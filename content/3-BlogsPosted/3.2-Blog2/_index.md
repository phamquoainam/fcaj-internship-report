---
title: "Blog 2"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Why does the API return HTML when the frontend works?

**Posted by** Khanh Duy · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

In Khanh Duy’s example, a React page loads successfully, but the application fails when it tries to read product data. The browser reports *Unexpected token '<'* because the response begins with an HTML tag where the application expects JSON.

### Where did the 404 become a 200?

CloudFront routes paths beginning with **/prod/** to API Gateway and sends other requests to S3 for the frontend. To support page refreshes on React routes, the example uses a custom error response that serves **/index.html** with status 200 for a 403 or 404.

That error rule applies to the entire CloudFront distribution. It can therefore replace an API error as well.

| Where the response is observed | HTTP status | Response body |
| --- | --- | --- |
| API Gateway when a product is missing | 404 Not Found | A JSON message explaining that the product was not found |
| Browser after CloudFront replaces the error page | 200 OK | HTML for the React application |

### How to diagnose and fix the issue

1. Open **Network** in the browser’s developer tools. Select the failing request and inspect the URL, HTTP status, *Content-Type* header, and the body in the **Response** tab.
2. Check the routing rules and the path sent to API Gateway. If the request already includes **/prod**, adding the prefix again can produce **/prod/prod/products**.
3. Rewrite only frontend routes to **/index.html**. Preserve the API’s status code and error body, then test both successful and failed requests.
