# Sai Vinay Kumar Reddy Vavilla

Software Engineer — Desktop Systems, Full-Stack & AI Evaluation · Hyderabad, India  
[LinkedIn](https://www.linkedin.com/in/svkrvavilla/) · [GitHub](https://github.com/svkrvavilla)

---

## Open-Source Contributions

### [NectarLink (`thtbee/nectarlink`)](https://github.com/thtbee/nectarlink) — 9.2k+ ⭐ · Top-6 All-Time Contributor · macOS Port
Authored 20 landed commits on `main` bringing the Rust Android-to-PC desktop suite to macOS:
- **Display & Recording:** Phone screen mirroring (`#410`), MP4 screen recording via shared Unix muxer (`#414`), and CoreMediaIO Camera Extension virtual camera (`#417`).
- **Audio & Storage:** AudioQueue PCM playback & mic routing (`#411`), ScreenCaptureKit system audio capture (`#415`), instant CoreAudio volume/mute (`#419`), and mounting phone storage in Finder via loopback WebDAV (`#416`).
- **macOS UX & Packaging:** Native menu bar tray, close-to-tray & Dock reopen (`#412`, `#426`), and `.app` / `.dmg` release packaging (`#413`, `#24`).
- **[View commits on `main`](https://github.com/thtbee/nectarlink/commits/main/?author=svkrvavilla)**

### [Mate-Engine-Mac-X (`CJackHwang/Mate-Engine-Mac-X`)](https://github.com/CJackHwang/Mate-Engine-Mac-X)
- Merged macOS fixes resolving 15–20 FPS choppy rendering during screen recording and 0-byte settings file / offline Discord startup crashes ([`#2`, `#3`](https://github.com/CJackHwang/Mate-Engine-Mac-X/pulls?q=is%3Apr+author%3Asvkrvavilla+is%3Amerged)).

---

## Featured Projects

### macOS & Full-Stack Applications
- **ThemeEngine** *(Flagship · Private Core · Public Tooling: [CreatorKit](https://github.com/svkrvavilla/ThemeEngine-CreatorKit) · [Releases](https://github.com/svkrvavilla/ThemeEngine-Releases))*
  Multi-component macOS theming studio combining a SwiftUI/AppKit host, ExtensionKit live wallpaper engine, C/Mach IPC window-border daemon (2D `.framepack`, 3D Metal `.glb`, WebGL GLSL shaders), 60Hz animated 3D Studio Glass Finder folders, and lock-screen widgets — backed by a **Cloudflare Workers + D1 SQLite REST API** (SQL migrations, indexes, creator auth, `.tepack` AES-256 DRM licensing, and multi-cloud S3 rollover across R2/B2/OCI), a **Python CLI validator & Blender exporter**, and 40+ automated verification tests.
- **[CineWall](https://github.com/svkrvavilla/CineWall)** *(Swift, AppKit, AVFoundation)*
  Shipped, Apple-notarized native macOS video wallpaper engine featuring multi-monitor playback synchronization, Sparkle auto-updates, and a companion website.

### Lotus Desktop Suite
- **[LotusPrivé](https://github.com/svkrvavilla/lotusprive)** *(Rust, `tao`/`wry`, WebGL, AES-256-GCM)* — **Strongest Rust Build**
  Cross-platform (macOS, Windows, Linux) transparent desktop media overlay and spatial library featuring real-time WebGL chroma keying, a chunked AES-256-GCM `.lotuscard` encrypted media vault with HTTP range streaming, a token-authenticated local HTTP server, unit/integration tests, and GitHub Actions release CI.
- **[LotusChat](https://github.com/svkrvavilla/lotuschat)** *(Rust, `whatsapp-rust`, SQLite FTS5, WebView)*
  Native macOS multi-device WhatsApp desktop client with local SQLite persistence, FTS5 full-text message search, and a menu-bar quick-reply panel.
- **[Lotus Browser](https://github.com/svkrvavilla/lotusbrowser)** *(Swift, AppKit, WebKit, WireGuard)*
  Native macOS Liquid Glass web browser featuring `WKContentRuleList` ad/tracker shields, a multi-tunnel positional chunk downloader, and a regression test suite.

### Personal Systems & AI Tooling
- **Local AI Archive & Knowledge Search Engine (LifeOS)** *(Python, SQLite FTS5, HTML/JS — Local)*
  Local-first ingestion pipeline, CLI query engine, and interactive offline graph viewer indexing 954 AI conversations (12,216 messages, 1,332 attachments) with sub-second SQLite FTS5 full-text search.

---

## Core Stack
- **Languages:** Python, Swift, Rust, SQL, TypeScript / JavaScript
- **Backend & Data:** SQLite / FTS5, REST APIs, Cloudflare Workers & D1, SQL Migrations & Indexing
- **Systems & AI:** macOS (AppKit / SwiftUI / WebKit), Git & GitHub Actions, LLM Evaluation & RLHF / RLVR
