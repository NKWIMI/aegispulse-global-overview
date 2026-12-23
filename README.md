# AegisPulse Global

**An AI command center that turns every customer call, email and visit into decisions, in English, Korean and French.**

🔗 **Live app:** https://aegispulse-global.onrender.com (sign-in required: private beta)

> The source code is private. This page describes what the product does.
> To request a demo account, contact the owner through GitHub ([@NKWIMI](https://github.com/NKWIMI)).

![Executive dashboard](screenshots/dashboard.png)

---

## The problem

Small and mid-sized companies, especially those working across Korea, Africa and Europe, receive requests on many channels: phone calls, KakaoTalk, WhatsApp, email, walk-in visitors.
Most of these conversations are never written down. Urgent requests get lost, follow-ups are forgotten, and management cannot see which problems are growing until it is too late.

## What AegisPulse does

| | |
|---|---|
| 📞 **Captures every call automatically** | Phone calls are recorded, transcribed and logged with no button to press, from a Samsung/Android phone or from the laptop microphone. |
| 🧠 **Understands the conversation** | A team of AI agents reads each interaction: who called, which company, what they need, how urgent it is, how they feel, and which UN Sustainable Development Goal it relates to. Call summaries quote the key points, what was asked or promised, dates and amounts; personal calls are recognised and get no business follow-up. |
| ✅ **Decides the next step** | Each case gets a concrete recommended action (e.g. *call back to confirm by Friday*) and scheduled follow-ups. Overdue cases are escalated automatically. |
| 📊 **Shows management the big picture** | A live dashboard and a printable executive report: top problems, trends, satisfaction, resolution rate, at-risk partners. |
| 🛟 **Coaches struggling businesses** | A Business Rescue module diagnoses a company's financial health and builds a step-by-step turnaround roadmap. |
| 📣 **Promotes partners worldwide** | An Ad Studio creates multilingual (EN/KO/FR) campaigns for partner products. |
| 🌏 **Works in three languages** | The whole interface, and every AI result, is available in English, 한국어 and Français. Callers can speak any of the three. |
| 🏢 **One platform, many partner companies** | Each partner company signs in with its own accounts and sees only its own data. |
| 📲 **On phones and laptops, even offline** | Installable app for Android, laptops and iPhone. Work saved without internet is sent automatically when the connection returns. |

---

## How calls reach the system

```mermaid
flowchart LR
    A["📱 Samsung / Android phone<br/>AegisPulse app"] -->|"call recording<br/>after each call"| S
    W["💬 WhatsApp / KakaoTalk call"] -->|"call logged +<br/>30-second voice summary"| S
    L["💻 Laptop microphone<br/>Call Listener"] -->|"starts on voice,<br/>stops after silence"| S
    U["⬆️ Uploaded audio files"] --> S
    S["🗣️ Speech-to-text<br/>KO · EN · FR"] --> F["📝 Auto-filled record<br/>name · phone · company"]
    F --> AG["🧠 AI agents<br/>topic · urgency · sentiment · SDG"]
    AG --> N["✅ Next action +<br/>follow-ups"]
    AG --> D["📊 Dashboard &<br/>executive report"]
```

### 1. Android phone app: fully automatic
A lightweight Android app (about 65 KB) contains the complete platform **and** automatic call capture. After signing in, one tap on *Use this phone for automatic call capture* connects the phone (a QR code from a computer also works).

- **Normal phone calls:** the phone's own automatic call recording (Samsung Galaxy) is sent to the platform when the call ends. The caller's number and contact name come from the call log.
- **WhatsApp and KakaoTalk calls:** these apps do not allow recording. The call is logged automatically, and the phone asks the user for a 30-second spoken summary, which is transcribed and analysed the same way.
- **Missed calls and calls without a recording** are logged too, so nothing is forgotten.
- Several phones can be connected at once (sales team, director, reception). Each one shows a live status light.

<p>
<img src="screenshots/phones.png" width="66%" alt="Phones page with status lights">
<img src="screenshots/phone-app.png" width="30%" alt="AegisPulse Android app">
</p>

### 2. Call Listener on the laptop
For calls taken on speakerphone or on a computer (KakaoTalk PC, Zoom, Teams). The listener waits in the background, starts recording when a conversation begins, and stops after a period of silence.

![Call Listener](screenshots/call-listener.png)

### 3. Upload
Any recording (m4a, mp3, wav…) can also be uploaded and processed.

---

## Omnichannel inbox

Every call, email and visit in one place, classified by domain, type, urgency and SDG, and filterable.

![Inbox](screenshots/inbox.png)

## Partner companies and roles

AegisPulse is used by several partner companies on the same platform, each completely separated from the others.

| Role | What they can do |
|---|---|
| 👑 **Platform administrator** | Creates partner companies and their accounts, can view all companies or one at a time, can deactivate a company, and can **restore anything deleted by mistake** from the recycle bin. |
| 🏢 **CEO** (company administrator) | Sees and manages everything of their own company: adds and edits its partners, deletes records, resets the secretary's password. |
| 📝 **Secretary** | Logs calls, visits and emails, manages follow-ups and partners, but **cannot delete** anything. |

Calls captured by a company's phones go straight into that company's inbox.

**Recycle bin:** nothing a CEO deletes is lost. Each deletion is kept in a recycle bin, together with what was deleted with it (follow-ups, call recording, partner links). The CEO can see their company's deleted items; the platform administrator can restore them exactly as they were, or erase them for good.

## Mobile app: phones, laptops, offline

The same app, with the same data, on every device:

- **Android:** download the app from the platform. It contains the whole platform plus automatic call capture.
- **Laptop / PC:** install it from Chrome or Edge as an app with its own window and icon.
- **iPhone / iPad:** add it to the home screen. (Apple does not allow automatic call recording on iPhone.)
- **Offline:** pages already opened still work. New records and call recordings are kept on the device and **synchronised automatically** when the connection returns.

<p><img src="screenshots/mobile-app.png" width="40%" alt="Mobile app download page"></p>

## Fully trilingual

The interface and the AI's recommendations switch instantly between English, Korean and French.

![Korean dashboard](screenshots/dashboard-ko.png)

---

## Privacy and security

- Every page requires sign-in. Call recordings are never publicly accessible.
- Partner companies are fully isolated: a company's staff can never see or change another company's data, and secretaries cannot delete records.
- Each connected phone has its own secret key, stored encrypted (hashed) on the server. A phone can be disconnected from the website at any moment.
- The phone app only sends calls made **after** it was connected; older recordings stay on the phone. From WhatsApp and KakaoTalk it reads only call notifications, never messages.
- Speech recognition runs on the platform's own server: audio recordings are never sent to third-party services. (Optionally, the written transcript can be sent to a large language model for richer summaries; this is off by default.)
- Users are reminded to inform callers that calls are recorded, as the law requires in many countries.

## Technology (overview)

| Layer | Technology |
|---|---|
| Web platform | Python · Django |
| Speech-to-text | Whisper (open-source model, runs on our own server) |
| AI agents | Multi-agent pipeline: collector, classifier, sentiment & urgency, advisor, follow-up scheduler, business-rescue coach (optional LLM enrichment) |
| Dashboards | Bootstrap · Chart.js |
| Offline & install | Progressive Web App (service worker, on-device queue, automatic sync) |
| Phone app | Native Android (Kotlin), no third-party libraries |
| Hosting | Render (Singapore region) |

## Status

🟢 **Private beta**: in live testing with real calls on Korean Samsung phones (December 2026).

## Roadmap

- Shared business phone number (cloud telephony) so that every call is captured, not only calls on connected phones
- Native iPhone app (call capture stays impossible on iPhone: Apple restriction)
- Integration with email inboxes and KakaoTalk Channel
- Weekly AI management briefing by email

---

© 2026 AegisPulse Global. All rights reserved. The source code is proprietary and not published.
