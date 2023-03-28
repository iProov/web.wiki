# Web SDK Options

The behavior of the iProov Biometrics Web SDK can be altered by setting the following options as attributes of the `<iproov-me>` tag in the same way as the token. See below for a detailed explanation of each option or alternatively see a more [compact example in our main documentation](https://github.com/iProov/web/#-options).

## Allow Landscape

When `allow_landscape` is set to `true`, handheld devices will be able to start in landscape orientation.

Here is the behaviour:

- For GPA and Liveness, landscape orientation is blocked in most handheld devices.
- For Liveness, no handheld device will be able to start in landscape mode, regardless of this setting.
- This blocking behaviour is not enforced on Android tablets due to the varying position of their camera.
- When in landscape mode in an affected UX, the iProov component will display the `rotate_portrait` slot.
- Desktop devices are unaffected by `allow_landscape`.

See [slots](https://github.com/iProov/web/#-slots) for details on how to override the `rotate_portrait` slot.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" allow_landscape="true"></iproov-me>
```

## Aria Live

Control screen reader priority of messages being read out. By default, this is set to `assertive`, this can be disabled by passing `off` or you can set this to `polite` to not override anything that's currently being read out. [See official documentation here.](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions)

```html
<iproov-me token="***YOUR_TOKEN_HERE***" aria_live="assertive"></iproov-me>
```

## Assets URL

Dependencies such as fonts and web workers are loaded from our CDN at cdn.iproov.app. We recommend in production that you self-host these, and set the assets_url to reflect this:

```html
<iproov-me token="***YOUR_TOKEN_HERE***" assets_url="https://cdn.iproov.app/assets"></iproov-me>
```

## Base URL

You can change the backend server you are attempting to iProov against by passing the `base_url` property. This needs to point to the same platform used for generating tokens (defaults to the EU platform if not defined). Reverse proxies are supported and a custom path to the WebSocket endpoint can be used, for example: `https://custom.domain.com/custom-path/socket.io/v2/`

```html
<iproov-me token="***YOUR_TOKEN_HERE***" base_url="https://eu.rp.secure.iproov.me"></iproov-me>
```

## Close Button

You can set a custom close button by setting a valid URI as below:

```html
<iproov-me
  token="***YOUR_TOKEN_HERE***"
  close_button="https://www.materialui.co/materialIcons/navigation/close_black_72x72.png"
></iproov-me>
```

## CSP Nonce

Set the `csp_nonce` option to a random string to avoid requiring `unsafe-inline` in your style-src CSP.

Note that inline CSS _is_ needed to provide critical styles for `<iproov-me>` for immediate user interaction.

## Custom Title

Specify a custom title to be shown. Defaults to empty string "" - hide the message entirely. You can also pass in `%@` characters which will be mapped in this order to `type` (Enrol or Verify), `user_name` (the user_name you passed when generating the token), `sp_name` (the service provider you used to generate the token).

> ⚠️ iProov-generated messages are passed through our translators. If you pass a custom title, you must provide the translated version.

```html
<!-- Set the title to a plain string -->
<iproov-me token="***YOUR_TOKEN_HERE***" custom_title="iProov Ltd" />

<!-- Hide the title, empty string, "null" or "false" can be used. Must be a string! -->
<iproov-me token="***YOUR_TOKEN_HERE***" custom_title="" />

<!-- Build dynamic string with type, user_name and sp_name-->
<!-- i.e. Below would generate "Enrol AS andrew@iproov.com TO iProov" -->
<iproov-me token="***YOUR_TOKEN_HERE***" custom_title="%@ AS %@ TO %@" />
```

```html
<iproov-me token="***YOUR_TOKEN_HERE***" csp_nonce="P5wB82PFZt"></iproov-me>
```

## Debug

Enable debug logs at level info or lower are hidden, but can be exposed to the console by setting `debug` to `true`.
Warnings and errors will always be emitted to the console.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" debug="true"></iproov-me>
```

This setting has no effect on any `iProovSupport` instance that's been initialised separately to the main component.

The checker itself accepts a logger argument which could be `console`, or any common logging library which you are free to configure to your own requirements.

## Enable Camera Selector

Support multiple camera selection on desktop devices by setting `enable_camera_selector` to `true`.

When enabled, the `camera_selector` slot, `multiple_cameras` event will be exposed. See [Camera Selector](https://github.com/iProov/web/#-slots) slot for customisation options. This feature is only available on desktop devices (laptops, PCs etc).

Regardless of `enable_camera_selector` value, if more than one camera is available and if the browser is not Firefox, a button to switch camera will be available in the application.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" enable_camera_selector="true"></iproov-me>
```

## Filter

This setting controls the filter for camera preview. Can be `classic`, `shaded` (additional detail, the default), `vibrant` (full color).

For Liveness, two additional filters are provided: `clear` (no filter) and `blur` (starts blurred, this filter is removed when the claim progresses).

```html
<iproov-me token="***YOUR_TOKEN_HERE***" filter="shaded"></iproov-me>
```

## Floating Prompt Rounded Corners

The floating prompt has an option to control rounded corners. Rounded corners are enabled by default (set to `true`); to disable rounded corners set `prompt_rounded_corners` to `false`.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" prompt_rounded_corners="false"></iproov-me>
```

## Logo

You can use a custom logo by simply passing a relative link, an absolute path or data URI to your logo. We recommend providing a logo in SVG format, but any web format is supported. If you don't pass a logo, the iProov logo will be shown by default. If you do not want a logo to show pass the `logo` attribute as `null`.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" logo="https://www.iproov.com/images/iproov_logo.svg"></iproov-me>
```

SVG is recommended.

## Kiosk Mode

Kiosk mode still utilises the same UX as prior SDK versions - this also applies to SDK and colour options.

When deploying iProov on physically secured hardware such as laptops and desktop devices, you can enable the kiosk mode UI.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" kiosk_mode="true"></iproov-me>
```

> ℹ️ Kiosk mode will only activate on tablets and desktops. It is automatically disabled on mobile devices.

## Network Timeout

Time in seconds for the backend to ack a message we send. In the event of the timeout being exceeded, the error event will fire with the feedback code [error_network](https://github.com/iProov/web/#details).

The minimum, default value is **_20 seconds_**. To set the timeout to 25 seconds you would pass the following option:

```html
<iproov-me token="***YOUR_TOKEN_HERE***" network_timeout="25"></iproov-me>
```

Setting this option lower than the defaults may increase error rates, so please be mindful when changing this.

> ℹ️ [Full wiki page on assets_url and hosting assets](https://github.com/iProov/web/wiki/Serving-Assets-And-CORS)

## Show Countdown

By setting `show_countdown` to `true`, a countdown will be shown to the user before scanning actually starts. If this is set to `false`, when the user's face becomes properly aligned the scanner will start in 2 seconds as long as the user's face is still properly aligned. By default, `show_countdown` is `false`. The example below shows how to enable the countdown.

```html
<iproov-me token="***YOUR_TOKEN_HERE***" show_countdown="true"></iproov-me>
```

## (todo) add colours with screen shots?