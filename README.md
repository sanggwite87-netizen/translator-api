# Kuki-Meitei Translator — React Native App

A React Native (Expo) app that translates Kuki and Meitei (Meiteilon/Manipuri) text to English using Claude AI.

---

## Features

- Translate **Kuki (Thadou-Kuki)** → English
- Translate **Meitei / Meiteilon** → English (supports Meitei Mayek script and romanized)
- Translation history saved locally on device
- Copy translations to clipboard
- Haptic feedback
- Light/dark mode support
- Ready for Google Play Store publishing

---

## Project Structure

```
KukiMeiteiTranslator/
├── App.js                        # Root entry point with navigation
├── app.json                      # Expo config (bundle IDs, splash, etc.)
├── eas.json                      # EAS Build config (APK / AAB)
├── package.json
├── babel.config.js
├── assets/
│   ├── icon.png                  # App icon 1024×1024 (YOU MUST ADD)
│   ├── adaptive-icon.png         # Android adaptive icon 1024×1024 (YOU MUST ADD)
│   ├── splash.png                # Splash screen (YOU MUST ADD)
│   └── favicon.png               # Web favicon (YOU MUST ADD)
└── src/
    ├── constants/index.js        # Colors, languages, API config
    ├── services/
    │   ├── translateService.js   # Anthropic API calls
    │   └── historyService.js     # AsyncStorage history
    ├── components/
    │   ├── LanguageSelector.js
    │   └── TranslationCard.js
    └── screens/
        ├── TranslatorScreen.js
        ├── HistoryScreen.js
        └── AboutScreen.js
```

---

## Step 1 — Install Dependencies

```bash
cd KukiMeiteiTranslator
npm install
```

---

## Step 2 — Add Your Anthropic API Key

Open `src/constants/index.js` and replace:

```js
export const ANTHROPIC_API_KEY = 'YOUR_ANTHROPIC_API_KEY_HERE';
```

with your actual key from https://console.anthropic.com

> ⚠️ **For production apps**: Never ship your API key in the app binary. Use a backend proxy instead. See "Secure API Key Setup" below.

---

## Step 3 — Add App Assets

You need to provide these image files in the `assets/` folder:

| File | Size | Purpose |
|------|------|---------|
| `icon.png` | 1024×1024 | App icon |
| `adaptive-icon.png` | 1024×1024 | Android adaptive icon foreground |
| `splash.png` | 1284×2778 | Splash screen |
| `favicon.png` | 48×48 | Web favicon |

Use tools like **Canva**, **Figma**, or **Adobe Express** to create these. Background color is `#4F46E5` (indigo).

---

## Step 4 — Run Locally

```bash
# Install Expo Go app on your Android phone first
npx expo start

# Scan the QR code in Expo Go
```

---

## Step 5 — Build for Play Store

### 5a. Install EAS CLI

```bash
npm install -g eas-cli
eas login
```

### 5b. Initialize EAS Project

```bash
eas init
```

This gives you a Project ID. Add it to `app.json`:

```json
"extra": {
  "eas": {
    "projectId": "YOUR_EAS_PROJECT_ID"
  }
}
```

### 5c. Build APK (for testing)

```bash
eas build --platform android --profile preview
```

This builds an `.apk` you can install directly on any Android device.

### 5d. Build AAB (for Play Store)

```bash
eas build --platform android --profile production
```

This builds an `.aab` (Android App Bundle) — the format required by Google Play.

---

## Step 6 — Publish to Play Store

### 6a. Create a Google Play Developer Account

1. Go to https://play.google.com/console
2. Pay the one-time $25 USD registration fee
3. Complete account setup

### 6b. Create a New App

1. Click **"Create app"**
2. Fill in: App name = "Kuki-Meitei Translator", Language = English, Type = App, Free
3. Complete the store listing (description, screenshots, category = "Tools")

### 6c. Suggested Play Store Listing

**Short description (80 chars max):**
> Translate Kuki & Meitei languages to English instantly using AI

**Full description:**
> Kuki-Meitei Translator is a fast, accurate translation app for the languages of Manipur, India.
>
> ✦ Translate Kuki (Thadou-Kuki) to English
> ✦ Translate Meitei / Meiteilon to English
> ✦ Supports Meitei Mayek script and romanized text
> ✦ Powered by Claude AI for high-accuracy translations
> ✦ Translation history saved on your device
> ✦ Copy translations with one tap
> ✦ Works offline history — no login required
>
> Perfect for students, travelers, researchers, and anyone bridging the languages of Manipur.

**Category:** Tools  
**Content rating:** Everyone  
**Tags:** translation, Manipur, Kuki, Meitei, Meiteilon, Manipuri, language

### 6d. Upload the AAB

1. Go to **Production → Releases → Create new release**
2. Upload the `.aab` file from EAS Build
3. Add release notes: "Initial release"
4. Save and submit for review

### 6e. Required Screenshots (Play Store)

You need at least 2 screenshots (max 8). Recommended sizes:
- Phone: 1080×1920 px (or 1080×2340 for modern phones)

Take screenshots using Expo Go or the Android emulator.

---

## Secure API Key Setup (Recommended for Production)

Instead of bundling the API key in the app:

1. **Deploy a simple proxy backend** (Node.js/Express on Render, Railway, or Vercel):

```js
// server.js
const express = require('express');
const app = express();
app.use(express.json());

app.post('/translate', async (req, res) => {
  const { text, language } = req.body;
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
    },
    body: JSON.stringify({ /* ... */ }),
  });
  const data = await response.json();
  res.json(data);
});

app.listen(3000);
```

2. **Update `translateService.js`** to call your proxy URL instead of Anthropic directly.
3. Set `ANTHROPIC_API_KEY` as an environment variable on your server — never in the app.

---

## Update App Package Name

Before publishing, update `app.json`:

```json
"android": {
  "package": "com.yourname.kukimeiteitranslator"
}
```

Use a unique reverse-domain format. Once published, this **cannot be changed**.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "API key not configured" | Add your Anthropic key to `src/constants/index.js` |
| Build fails | Run `eas build:configure` and make sure assets exist |
| Splash screen not showing | Check `assets/splash.png` exists and `app.json` paths match |
| Play Store rejects app | Ensure content rating is filled, privacy policy URL is set |

---

## Privacy Policy Requirement

Google Play requires a **privacy policy URL** for apps that use the internet. Create a simple privacy policy page (e.g., on GitHub Pages or Notion) and add it to your Play Store listing.

Minimum content:
- What data is collected (text entered for translation)
- Where it goes (Anthropic API)
- That history is stored locally only
- Contact email

---

## License

MIT License — free to use, modify, and publish.
