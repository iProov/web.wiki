Integrating with an Angular project has a few steps that need to be implemented to work out of the box. You will first need to create a custom Angular component which will allow you to inject the iProov Web SDK into your project.

> Note that the iProov Web SDK has only been tested with Angular v7 and may not be compatible with earlier versions.

The example below shows how to use iProov within your application and an example integrating with some of the events available for you to use. [View the full list of events](#https://github.com/iProov/web#-events)

`iproov-component.html`

```html
<!-- <iproov-me> web component is injected here-->
<div id="iproov-container"></div>
```

`iproov.component.ts`

```javascript
import { Component, OnInit } from "@angular/core"
import "@iproov/web"

@Component({
  selector: "app-iproov", // component name used to inject iproov into app <app-iproov>
  template: "./iproov-component.html", // iproov-component.html as shown above
})
export class IproovComponent implements OnInit {
  token = "***YOUR_TOKEN_HERE***" // replace with your generated token
  ngOnInit() {
    //- Wait for web components to be ready before trying to use them
    window.addEventListener("WebComponentsReady", () => {
      const iProovMe = document.createElement("iproov-me")

      //- Bind any events before injecting into the page (must be before to work)
      iProovMe.addEventListener("unsupported", () => {
        console.warn("unsupported event was fired!")
      })

      //- Set your generated token
      iProovMe.setAttribute("token", this.token)

      //- Inject any custom slots
      iProovMe.innerHTML = `
      <div slot="button">
          <button type="button">
              Scan Face
          </button>
      </div>`

      //- An alternative way of injecting a custom slots
      const buttonSlot = document.createElement("button")
      buttonSlot.setAttribute("slot", "button")
      buttonSlot.innerHTML = `Scan Face`
      iProovMe.appendChild(buttonSlot)

      //- Inject iproov element into your page
      document.getElementById("iproov-container").insertAdjacentElement("beforebegin", iProovMe)
    })
  }
}
```

You will then need to inject the component into your application and also tell Angular that we are using custom web components. The code below is from the `angular-cli` default generated app.

`app.module.ts`

```javascript
import { BrowserModule } from "@angular/platform-browser"
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from "@angular/core" // import Custom Elements from Angular

import { AppRoutingModule } from "./app-routing.module"
import { AppComponent } from "./app.component"
import { IproovComponent } from "./iproov.component" // import the iproov component we just created

@NgModule({
  declarations: [
    AppComponent,
    IproovComponent, // include the iproov component
  ],
  imports: [BrowserModule, AppRoutingModule],
  providers: [],
  bootstrap: [AppComponent],
  schemas: [
    CUSTOM_ELEMENTS_SCHEMA, // define the custom element schema
  ],
})
export class AppModule {}
```

We then need to reference our new component in our app. The code below is again from the `angular-cli` default generated app.

`app.component.html`

```html
<div style="text-align:center">
  <app-iproov></app-iproov>
  <h1>
    Welcome to {{ title }}!
  </h1>
</div>
```
