---
title: "Blog 2"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# The frontend works, so why is the API returning HTML?

**Posted by** Khanh Duy · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

The React app loads normally. When you open a product page, the browser reports `Unexpected token '<'` at the call to `response.json()`. Yet the **Network** tab shows `200 OK` for `GET /prod/products/123`.

In our example, the first clue is the `<` character. Open the **Response** tab and the first line reads `<!doctype html>`. The browser received the React page where the application expected product data.

## One domain, two origins

Suppose we deploy the React frontend to Amazon S3 and use Amazon API Gateway for backend requests. Both share a domain through a single CloudFront distribution. CloudFront uses path patterns in its cache behaviors to decide which origin receives each request.

| Request path | Behavior | Origin | Expected response |
| --- | --- | --- | --- |
| `/prod/products/123` | `/prod/*` | API Gateway | Product data or an error message in JSON |
| `/assets/main.js` | Default (`*`) | S3 | JavaScript |
| `/index.html` | Default (`*`) | S3 | The React application's HTML page |

CloudFront checks the behaviors in order and uses the first matching path pattern. If none matches, the default behavior applies. In this example, the product request can reach the correct API Gateway origin and the browser can still receive HTML.

![CloudFront routes /prod/* to API Gateway and other paths to S3. A shared error rule can turn a JSON 404 into a 200 response with index.html.]({{< asset "images/3-BlogsPosted/cloudfront-api-html.png" >}})

*Figure 1. A distribution-wide error rule can replace the API's JSON error with the React page from S3. [Open the team's original diagram in Vietnamese]({{< asset "images/3-BlogsPosted/cloudfront-api-html.png" >}}).*

## How an API 404 becomes a 200 OK in the browser

When a user refreshes `/products/123`, S3 may return `403` or `404` because there is no file at that path. A common approach for a React app is to configure a **custom error response** that serves `/index.html` with status `200`. React Router handles the path once the app loads.

The detail that is easy to miss is that this rule applies to **the entire distribution**. Suppose a customer looks up a product that does not exist. The API sends the following response.

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"message":"Product not found"}
```

If CloudFront is configured to replace a `404` with `/index.html`, it looks up the behavior matching the error page path. In the table above, `/index.html` matches the default behavior. If CloudFront retrieves the file from S3, the browser may receive the following response.

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html>
<html>...</html>
```

Now `response.ok` is `true`. When the application calls `response.json()`, the parser fails on the first `<` character. The original “Product not found” message is gone.

## 1. Preserve API error responses

On a shared distribution, our team avoids mapping every `403` and `404` to `/index.html`. How we handle page refreshes depends on the frontend routing strategy.

- **Hash routes** such as `/#/products/123`. The browser sends only `/` to CloudFront and handles the fragment after `#` locally. If the root already serves the React app, these routes need no custom error response.
- **Path-based routes** such as `/products/123`. A CloudFront Function attached to the frontend behavior at the *Viewer request* stage can rewrite known React routes to `/index.html`. Leave API paths and static file requests untouched, including requests for missing files.

## 2. Use separate cache settings for the frontend and API

JavaScript, CSS, and image files can benefit from caching. For an API that returns user-specific data, our team suggests the following starting configuration for the `/prod/*` behavior.

| Setting | Suggested value | Reason |
| --- | --- | --- |
| Cache policy | `CachingDisabled` | Each request fetches fresh data from the API. |
| Origin request policy | `AllViewerExceptHostHeader` | CloudFront forwards the request details and replaces the browser's `Host` header with the API Gateway origin domain. |
| Allowed HTTP methods | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` | Select this group if the API needs `POST` or `PATCH`. API Gateway and the backend still control which methods each route accepts. |
| Origin protocol policy | `HTTPS only` | CloudFront connects to API Gateway over HTTPS. |
| Origin path | Leave blank in this example | The request path already includes the `/prod` stage. Adding it again would produce `/prod/prod/products/123`. |

**Does disabling caching fix the problem?** With `CachingDisabled`, CloudFront does not cache a `404` response or its custom error page. The error rule can still replace the response on each request. If the policy allows caching, also check the *Error Caching Minimum TTL* and headers such as `Cache-Control` from the origin.

## Check the result in Developer Tools

1. Open **Network**, select the failed request, and inspect the **Request URL**. Check whether `/prod` is missing or appears twice.
2. In **Headers**, check both **Status Code** and **Content-Type**. Open **Response** to inspect the actual body.
3. If you see HTML, check which behavior matches the URL, which origin receives the request, and the distribution's **Error pages** settings.
4. Once the updated configuration is deployed, repeat the following checks.

| Test | Expected result |
| --- | --- |
| Request an existing product from the API | `200` with product data in JSON |
| Request a missing product from the same API | `404` with a JSON error message |
| Refresh a product page in the frontend | React opens the correct product page |
| Request a missing JavaScript file | The origin's error status is preserved. The browser does not receive the React page with status `200`. |

## What I learned

When checking the conversation list API, I want to know where the request went and whether errors still reach the frontend in the expected format. Our team tested the same `/prod/conversations` path three ways in Sydney.

| Test | Observed response | What I check |
| --- | --- | --- |
| E02 · CloudFront with a valid token | `200`, JSON | The request reached the REST API. |
| E05 · CloudFront without a token | `401`, JSON | The frontend can detect the authentication error and handle sign-in. |
| E04 · Direct API origin request with a valid token but no origin verification header | `403`, JSON | A valid token alone cannot bypass CloudFront. |

If all three returned `200`, I would check **Response** for signs of `index.html` and compare the [CloudFront configuration in 5.3.6](../../5-workshop/3-manual-deployment/6-s3-cloudfront-waf/) with the [E02, E04 and E05 screenshots in 5.4.2](../../5-workshop/4-testing-demo/2-auth-access-security/).

## References

- [AWS – Change response codes returned by CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages-response-code.html)
- [AWS – How CloudFront processes HTTP 4xx and 5xx status codes from your origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HTTPStatusCodes.html)
- [AWS – Cache behavior settings and path pattern order](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)
- [AWS – Managed origin request policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [AWS – Origin settings and origin path](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html)
- [AWS – Rewriting request URLs with CloudFront Functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/example_cloudfront_functions_url_rewrite_single_page_apps_section.html)
