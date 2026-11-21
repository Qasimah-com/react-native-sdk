# @qasimha/react-native-checkout

New to Qasimha? Start with [Getting started](../../docs/getting-started.md).

Qasimha checkout for React Native apps. Your server creates the checkout session with a server
SDK and hands the app a `paymentUrl`; this module presents it in the system browser sheet, detects
the return to your app and resolves a typed result. It also ships `QasimhaPromo`, an instalment
summary for product, cart and checkout screens.

The app holds no secret key and makes no API call other than the publishable-key promo request.
The outcome is always confirmed by your server.

## Minimum setup

Each item is **Required**; nothing else is needed to take a payment. The levels (**Required**,
**Conditional**, **Recommended**, **Optional**, **Do not send**) and the server side are in
[Integration requirements](../../docs/integration-requirements.md).

1. **Your server** creates the session with its secret key and `merchantUrl.success` and
   `.failure` (and `.cancel` if you want a separate one), returns `orderId`, `paymentUrl` and
   those URLs to the app, and later confirms the order with `orders.get`. The app never holds
   the secret key.
2. Install the package and rebuild the app ([Install](#install)).
3. Android: add the `qasimhaReturnScheme` manifest placeholder. Both platforms: make the return
   URLs open your app with App Links / Universal Links **or** a custom scheme
   ([Return URLs](#return-urls)).
4. Pass every incoming link to `handleReturn` from `Linking`, once, near the root of the app
   ([Usage](#usage)).
5. Call `startCheckout` with `paymentUrl` and the return URLs.
6. On every result, ask your server to read the order before you show "paid"
   ([Confirm on your server](#confirm-on-your-server)).

Optional, and safe to skip on a first integration: `merchantUrl.cancel`, `presentation`,
`language`, `QasimhaPromo` (with its publishable key and `react-native-svg`), flavours per
environment.

## Requirements

- React Native 0.72 or later, React 18 or 19, Node 18 or later.
- Android: minSdk 24, AndroidX, Kotlin 1.9+, a browser with Custom Tabs (falls back to the default
  browser).
- iOS: 13.4 or later, Swift 5.9, CocoaPods. `ASWebAuthenticationSession` with an https return URL
  needs iOS 17.4.
- Optional: `react-native-svg` 13+ for the riyal symbol and the logo in `QasimhaPromo` (see below).

## Install

Version 0.1.0 is not yet published to npm. Install it from the integrations repository that
Qasimha shared with you; the package is in `mobile/react-native`. See
[Installation](../../docs/installation.md) for every package.

1. Build a package tarball from your copy of the repository:

   ```sh
   cd path/to/integrations-repository/mobile/react-native
   npm ci
   npm pack
   ```

   `npm pack` compiles `lib/` and writes `qasimha-react-native-checkout-0.1.0.tgz`. The tarball
   contains `lib/`, `src/`, `android/`, `ios/` and `QasimhaCheckout.podspec`.

2. Copy the tarball into your app (for example `vendor/`, committed so CI can build) and install it:

   ```sh
   npm install ./vendor/qasimha-react-native-checkout-0.1.0.tgz
   cd ios && pod install
   ```

   `package.json` then lists `"@qasimha/react-native-checkout": "file:vendor/qasimha-react-native-checkout-0.1.0.tgz"`.

Once the package is published to npm:

```sh
npm install @qasimha/react-native-checkout
cd ios && pod install
```

Autolinking registers the native module on both platforms: the Android library in `android/` and
the iOS pod from `QasimhaCheckout.podspec` inside the package. The New Architecture runs it
through the interop layer; see [New Architecture](#new-architecture).

The [demo app](demo/README.md) depends on the folder itself (`"file:.."`) and has Metro compile
the TypeScript sources. That needs the Metro and TypeScript settings described in its README; the
tarball does not.

## Configuration

[Configuration](../../docs/configuration.md) covers keys and environments for every package;
[Return URLs](../../docs/return-url-contract.md) gives the full return-URL rules.

### Keys and environments

- **No secret key in the app (Required).** Your server holds the secret key (`sk_test_…` or `sk_live_…`),
  creates the checkout session and returns the `paymentUrl` and the `merchantUrl` it used. The
  app passes both to `startCheckout` unchanged. `startCheckout` has no environment setting: the
  `paymentUrl` already points at the environment your server used.
- **Publishable key (Conditional: only if you use the promo).** `QasimhaPromo` needs a publishable key: `pk_test_…`
  for sandbox, `pk_live_…` for production. The environment follows the key prefix:

  | Environment | Key | API host |
  |---|---|---|
  | Sandbox | `pk_test_…` | `https://api-uat.qasimha.com` |
  | Production | `pk_live_…` | `https://api.qasimha.com` |

  Keep the key out of source code. Either have your backend return it (the demo app reads it from
  `GET /api/qasimha/config` on its backend), so the app always matches the backend's
  environment, or set it per build with env files read by `react-native-config` or a similar
  tool:

  ```sh
  # .env.sandbox
  QASIMHA_PUBLISHABLE_KEY=pk_test_XXXXXXXX
  # .env.production
  QASIMHA_PUBLISHABLE_KEY=pk_live_XXXXXXXX
  ```

  ```tsx
  import Config from 'react-native-config';

  <QasimhaPromo amount={1200} publicKey={Config.QASIMHA_PUBLISHABLE_KEY} />
  ```

  Use the sandbox key with a sandbox backend and the live key with a production backend.

### Return URLs

The hosted checkout sends the shopper back to one of the `merchantUrl` values your server
set when it created the session. Choose one of two kinds:

| Kind | Example | Configure on Android | Configure on iOS |
|---|---|---|---|
| App Links / Universal Links (recommended) | `https://shop.example/qasimha/return` | Verified intent filter + `/.well-known/assetlinks.json` | Associated Domains (`applinks:shop.example`) + `/.well-known/apple-app-site-association` |
| Custom scheme | `myshop://qasimha/return` | `qasimhaReturnScheme` manifest placeholder | `CFBundleURLTypes` in `Info.plist` |

One of the two kinds is required. What each entry needs:

| Platform | Entry | Required |
|---|---|---|
| Android | `qasimhaReturnScheme` manifest placeholder | **Required** in every Android build, with both kinds of return URL: the build fails without it |
| Android | Verified `https` intent filter and `assetlinks.json` | **Conditional**: required when your return URLs are `https` |
| Android | `android:launchMode="singleTask"` on the main activity | **Conditional**: required when your return URLs are `https`. It is the template default; keep it in every case |
| iOS | `CFBundleURLTypes` with your scheme | **Conditional**: required when your return URLs use a custom scheme |
| iOS | Associated Domains and `apple-app-site-association` | **Conditional**: required when your return URLs are `https` |
| iOS | `RCTLinkingManager` forwarding in `AppDelegate` | **Conditional**: required with `presentation: 'systemBrowser'` (the default) |
| Both | `Linking` listener that calls `handleReturn(url)` | **Required** on Android. On iOS, required with `presentation: 'systemBrowser'` (the default) |
| Both | App Links / Universal Links rather than a custom scheme | **Recommended** for production |

Custom schemes are simpler but any app can claim them. Sandbox and production builds can use
different schemes or hosts (for example `myshop-sandbox` and `myshop`); your server must then
create each session with the return URLs of the build that asked for it. Whatever comes back,
confirm the order on your server with `orders.get` before showing "paid"
(see [Confirm on your server](#confirm-on-your-server)).

#### Android

1. (Required) Declare the custom return scheme the module's `QasimhaReturnActivity` listens on, in
   `android/app/build.gradle`. The build fails without it; set any unused value if you only use
   App Links.

   ```groovy
   android {
     defaultConfig {
       manifestPlaceholders = [qasimhaReturnScheme: "myshop"]
     }
   }
   ```

   `myshop://qasimha/return` then reaches your app. With separate sandbox and production
   flavours, set the placeholder per flavour instead:

   ```groovy
   android {
     flavorDimensions "environment"
     productFlavors {
       sandbox {
         dimension "environment"
         applicationIdSuffix ".sandbox"
         manifestPlaceholders = [qasimhaReturnScheme: "myshop-sandbox"]
       }
       production {
         dimension "environment"
         manifestPlaceholders = [qasimhaReturnScheme: "myshop"]
       }
     }
   }
   ```

2. (Conditional: only for https return URLs) For App Links, add a verified intent filter to your main activity in
   `AndroidManifest.xml` and publish `/.well-known/assetlinks.json` on that host:

   ```xml
   <intent-filter android:autoVerify="true">
     <action android:name="android.intent.action.VIEW" />
     <category android:name="android.intent.category.DEFAULT" />
     <category android:name="android.intent.category.BROWSABLE" />
     <data android:scheme="https" android:host="shop.example" android:pathPrefix="/qasimha/return" />
   </intent-filter>
   ```

   A flavour-specific `src/sandbox/AndroidManifest.xml` can declare a different host for the
   sandbox build.

3. Keep `android:launchMode="singleTask"` on the main activity (the React Native template
   default). The return is delivered through `onNewIntent`, which also closes the Custom Tab.

#### iOS

1. (Conditional: only for custom-scheme return URLs) Add the scheme to `Info.plist`. To use a different scheme per build configuration,
   define it as a build setting (for example `QASIMHA_RETURN_SCHEME` in each configuration's
   `.xcconfig`) and write `$(QASIMHA_RETURN_SCHEME)` here.

   ```xml
   <key>CFBundleURLTypes</key>
   <array>
     <dict>
       <key>CFBundleURLSchemes</key>
       <array><string>myshop</string></array>
     </dict>
   </array>
   ```

2. (Conditional: only for https return URLs) Universal Links: add the Associated Domains capability (`applinks:shop.example`) and publish
   `/.well-known/apple-app-site-association` on that host.

3. (Required with the default presentation) Forward links to React Native's `Linking` in `AppDelegate` (Swift shown; the Objective-C
   equivalent calls the same `RCTLinkingManager` methods):

   ```swift
   import React

   func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
     return RCTLinkingManager.application(app, open: url, options: options)
   }

   func application(_ application: UIApplication, continue userActivity: NSUserActivity,
                    restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
     return RCTLinkingManager.application(application, continue: userActivity, restorationHandler: restorationHandler)
   }
   ```

4. `SFSafariViewController` opens a Universal Link into your app only from a user tap. The hosted
   checkout shows a "Return to store" button on every final screen, so the shopper's tap brings the
   result back; the automatic redirect that follows is shown in the sheet instead. Custom-scheme
   return URLs and `presentation: 'webAuthenticationSession'` return without a tap.

## Usage

The `Linking` hook and the success and failure return URLs are required. The example also passes
the optional `cancel` and `language`.

```tsx
import { useEffect } from 'react';
import { Linking } from 'react-native';
import { handleReturn, startCheckout } from '@qasimha/react-native-checkout';

function useQasimhaReturn() {
  useEffect(() => {
    const subscription = Linking.addEventListener('url', ({ url }) => handleReturn(url));
    Linking.getInitialURL().then((url) => url && handleReturn(url));
    return () => subscription.remove();
  }, []);
}

async function pay(paymentUrl: string) {
  const result = await startCheckout({
    paymentUrl,
    merchantUrl: {
      success: 'https://shop.example/qasimha/return?order=1001',
      failure: 'https://shop.example/qasimha/return?order=1001',
      cancel: 'https://shop.example/cart',
    },
    language: 'ar',
  });

  switch (result.type) {
    case 'success':
      await confirmOnServer(result.orderId);
      break;
    case 'failure':
      showDeclined(result.status);
      break;
    case 'cancelled':
      break;
  }
}
```

`merchantUrl` must be the same URLs your server passed to `POST /pay/session/create`. `cancel`
defaults to `failure` when omitted, as on the server.
The hosted checkout navigates to one of them with `orderId`, `orderReferenceId` and `status`
appended (your own query string is preserved); the module matches scheme, host and path, closes
the sheet and resolves.

### Confirm on your server

A return URL is a navigation, not a proof. Before showing "paid" or fulfilling, ask your server to
read the order with the secret key (`orders.get` in the server SDKs, `GET /merchant/orders/{id}`)
and act on the order status it returns. Your server also receives the webhook, which is the
durable record. Never change an order on the basis of the return URL parameters alone.

### `startCheckout(options): Promise<CheckoutResult>`

| Option | Type | Required | Notes |
|---|---|---|---|
| `paymentUrl` | string | **Required** | The `paymentUrl` from session creation; `https` only. |
| `merchantUrl.success`, `.failure` | string | **Required** | The URLs the session was created with. Each absolute, at most 1024 characters, no fragment; `https`, `http` on `localhost` / `127.0.0.1`, or a custom app scheme of at least three characters (`javascript`, `data`, `file`, `blob`, `vbscript` refused). |
| `merchantUrl.cancel` | string | **Conditional**: required when your server sent a cancel URL different from `failure`; otherwise leave it out (default: `failure`) | Same rules. An empty string is refused. |
| `presentation` | `'systemBrowser'` \| `'webAuthenticationSession'` | **Optional** (default `systemBrowser`) | `systemBrowser`: Android Custom Tabs, iOS `SFSafariViewController`. `webAuthenticationSession` (iOS only, Android uses Custom Tabs) presents `ASWebAuthenticationSession` and receives the return URL without any `Linking` wiring; the return URLs must share one custom scheme, or one https host and path (iOS 17.4+). The session is ephemeral (no shared cookies). |
| `language` | `'ar'` \| `'en'` | **Optional** (no default) | Sent as `Accept-Language` to the Custom Tab. The hosted checkout follows the shopper's browser language and offers an in-page toggle; this hint does not override it today. |

```ts
type CheckoutResult =
  | { type: 'success'; orderId: string; orderReferenceId?: string }
  | { type: 'failure'; status: string; orderId?: string; orderReferenceId?: string }
  | { type: 'cancelled' };
```

- `success`: `status=confirmed` with an `orderId`.
- `failure`: `status` is `declined`, `expired` or `failed`; `unknown` when the return URL matched but
  carried no usable status or no `orderId` with `confirmed`. Confirm with your server either way.
- `cancelled`: `status=cancelled`, the cancel URL without a status, or the shopper dismissed the
  sheet. The order stays `AwaitingCheckout` and expires on its own; your server may cancel it.
  When `cancel` is left out, the shopper who cancels returns on the failure URL: the result is
  `cancelled` only when that URL carries `status=cancelled`, and any other status on it is a
  `failure`.

Rejections are `QasimhaCheckoutError` with a `code`: `INVALID_OPTIONS` (with `field`),
`IN_PROGRESS`, `NATIVE_MODULE_MISSING`, `NO_ACTIVITY`, `NO_VIEW_CONTROLLER`, `NO_BROWSER`,
`UNSUPPORTED`, `PRESENTATION_FAILED`, `HOST_DESTROYED`, `INVALID_URL`, `NATIVE_ERROR`.

One checkout at a time. A dismissed sheet resolves `cancelled` after a 300 ms grace period so a
return URL that is still in flight through `Linking` wins.

### `handleReturn(url): boolean`

Call it from `Linking`'s `url` event and with `getInitialURL()`. Returns `true` when the URL
matched the pending checkout's return URLs (the checkout resolves and the sheet closes), `false`
otherwise, including when no checkout is pending. Keep your own deep-link handling for the
`false` case.

Give a separate cancel URL a dedicated path: the match is a prefix on the path at a segment boundary,
so a root-path return URL matches every link on that host.

### `parseReturnUrl(url, merchantUrl)` and `validateCheckoutOptions(options)`

The pure functions behind the module, exported for tests and for apps that route the return
themselves.

## `QasimhaPromo`

```tsx
import { QasimhaPromo } from '@qasimha/react-native-checkout';

<QasimhaPromo amount={1200} publicKey={publishableKey} lang="ar" textStyle={{ fontSize: 16, color: '#1f2937' }} />
```

Renders the Qasimha logo followed by "قسّمها على 4 دفعات شهرية بقيمة [symbol] 300" (or "Split
into 4 monthly payments of [symbol] 300") from `GET {apiBaseUrl}/api/v1/widget/plans?amount=1200.00&currency=SAR&lang=ar`
with header `X-Public-Key`, `credentials: 'omit'`, a 5 s timeout, no cookies and no storage. The
headline plan is the first entry of `plans`; a trust line ("Interest-free · Sharia-compliant")
follows when the plan is flagged Sharia-compliant.

`QasimhaPromo` is **Optional**. When you use it:

| Prop | Type | Required | Notes |
|---|---|---|---|
| `amount` | number \| string | **Required** | Positive, at most two decimals; strings must match `^\d{1,9}(\.\d{1,2})?$`. |
| `publicKey` | string | **Required** | `pk_test_…` or `pk_live_…` (see [Keys and environments](#keys-and-environments)). |
| `lang` | `'ar'` \| `'en'` | **Optional** (default `'ar'`) | |
| `apiBaseUrl` | string | **Do not send** in sandbox or production | Default by key prefix: `pk_live_` → `https://api.qasimha.com`, `pk_test_` → `https://api-uat.qasimha.com`. Must be `https`; `http` for `localhost` / `127.0.0.1` only. Set it only for a local test server. |
| `renderSymbol` | `({ size, color }) => ReactNode` | **Conditional**: required to show the riyal symbol when `react-native-svg` is not installed | Your own riyal symbol node (an `Image`, an icon font glyph, your SVG). |
| `showLogo` | boolean | **Optional** (default `true`) | The Qasimha logo at the start of the line, 1.45 em high. |
| `onLearnMore` | `() => void` | **Optional** | When given, a "المزيد" / "Learn more" link follows the trust line, in the darker brand coral `#b9431f` (`PROMO_LINK_COLOR`). Open your own explainer from it. |
| `onPlan` | `(plan \| null) => void` | **Optional** | Called with the headline plan once the quote arrives, or `null` when the component renders nothing; use it to hide a surrounding card. |
| `style`, `textStyle` | | **Optional** | Container and text styles; the symbol takes its size (0.82 em) and colour from `textStyle`. |

### Logo

`QasimhaLogo` (`height`, `lang`, `style`) is the official logotype: the coral (`#fd6c43`) pill
with «قسّمها» in cream, drawn with `react-native-svg` when the app has it. Without it the logo
falls back to a coral pill with the wordmark as text (قسّمها, or Qasimha in English). The promo
uses the same component.

### Money rendering

Money is the Saudi riyal symbol to the left of the number in Arabic and English alike, in a row
with `direction: 'ltr'` (on Android Paper, which ignores `direction`, the row is reversed under
an RTL app instead), Latin digits, thousands separator, decimals only when the halalas are
non-zero: `1,200`, `300.50`. The word ريال, the codes SAR/SR and U+FDFC never appear as visible
text; they are used only in the accessibility label.

The symbol itself:

1. `renderSymbol`, when you pass it.
2. Otherwise `react-native-svg`, when it is installed in the app. It is an optional peer
   dependency resolved at runtime with `require` inside `try`/`catch`; the two reference paths
   are drawn in the text colour. Metro's `resolver.allowOptionalDependencies` is `false` by
   default and an app without `react-native-svg` may then fail to bundle on that `require`;
   either install `react-native-svg` or set the Metro option to `true`.
3. Otherwise a text-free `View` with the glyph's aspect ratio, hidden from accessibility, so the
   layout is stable and nothing wrong is ever shown. Use `renderSymbol` to fill it.

### Fail closed

The component renders nothing, never a computed or fallback number, when the key, amount or
`apiBaseUrl` is invalid, the request fails or times out, the status is not 2xx, the envelope is
not `success: true` with `currency: 'SAR'` and at least one well-formed plan, or the amount is
outside `[minAmount, maxAmount]`. Place it on product, cart and checkout screens rather than in
every row of a list; each mounted instance issues one request.

## New Architecture

The module is a legacy `NativeModules` bridge module and runs under the New Architecture through
the interop layer (React Native 0.74+ enables it by default). `src/NativeQasimhaCheckout.ts` is a
codegen-ready `TurboModule` spec of the same two methods (`open`, `close`); the package does not
declare `codegenConfig`, so no code is generated today. JavaScript resolves the module through
`TurboModuleRegistry.get` with a `NativeModules` fallback, which covers both bridge and bridgeless
apps.

## Security

- The app holds no secret. The checkout session is created on your server; the only credential
  in the app is the publishable key for the promo, which the API scopes to reading plans.
- TLS validation is the platform's; there is no option to disable it and no certificate pinning.
- No storage, no analytics, no device fingerprinting. Nothing is written to logs.
- PCI DSS: no card data passes through your app; card entry happens on the hosted checkout and
  the PSP. Merchants integrating this module stay in SAQ-A scope.
- Application shielding: root/jailbreak detection, anti-tamper and runtime protection are
  recommended for merchant apps that present payments. The module does not perform them; use a
  RASP product or the platform's integrity APIs.
- Consumer R8 rules are shipped; symbols are stripped in your release build with the rest of the
  app.

Report a vulnerability privately to Qasimha Integration Support (customercare@qasimha.com) rather
than in a public issue.

## Demo app

[`demo/`](demo/README.md) is a complete React Native store (Android verified, iOS configured)
that pays with Qasimha through this module: product, cart and checkout screens with
`QasimhaPromo`, `startCheckout` against a demo merchant backend, the return through `Linking`
and `handleReturn`, and the server-side confirmation. Start there.

`example/App.tsx` is the minimal version: a single screen where you paste a `paymentUrl` created
by your server, tap "Pay with Qasimha" and read the result.

## Development

```sh
npm ci
npm run typecheck
npm run lint
npm test
npm run build      # lib/ (CommonJS + declarations)
```

Native code is compiled by the consuming app. `android/` is a Gradle library module resolved by
autolinking; `QasimhaCheckout.podspec` is picked up by `pod install`.
