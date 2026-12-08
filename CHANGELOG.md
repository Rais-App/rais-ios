# Changelog

All notable changes to the Raïs iOS SDK. The SDK follows [semantic versioning](https://semver.org). The checkout page itself is hosted by Raïs and improves without an SDK release; changes to what the page sends the app are announced here first.

## 1.1.0 (2026-12-08)

- **Send the code again** on the bank's code screen, for a card whose issuer offers it (Edahabia, Algérie Poste): a button under the code cells, available again after a short pause (a text message needs time to arrive), saying how many sends are left and gone when none is. The server decides when it is offered (`resend` in the answer that asks for the code) and words it in the payer's language (`otp.resend`, `js.otp_resent`, `js.otp_resend_wait`, `js.otp_resend_left`, `js.code.resend_*`); against an older server, or for a bank's card, nothing changes and nothing shows. Server (additive): `POST /pay/{id}/otp/resend`.
- **Pay with Raïs**, first on the screen when the store can be paid from a Raïs wallet: with the Raïs app (it opens on the payment, the payer confirms with Face ID and the app brings them back to your app through the payment's `success_url`), or, without the app, by signing in with Raïs on the Raïs website in the system's sign-in sheet and then paying from the balance or a saved card in the SDK's own screen. No configuration, no `LSApplicationQueriesSchemes`.
- Choosing "Use another card" folds the saved ways to pay (balance, saved cards) away so the whole card form fits on screen; the "Use another card" row itself then reads "Use a saved card" and brings them back, and picking one of them hides the card form again.
- The SwiftUI `raisCheckout` modifier no longer ignores a checkout URL that is set together with, or after, `isPresented` (it read a stale copy of the URL). When it cannot find a screen to present from it now reports `.failed(.cannotPresent)` instead of staying silent.
- Back from the Raïs app, a payment that was just made reads "Payment Successful" (not "Invoice Already Paid").
- Server (additive): `GET /m/v1/payments/{id}` carries `return_urls`, `POST /m/v1/payments/{id}/pay` carries `return_url`; `GET /pay/{id}/raisid/start?native=raiscb-…` hands the payer session to the app.

## 1.0.0 (2026-11-14)

First release.

- The SDK's own words (close, "Can't load the payment page", Try again) follow `configuration.language`, not only the phone's language. Button titles shrink further before being cut, for apps with a wider typeface.
- Keyboard: a field typed in is always fully above the keyboard and the pay button. It is brought into view again once the keyboard has settled (or changed height), the last field on the page gets room to rise clear of the button, and the e-mail receipt form comes into view whole (its note and its Send button included).
- A development server on the local network works on a real phone: `additionalTrustedHosts` now accepts a private address (192.168.x.x, 10.x, 172.16-31.x, 100.64-127.x, `*.local`) over plain http. Public hosts still need https.
- `appearance.fontProvider`: the native checkout in the app's own typeface.
- The checkout scrolls under everything: nothing above the page but a glass close button (what scrolls under the status bar fades out), and the pay button sits in a floating pane of glass (Liquid Glass on iOS 26, the system's thin blur before).
- The "I accept the terms" checkbox is gone. "Save this card" is a switch.
- The ways to pay lead with their mark (the card's network, the Raïs mark) and the chosen one carries a check.
- `Configuration.merchantLogo`: a picture to show instead of the logo of the merchant's Raïs account.
- A top-up opened by the Raïs app offers the cards of the person's own Raïs account (server: `GET /pay/{id}/sheet` lists them for the top-up's owner, `POST /pay/{id}/process-wallet-card` charges one).

- `RaisCheckout`: shows a payment's checkout in a native screen (UIKit `present(from:)`, async `present(from:)`, and a SwiftUI `.raisCheckout` modifier) and returns `.completed`, `.cancelled` or `.failed`.
- The checkout is drawn with native controls (`Configuration.style = .native`, the default): the payment and its details, card fields for CIB and Edahabia, a store's saved cards, the payer's Raïs balance and cards, the receipt address, the bank's confirmation code, and the result with its PDF receipt and the receipt by e-mail. It reads `GET /pay/{id}/sheet` and makes the hosted page's own calls. No robot check is shown: its proof of work is solved in the background.
- `Configuration.style = .web` shows the hosted page in a web view instead. The native screen also falls back to it by itself for a payment whose card is typed on the bank's own page and for a server without a native checkout.
- English, French and Arabic (right to left), following `Configuration.language`, else the payment and the device.
- Light and dark mode, following the device live or fixed with `colorScheme`.
- `Appearance`: colors (dynamic `UIColor`s accepted), corner radius, font family. `Configuration`: language, presentation style, close button, return URL scheme, additional trusted hosts.
- The keyboard never covers anything: the pay button sits above it, and in the web checkout the web view is pinned above it, so the page never jumps.
- The checkout address is validated (https on `rais.app`, or loopback for testing); in the web checkout the page's bridge to the app is limited to the checkout's own origin.
