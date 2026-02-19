# ben_hero.md

## Identity
- Name: Benjamin Claude Blodgett (goes by Ben)
- Location: Boise, Idaho
- School: Boise State University
- Program/Emphasis: Computer Science student with entrepreneur emphasis (Sandbox program)
- Core vibe: builder who ships real software (systems, CLIs, self-hosting, performance, graphics/procedural)

## Contact
- Phone: 208-921-9877
- Email: benjamin@ben256.com
- GitHub: https://github.com/ben256dev
- YouTube: https://www.youtube.com/@ben256dev
- itch.io: https://ben256.itch.io

## Public sites
- Ben256 — https://ben256.com
- Audioma — https://audioma.app
- Audioma Extension — https://addons.mozilla.org/en-US/firefox/addon/audioma/
- ShtHub — https://shthub.org
- Restream — https://github.com/ben256dev/restream
- La Manga Tacos — https://lamangatacos.com

## One-liner
Systems-leaning CS student who builds and self-hosts real products: C/C++/Go services and tooling, content-addressed storage, and graphics/procedural projects (voxel engine).

## What I want roles-wise
- Systems / backend / infra-leaning software engineering
- Dev tools / platform-ish work
- Roles where reliability + performance + shipping matter

## Strengths / "why me"
- Comfortable owning the whole thing: code + deploy + keep it running
- Strong Linux + automation instincts (systemd, shell tooling)
- Performance-minded (C, C++, data layout, measurements)
- Likes building clean CLIs and workflow tools

## Core tech (explicit)
- Languages: C, C++, Go, Java, C#, Bash, TypeScript, JavaScript, Python
- Infra/tools: Debian Linux, systemd services/timers, Git, Nginx/Caddy reverse proxy, Cloudflare, TLS, ZFS, tmux, Vim/Neovim
- Graphics & Media: OpenGL, GLFW, ImGui, SDL3 GPU, FFmpeg
- Concepts: BLAKE3 hashing (speed + integrity), content-addressed storage, dedupe, chunked data, structured logging, deployment automation

---

# HERO PROJECTS (resume-grade)

## 1) Voxel Engine (C++ + GPU rendering)
**Pitch:** Chunked voxel world engine with real-time rendering and procedural terrain.
- Built:
  - Chunked voxel storage and streaming-friendly world representation
  - Meshing pipeline (rebuild touched chunks only; minimize work per edit/update)
  - Procedural terrain generation (noise-based)
  - AABB collision for entity interactions
  - DDA raycasting for block selection
  - ImGui integration for real-time debug and engine parameter controls
- Notable engineering:
  - Efficient chunk meshing + update strategy
  - Data layout choices for cache/perf
  - AABB + DDA algorithms implemented from scratch
- Tech: C++, OpenGL, GLFW, ImGui
- Proof:
  - Demo video/GIF: <ADD_URL>
  - Repo: <ADD_URL>
- Metrics (add real numbers):
  - FPS in target scene: <ADD>
  - Chunk rebuild time: <ADD_ms>

## 2) ShtHub (self-hosted file platform + CLI)
**Pitch:** Self-hosted platform for storing and serving files with fast BLAKE3 hashing and practical content delivery.
- Built:
  - CLI workflow for upload/download/management (no web interface, just a homepage)
  - BLAKE3 hashing for speed and integrity verification
  - `raw` and `html` URL query params to serve markdown content as rendered HTML
  - Email OTP authentication gates new user registration
  - Storage layout designed for backups + dedupe-ish workflows
- Notable engineering:
  - BLAKE3 chosen specifically for speed
  - Dual query param content delivery (raw vs rendered)
  - Simple auth via email OTP
- Tech: Go, C, BLAKE3, Linux filesystem, systemd
- Proof:
  - Site: https://shthub.org
  - Demo GIF: <ADD_URL>
  - Repo: <ADD_URL>

## 3) Restream (multi-platform live restreaming CLI)
**Pitch:** CLI tool to simultaneously restream live video to YouTube, Twitch, and Kick from a single source.
- Built:
  - Fan-out to multiple RTMP endpoints from one input
  - Per-platform configuration handling
  - Lightweight Linux process; reliable for long live sessions
- Notable engineering:
  - FFmpeg-based multi-output stream management
  - Designed for reliability under long-running conditions
- Tech: Go, FFmpeg, Linux
- Proof:
  - Repo: https://github.com/ben256dev/restream

## 4) Audioma (class project MVP — language-learning PWA)
**Pitch:** Team class project; built a language-learning MVP/mockup demoed to stakeholders.
- Role: Project manager — scoped features, coordinated team, drove demo deliverable
- Built:
  - React PWA with offline-first storage
  - Curated a word-frequency list for grammar scaffolding (corpus analysis + data curation)
- Honest framing: this is a mockup/MVP, not a shipped product. Main takeaways are PM experience, team React development, and the frequency list curation work.
- Tech: React, TypeScript, PWA/service worker
- Proof:
  - Site: https://audioma.app
  - Repo: <ADD_URL>

## 5) Audioma Extension (cross-browser language-learning extension)
**Pitch:** Personal browser extension for primed listening — pauses and auto-hides subtitles on Netflix and YouTube.
- Built:
  - Subtitle pause + auto-hide to train audio separation from on-screen text
  - Cross-browser support: Chrome + Firefox
  - Runs on Netflix and YouTube
  - Single codebase via WebExtensions API
- Published to Mozilla Add-ons store
- Tech: JavaScript, WebExtensions API
- Proof:
  - Mozilla Add-ons: https://addons.mozilla.org/en-US/firefox/addon/audioma/
  - Repo: https://github.com/ben256dev/audioma-extension

## 6) Ben256.com (personal platform + self-hosted deploy story)
**Pitch:** Personal product hub + real deployment surface where my projects live.
- Built:
  - Static + app routing across multiple sites/services
  - Deployment workflow and hosting configuration (reverse proxy, TLS, Cloudflare)
  - Ongoing iteration on branding + UX
- Notable engineering:
  - Keeping multiple apps deployed cleanly and reliably
- Tech: Linux, systemd, Nginx/Caddy, Cloudflare, DNS/TLS
- Proof:
  - Site: https://ben256.com
  - Infra/writeup: <ADD_URL>

---

# Additional (optional / if space allows)

## La Manga Tacos (client site — in progress)
- Site: https://lamangatacos.com
- Status: In progress, actively working with the business owner
- Built so far:
  - Go server-side rendering with HTML templates
  - Google Places API integration for live business hours + open/close countdown
  - Social media links
- In progress:
  - Three.js map showing restaurant location relative to nearby landmarks
- Tech: Go, HTML Templates, Three.js, Google Places API

---

# Education
- Boise State University — B.S. Computer Science
- Entrepreneur emphasis: Sandbox program
- Graduation: Spring 2027

---

# Resume generation preferences
- Keep it tight and proof-driven.
- Use strong verbs + outcomes.
- Prioritize: C + C++ + Go + Linux + self-hosting + performance + tooling.
- Do NOT include "Moon Wars".
- Do NOT say "end-to-end" or "ongoing" or "delivered" as date labels.
- Be honest about Audioma being a mockup/MVP class project.
- Include links to public sites where relevant.
- YouTube: https://www.youtube.com/@ben256dev
- itch.io: https://ben256.itch.io
