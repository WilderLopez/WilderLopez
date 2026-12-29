<a href="https://wilderlopezelias.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img alt="Wilder López. Software Engineer building native Apple apps end to end since 2019." src="./assets/hero-light.svg" width="100%">
  </picture>
</a>

<br>

I build software products end to end: native Apple apps, the backend and infrastructure behind them, security, analytics, App Store review and the paywall. I started in Cuba on the country's national messaging app, worked on large-scale consumer apps for Grupo Salinas in Mexico, and spent four years on real-time video and VoIP apps for Anteklab in Italy. Today I run Always Blue IT Solutions from Novi Sad: I lead iOS on a dating app for a US client and ship my own products on the App Store.

My north star: *if it doesn't feel native, it isn't done.*

## On the App Store

<table>
  <tr>
    <td width="112" align="center" valign="top">
      <a href="https://apps.apple.com/us/app/kist-antique-identifier/id6792853183"><img src="./assets/apps/kist.png" width="88" alt="Kist app icon"></a>
    </td>
    <td valign="top">
      <b><a href="https://apps.apple.com/us/app/kist-antique-identifier/id6792853183">Kist</a></b> · Antique identifier<br>
      Snap a photo of an antique and get an honest value range with a confidence meter, never a fake-precise number. Your collection stays on your device and syncs through your own iCloud. No ads, and your first five identifications are free, with no credit card asked for them.<br>
      <sub>SwiftUI · SwiftData + CloudKit · App Attest · Cloudflare Workers · tiered vision models</sub>
    </td>
  </tr>
  <tr>
    <td width="112" align="center" valign="top">
      <a href="https://apps.apple.com/app/id6757620270"><img src="./assets/apps/clipcard-pro.png" width="88" alt="ClipCard app icon"></a>
    </td>
    <td valign="top">
      <b><a href="https://apps.apple.com/app/id6757620270">ClipCard: Paste Keyboard</a></b> · Secure paste keyboard and vault<br>
      Your IBAN, tax ID, cards and wallet addresses, pasted inside any app from a keyboard that never asks for Full Access, so iOS keeps it off the network. Recovery phrases and 2FA secrets stay in the vault and never reach it. Unlimited clips and the AES-256 encrypted backup are free, and sync runs through your own iCloud. No account, no server.
      The rebuild of ClipCard, the first app I ever published, back in Cuba in 2021.<br>
      <sub>SwiftUI · StoreKit 2 · Core Data + CloudKit · CryptoKit · App Intents · Keyboard extension  · Vision OCR</sub>
    </td>
  </tr>
  <tr>
    <td width="112" align="center" valign="top">
      <a href="https://apps.apple.com/us/app/nongrata-dashboard/id6835879998"><img src="./assets/apps/nongrata.png" width="88" alt="NonGrata Dashboard app icon"></a>
    </td>
    <td valign="top">
      <b><a href="https://apps.apple.com/us/app/nongrata-dashboard/id6835879998">NonGrata Dashboard</a></b> · Ban and unban from your Worker<br>
      The admin app for NonGrata, below. Find a device by its support code or an account by its user ID, then ban or unban it. Every request is signed with a key that never leaves the Secure Enclave. Free, for iPhone, iPad and Mac, and it collects no data.<br>
      <sub>SwiftUI · Swift 6 · Secure Enclave · Apple frameworks only · <a href="https://github.com/WilderLopez/nongrata-dashboard">Source</a></sub>
    </td>
  </tr>
</table>

## Open source

- **[NonGrata](https://github.com/WilderLopez/nongrata)** · Device, account and Apple Account bans for iOS and Android apps. Once someone is out, reinstalling, opening another account or erasing the iPhone does not let them back in.<br><sub>Swift and Kotlin SDKs · DeviceCheck · Cloudflare Worker + D1 · CLI · MIT</sub>
- **[replyback](https://github.com/WilderLopez/replyback)** · Answer, inside your app, the feedback your users send through Sentry. Early stage.<br><sub>Swift SDK with no dependencies · Cloudflare Worker + D1 · CLI · MIT</sub>

## Inside Kist

A one-person app still deserves a real architecture. The API key never ships in the binary, only genuine copies of the app can reach the backend, and the expensive model runs only when the cheap one isn't sure. The result costs about one cent per identification.

```mermaid
flowchart LR
    A["SwiftUI app"] -->|"photo + App Attest assertion"| W["Cloudflare Worker"]
    W -->|"verified device"| F["Fast vision model"]
    F -->|"low confidence"| S["Stronger vision model"]
    F --> R["Value range + confidence"]
    S --> R
    R --> A
    A <--> D[("SwiftData")]
    D <--> C[("Your iCloud")]
```

## Production work

Through my company, **Always Blue IT Solutions**:

- **Conexxxion, US client, since 2024** · iOS Tech Lead on a dating app: real-time chat over WebSocket, resilient networking with retry and token refresh, product analytics. I also led its cross-functional team of 7 across iOS, Android, backend and QA.<br><sub>Swift · WebSocket · REST · Amplitude</sub>

Previously:

- **Anteklab, Italy, 2022 to 2026** · Four years owning iOS delivery of AylookPro, real-time video surveillance, and AbilisPhone, VoIP telephony.<br><sub>GStreamer · WebRTC · RxSwift · UIKit · GitLab CI</sub>
- **Mexico and Cuba** · ToDus, Cuba's national messaging app, where I built the XMPP framework at its core, and consumer apps at Grupo Salinas / UPAX in Mexico, including jailbreak detection for security compliance.

## Toolbox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img alt="Language and UI: Swift, SwiftUI, UIKit, Swift Concurrency, Combine, RxSwift. Architecture: MVVM, VIPER, Swift Package Manager, XCTest. Apple platforms: watchOS, macOS, SwiftData, CloudKit, Core Motion, App Attest. Real-time media: WebRTC, GStreamer, WebSocket, VoIP. Monetize and measure: StoreKit 2, RevenueCat, TelemetryDeck, Amplitude, Firebase. Ship: GitHub Actions, GitLab CI, Azure DevOps, Cloudflare Workers, Claude Code." src="./assets/stack-light.svg" width="100%">
</picture>

## Elsewhere

[wilderlopezelias.com](https://wilderlopezelias.com) · [LinkedIn](https://www.linkedin.com/in/wilderlopezelias) · [Kist on X](https://x.com/kist_app)
