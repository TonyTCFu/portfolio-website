# Long-term Memory - 傅天君 Tony Fu 个人网站 (Portfolio Website)

This document records architectural decisions, major design iterations, and maintenance notes for the portfolio website.

---

## 1. Architectural Decisions & Key Iterations

* **Glassmorphism & Dual Theme Support**:
  * Adopted a custom glassmorphism design system using CSS variables (`--bg-color`, `--card-bg`, `--glass-border`, `--primary-color`).
  * Default theme is `dark` with glowing cyan/purple orbs, with a clean `light` mode toggle persisted in `localStorage`.
* **Sub-application Integration**:
  * `/dashboard/`: Antigravity Taiwan Stock Quant Model real-time dashboard.
  * `/ark/`: ARK Investment Tracking and research daily notes.
* **Content Organization**:
  * **Hero**: Executive profile (30-year multinational corporate executive ✕ 喜欢折腾新科技的动手派). Tone is relaxed, grounded, conversational, and personal ("管了 30 多年跨国公司，退休后我没闲着，彻底玩起了 AI... 建这个小站，就是想交个朋友，轻松聊聊新科技").
  * **About / Strengths**: Approachable narrative ("退而不休，换个方式玩科技"); conversational tone describing hands-on coding, Taiwan stock quant model, multi-agent bot workflows, cross-border eCommerce, and "Tony's Lab" podcast. Categorized into 3 natural pillars: 常用的 AI 工具箱, 平时在折腾的事, 过去 30 年积累.
  * **Projects / AI Practice Notes**:
    * Added `Dr eggbot / GrokBot 智能协同中枢` as the featured full-width card (`featured-full`) on desktop (swapped position with Taiwan Stock Quant model). Features a high-fidelity animated GIF (`grokbot-demo.gif`) simulating a conversational multi-agent Chief of Staff workspace (scheduling market research, coordinating podcast bots, and syncing Antigravity quant loops). Fictionalized dialogue protects personal privacy. Bottom badges updated to authentic `GrokBot` App icon (black squircle with 3D white dome character and diagonal capsule eyes), `Codex`, and `Antigravity`.
    * Added Antigravity Taiwan Stock Quant Model, Open Claw Scraper, AI Task Orchestrator, and Obsidian Personal Wiki.
  * **Podcast Section ("Tony的跨界笔记 / Tony's Lab")**:
    * Strictly corrected topic positioning: Does NOT cover corporate management history; focused 100% on global tech news, frontier AI shifts, visionary reports (ARK Big Ideas, Dario Amodei, Cybercab, GPT-6), biopharma breakthroughs, longevity medicine, and cross-border insights.
    * English branding established as `Tony's Lab`.
    * Kept section evergreen by intentionally removing hard-coded episode lists, directing listeners seamlessly to Apple Podcasts, Spotify, 小宇宙, and 喜马拉雅.
  * **Contact & Social**: Email, locations (Shanghai & Taipei), direct feedback form.
* **2026-12-31 Portfolio Refresh (Deployed via origin/main)**:
  * **Hero**: Refreshed cover positioning, bilingual intro, and 4 quick anchor pills (`.hero-highlights`) spanning Podcast, Suno AI Music, Self-Hosted VPS, and Google AI Studio / Flow / Kaggle / Colab; updated `.hero-section` to `min-height: 100vh` with generous padding to prevent clipping/overlap.
  * **About & Toolkit**: Updated narrative, `2026 - Present` timeline item, and toolkit tags with `Google AI Studio`, `Suno AI`, `Flow`, `Kaggle`, `Google Colab`, and `VPS (Virtual Private Server)` (corrected from informal "virtual personal server").
  * **Projects**: Added 2 standard cards (`Self-Hosted VPS Automation Nodes` with `vps-pipeline-demo.svg` and `Google AI Studio & Cloud GPU Visual Pipeline` with `aistudio-visual-demo.svg`) for a balanced 3×2 grid above the full-width GrokBot card.
  * **Podcast (`Tony的跨界笔记 / Tony's Lab`)**: Added milestone metrics (`22` full episodes, `3` minisodes, `4` platforms) while preserving the evergreen policy (no hard-coded episode list).
  * **Music Section (`#music`)**: Added dedicated Suno AI original album release section with custom `music-cover.svg` and 5 platform cards (`QQ音乐`, `Spotify`, `抖音`, `网易云音乐`, `KKBOX`); links currently point to official platform homepages pending verified artist/album deep URLs.
  * **Nav & Light Mode**: Added `#music` nav link (`6` items, `white-space: nowrap`, tightened responsive gap) and `[data-theme="light"]` subtle backgrounds for `.platform-card` and `.podcast-stat-item`.
