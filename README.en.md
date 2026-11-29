<div align="center">

<img src="docs/img/banner-en.png" alt="Gladko — spelling and grammar check" width="100%">

<a href="https://addons.mozilla.org/en-US/firefox/addon/gladko-grammar-check/"><img src="https://img.shields.io/badge/Get_it_for_Firefox-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Get it for Firefox"></a>

[🇷🇺 Русский](README.md) · **🇬🇧 English**

[![CI](https://github.com/Oxyg1/gladko/actions/workflows/ci.yml/badge.svg)](https://github.com/Oxyg1/gladko/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.8.0-126067)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-126067)](LICENSE)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox_Add--ons-install-FF7139?logo=firefoxbrowser&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/gladko-grammar-check/)
![Chrome MV3](https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white)
[![Powered by LanguageTool](https://img.shields.io/badge/powered_by-LanguageTool-F2A45A)](https://languagetool.org)

</div>

**Gladko is a free, open-source Firefox extension for checking spelling, grammar, punctuation and style as you write.** It highlights issues directly in text fields on supported websites, with one-click suggestions and no need to copy your writing into a separate editor. It supports Russian, English and other languages provided by the LanguageTool engine.

The extension has no paid features, mandatory account, ads or its own analytics. Review all issues in one panel, apply fixes, add words to a personal dictionary, and optionally correct a mistyped Russian/English keyboard layout.

[**Get Gladko for Firefox**](https://addons.mozilla.org/en-US/firefox/addon/gladko-grammar-check/) from Mozilla's add-on store. A welcome page with a live demo opens after installation; you do not need to enter a server address to launch the extension. See the grammar-checking modes and service requirements below.

<div align="center">
<img src="docs/img/en-2-suggestion.png" alt="Suggestion card" width="88%">
</div>

## ✨ Features

| | |
|---|---|
| 🔤 **Spelling, grammar, punctuation, style** | Russian, English, German, Ukrainian, French, Spanish and more; automatic language detection |
| ⚡ **Fewer repeated checks** | paragraph-level caching avoids rechecking unchanged fragments already in the cache |
| 🖱️ **One-click fixes** | suggestion card, "Ignore", "Add to dictionary", "Fix all" |
| ⌨️ **Hotkeys** | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> fix all · <kbd>N</kbd> next issue · <kbd>P</kbd> pause for an hour |
| 🎯 **In your control** | pause, per-site disable, picky mode, check selected text from the context menu |
| 📚 **Personal dictionary** | import and export as a text file |
| ⌨️ **Wrong keyboard layout** | “руддщ” → “hello” with Alt+Shift+L, as a suggestion, or right after space (with undo); runs locally, opt-in |
| 🔒 **Privacy** | no analytics, no servers of our own; local mode keeps text on your machine |
| 🌍 **UI languages** | Russian and English |

## 🎛️ Menu and settings

Click the toolbar icon for a quick menu: main switch, "check on this site", pause, server, language and today's stats. Full settings are organised into sections, in light and dark themes. A welcome page with a live demo opens after install.

<div align="center">
<img src="docs/img/ui-popup.png" alt="Toolbar menu" width="30%">&nbsp;
<img src="docs/img/ui-popup-dark.png" alt="Toolbar menu, dark theme" width="30%">
</div>

<details>
<summary><b>More screenshots</b></summary>
<img src="docs/img/ui-options.png" alt="Settings page" width="100%">
<br>
<img src="docs/img/en-1-underlines.png" alt="Underlined mistakes" width="100%">
<img src="docs/img/en-3-panel.png" alt="Issues panel" width="100%">
</details>

## 📦 Install

| Browser | How |
|---|---|
| **Firefox** | **[Install from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/gladko-grammar-check/)** — signed by Mozilla, updates automatically |
| **Chrome / Edge / Brave** | Chrome Web Store — *coming soon*. For now, download `gladko-chrome-*.zip`, unzip, open `chrome://extensions`, enable Developer mode → Load unpacked |

## Frequently asked questions

**Do I have to run my own server to install Gladko?** No. Install the extension from Firefox Add-ons. Automatic source selection is enabled by default, so no manual server configuration is needed to launch the extension. For automatic grammar checking, use a LanguageTool instance that permits such requests (see below).

**Is Gladko free?** Yes. The extension is free and open source under the MIT license, without its own subscriptions or paid features. Third-party checking services may have their own terms and pricing.

**What does Gladko do beyond the browser's spell checker?** LanguageTool can flag grammar, punctuation and style issues as well as spelling. Gladko adds inline explanations and suggestions, a list of issues, a personal dictionary and optional keyboard-layout correction. No checker catches every mistake.

**Can I keep my writing on my device?** Yes, if you run LanguageTool locally and select the Local mode. Grammar checks then stay on your computer. Keyboard-layout correction is independent of LanguageTool and runs locally when enabled.

## 🔧 Grammar-checking sources and privacy

By default, Automatic mode tries your local LanguageTool instance and falls back to the public API if it is unavailable. The public API has usage limits and its [rules prohibit automated requests](https://dev.languagetool.org/public-http-api). For automatic grammar checking, use your own LanguageTool instance or another server that permits your requests.

| Mode | What it is | Privacy |
|---|---|---|
| **Automatic** | your local server if running, otherwise the public one | depends |
| **Local** | `localhost:8081`, no public API limits | text stays on your computer; no cloud fallback |
| **Public** | `api.languagetool.org` | text is sent to LanguageTool; rate-limited |
| **Premium** | `api.languagetoolplus.com`, needs e-mail and API key | same as public, higher limits |
| **Custom** | any LanguageTool server; access is requested separately | up to you |

```bash
docker run -d --name languagetool -p 127.0.0.1:8081:8010 erikvl87/languagetool
```

## 🛠️ Development

```bash
git clone https://github.com/Oxyg1/gladko.git && cd gladko
npm install
npm test && npm run build && npm run lint:firefox
```

See [CONTRIBUTING.md](CONTRIBUTING.md). Privacy policy: [store/PRIVACY_POLICY.md](store/PRIVACY_POLICY.md).

## 📄 License

[MIT](LICENSE). Spell and grammar checking by [LanguageTool](https://languagetool.org) (LGPL). Gladko is an independent project and is not affiliated with LanguageTool.
