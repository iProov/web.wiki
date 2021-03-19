Target SDK Version: 3.2+

## 🖼 Iframe Bridge for Safari

If integrating iProov Liveness into an iframed document, you must use Iframe Bridge to support Safari on iOS versions prior to iOS 15.

These affected versions don't support the device sensors we need, even if you grant permission using the iframe feature policy. Here is briefly how we work around that:

1. Iframe Bridge will open the SDK in a new tab.
2. The user will perform their Liveness transaction within that tab.
3. When complete, the tab will automatically and seamlessly close, and the host page can continue as normal.

### Integration

**Step 1: Bind and respond to the `iframe_handover` event**

The following properties are exposed in `event.detail`:

  - **title** - data type: string - the document title
  - **bodyTemplate** - data type: string - the document body HTML which must contain an element with the ID of `iproov-container`
  - **criticalCSS** - data type: string - any critical CSS to display while loading the new page
  - **css** - data type: string[] - an array of any secondary CSS files that you wish to load
  - **js** - data type: string[] - an array of any secondary JavaScript files that you wish to load

See the example:

```javascript
const iframeHandoverYield = (event) => {
  Object.assign(event.detail, {
    title: "iProov - iFrame Bridge",
    bodyTemplate: `
<main role="main">
<section class="text-center mt-4">
<div id="iproov-container" class="mx-auto w-75"></div>
</section>
</main>
`,
    criticalCSS: "body { margin: 0; padding: 0; background: hotpink; }",
    css: Array.from(document.querySelectorAll("link[rel=stylesheet]")).map((link) => link.href),
    js: [],
  })
}

iProovComponent.addEventListener("iframe_handover", iframeHandoverYield)
```

**Step 2: Optionally, specify the `iframe_handover_button` slot.**

This slot will be displayed if the Web SDK detects it's been instantiated on a webpage inside an iframe on iOS.
Note that the SDK does not check the version as we don't know when any bugfix to enable Liveness sensors will be released.

Here is the default markup:

```html
<slot name="iframe_handover_button">
  <button role="button" type="button" aria-label="Click to open new window" tabindex="1" class="iproov-lang-heading">
    Begin in new window
  </button>
</slot>
```

**Step 3: Continue as normal.**

Users using iProov Liveness on affected devices will complete Liveness in the new Iframe Bridge tab.
When capture is complete, the Iframe Bridge tab seamlessly closes.
The host window and Web SDK will receive progress updates as normal.