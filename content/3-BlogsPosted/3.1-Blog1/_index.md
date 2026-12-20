---
title: "Blog 1"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# How Amazon CloudFront reduces origin load during a game launch like GTA VI

**Posted by** Pham Hoai Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

Imagine 10,000 players asking for the same piece of a game in the same second. If CloudFront already has a copy in its cache, it can send the data straight away. But what if downloads have just opened and none of the caches has a copy yet? How many requests will reach the server that stores the original file, known as the origin?

That was the question that caught my attention in [AWS's account of the Grand Theft Auto VI launch](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/). The game is over 200 GB, so consoles download it in smaller pieces called *chunks*. Many players can ask for the same chunk while the cache is still empty.

![A phone showing the GTA VI pre-load announcement and November 19, 2026 launch date]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-preload.png" >}})

*Figure 1. Players could download game files in advance of the November 19, 2026 launch. [Open full-size image]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-preload.png" >}}).*

## Where and when did traffic peak?

According to AWS, game download traffic on CloudFront reached **3.6 times** its usual daily peak on November 10, 2026, during the pre-load period. At launch, it reached **4.1 times** the usual peak. The game unlocked at local midnight, so different regions experienced surges at different times.

At the busiest point, CloudFront carried **122 Tbps** of gaming traffic. That figure includes game downloads and video on Twitch and Amazon IVS. In the same minute, traffic across all CloudFront customers exceeded 250 Tbps. Using 122 Tbps as an estimate for GTA VI downloads alone would overstate the bandwidth used by the game.

![Game downloads in Spain reaching 9.6 times the usual daily peak at 00:30]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-spain.png" >}})

*Figure 2. In Spain, the pink line shows traffic at edge locations. It reached 9.6 times the usual daily peak half an hour after pre-loading opened. [Open full-size image]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-spain.png" >}}).*

![One embedded POP in São Paulo rising from 18% of capacity at 23:59 to 89% at 00:03]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-sao-paulo.png" >}})

*Figure 3. The São Paulo chart covers all CloudFront traffic at one site inside an internet service provider (ISP). Utilization rose from 18% to 89% of capacity in four minutes. [Open full-size image]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-sao-paulo.png" >}}).*

The charts answer different questions. The one for Spain shows how much demand grew compared with a typical day. The one for São Paulo shows how much spare capacity a particular site had left. When planning for a sudden burst of demand, or *flash crowd*, I need to consider both when the traffic arrives and where it lands.

## How much difference can 1.1 percentage points make?

CloudFront serves users from nearby sites called *edge locations*. Some ISPs also host CloudFront servers inside their own networks at *embedded points of presence (POPs)*. When a chunk is available there, the download can stay within the player's ISP network.

AWS compared the proportion of requests served from cache, known as the *cache hit ratio*, at both types of site on launch day. Our team applied those ratios to **one million requests** at each type of site to see what the difference would mean.

| Site | Cache hit ratio measured by AWS | Estimated misses per million requests |
| --- | ---: | ---: |
| Edge location | 98.4% | 16,000 |
| Embedded POP | 99.5% | 5,000 |

At the same request volume, a difference of 1.1 percentage points means 11,000 fewer cache misses, a reduction of about **68.8%** from the initial 16,000. A miss at this point can still be served by the next cache tier.

AWS also measured about 18% lower median time to first byte (TTFB) at embedded POPs, with error rates staying at normal levels. TTFB tells us how long a player waits for data to start arriving. Total download time also depends on the transfer rate throughout the download.

## Following a chunk through the cache

![Reference architecture from a console through an embedded POP, edge location, regional edge cache, and Origin Shield to Amazon S3 replicas]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-architecture.png" >}})

*Figure 4. AWS reference architecture for a large game launch. The actual GTA VI deployment may differ. [Open full-size image]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-architecture.png" >}}).*

### 1. Check download permissions

A player can present a signed URL or a signed cookie to show that they have permission to download the content. On the origin side, Origin Access Control (OAC) lets CloudFront sign requests to Amazon S3. The first check controls who can download the file. The second controls which service can read it from the bucket.

### 2. Look for the chunk at each cache tier

When an edge location lacks a chunk, CloudFront can check a *regional edge cache* shared by several locations. If the chunk is still missing, the request can pass through **Origin Shield**, an optional cache tier in front of the origin.

Suppose one million cacheable requests pass through the three tiers below. Each assumed hit ratio applies only to the requests that reach that tier.

| Cache tier | Incoming requests | Assumed hit ratio | Requests forwarded |
| --- | ---: | ---: | ---: |
| Edge location | 1,000,000 | 95% | 50,000 |
| Regional edge cache | 50,000 | 80% | 10,000 |
| Origin Shield | 10,000 | 90% | 1,000 |

In this example, the origin receives **1,000 requests**. Removing Origin Shield while keeping the first two ratios unchanged would leave 10,000 requests for the origin. This calculation considers only cache hits and misses. It leaves out retries, revalidation, requests that bypass a tier, and concurrent requests that can be combined.

### 3. Combine requests while the cache is empty

Back to the opening question. When several players request a cacheable chunk with the same *cache key*, CloudFront can forward the first request and use its response to satisfy the others that arrive while it waits. This is called **request collapsing**.

![An example showing 10,000 requests for a single chunk reduced to 40, then 4, then one request to the origin]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-request-collapsing.png" >}})

*Figure 5. AWS uses illustrative numbers to show what can happen when many consoles request the same uncached chunk at once. [Open full-size image]({{< asset "images/3-BlogsPosted/cloudfront-gta-vi-request-collapsing.png" >}}).*

In this example, 40 edge locations forward a total of 40 requests. Four regional edge caches combine them into four requests to Origin Shield. Under these conditions, **one request reaches the origin** for that chunk.

If the cache key includes a different tracking ID for each player, CloudFront can treat the same file as many distinct objects. This reduces the opportunity to combine requests. For public files, I would check which parameters actually change the content before including them in the cache key.

### 4. Retrieve files across AWS Regions

In the diagram, an S3 Multi-Region Access Point provides a single endpoint for buckets in multiple Regions. CloudFront Functions can choose the origin and Origin Shield Region for each request. When a chunk has to come from the origin, the access point routes the request to an available bucket close to the requesting location.

The deployment team still needs to configure S3 Replication and check file versions in each Region before opening downloads. A single endpoint is of limited use if one bucket is missing the latest update.

## What I would apply to OmniInbox

[RIPE Labs measurements](https://labs.ripe.net/author/emileaben/whos-delivering-gta-6-a-ripe-atlas-measurement-story/) show that PlayStation and Xbox download hostnames can direct users to several CDNs through DNS. CloudFront measurements therefore cover only part of the delivery network that players use.

Several agents can request the same JavaScript file from the Agent Portal at once. For eligible requests with the same cache key, CloudFront can serve multiple viewers with one origin fetch. Before proposing Origin Shield, I would measure how often S3 actually receives repeated requests for the same file version.

On the backend, I see a different timing problem. By the time SQS delivers a Telegram message again, the first attempt may have finished. The question is whether the message has already been stored. In [Workshop 5.4.3](../../5-workshop/4-testing-demo/3-deduplication-retry-dlq/), the Normalizer Lambda identifies the original message by `telegram#chatId#msgId`. Two chats with the same `msgId` still produce distinct keys.

I would measure each case separately. For static files, I would count requests reaching S3. For messages, I would count DynamoDB records for the same source identifier after reprocessing.

## References

- [AWS – How Amazon CloudFront helped deliver Grand Theft Auto VI to players, November 23, 2026](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/)
- [Wendell and Freedman – Going Viral: Flash Crowds in an Open CDN](https://doi.org/10.1145/2068816.2068867) · [Princeton University abstract](https://collaborate.princeton.edu/en/publications/going-viral-flash-crowds-in-an-open-cdn/)
- [AWS – How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [AWS – Use Amazon CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html)
- [IETF – RFC 9111 on HTTP caching](https://www.rfc-editor.org/rfc/rfc9111.html)
- [AWS – Understand the cache key](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html)
- [AWS – Configuring replication for use with Multi-Region Access Points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiRegionAccessPointBucketReplication.html)
- [AWS – Serve private content with signed URLs and signed cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)
- [RIPE Labs – Who’s Delivering GTA 6? A RIPE Atlas Measurement Story](https://labs.ripe.net/author/emileaben/whos-delivering-gta-6-a-ripe-atlas-measurement-story/)
