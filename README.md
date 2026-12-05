<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="132" alt="InstaMaps app icon">

# InstaMaps

### Saw a place on a Reel? Get the Google Maps pin.

Share an Instagram Reel or TikTok to InstaMaps. It works out which place the video is about and opens it in Google Maps.

[![Latest release](https://img.shields.io/github/v/release/neteinstein/InstaMaps?style=for-the-badge&logo=android&logoColor=white&label=release&color=3DDC84)](https://github.com/neteinstein/InstaMaps/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/neteinstein/InstaMaps/total?style=for-the-badge&logo=github&color=1F8AA8)](https://github.com/neteinstein/InstaMaps/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/neteinstein/InstaMaps/release.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build)](https://github.com/neteinstein/InstaMaps/actions/workflows/release.yml)
[![License: GPL v3](https://img.shields.io/github/license/neteinstein/InstaMaps?style=for-the-badge&color=F2893A)](LICENSE)

![Android 8.1+](https://img.shields.io/badge/Android-8.1%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Works with Instagram](https://img.shields.io/badge/Instagram-Reels-E4405F?style=for-the-badge&logo=instagram&logoColor=white)
![Works with TikTok](https://img.shields.io/badge/TikTok-videos-000000?style=for-the-badge&logo=tiktok&logoColor=white)
![Google Maps](https://img.shields.io/badge/Opens%20in-Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)
![Gemini](https://img.shields.io/badge/Powered%20by-Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![No backend](https://img.shields.io/badge/Backend-none-E5483B?style=for-the-badge)
![English and Portuguese](https://img.shields.io/badge/Languages-EN%20%C2%B7%20PT-0F2430?style=for-the-badge&logo=googletranslate&logoColor=white)

**[⬇️ Download the APK](https://github.com/neteinstein/InstaMaps/releases/latest)** · [Features](#-features) · [Screenshots](#-screenshots) · [Get started](#-get-started) · [Tech details](TECH.md)

<br>

<a href="docs/media/brag.mp4"><img src="docs/media/brag.gif" width="100%" alt="InstaMaps in 20 seconds: share a Reel, InstaMaps reads it, and the place opens in Google Maps"></a>

<sub>▶️ <a href="docs/media/brag.mp4">Full video with sound (MP4, 20 s)</a> · made with <a href="https://github.com/latent-spaces/brag">/brag</a></sub>

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

📲 **Lives in your share sheet.** Tap *Share* on any Reel or TikTok and pick InstaMaps.

🔍 **Reads the video for you.** Storefront signs, text overlays, location stickers and the caption all count.

🧠 **Finds every place it mentions.** You get every match, ranked from most to least likely.

📍 **One tap to Google Maps.** Opens the Maps app, or your browser if Maps isn't installed.

</td>
<td width="50%" valign="top">

🔔 **Keeps going in the background.** Go back to scrolling and a notification pops up when the place is found.

🕘 **Remembers your last 50 shares.** Reopen the video or jump to the place any time.

🔒 **Private by design.** There's no InstaMaps server. The video is processed on your phone, and only its text goes to Google Gemini, using your own key.

🔄 **Updates itself.** One tap installs the newest release from GitHub. No Play Store needed.

</td>
</tr>
</table>

## 📸 Screenshots

<table>
<tr>
<td align="center" width="33%"><img src="docs/screenshots/onboarding.png" width="250" alt="Onboarding screen"><br><b>Guided setup</b><br><sub>Shows what's missing and fixes it in one tap</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/idle.png" width="250" alt="Main screen"><br><b>Ready when you are</b><br><sub>Share a video from Instagram or TikTok</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/processing.png" width="250" alt="Processing screen"><br><b>Reads the video</b><br><sub>Downloads it, then reads the text on screen</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/found.png" width="250" alt="Results screen with three places"><br><b>Every match, ranked</b><br><sub>Tap the one you want to open in Maps</sub></td>
<td align="center"><img src="docs/screenshots/history.png" width="250" alt="History screen"><br><b>History</b><br><sub>Your last 50 shares, found or not</sub></td>
<td align="center"><img src="docs/screenshots/settings.png" width="250" alt="Settings screen"><br><b>Settings</b><br><sub>API key, test a link, language, updates</sub></td>
</tr>
</table>

<sub>Screenshots use placeholder links and public landmarks.</sub>

## 🧭 How it works

```mermaid
flowchart LR
    A["📱 Reel or TikTok"] -->|Share| B["InstaMaps"]
    B --> C["⬇️ Downloads the video<br/>on your phone"]
    C --> D["🔍 Reads signs, captions<br/>and stickers"]
    D --> E["🧠 Gemini names<br/>the place"]
    E --> F["📍 Google Maps"]
```

Curious about what's under the hood? See [TECH.md](TECH.md).

## 🚀 Get started

### 1. Install

Download the latest `InstaMaps_version*.apk` from **[Releases](https://github.com/neteinstein/InstaMaps/releases/latest)** and open it on your Android phone (Android 8.1 or newer). Android will ask you to allow installs from your browser or file manager the first time.

### 2. Add a free Gemini API key

InstaMaps uses Google's Gemini to work out which place a video shows, so it needs your own (free) key:

1. Open [Google AI Studio → API keys](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Click **Create API key**. Pick an existing project or let AI Studio make one; the free tier is plenty for personal use.
3. Copy the key (it starts with `AIza…`).
4. In InstaMaps, open **Settings** (top-right of the main screen, or straight from the setup screen), paste the key and tap **Save**.

The Save button turns **green** when the key works and **red** if Gemini rejects it. Either way the key is saved, so red just means "double-check it".

> [!TIP]
> Keep your key private: anyone who has it can use your Gemini quota. If it ever leaks, delete it on the same AI Studio page and paste a new one into Settings.

<details>
<summary><b>Seeing rate-limit errors? Optional prepaid billing</b></summary>
<br>

The free tier is enough to try InstaMaps, but its rate limits are low. If you use the app a lot:

1. On the AI Studio [Billing](https://aistudio.google.com/billing) page, click **Set up billing** next to your key's project.
2. Create a Google billing account (or pick an existing one).
3. Prepay at least $10 (or the same in your currency) in credits. Usage is deducted as you go, and keys stop working when the balance hits $0.
4. Optionally turn on **auto-reload** with a monthly cap.

See Google's [Gemini API billing guide](https://ai.google.dev/gemini-api/docs/billing) for current limits and pricing.
</details>

### 3. Allow notifications

That way InstaMaps can tell you when a place is found, even if you've gone back to Instagram. The setup screen has a button for it.

### 4. (Optional) Connect Instagram

Instagram sometimes blocks logged-out downloads. Tap **Connect Instagram** on the main screen and log in on Instagram's own page. InstaMaps never sees your password.

## 📱 Using InstaMaps

1. In Instagram or TikTok, find a video about a place and tap **Share**.
2. Pick **InstaMaps**.
3. Watch it work, or go back to scrolling and wait for the notification.
4. Tap the place you want and it opens in Google Maps. Tapping the notification goes straight to the top match.

**Something went wrong?** If the download fails or no place is found, a **Retry** button re-runs the same video, so there's no need to share it again.

**Try it without sharing:** once your key is saved, **Settings → Test a link** runs any pasted Instagram or TikTok link through the same steps.

**History:** the list icon next to Settings shows your last 50 shares. Tap one to reopen the video, or tap **Open in Google Maps**.

**Language:** InstaMaps speaks English and Portuguese. On Android 13+, **Settings → Change language** sets it just for this app.

**Updates:** **Settings → Update to latest** checks GitHub for a newer version and installs it. The first time, Android asks you to allow installs from InstaMaps.

## 🔒 Privacy

- There is **no InstaMaps server**. The video is downloaded and read on your phone.
- Only the **text** from the video (caption plus what's written on screen) is sent to **Google Gemini**, using **your own** API key.
- Your Gemini key stays on your phone and goes nowhere but Google. Android's backup can restore it on a new phone.
- If you connect Instagram, only Instagram's login cookie is stored, encrypted on your phone. It's never backed up or sent anywhere except Instagram.

## 🤝 Contributing

Issues and pull requests are welcome. Building from source, architecture, coding standards and the release pipeline are all in **[TECH.md](TECH.md)**.

## 📄 License

[GNU GPL v3](LICENSE). InstaMaps bundles yt-dlp (through `youtubedl-android`), which is GPL-3.0 licensed.
