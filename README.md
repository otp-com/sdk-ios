# otp.com iOS SDK

Verifies a phone number or an email address with a one-time code. The channel is chosen by your
account routing, so you pass the recipient and nothing else.

Requires **iOS 15** and Xcode 16 or later.

## Before you start

You need two keys, and they are not interchangeable.

1. Sign in at [panel.otp.com](https://panel.otp.com?utm_source=github-sdk-ios). If you do not have an
   account yet, [create one](https://panel.otp.com/signup?utm_source=github-sdk-ios); it takes a
   minute and comes with sandbox credit.
2. Open your app, then **API Keys**, and create two:
   - a **publishable key** (`otp_pk_live_…`) for this SDK, which goes in your app;
   - a **server key** (`otp_live_…`) for your own backend, which never leaves it.
3. While you are integrating, use the `otp_pk_test_…` and `otp_test_…` pair instead. Sandbox sends no
   real messages and costs nothing.

The publishable key is meant to be readable: it ships inside your app, it is scoped to that one app,
and it can only start and answer verifications. It cannot read a recipient and it cannot exchange a
verification, which is why the server key exists and why it stays on your server.

## Install

Swift Package Manager, in Xcode under **File > Add Package Dependencies**:

```
https://github.com/otp-com/sdk-ios
```

Or in a `Package.swift`:

```swift
.package(url: "https://github.com/otp-com/sdk-ios", from: "0.5.0")
```

CocoaPods, in your app's target in the `Podfile`:

```ruby
target 'YourApp' do
  pod 'Otp', :podspec => 'https://raw.githubusercontent.com/otp-com/sdk-ios/0.5.0/Otp.podspec'
end
```

CocoaPods trunk stopped accepting new versions in December 2026, so a plain `pod 'Otp'` stays on 0.4.1
and asking for a later version by number fails to resolve. To upgrade, change the version in the URL
and run `pod install`.

The framework is static. If you add `Otp.xcframework` to a target by hand, set it to **Do Not Embed**
under **General > Frameworks, Libraries, and Embedded Content**. Xcode defaults to **Embed & Sign**,
which copies a static archive into your app bundle and can fail App Store validation. Swift Package
Manager and CocoaPods set this correctly on their own.

## Use it

Configure once, at launch:

```swift
import Otp

OtpClient.configure(publishableKey: "otp_pk_live_…")
```

Then run a verification. This presents a screen, sends the code, takes the user's input, and returns
when it is done:

```swift
let verification = try await OtpClient.verify(recipient: "+14155552671")
```

If your flow has no phone field yet, let the SDK collect it:

```swift
let verification = try await OtpClient.verify(collecting: .phone)   // or .email
```

Pass a locale and the message and the screen both use it. The default is `Locale.current`, which is
limited to the languages your app is localized in. To override it:

```swift
let verification = try await OtpClient.verify(recipient: recipient, locale: "en-GB")
```

## Custom texts

Pass `texts` to `configure` to reword or translate the built-in screens. It is a
`[String: [String: String]]` that maps a language tag to text keys to texts.

```swift
OtpClient.configure(
  publishableKey: "otp_pk_test_…",
  texts: [
    "en": [
      "entry.continue": "Send my code",
      "code.sentTo": "Check {1}",
    ],
    "es": [
      "code.title": "Introduce el código",
      "entry.continue": "Continuar",
    ],
  ]
)
```

- The SDK ships `ar`, `de`, `en`, `fr`, `ru` and `tr`. You can change any text in those, and add a
  language such as `es` by supplying its texts.
- Tags are case-insensitive, `_` and `-` are the same, and the most specific tag wins: on a `pt-BR`
  screen a `pt-BR` entry beats a `pt` one. An `en` entry applies to `en-GB`.
- For each key the screen shows the first of these that exists: your text for its language, the SDK's
  text for that language, your `en` text, the SDK's English.
- Some texts carry a value the screen fills in. Write `{1}` where it goes, or leave it out to omit the
  value. A `%` is shown as written.
- A blank text or an unknown key is ignored. A wrong entry never makes the SDK fail.
- Each `configure` call replaces the earlier texts, and a call without `texts` clears them.
- The screen's language is the `locale` you pass to `verify` and the other calls that take one. If you
  omit the argument to `verify`, it is `Locale.current`, which is limited to the languages your app is
  localized in. Pass `locale: nil` and the screen follows the phone's language, while the message uses
  your app's default.
- The screen is laid out right to left when its language reads that way and texts exist for it: a
  shipped language, or one you supply texts for.

Country names in the dialing code picker come from the operating system and are not part of `texts`.
Buttons have a fixed height, so keep button texts about as long as the defaults. Plural forms are not
supported, which is why the defaults read like "Attempts left: 2".

| Key | Default (English) | `{1}` |
| --- | --- | --- |
| `code.title` | Enter the code | |
| `code.sentTo` | We sent it to {1} | The masked recipient, such as `+14****71` |
| `code.expiresIn` | Expires in {1} | Time left: `1:05` from a minute up, seconds alone below it (`9`) |
| `code.expired` | This code has expired. | |
| `code.resend` | Send a new code | |
| `code.resendIn` | Send a new code in {1} | Seconds until a resend is allowed, as a number |
| `code.wrong` | That code did not match. | |
| `code.wrongWithAttempts` | That code did not match. Attempts left: {1} | Attempts left, as a number |
| `code.noAttemptsLeft` | No attempts left for this code. | |
| `entry.phoneTitle` | Your phone number | |
| `entry.emailTitle` | Your email address | |
| `entry.subtitle` | We will send you a code to confirm it. | |
| `entry.emailPlaceholder` | name@example.com | |
| `entry.continue` | Continue | |
| `country.title` | Country | |
| `country.search` | Country or code | |
| `common.close` | Close | |
| `error.network` | No connection. Check your network and try again. | |
| `error.rateLimited` | Too many attempts. Please wait a moment and try again. | |
| `error.invalidRecipient` | That does not look right. Check it and try again. | |
| `error.unreachable` | We cannot reach you there. Try another number or address. | |
| `error.expired` | This verification has expired. Start again. | |
| `error.generic` | Something went wrong. Please try again. | |
| `whatsapp.open` | Open WhatsApp | |
| `whatsapp.useSms` | Send it by SMS instead | |
| `whatsapp.approveTitle` | Confirm on WhatsApp | |
| `whatsapp.approveSubtitle` | Send the message that opens from {1} and you are done. There is no code to enter. | The masked recipient, such as `+14****71` |
| `whatsapp.waiting` | Waiting for your message… | |
| `code.resendExhausted` | No more codes can be sent for this attempt. | |

## The one thing to get right

**`verification.token` is the result. Nothing else is.**

Send it to your own backend, which exchanges it with your **server** key:

```
POST https://api.otp.com/api/v1/verifications/exchange
Authorization: Bearer otp_live_…

{ "verification_token": "…" }
```

It answers with what was actually verified:

```json
{
  "otp_id": "6f0d2c5e-1c3a-4f1b-9a2e-6a1f2b3c4d5e",
  "recipient": "+14155552671",
  "recipient_type": "phone",
  "channel": "sms",
  "verified_at": "2026-09-08T19:33:21Z"
}
```

Until you make that call, your backend knows nothing. A success read off a device you do not control
is not evidence, and anyone running a modified build can claim any outcome they like. The token is
short-lived and single-purpose, so treat it as the only thing you trust.

Our [backend SDKs](https://github.com/otp-com?utm_source=github-sdk-ios) do this call for you in
Node, PHP, Go and Python.

## Resuming

On the WhatsApp channel the code is not sent until the user messages us, which means they leave your
app and iOS may terminate it while they are away. Call this when your app becomes active and they
come back to the screen they left:

```swift
if let verification = try await OtpClient.resumeInterrupted() {
    // finish the sign-in
}
```

It returns `nil` when there was nothing in flight, which includes a verification that expired while
they were away and one they closed without answering. If their WhatsApp message approved the
verification while they were away, it returns the proof directly and shows no screen.

## Your own screen

The drop-in screen has one layout. You can change its accent colour, from your panel, and its
texts, with `texts`. There is no view-slot API, because a screen assembled from someone else's slots is worse than one you
wrote. If you want a different screen, build it on the same core the drop-in uses:

```swift
let session = OtpSession()
let pending = try await session.start(recipient: "+14155552671")

pending.codeLength          // how many boxes to draw
pending.expiresAt           // count down from this
pending.resendAvailableAt   // nil means it can never be resent
pending.handoffURL          // WhatsApp only: open this
pending.completion          // .code: the user enters one. .inbound: their WhatsApp message is the answer

switch try await session.submit(code: enteredCode) {
case .verified(let verification):
    // verification.token
case .rejected(let attemptsRemaining, let reason):
    // a wrong code is an outcome, not an error
@unknown default:
    break
}
```

When `completion` is `.inbound` there is no code to collect. Open `handoffURL` and wait instead:

```swift
let outcome = try await session.awaitApproval()   // same shape as submit
```

Everything the screen needs is on `PendingOtp`, including both deadlines, so a `.code` verification
is never polled. An `.inbound` one is, and `awaitApproval` is that loop: it reads the verification
every few seconds until it is approved, expired or failed. Which WhatsApp mode your account runs is
set on our side; read `completion` rather than assuming one. After a restart, `session.resume(_:)`
on an approved `.inbound` verification carries its proof in `pending.verification`; the API issues it
once, so take it from there rather than resuming again.

The `@unknown default` is not boilerplate. The SDK ships as a resilient binary so its enums can gain
cases without breaking apps already on the App Store, and Swift asks you to say what happens if one
does. The same applies to `OtpChannel`, `OtpStatus`, `OtpCompletion`, `OtpError.Kind` and `RecipientKind`. Leave it out
and you get a warning today and an error under the Swift 6 language mode.

## Device integrity

The SDK registers a hardware-backed key with Apple's App Attest on first use and signs every send
with it. That is what stops a publishable key lifted out of your binary from being used outside your
app.

You do not have to configure anything for this. `DeviceProof.register()` returns a `DeviceRegistration`:
`.verified` when the key can sign, and `.inert` when the API recorded the key but could not verify it,
so it cannot sign. `.inert` is not fatal: it still throws `deviceProofRejected` for the failures that
really are one (not configured, unsupported device, transport, a hard 403). Whether an unsigned send
from an inert key is accepted is the server's decision, not something to branch on here.

Three consequences worth knowing:

- **App Attest is unavailable on the simulator.** Where a proof is required, sends from one are
  refused. The SDK logs one line saying so.
- **Whether a proof is required follows the key.** A sandbox key (`otp_pk_test_…`) never requires
  one, so the simulator is fine while you integrate. A live key does, once the platform asks for it,
  which is why the last thing to test before going live is a real device with your live key.
- **A live key needs a build that attests in production.** App Attest runs in one of two
  environments: a build installed from Xcode attests in the development one, TestFlight and App Store
  builds in production. A live key accepts only production, so an app that registers fine with a
  sandbox key is refused with a live key on that same real device, with a 403 at registration and
  `Device attestation rejected: attestation`. Develop against the sandbox key and test the live key
  from TestFlight. The refusal is deliberate: a development attestation comes from Xcode, so
  honouring it on a live key would let anyone holding your publishable key and a Mac register a
  device as yours.

`DeviceProof.isSupported` tells you whether this device can produce a proof at all, which is the first
thing to check when a send is refused on hardware you expected to work.

## Errors

Everything throws `OtpError`. Read `kind` to decide what to do and show `message` only in your logs:
it is written for you, not for your user, and it is not translated.

```swift
do {
    let verification = try await OtpClient.verify(recipient: recipient)
} catch {
    // `error` is already an OtpError. The SDK uses typed throws, so there is nothing to cast.
    switch error.kind {
    case .cancelled:       break                      // the user closed the screen
    case .rateLimited:     wait(error.retryAfter)      // seconds, when the API sent one
    case .validationFailed: showYourOwnFieldError()
    default:               log(error)
    }
}
```

The screen speaks English, Turkish, Russian, Arabic, German and French, plus any language you supply
[texts](#custom-texts) for. It follows the `locale` you pass; with `nil` it follows the phone's
language.

## Support

Docs and status: [otp.com](https://otp.com?utm_source=github-sdk-ios). Anything else:
info@otp.com.
