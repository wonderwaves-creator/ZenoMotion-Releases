# Privacy policy

Last updated: 23 December 2026

ZenoMotion is a video and motion graphics editor for Android, iOS, Windows, macOS and Linux. This policy explains
what data the app handles, when it leaves your device and the choices you have. ZenoMotion has no advertising, no
analytics and no tracking.

You can use ZenoMotion as a guest without an account. An account is optional and is only needed for a ZenoMotion
subscription, a profile and the connected devices list.

## Your projects and media

Projects, imported pictures, videos and audio, and everything you export stay on your device. They are not uploaded to
ZenoMotion's servers. The photo, video and audio permissions let the app show your library and use the files you pick,
on the device.

The camera and microphone permissions are used only by the in-app camera, while it is open, to take the photos and
videos you add to a project, and the camera to scan the code in Send between devices. Recordings are saved on the
device. Backups of your projects are written to `Documents/ZenoMotion` on the device and stay there.

While an export runs, the app shows its progress in a notification, so the export can continue when you switch to
another app. On Android 13 and newer it asks for the notification permission at the first export; exports work the same
if you say no.

If the app closes unexpectedly, it keeps a crash log in its own storage on the device: when it happened, the reason in
one sentence, the app and Android versions, the phone model, what you were doing and the technical error. Only the last
20 are kept, they are not included in phone backups and they are never sent anywhere; you can read or copy them in
Settings under Crash logs.

## Account, subscription and device data

When you sign in with a one-time email code or with Google, ZenoMotion uses Supabase for authentication and stores
these records on its behalf:

- **Account and profile:** your email address, display name, avatar URL (if you sign in with Google or set one), a
  Supabase user ID and the date the account was created (shown as "Member since").
- **Subscriptions:** your plan (Free or Pro), subscription status, the current billing period end date, the payment
  provider's subscription and payment identifiers, and whether the one-time free trial has been used, so the trial
  cannot be claimed again.
- **Connected devices:** the platform of each device signed in with your account (for example Android, iOS, Windows,
  macOS or Linux) and when it was last active. This list powers the Connected devices and Log out actions in Profile.
- **Support messages:** anything you send us when you report a problem or ask for help.

We use this data to provide the account and Pro features you ask for, keep your plan working across platforms, manage
connected devices, prevent trial abuse and fraud, answer support requests and meet legal and accounting duties. The
lawful basis is performing the service you requested and our legitimate interest in keeping it secure; where the law
requires consent, you give it when you sign in or subscribe. We do not sell this data and do not use it for advertising.

Supabase stores these records with row-level security, so each signed-in account can read only its own rows over
HTTPS. A computer or phone that is not signed in has no access to another person's profile or subscription.

## Payments

Paid plans are sold and renewed through Razorpay and the payment methods it supports, including UPI AutoPay. Razorpay
collects and processes your payment details (such as your UPI mandate, card or bank details) under its own privacy
policy at https://razorpay.com/privacy/. ZenoMotion does not receive or store your full card number, UPI PIN or bank
credentials. Our server receives the subscription and payment identifiers, amount, status and billing period end from
Razorpay and saves the plan and status in your subscription record so the app can show your Pro access.

## When the app uses the internet

The app asks for the internet permission for these things only:

- **Fonts.** When you pick one of the downloadable fonts, the app downloads it from Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`).
  Google receives the request for that font and your IP address, as for any web request.
  Searching Google Fonts loads the list of Google Fonts families from `fonts.google.com` (kept for 7 days); that search runs on the device and nothing you type is sent to Google.
  If you use **Find more fonts on DaFont** in the font browser, the text you type is sent to `www.dafont.com` in the search address, and the previews and font files you choose are downloaded from `www.dafont.com` and `dl.dafont.com`; DaFont sees your IP address, as for any web request. Each font's own licence is shown with it before you add it.
- **Auto captions.** The first time you generate captions, the app tells you the size of the speech model (about 264 MB for Standard, or about
  874 MB for Higher precision) and downloads it from the project's own GitHub releases (`github.com`). Speech recognition itself runs on the device.
- **Background removal.** The first time you remove a background, the app downloads its model once (about 3 MB) from the project's GitHub
  releases (`github.com`). The cut-out itself runs on the device.
- **AI Enhance, AI Reduce Noise and AI Smooth.** The first time you use one of them, the app tells you the size of the model it needs and downloads
  it from GitHub (`github.com` and `raw.githubusercontent.com`). AI Enhance is about 2.4 MB (cartoon adds about 1.3 MB and film grain about
  2.4 MB; AI Enhance Max, computers only, is about 32 MB Realistic or about 8.6 MB Anime and cartoon); AI Reduce Noise is about 4.1 MB; AI Smooth
  is about 11 MB per level. The AI work itself runs on the device.
- **AI background removal 2.0.** Only if you choose AI background removal 2.0 for removing backgrounds, the app downloads its
  model once (about 62 MB) from GitHub (`github.com`). The cut-out itself runs on the device.
- **Remove Object.** The first time you use it, the app tells you the size of the model it needs (about 15 MB Light or 98 MB Strong) and
  downloads it from GitHub (`github.com`). Removing the object runs on the device.
- **Community.** When you open the Community tab, the app loads the list of shared presets and bundles and their pictures from GitHub (`raw.githubusercontent.com`); to draw a preset's picture it downloads that preset file, and when you tap Add it downloads the item. The app does not upload your projects or files. If you choose to share something through the community form, you send the link yourself to the external file host you pick, and GitHub sees your IP address, as for any web request.
- **Video Downloader.** Only if you use Tools > Video Downloader: the first time, the app downloads its add-on (about 25 MB): Python from `python.org` and yt-dlp from GitHub (`github.com`, served from `objects.githubusercontent.com` or `release-assets.githubusercontent.com`). While the add-on is installed, it asks GitHub at most once a day whether there is a newer yt-dlp and downloads it if there is. When you paste a link, the add-on contacts that website (for example YouTube, Instagram or TikTok) to read the video's details and download the parts you choose, the same as a web browser would; the files are saved on the device.
- **Links you give the app.** When you paste or drop an `https` link to a picture or video, or use Import project from link, the app downloads that file from the address you gave, following its redirects to other addresses. That site sees your IP address, as for any web request.
- **Update check.** While "Check for a new version each time the app opens" is on (the app asks you once, on its first screens or at the first start after an update, and the switch is also in Settings), and when you tap Check for Update, the app makes one normal HTTPS request to GitHub (`api.github.com`) to read the latest version number. With Community effect packs added, it also checks GitHub (`raw.githubusercontent.com`) once a day for changes to those packs. Nothing else is sent, and GitHub sees your IP address, as for any web request. Only if a newer version is shown and you tap Download update, the app downloads that version's app file (the dialog shows its size) from the GitHub release (`github.com`, which serves it from `release-assets.githubusercontent.com` or `objects.githubusercontent.com`), and for older releases its checksum file; it is installed only after you confirm it in Android's installer.
- **ZenoMotion account (only if you sign in).** The app talks to Supabase (`*.supabase.co`) for sign-in, sending your email address for a one-time code, or using Google Sign-In if you choose it. Email sign-in codes are sent only to supported consumer mailbox providers (Gmail, Outlook, Yahoo, iCloud, ProtonMail, Zoho and similar); temporary or disposable email domains are refused. Brevo (`brevo.com`) delivers the sign-in email to your inbox and receives your email address and the code in that message. Google sends us your name, email address and profile picture when you sign in with Google. With an account, the app reads and updates the profile, subscription and connected-device records described above. To prevent abuse, our servers keep short-lived security records: keyed hashes (not plain text) of your email address, device identifier and IP address, email send counters, wrong-code counters and lock timers, and an append-only audit log of sign-in and rate-limit events. The app also checks the server for your current lock or wait timer after a refresh or restart. Sign-in codes expire after 5 minutes, are never stored by our servers, and three wrong codes temporarily lock verification for that email. Signing out stops the sync; your projects and media are not uploaded.
- **Payments (only if you buy Pro).** The app asks our server to start a Razorpay subscription or order, and Razorpay's checkout handles the payment and UPI AutoPay mandate. Razorpay (`razorpay.com`) receives your payment details and IP address; our server receives the payment status and saves it to your subscription record. ZenoMotion never receives your UPI PIN or full card number.

**Discord status.** On a computer, while "Show in Discord status" is on, the app tells the Discord app on the same computer that ZenoMotion is open, so Discord can show the ZenoMotion logo. No project or file details are included, and ZenoMotion itself sends nothing over the internet for this.

**Send between devices** moves a project straight from one of your devices to another over your own Wi-Fi, only while you use it. The two devices connect to each other directly on the local network, nothing goes through the internet, and the transfer is encrypted with a one-time key from the QR code.

Nothing else is sent anywhere. Background removal and the AI tools run on the device; only the model files listed above
are downloaded. Text to speech uses the voices already installed on your device and works offline.

## Service providers

We share the data described above only with providers that help run the service:

- **Supabase** — account authentication and database hosting (https://supabase.com/privacy).
- **Brevo** — email delivery for sign-in codes (https://www.brevo.com/legal/privacypolicy/).
- **Razorpay** — subscription payments and UPI AutoPay (https://razorpay.com/privacy/).
- **Google** — Google Sign-In, when you choose it, and Google Fonts when you download a font (https://policies.google.com/privacy).
- **DaFont** — font search, previews and downloads when you use the DaFont search in the font browser (https://www.dafont.com/).
- **GitHub** — update checks, downloads and the Community tab (https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

These providers may process data in other countries. Where the law requires safeguards for an international transfer, we
rely on the provider's standard contractual clauses and security terms. We may also disclose data if the law requires it,
to protect our rights, or to investigate fraud or abuse.

## Keeping and deleting your data

We keep your account, profile, connected-device and subscription records while your account exists and for as long as
needed to provide the service, resolve disputes and meet legal, tax and accounting duties. Sign-in send counters are
pruned after 48 hours; security audit records are kept only as long as needed to prevent abuse and investigate
incidents. You can change your display name in Profile at any time.

To delete your account, sign in, open Profile and tap **Delete account**. This records a deletion request, signs you out
immediately and revokes your sessions on the server. Account deletion takes effect after 30 days. If you sign in again
within 30 days, the deletion request is cancelled automatically and your account works normally. If you do not sign in
for 30 days, the server deletes your Supabase sign-in record, profile, connected devices, subscription record and the
deletion request. Cancelling a Razorpay subscription or AutoPay mandate is separate: if you have an active paid
subscription, cancel it first (in the app or through Razorpay) and withdraw any UPI AutoPay mandate in your bank or UPI
app; deleting the account does not by itself stop an active payment mandate. Even after the 30-day deletion period, a
UPI AutoPay or card mandate stays active until you delete/cancel it yourself in your UPI or bank/card app. Residue in
encrypted backups is overwritten on the normal backup cycle. Razorpay and payment records may be kept where tax or
accounting law requires, and we may keep a minimal record of a completed deletion where the law requires it. Projects,
media and crash logs on your device are not deleted by deleting your account; remove them in the app if you want them
gone.

You can ask questions about your data or request access, correction or deletion through **Report issue** in the app
(**Settings → Report issue**) or by email to Wonderwavesytofficial@gmail.com (Mahesh Kandakatla). Do not include
payment details or other sensitive information in a report.

## Children

The app is not directed at children. We do not knowingly collect personal data from children under 13 (or the minimum
age in your country). If you are under 18, use a paid subscription only with the consent of a parent or guardian. If
you believe a child has created an account, contact us through **Report issue** in the app (**Settings → Report issue**)
or at Wonderwavesytofficial@gmail.com and we will delete it.

## Changes and contact

If this policy changes, the new text appears in this file with the release that changes it. Questions can be asked
through **Report issue** in the app (**Settings → Report issue**) or at Wonderwavesytofficial@gmail.com
(Mahesh Kandakatla).
