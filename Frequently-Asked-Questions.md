# What is the size impact of the Web SDK?

We know that SDK size impact is an important factor, and we continue to do everything we can to pack iProov's advanced technologies into as small a payload as possible. We get asked this question quite a bit, and it's a hard one to answer.

**The short answer**: as of version 2.0.1, the initial payload is around 900kB without GZIP. Additional resources are loaded from our CDN once we have a connection to the iProov platform including face detector models, workers, and WebAssembly files. Altogether, without GZIP, the fully initialised size impact is around 1900kB. Using GZIP can cut this number massively, and for our CDN requested subresources, GZIP is enabled by default.

**The long answer:** When including the iProov Web SDK into your project there are 2 options available to you. One being through a script tag into your web page or alternatively using NPM and bundling the SDK into your project which is the recommended way of integrating to achieve the smallest size possible.

When using the script tag integration the gzipped file will be downloaded and then cached in the browser.

When including the SDK with NPM assessing the size impact is more complicated. Dependencies are shared between your project and the SDK if any are matched which will lower the size impact. The iProov Web SDK currently has the following dependencies:

```
@mattiasbuelens/web-streams-adapter: ^0.1.0-alpha.3
@tensorflow-models/blazeface: ^0.0.5
@tensorflow/tfjs: ^1.7.2
@tensorflow/tfjs-backend-wasm: ^1.7.2
@tensorflow/tfjs-converter: ^1.7.2
@tensorflow/tfjs-core: ^1.7.2
@webcomponents/webcomponentsjs: ^2.4.3
axios: ^0.19.0
events: ^3.0.0
screenfull: ^5.0.2
seedrandom: ~2.4.3
socket.io-client: ^2.2.0
three-full: 17.1.0
ua-parser-js: ^0.7.20
web-component: ^1.0.25
```

_These calculations were performed in April 2020 and are correct as of iProov Web SDK 2.0.5._

This is achieved with a concept called "Tree Shaking" which for example should your app already use axios (or another library which depends on axios), the size impact that the SDK will have on your app will be lowered as that module will be shared between your app and the iProov Web SDK when your app compiles using Webpack or any other ESM builder like Parcel, Rollup etc. More details about the concept of tree shaking can be found here: [https://bitsofco.de/what-is-tree-shaking/](https://bitsofco.de/what-is-tree-shaking/)