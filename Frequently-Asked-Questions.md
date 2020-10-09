# What is the size impact of the Web SDK?

We know that SDK size impact is an important factor, and we continue to do everything we can to pack iProov's advanced technologies into as small a payload as possible. We get asked this question quite a bit, and it's a hard one to answer.

**The short answer**: as of version 3.0, we supply all of iProov's dependencies in a single bundle which is 1.4MB gzipped. This includes WebAssembly files and all required code dependencies. From 3.1, see the more comprehensive [Package Size](Package-Size) article.

**The long answer:** When including the iProov Web SDK into your project there are 2 options available to you. One being through a script tag into your web page or alternatively using NPM and bundling the SDK into your project which is the recommended way of integrating to achieve the smallest size possible.

When using the script tag integration the gzipped file will be downloaded and then cached in the browser.

When including the SDK with NPM assessing the size impact is more complicated. Dependencies are shared between your project and the SDK if any are matched which will lower the size impact of adding iProov to your bundle. The iProov Web SDK currently has the following dependencies:

```
    "@mattiasbuelens/web-streams-adapter": "^0.1.0-alpha.3",
    "@tensorflow-models/blazeface": "^0.0.5",
    "@tensorflow/tfjs-backend-wasm": "^1.7.4",
    "@tensorflow/tfjs-converter": "^1.7.4",
    "@tensorflow/tfjs-core": "^1.7.4",
    "@tensorflow/tfjs": "^1.7.4",
    "@tweenjs/tween.js": "^18",
    "@webcomponents/webcomponentsjs": "^2.4.3",
    "core-js": "^3.6.5",
    "events": "^3.0.0",
    "regenerator-runtime": "^0.13.7",
    "screenfull": "^5.0.2",
    "seedrandom": "~2.4.3",
    "socket.io-client": "^2.2.0",
    "three-full": "^28.0.2",
    "ua-parser-js": "^0.7.20",
    "web-component": "^1.0.25",
    "web-streams-polyfill": "^2.1.1"
```

_These calculations were performed in September 2020 and are correct as of iProov Web SDK 3.0.1._

This is achieved with a concept called "Tree Shaking" which for example should your app already use `@tensorflow/tfjs-core` (or another library which depends on `@tensorflow/tfjs-core`), the size impact that the SDK will have on your app will be lowered, becauses that module will be shared between your app and the iProov Web SDK when bundled using any ESM builder such as Webpack, Parcel or Rollup. More information about tree shaking can be found here: [https://bitsofco.de/what-is-tree-shaking/](https://bitsofco.de/what-is-tree-shaking/)

# Why am I seeing a 404 error on a token metadata request?

These 404 errors can be ignored and will disappear when the platform you are using has been upgraded, which will support the latest version of iProov Liveness.

Note that Liveness transactions are only supported on our beta platform as of October 1st 2020. To request access and for more information, please contact support@iproov.com.