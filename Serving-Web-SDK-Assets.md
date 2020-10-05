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

## Compression

If you serve these files yourself, it's possible and highly recommended to switch on GZip compression.

## Common errors

Below are some common errors you'd expect to see in the console as a result of misconfiguration:

- WebAssembly headers are incorrect or content is corrupt: `WebAssembly.instantiate(): expected magic word`
- WebAssembly headers are incorrect: `Failed to execute 'compile' on 'WebAssembly': Incorrect response MIME type. Expected 'application/wasm'., falling back to ArrayBuffer instantiation.`

If everything is correctly configured, no such errors should occur in the console and you will be able to run an iProov transaction end to end.