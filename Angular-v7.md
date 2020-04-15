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
## Local language file
Add below to your `tsconfig.json` file to import json files locally in Angular. The example below is based from the [Angular integration examples](#Angular-v7).

```json
{
  "resolveJsonModule": true,
  "esModuleInterop": true
}
```

```typescript
import { Component, OnInit, Injectable } from "@angular/core"
import "@iproov/web"

import Language from "./lang.json" // enter your relative path to desired language file

@Component({
  selector: "app-iproov",
  templateUrl: "./iproov-component.html",
})
export class IproovComponent implements OnInit {
  constructor() {
    // this.getData() // external file example
    this.language = <any>Language // local file example
    this.token = "***YOUR_TOKEN_HERE***" // replace with your generated token
  }

  ngOnInit() {
    // inject iproov-me component into page with token
    window.addEventListener("WebComponentsReady", () => {
      let iProovMe = document.createElement("iproov-me")
      // set your generated token
      iProovMe.setAttribute("token", this.token)
      iProovMe.setAttribute("language", JSON.stringify(this.language))

      // inject iproov element into your page
      document.getElementById("iproov-container").insertAdjacentElement("beforebegin", iProovMe)
    })
  }
}
```
## External language file
Add below to your `tsconfig.json` file to import json files locally in Angular. The example below is based from the [Angular integration examples](#Angular-v7).

```json
{
  "resolveJsonModule": true,
  "esModuleInterop": true
}
```

You then need to import `HttpClientModule` within your `app.module.ts`

```typescript
import { BrowserModule } from "@angular/platform-browser"
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from "@angular/core"
import { HttpClientModule } from "@angular/common/http" // import HttpClientModule from Angular

import { AppRoutingModule } from "./app-routing.module"
import { AppComponent } from "./app.component"
import { IproovComponent } from "./iproov.component"
@NgModule({
  declarations: [AppComponent, IproovComponent],
  imports: [
    BrowserModule,
    HttpClientModule, // add new imported module here
    AppRoutingModule,
  ],
  providers: [],
  bootstrap: [AppComponent],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
})
export class AppModule {}
```

Then within your component, you can access the HttpClient and inject into the `<iproov />` component as shown below.

```typescript
import { Component, OnInit, Injectable } from "@angular/core"
import { HttpClient } from "@angular/common/http" // import HttpClient from angular
import "@iproov/web"

@Component({
  selector: "app-iproov",
  templateUrl: "./iproov-component.html",
})
export class IproovComponent implements OnInit {
  // add HttpClient to component
  constructor(private http: HttpClient) {
    this.getData()
  }
  getData() {
    // get the json file and return as a string
    this.http.get("https://path-to-your-lang-file.json", { responseType: "text" }).subscribe(res => {
      this.language = <any>res
      this.injectElement()
    })
  }
  ready = false
  language = ""
  token = "***YOUR_TOKEN_HERE***" // replace with your generated token
  ngOnInit() {
    // inject iproov-me component into page with token
    window.addEventListener("WebComponentsReady", () => {
      this.ready = true
      this.injectElement()
    })
  }

  injectElement() {
    // only inject <iproov> component if lanugage has loaded and WebComponentsReady event has fired
    if (this.ready && this.language) {
      let iProovMe = document.createElement("iproov-me")
      // set your generated token
      iProovMe.setAttribute("token", this.token)
      iProovMe.setAttribute("language", this.language)

      // inject iproov element into your page
      document.getElementById("iproov-container").insertAdjacentElement("beforebegin", iProovMe)
    }
  }
}
```