* **2026-12-31 Copy Refinement & Uniform 4×2 Card Grid**:
  * **Tone & Accuracy**: Rewrote Hero and About copy in a more cultured, composed executive register; corrected phrasing to accurately reflect 30+ years as a senior executive in multinational enterprises (not running an entire corporation).
  * **Evergreen Podcast & Video Podcast**: Removed hardcoded episode counts (`22` / `3 Minisode`) and `.podcast-stats`; upgraded `#podcast` to Audio & Video Podcast with **YouTube** added alongside **Spotify** (5 platforms in a 3+2 grid).
  * **Tools & Music Alignment**: Removed `Claude Code`, `Open Claw` scraper, `Hermes`, and `Suno` mentions; standardized music branding to `AI 作曲` / `Original AI Music`; highlighted `Muse` (deep mastery), `ChatGPT Dots`, and `Gemini` alongside `Codex`, `Antigravity`, and `Grok Bot`.
  * **Uniform 4×2 Projects Grid**: Removed GrokBot `featured-full` span so all 8 project cards share identical 2-column small-card dimensions (`dashboard-demo.gif`, `grokbot-demo.gif`, `agents-muse-dots-demo.svg`, `wiki-demo-v4.gif`, `vps-pipeline-demo.svg`, `aistudio-visual-demo.svg`, `videopodcast-demo.svg`, `ai-music-demo.svg`).
  * **Full Bilingual Parity**: Completed Chinese-English parity across all Hero highlight pills, toolkit skill tags, project tags, Podcast/Music badges, taglines, focus chips, platform subtitles, and search tips.
* **2027-01-01 Single Podcast Hub Link**:
  * Replaced the 5 individual platform cards and search tip inside `#podcast` with a single unified bilingual hub card (`.podcast-hub-card`) linking to `https://tonyfupodcast.cloud.run` (`target="_blank" rel="noopener noreferrer"`). Music section (`#music`) platform links remain unchanged.
* **2027-01-01 Branding, Favicon & Wording Polish**:
  * Removed `.hero-badge` line above the Hero `<h1>`; standardized `外商` → `国际跨国企业` across Hero, About, Timeline, and meta tags; updated document `<title>`, OG, and Twitter link preview title to `Tony Fu | Official Website`; configured `logo-v3.png` as favicon, `apple-touch-icon`, and OG/Twitter share image (`https://futienchun.com/logo-v3.png`).
* **2027-01-01 Wiki Animation Fix & 3×2 Projects Deduplication**:
  * Replaced overflowing `wiki-demo-v4.gif` with 2× supersampled, strictly truncated `wiki-demo-v5.gif` (`800×480`, vector folder triangles, zero overflow/collision).
  * Removed the redundant Podcast and AI Music cards from `#projects`, keeping a balanced 6-card (`3×2`) grid since `#podcast` and `#music` are dedicated full-width sections below.
* **2027-01-01 Music Platform Artist Search Deep Links**:
  * Upgraded all 6 `#music` platform links (QQ音乐, Spotify, 抖音, 网易云音乐, KKBOX, **YouTube Music**) to official pre-filled search URLs for artist **「托你福」** (`%E6%89%98%E4%BD%A0%E7%A6%8F`; NetEase locked to `type=100` artist search), forming a balanced 3×2 desktop grid. Ready to swap in direct artist profile URLs once shared from each app.
  * Added 6 bilingual featured original track pills inside `#music`: `《晚风》`, `《午夜旅店》`, `《末班列车》`, `《在世界中央》`, `《初见》`, and `《有妳在一起》` (`妳` preserved).

---

## 2. Maintenance & Deployment Notes

* Static files are deployed via Git push to `origin/main` (`TonyTCFu/portfolio-website`).
* Cloudflare Pages handles automated continuous deployment.
* Asset caching: Use cache-busting query strings (e.g. `?v=YYYYMMDDHHMMSS`) on CSS and JS references when publishing updates.
* Background dashboard sync (~every 30 min) commits and pushes `index.html` directly; always commit and push paired CSS/asset edits promptly together with `index.html` to avoid partial deployments.
