Integrating with Vue JS is super easy and can be done with just a few lines of code. The example below was taken from using [Vue create hello-world](https://cli.vuejs.org/guide/creating-a-project.html). Include the `<iproov-me>` web component and replace with your generated token. Then all you need to do is include the `@iproov/web-sdk` client.

```html
<template>
  <div class="hello">
    <iproov-me token="***YOUR_TOKEN_HERE***"
      ><!-- replace with your generated token -->
      <!-- add any custom slots here -->
      <div slot="button">
        <button type="button">Scan Face <small>Vue Example</small></button>
      </div>
    </iproov-me>
  </div>
</template>

<script>
  require("@iproov/web-sdk") // include the @iproov/web-sdk client
  export default {
    name: "HelloWorld",
    props: {
      msg: String,
    },
  }
</script>
```
