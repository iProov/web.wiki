**Target SDK Version: 3.1+**

iProov has been asked to provide guidance to certain customers around the deployment of CSP. Prior to version 3.1, we have required `unsafe-eval`, but this is something that we have avoided from 3.1.0 onwards. As we rely on using WebAssembly, and [to date browser vendors and working groups not converged on this technology with regard to CSP](https://github.com/WebAssembly/content-security-policy/blob/master/proposals/CSP.md#behavior-of-current-implementations), it's complicated.

There are currently proposals in motion to add a specific exception for WASM, while continuing to block eval in JavaScript, which should allow us to provide a single recommendation that would apply to all modern browsers once universally available.

Until that time, we can offer a tiered-browser approach to CSP, as Safari behaves differently from others.

### Recommended Configuration Additions

In order for us to support our customers deploying CSP, we advise the below configurations as a starting point.

* If you set custom `base_url` or `assets_url` settings, then `*.secure.iproov.me` and `cdn.iproov.app` will need to be interchanged respectively.
* If you serve Web SDK assets from the same origin, then workers shall be instantiated directly. Otherwise the cross-origin Worker pattern is used, which requires `blob:` in `worker-src` and `child-src` as appropriate.
* Combine the `CSP_NONCE_ATTRIBUTE` with the `csp_nonce` option available starting in `3.1.0-beta.3`.
* If you do not wish to use a nonce, then it can be substituted with `unsafe-inline` instead.

### A-Grade (CSP Level 3 Browsers like Chrome, Edge, Firefox)
```
default-src 'self' https://cdn.iproov.app;
font-src 'self';
script-src blob: https://cdn.iproov.app;
style-src https://cdn.iproov.app 'nonce-CSP_NONCE_ATTRIBUTE';
worker-src blob: https://cdn.iproov.app;
connect-src https://*.secure.iproov.me wss://*.secure.iproov.me;
object-src 'none';
base-uri 'none';
frame-ancestors 'none';
form-action 'self';
report-uri: https://csp.example.com/report;
```

### B-Grade (Safari)
```
default-src 'self' https://cdn.iproov.app;
font-src 'self';
script-src blob: https://cdn.iproov.app 'unsafe-eval';
style-src https://cdn.iproov.app 'nonce-CSP_NONCE_ATTRIBUTE';
worker-src blob: https://cdn.iproov.app;
child-src blob: https://cdn.iproov.app;
connect-src https://*.secure.iproov.me wss://*.secure.iproov.me;
object-src 'none';
base-uri 'none';
frame-ancestors 'none';
form-action 'self';
report-uri: https://csp.example.com/report;
```

Replace `csp.example.com` with a reporting service such as https://report-uri.com/ or https://sentry.io/, however we will need paid accounts for these.

Note that:
* This advice is relevant to Web SDK 3.1.0 GA.
* There is no one-size-fits-all CSP template.
* These requirements will change according to how the Web SDK is integrated into your web app.

#### Why do you require a nonce or unsafe-inline for style-src?
We deliver a small payload of inline CSS to ensure `<iproov-me>`  won't cause a FOUC before, during or after it loads into the DOM. It is more convenient for all if the component self-manages its critical render path; in this way, no configuration is needed from the integration team.

#### Known issues
* As of November 2020, there is a single CSP exception that is emitted from our web component wrapper if unsafe-inline is not specified within script-src. This can be safely ignored.
* As of November 2020, `script-src unsafe-eval` is required in Safari for the correct operation of any WebAssembly module.

iProov's ultimate goal is to ensure that our SDK requires minimal content security modification beyond allowlisting the base (streaming) and asset URLs.

---

## Preventing Unauthorised Framing

We strongly recommend that you configure your web app to prevent it from being framed by other sites, except for your own domain (e.g. `www.example.com`). This helps protect your users from clickjacking and other security risks while using our Web SDK.

You can achieve this by setting the following HTTP response headers on any page that incorporates our SDK:

### Content Security Policy (CSP)

```
Content-Security-Policy: frame-ancestors 'self' https://www.example.com;
```

Please make sure that the domain at the end is the domain you are using for our Web SDK integration. If you don't need to allow framing from any external domain, you can simply use:

```
Content-Security-Policy: frame-ancestors 'self';
```

Or to completely prevent any framing (as shown in our recommended configurations above):

```
Content-Security-Policy: frame-ancestors 'none';
```

For more information, see the [MDN documentation on frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors).

### X-Frame-Options (Legacy Browser Support)

For legacy browser support, you should also set the `X-Frame-Options` header:

```
X-Frame-Options: SAMEORIGIN
```

This header ensures that only your own domain can frame your web app, while all other sites (e.g. attacker phishing sites) are blocked from doing so.

If you want to prevent all framing (equivalent to `frame-ancestors 'none'`), use:

```
X-Frame-Options: DENY
```

Note: `X-Frame-Options` is superseded by `frame-ancestors` but is still recommended for browsers that don't fully support CSP Level 2. Unlike `frame-ancestors`, `X-Frame-Options` cannot allowlist multiple specific external domains—if you need multi-origin framing support, rely on CSP `frame-ancestors` instead.

---

## Origin Checking

When integrating the Web SDK, we recommend implementing server-side origin validation as an additional security measure. This is particularly relevant for WebSocket connections.

### Why Origin Checking Matters

Without origin validation, a malicious website could attempt to establish WebSocket connections to your server on behalf of a user, potentially as part of a cross-site WebSocket hijacking or phishing attack. Validating the `Origin` header on your server helps prevent such attacks by ensuring requests only originate from your authorised domains.

### Implementation

On your server, maintain an allowlist of permitted origins for your integration:

```
https://example.com
https://example.edu
https://example.org
```

Note that origins include the scheme (e.g. `https://`), so ensure your allowlist matches the full origin format.

When handling connections or requests, validate the `Origin` header against this allowlist and reject any connections that don't match.

For more information about the Origin header, see the [MDN documentation on Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Origin).

Note: Origin checking must be implemented on the server-side of your integration. The Web SDK connects to iProov endpoints (e.g. `wss://*.rp.secure.iproov.me/`), and while iProov validates origins on our infrastructure, you should also implement origin validation on your own servers that interact with the SDK.
