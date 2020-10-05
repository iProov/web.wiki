**Target SDK Version: 3.1+**

The Web SDK needs to load WebAssembly files, JavaScript worker files, various Tensorflow support resources, CSS styles and various fonts to function correctly.

As a consumer of the Web SDK, if you choose to serve these assets via your own web server or reverse proxy, you must ensure the correct Content-Type and CORS headers are set.

File Type|Extension|Required Content-Type|Compressable?
---------|---------|---------------------|-------------
Binary|.bin|application/octet-stream|:heavy_check_mark:
WASM (Binary)|.wasm|application/wasm|:heavy_check_mark:
Stylesheet|.css|text/css|:heavy_check_mark:
OpenType Fonts|.eot| application/vnd.ms-fontobject|:heavy_check_mark:
Web Open Fonts|.woff| application/font-woff|:heavy_check_mark:
TrueType Fonts|.ttf|application/x-font-truetype|:heavy_check_mark:
Fonts|.svg|image/svg+xml|:heavy_check_mark:
JavaScript workers|.worker.js|application/javascript|:heavy_check_mark:

## CORS

With the exception of the transaction metadata endpoint, the static Web SDK assets do not interact with CORS, because only ["simple" requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#Simple_requests) are made, i.e. GET, no credentials, no request payload.

Our recommendation is that you do not set, add, update or remove any CORS headers for any endpoint that the Web SDK directly interacts with, including the metadata endpoint. Any headers from the iProov API, CDN, or your own service location that serves up assets should be transparently passed through. The metadata endpoint that is called before a transaction requires a [preflight check](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#Preflighted_requests), and the platform responds with specific CORS headers to avoid insecure blanket configurations, such as setting the ACAO header to * for all requests.

If your server configuration deviates from this, it may result in misconfiguration that prevents the Web SDK from working properly. It may be the case that there is an overly permissive configuration that applies to both your application's assets as well as any reverse proxy configuration. If you suspect this is the case, please get in touch with us at support@iproov.com and we can help - we love talking about CORS!

Read more about CORS here: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

## Compression

If you serve these files yourself, it's possible and highly recommended to switch on GZip compression.

## Common errors

Below are some common errors you'd expect to see in the console as a result of misconfiguration:

- WebAssembly headers are incorrect or content is corrupt: `WebAssembly.instantiate(): expected magic word`
- WebAssembly headers are incorrect: `Failed to execute 'compile' on 'WebAssembly': Incorrect response MIME type. Expected 'application/wasm'., falling back to ArrayBuffer instantiation.`

If everything is correctly configured, no such errors should occur in the console and you will be able to run an iProov transaction end to end.