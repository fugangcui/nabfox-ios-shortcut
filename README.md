# Nabfox iOS Shortcut — 5-Action Share Sheet Video, Slideshow & X GIF Saver

A minimal, auditable **5-action Apple Shortcut** for iPhone, iPad, and Mac that sends any public post link from the iOS Share Sheet (or Clipboard) straight to [Nabfox](https://nabfox.com/en/) in Safari.

- **Install from iCloud:** [Get "Save with Nabfox" on iCloud](https://www.icloud.com/shortcuts/364ce3eda87e436495fb53e19b7d7d31)
- **RoutineHub Listing:** [Social Video & X GIF Downloader (Nabfox)](https://routinehub.co/shortcut/27272/)
- **iPhone Saving Guide:** [nabfox.com/en/guide/iphone](https://nabfox.com/en/guide/iphone/)
- **Engineering Write-up:** [5 actions instead of 150: an auditable iOS Share Sheet handoff (DEV)](https://dev.to/fgcui/5-actions-instead-of-150-an-auditable-ios-share-sheet-handoff-and-turning-xs-silent-mp4s-back-2li)

![5-Action Share Sheet Handoff Flow](./diagram.svg)

---

## Why 5 Actions Instead of 150?

Traditional all-in-one media downloader shortcuts embed regex scrapers, undocumented GraphQL queries, or third-party API keys inside 100–200 Shortcut actions:

1. **Hard to audit:** Reviewing 180 nested `Dictionary` and `Get Contents of URL` blocks on a phone screen before granting network permissions is impractical.
2. **Constant breakage:** Every time TikTok, X, or Instagram changes a JSON field, everyone has to download and trust a new `.shortcut` version.

This shortcut takes the opposite approach: **keep the Shortcut down to 5 built-in Apple actions** that only extract, URL-encode, and open the shared link, while keeping format extraction, multi-photo unpacking, and GIF palette conversion on the web tool.

---

## What It Solves on iPhone & iPad

| Platform | What You Can Save | iPhone / iPad Behavior |
|---|---|---|
| **X (Twitter)** | Multi-GIF posts (1–4 clips) & public videos | Exports real looping **`.gif`** files (up to 480px wide, 15 fps Lanczos palette) via [Twitter GIF Downloader](https://nabfox.com/en/twitter-gif-downloader/) **or** original silent `.mp4` |
| **TikTok** | Photo slideshows & watermark-free videos | Unpacks multi-photo slideshows in the browser and hands images directly to **iPhone Photos** via the native iOS Share Sheet (`navigator.share`) instead of leaving a `.zip` in Files — see [TikTok Photo Downloader](https://nabfox.com/en/tiktok-photo-downloader/) |
| **Instagram** | Public Reels, videos & MP3/M4A audio | Direct MP4 / audio download in Safari via [Instagram Reels Downloader](https://nabfox.com/en/instagram-video-downloader/) |
| **Pinterest & Facebook** | Public video pins, images & Reels | Direct MP4 / image download in Safari |

---

## All 5 Actions (Audit or Build It Yourself in 60 Seconds)

You can inspect every action inside the [iCloud Shortcut](https://www.icloud.com/shortcuts/364ce3eda87e436495fb53e19b7d7d31) before adding it, or build the exact same shortcut from scratch in the Apple Shortcuts app:

1. **Receive Input from Share Sheet**  
   Accept **URLs**, **Text**, **Safari web pages**, and **Articles** from the Share Sheet.  
   Set *"If there's no input"* → **Get Clipboard** (so tapping the shortcut icon directly also works).
2. **Get URLs from Input**  
   Extracts actual URLs out of Share Sheet strings (apps like X and TikTok often prepend post captions before the link).
3. **Get Item from List** → **First Item**  
   Takes the first extracted URL cleanly.
4. **URL Encode**  
   Percent-encodes query parameters (`?s=20`, `&t=...`, etc.) so they aren't truncated when passed in a query string.
5. **Open URLs**  
   Opens `https://nabfox.com/share/?url=[URL Encoded Text]&source=ios_shortcut` in Safari.

---

## How the `/share/` Handoff Works in Safari

When Safari opens `https://nabfox.com/share/?url=...&source=ios_shortcut`:

1. **Immediate URL cleanup:** Before starting the lookup, the page strips the query parameters out of the address bar and browser history using `window.history.replaceState(null, '', '/share/')`.
2. **Language memory:** Reads your preferred UI language (16 languages supported) from `localStorage` and starts resolving the post automatically.
3. **No repeat install prompts:** Marks `nabfox.shortcut.used = "1"` locally so the web page never nags you to install the Shortcut you are already using.

---

## Scope & Honest Boundaries

- **Public single posts only:** Works only on publicly accessible single post links (verify by opening the link in a private/incognito tab). Does **not** access private accounts, login-gated posts, or Instagram Stories / Highlights.
- **Rights:** Only save content you own or have permission from the creator to save.
- **Free & ad-supported:** No account or subscription required. Result pages display a static native banner below the download to cover server and bandwidth costs (popunders are disabled on iPhone and iPad).

---

## License

[MIT](./LICENSE)
