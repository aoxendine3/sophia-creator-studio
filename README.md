# Lampwise Creator Studio

Product videos and posts, made on your own computer: write hooks, scripts, captions and customer
emails in your shop's voice, and turn product photos into voiced 1080×1920 videos for Reels,
TikTok and Shorts. Runs on your Mac or Windows PC. No account, no cloud, no per-video fees.

- Website: https://aoxendine3.github.io/sophia-creator-studio/
- Download (free 7-day trial): https://github.com/aoxendine3/sophia-creator-studio/releases/latest
- Buy a licence: https://aoxendine3.github.io/sophia-creator-studio/#get

This public repository holds the website (`site/`) and the installers (Releases) only. The app
source is private. Lampwise Creator Studio is proprietary software; all rights reserved. It includes
FFmpeg (LGPL) and runs eSpeak NG (GPL) as a separate program; their licences and source locations
ship in the app's `bin/licenses` folder.

## Licensing

Lampwise Creator Studio is proprietary software; all rights reserved. See [`LICENSE`](LICENSE). Bundled open-source components keep their own licences (listed in the app's `bin/licenses` folder).

---

## Architecture & Repository Layout
- **`site/`** — Public landing page and storefront assets deployed via GitHub Pages.
- **`.github/`** — Automated workflows, dependency hygiene, and repository governance configuration.
- **`LICENSE`** — Licensing terms governing this public repository.

## Local Preview
Serve the static storefront locally with zero external dependencies:

```bash
python3 -m http.server 8080 --directory site
```

Open `http://127.0.0.1:8080` in your browser.

## Security, Privacy & Contributions
- **Local-First Principle:** Companion desktop/mobile studio applications run locally on owner-controlled hardware without sending private project media to third-party servers.
- **Reporting Security Issues:** Please report vulnerabilities privately using the repository security policy (`SECURITY.md`) rather than opening a public issue.
- **Contributions:** Pull requests are welcome for documentation, accessibility, and storefront clarity. Keep changes focused and run local HTML/link checks before opening a PR.

**Copyright (c) 2026 Anthony Oxendine / XORAS Systems.**
