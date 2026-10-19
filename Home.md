Welcome to the Web SDK Wiki. The [README](https://github.com/iProov/web) is the reference for the SDK's options, slots and events; these pages cover integration recipes and the operational detail around them.

## Upgrading

- The [latest changelog](https://github.com/iProov/web/blob/master/CHANGELOG.md) for a summary of fixes and improvements.
- The [Upgrade Guide](https://github.com/iProov/web/wiki/Upgrade-Guide) for the breaking changes between releases.

**7.0.0 is a breaking release.** The SDK is now an ES module only — a classic `<script src="...">` tag no longer executes, `require()` is unsupported, and the `window.IProov` global has been removed. The default camera filter also changed from `shaded` to `clear`, which changes how every claim looks unless you set `filter` explicitly. Read the Upgrade Guide before you deploy it.

If you need any assistance with an upgrade, we're always available at [support@iproov.com](mailto:support@iproov.com).

## Framework Integration Guides

We support any framework version that is still receiving security patches from its maintainers. Where a framework publishes a support policy, that policy is the reference rather than a version number on this page — so these guides stay accurate as each support window moves.

- [Angular](https://github.com/iProov/web/wiki/Angular) (Standalone, Zoneless) — any [actively supported Angular version](https://angular.dev/reference/releases#actively-supported-versions), which at the time of writing is v20 and above
- [React](https://github.com/iProov/web/wiki/React) (Hooks) — React 19 and above. React publishes no support policy and patches only the latest major; see [React versions](https://react.dev/versions)
- [Next.js](https://github.com/iProov/web/wiki/NextJS) (SSR, Dynamic Import) — any release in Active or Maintenance LTS under the [Next.js support policy](https://nextjs.org/support-policy), which at the time of writing is v15 and above
- [Vue](https://github.com/iProov/web/wiki/Vue) (Vite) — Vue 3 and above. [Vue 2 reached end of life](https://v2.vuejs.org/eol/) on 31 December 2023 and receives no further patches

## Deployment and hosting

- [Serving Assets And CORS](https://github.com/iProov/web/wiki/Serving-Assets-And-CORS) — hosting the SDK's runtime assets on your own origin.
- [Content Security Policy](https://github.com/iProov/web/wiki/Content-Security-Policy) — the directives the SDK needs.
- [Cross Origin Isolation](https://github.com/iProov/web/wiki/Cross-Origin-Isolation) — `COOP` / `COEP`, and the one setting that breaks the Iframe Bridge.
- [Package Size](https://github.com/iProov/web/wiki/Package-Size) — what the SDK adds to your bundle, and what your users download.

## Behaviour and examples

- [User Gestures](https://github.com/iProov/web/wiki/User-Gestures) — which capabilities need a real user gesture, and what silently breaks without one.
- [Camera Selection Example](https://github.com/iProov/web/wiki/Camera-Selection-Example) — letting the user pick between multiple cameras.
- [Liveness Support Checker Example](https://github.com/iProov/web/wiki/Liveness-Support-Checker-Example) — gating the journey on device support.

For everything else, please [see the FAQ](https://github.com/iProov/web/wiki/Frequently-Asked-Questions).
