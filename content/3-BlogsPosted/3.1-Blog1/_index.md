---
title: "Blog 1"
date: 2026-12-16
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## How does CloudFront reduce origin load during a game release like GTA VI?

**Posted by** Pham Hoai Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

When GTA VI became available for preloading, many players requested the same parts of the game at once. Sending a separate copy from the origin server to every player would quickly increase the load on that server. Pham Hoai Nam uses this example to explain how a content delivery network (CDN) distributes the work.

### How many of one million requests reach the origin?

Suppose one million requests are eligible for caching. Each cache layer forwards only the requests it cannot serve. The example uses three hypothetical cache hit rates.

| Cache layer | Incoming requests | Cache hit rate | Requests forwarded |
| --- | ---: | ---: | ---: |
| Edge Cache | 1,000,000 | 95% | 50,000 |
| Regional Edge Cache | 50,000 | 80% | 10,000 |
| Origin Shield | 10,000 | 90% | 1,000 |

Only **1,000 requests** reach the origin in this example. Without Origin Shield, the same assumptions yield 10,000 origin requests. The actual count also depends on how CloudFront handles requests that arrive at the same time.

### What happens when the cache is empty?

Imagine several players requesting a new file before the first copy reaches the cache. If the requests are eligible and share a cache key, CloudFront can use the result of the first fetch to serve the others. This is called *request collapsing*.
