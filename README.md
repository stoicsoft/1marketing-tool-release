<p align="center">
  <a href="https://1marketingtool.com"><img src="images/banner.png" alt="1MarketingTool: Research, write and publish without renting an SEO suite." width="100%"></a>
</p>

<h1 align="center">1MarketingTool</h1>

<p align="center"><strong>One desktop app to research, write, publish and measure your marketing, on your own machine.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1marketing-tool-release/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1marketing-tool-release?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1marketing-tool-release/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1marketingtool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1marketingtool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1marketing-tool-release/issues">Report an issue</a>
</p>

---

1MarketingTool is a local-first marketing app for founders and small teams who market their own product. It writes channel-ready campaigns, schedules and publishes them, audits your site, tracks your brand in AI answers, and finds people asking for what you sell, all in one window. Instead of paying for a writing tool, a scheduler, an SEO suite and an AI-visibility tracker, you run one app with your own keys and AI.

- **Your data stays on your disk.** Projects, content and logs live in a local database with no account and no StoicSoft server in between. API keys and channel tokens go to the OS keychain.
- **Your own AI, with no markup.** Use your own OpenAI, Anthropic or Gemini key, an AI CLI you already have such as Claude Code or Codex, or a model on your machine through 1LocalAITool, LM Studio or Ollama.
- **Free to start, Pro once.** Free covers one workspace and two projects with every feature; Pro is a one-time license from $29.

## Download

