<div align="center">

<img src="assets/logo.png" alt="Scio logo" width="120" />

# Scio

**Academic papers, science articles and news in one feed, readable in your own language.**

![Expo SDK 58](https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo&logoColor=white)
![React Native 0.88](https://img.shields.io/badge/React%20Native-0.88-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)

</div>

---

Scio brings content from scattered sources into a single app, translates it into the language you choose and saves it to your device so you can read it offline. No account needed, no ads and no trackers.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/discover.jpg" width="250" alt="Discover screen: academic papers picked from your interests" /><br /><sub><b>Discover</b> · papers for your interests</sub></td>
    <td align="center"><img src="assets/screenshots/science.jpg" width="250" alt="Science screen: Evrim Agaci articles" /><br /><sub><b>Science</b> · Evrim Agaci articles</sub></td>
    <td align="center"><img src="assets/screenshots/technology.jpg" width="250" alt="Technology screen: Hacker News stories" /><br /><sub><b>Technology</b> · Hacker News</sub></td>
  </tr>
</table>

## Features

| Section | What it does |
|---|---|
| **Discover** | Searches academic papers on arXiv, Semantic Scholar and OpenAlex; Turkish queries are translated to English automatically |
| **Science** | Articles from Evrim Agaci, a Turkish popular-science site |
| **Technology** | Hacker News stories with points and comment counts |
| **Headlines** | BBC, Reuters, The Guardian, Nature, TechCrunch, Ars Technica, Turkish news outlets and more |
| **Your own sources** | Enter any site's address and Scio finds its RSS feed |
| **Translation** | Titles, abstracts and full text in 17 languages; web pages translated in place |
| **AI summaries** | Turns long abstracts into 2–3 plain-language paragraphs |
| **Offline reading** | Saves pages as a single file with their images and layout, readable together with the translation |
| **Saved** | Bookmark papers, HN stories and Evrim Agaci articles to read later |
| **Interests** | Shape your feed around technology, science, AI, philosophy, history and more |
| **App language** | English and Turkish interface; follows your phone's language by default |
| **Dark mode** | A dark theme for comfortable reading |

## Translation engines

| Engine | Cost | Notes |
|---|---|---|
| **MyMemory** | Free | Default; no key needed, called directly from the phone |
| **Anthropic** | Your own API key | Translation and summaries |
| **OpenAI** | Your own API key | Translation and summaries |
| **Groq** | Your own API key | Fast translation and summaries |
| **Google Gemini** | Your own API key | Translation and summaries |

Your API key is stored encrypted in your device's secure storage and is only passed to the provider you chose; it is never kept on the server.

## Privacy and security

- No accounts, ads, analytics or trackers; no personal data is collected.
- Settings, saved items and downloaded pages stay on the device and are excluded from backups.
- The in-app browser only opens `http(s)` addresses; local file access and pop-up windows are disabled.
- Saved pages are stripped of scripts and event handlers and are opened with JavaScript turned off.
- When fetching pages, the server rejects local and private network addresses (SSRF protection).

Full privacy policy: [scio-api.scioapp.workers.dev/privacy](https://scio-api.scioapp.workers.dev/privacy)

## Tech stack

- **Expo SDK 58 · React Native 0.88 · React 19 · TypeScript (strict)**
- **Navigation:** no library; state-based in `App.tsx`, Android back button via `BackHandler`
- **State:** Context API (`SettingsContext`, `SavedArticlesContext`, `DownloadsContext`, `CustomSourcesContext`)
- **Storage:** AsyncStorage, `expo-file-system` for saved pages, `expo-secure-store` for the API key
- **Localization:** `src/i18n`, with Turkish source strings and an English dictionary
- **Backend:** Cloudflare Worker with `/api/search`, `/api/translate`, `/api/summarize`, `/api/extract` and `/privacy`

See [ARCHITECTURE.md](ARCHITECTURE.md) for screen flows, the data model and API details.

## Getting started

```bash
npm install
npx expo start
```

Scan the QR code with the **Expo Go** app on your phone for an instant preview.

## Building (EAS Build)

```bash
npx eas-cli login
npx eas-cli build -p android --profile preview      # installable APK
npx eas-cli build -p android --profile production   # AAB for Google Play
```

The `production` profile bumps `versionCode` automatically on every build.

## Project structure

```
App.tsx                 App shell, tabs and navigation
src/
  api/                  Sources (HN, RSS, news, search), translation client, page saving
  components/           Shared components (search bar, filters, language toggle, motion)
  hooks/                Content translation and debounced search
  i18n/                 App language detection and the English dictionary
  screens/              Discover, Science, Technology, Headlines, readers, settings…
  store/                Contexts and the saved-page store
  theme/                Light and dark color palettes
  utils/                URL, search and translation helpers
assets/                 Icon, logo, splash and screenshots
```

## Known limitations

- There is no test suite yet.
- Long lists are rendered with `ScrollView`; this is fine at the current item counts.
- Article content keeps its original language; Evrim Agaci and Turkish news sources are in Turkish and can be translated in the app.
- `DESIGN.md` and `DESIGN_STITCH_REFERENCE.ts` are references for design tools and are not used by the app.