<!-- release:download -->
**Latest: [v1.9.2](https://github.com/stoicsoft/1marketing-tool-release/releases/tag/v1.9.2)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1MarketingTool-1-9-2-mac-arm64.dmg`](https://github.com/stoicsoft/1marketing-tool-release/releases/download/v1.9.2/1MarketingTool-1-9-2-mac-arm64.dmg) | 185 MB |
| macOS, Intel | [`1MarketingTool-1-9-2-mac-x64.dmg`](https://github.com/stoicsoft/1marketing-tool-release/releases/download/v1.9.2/1MarketingTool-1-9-2-mac-x64.dmg) | 200 MB |
| Windows installer | [`1MarketingTool-1-9-2-windows-setup.exe`](https://github.com/stoicsoft/1marketing-tool-release/releases/download/v1.9.2/1MarketingTool-1-9-2-windows-setup.exe) | 165 MB |
| Linux, AppImage | [`1MarketingTool-1-9-2-linux.AppImage`](https://github.com/stoicsoft/1marketing-tool-release/releases/download/v1.9.2/1MarketingTool-1-9-2-linux.AppImage) | 189 MB |
| Linux, Debian and Ubuntu (.deb) | [`1MarketingTool-1-9-2-linux-amd64.deb`](https://github.com/stoicsoft/1marketing-tool-release/releases/download/v1.9.2/1MarketingTool-1-9-2-linux-amd64.deb) | 150 MB |
<!-- /release:download -->

On a Mac, pick the DMG for your chip and move the app into Applications. On Linux, install the `.deb` on Debian or Ubuntu, or make the AppImage executable and run it. The Windows installer is not code-signed yet, so SmartScreen may warn on first run: choose **More info**, then **Run anyway**.

Older versions are on the [Releases](https://github.com/stoicsoft/1marketing-tool-release/releases) page.

<!-- release:notes -->
## What's new in 1.9.2

- **One StoicSoft MCP name, `stoicsoft_1mkt`.** The StoicSoft MCP gateway now ships inside the app, and every agent entry it writes uses that name. The tools and what they do are unchanged.
- **Your existing setup moves over by itself.** Old `onemarketingtool` entries in Claude Code, Codex, Gemini CLI, Cursor and the other supported agents move to the new name on first start, with every file backed up in `~/.stoicsoft/backups`.
- **More agents.** AI Access adds GitHub Copilot CLI, Qwen Code, Amp and Command Code from the signed StoicSoft agent catalog, so new agents appear without an app update.
- **Mistral Vibe and DeepSeek Harness in chat.** Both work as chat agents when installed; DeepSeek Harness also writes content and runs read-only.
- **Clearer messages across StoicSoft apps.** Before it calls another StoicSoft app, 1MarketingTool checks what that app supports and says which one to update if a feature needs a newer version.
- **Fixes.** The Intel Mac app no longer bundles Apple silicon components, and Windows no longer offers an older version as an update.

Recent releases: **1.8.0** added Campaigns (Beta), which plans a season of video episodes and produces them with the other StoicSoft apps, with your approval at five points. **1.6.0** rebuilt Site Audit into a full technical SEO auditor and moved the app to a supported Electron runtime.

[Full release notes](https://github.com/stoicsoft/1marketing-tool-release/releases/tag/v1.9.2)
<!-- /release:notes -->

## Features

| Feature | What it does |
|---|---|
| Content Machine | Turns a brief, a URL or product facts into pieces shaped for each channel (LinkedIn post, X thread, Reddit post, blog article and more) in your brand voice and languages. Regenerate any piece and keep versions. |
| Repurpose and Pipelines | Turns one finished post into native versions for other channels. Pipelines watch a social account, a public URL or a folder on your machine and turn each new item into drafts or scheduled posts. |
| Design Studio and video | Makes feature images, banners and social cards, generates images on your CLI or API key, captures a website's visual style, and renders short videos locally. |
| Content Calendar | Schedules and auto-publishes to 17 networks, including X, LinkedIn, Instagram, Threads, Bluesky, YouTube, WordPress and Ghost, plus a Custom API. Follow-up comments run through a queue. |
| Distribution Performance | Reads each post's results back from the platform's own analytics. Distribution History logs what went where and when. |
| Signalify | Listens for your keywords on Reddit, X, LinkedIn, Hacker News, Stack Overflow, Quora and forums, scores each match 0 to 100 for intent, and drafts a reply you post yourself. |
| Site Audit | Crawls up to 10,000 pages, runs 156 checks, shows what changed since the last crawl, schedules crawls and writes fix briefs for your coding agent. |
| Performance | Puts Google Search Console and GA4 in one dashboard, compared with the previous period, with Bing Webmaster for backlinks and index checks. |
| Keyword research and briefs | Keyword volume, difficulty and intent through your DataForSEO key, keyword clustering, SERP analysis and content briefs. |
| AI Visibility | Tracks whether Google AI Overview, Google AI Mode, ChatGPT, Perplexity, Gemini, Claude and Grok mention and cite your brand, with share of voice against competitors. Mentions finds the questions that already cite you. |
| Indexing and directories | Google Request Index and IndexNow get new pages crawled; Directory Submit works through 367 startup and product directories. |
| Campaigns (Beta) | Plans a season of video episodes and runs each one through 1DesignTool, 1AudioTool, 1VideoTool and Stoic Browser, with your approval at five points. |
| AI Access (MCP) | Connects Claude Code, Codex, Gemini CLI, Cursor and other agents to `stoicsoft_1mkt`. Per-group and per-tool switches decide what an agent may read, write or publish, and publishing can be limited to content a person approved. |
| Encrypted sync (Pro) | Moves a workspace between your own devices over the same Wi-Fi, through a synced folder such as iCloud Drive or Dropbox, or through your own S3-compatible bucket. |

It has no daily rank tracker and no backlink index of its own: positions come from Search Console and on-demand SERP checks, and backlinks come from your DataForSEO key.

## Screenshots

<p align="center"><img src="images/screenshots/01-campaign-results.jpg" alt="Campaign results for a launch week campaign: a LinkedIn post, an X thread, a Reddit post, a blog article, an Instagram post and a Facebook post, each with schedule and post controls" width="100%"></p>
<p align="center"><sub><b>Campaign results.</b> One brief becomes a piece for each channel, and each piece can be regenerated, sent to another channel, scheduled or posted.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-content-calendar.jpg" alt="Content Calendar in month view for November 2026 with scheduled posts on several days and channel and status filters on the left" width="380"><br><sub><b>Content Calendar.</b> Scheduled and published posts by month, week or day, filtered by channel and status.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-signalify-inbox.jpg" alt="Signalify inbox listing scored posts from Reddit, X, Quora, LinkedIn and Hacker News, with one Reddit post open and a drafted reply below it" width="380"><br><sub><b>Signalify.</b> Posts that match your keywords, scored for intent, with a drafted reply you copy and post yourself.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-site-audit.jpg" alt="Site Audit overview for example-shop.com: health score 81, URLs crawled, errors, warnings and notices, top issues, HTTP status, status by depth and crawl coverage" width="380"><br><sub><b>Site Audit.</b> The overview after a crawl: health score, top issues, status codes, depth and coverage.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-site-audit-crawl-changes.jpg" alt="Site Audit, Issues tab: every issue with a trend line and the change, added, new and removed counts since the previous crawl, and a notification that site health dropped" width="380"><br><sub><b>Crawl changes.</b> Each issue shows what changed since the last crawl, and a notification tells you when site health drops.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-search-performance.jpg" alt="Performance, Search performance tab: clicks, impressions, CTR and average position from Google Search Console with a chart and a queries table" width="380"><br><sub><b>Performance.</b> Search Console clicks, impressions, CTR and position, with the queries behind them.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/07-ai-visibility.jpg" alt="AI Visibility tracker for hiking daypacks on the Trends and terms tab: visibility, position, sentiment and share of voice, a trend chart and a search terms table" width="380"><br><sub><b>AI Visibility.</b> How often AI answers mention and cite your brand, over time and per search term.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/08-campaign-episode.jpg" alt="An episode page in Campaigns: the stages Spec, Script, Look, Proof, Film, Versions, Copy, Publish and Results with their status, thumbnails and captured product screens" width="380"><br><sub><b>Campaigns (Beta): an episode.</b> Every stage from script to results with its status and files, while 1VideoTool renders a version.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-campaign-look-cast-voices.jpg" alt="The Look, cast and voices screen in Campaigns: two characters drawn in 1DesignTool, the agents picked for design and directing, and an approval made by an agent over MCP" width="380"><br><sub><b>Campaigns (Beta): look, cast and voices.</b> The characters, the agents that draw and direct them, and the approval that locks them in.</sub></td>
  </tr>
</table>

## Updates

1MarketingTool updates itself with electron-updater. Each release carries `latest-mac.yml`, `latest-windows.yml` and `latest-linux.yml`; the app reads the one for your platform, downloads the new build (the ZIP on macOS, the setup `.exe` on Windows, the AppImage on Linux) and checks its SHA-512 before installing. The `.deb` is not in the update feed, so install new versions of it by hand. Only published releases are served; drafts are not.

## System requirements

- **macOS:** 13 Ventura or later, on Apple silicon or Intel.
- **Windows:** 64-bit (x64).
- **Linux:** x64, as a `.deb` for Debian or Ubuntu or as an AppImage. Keys are stored in the Linux secret service.
- **Internet:** for the APIs and channels you configure, license activation and update checks.

## Pricing

- **Free:** $0, with one workspace, two projects, Search Console project import, and every content, SEO, channel and AI feature inside those limits.
- **Pro:** a one-time license per device, not a subscription: $29 for one device, $59 for three or $89 for five. It removes the workspace and project limits and adds local data import, backup restore, export and encrypted sync between your devices.
- A StoicSoft bundle key also activates Pro.

Details on [1marketingtool.com/pricing](https://1marketingtool.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1marketing-tool-release/issues)
- **Email:** [hello@stoicsoft.com](mailto:hello@stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
