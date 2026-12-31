# TubePress — Free, Self‑Hosted Adult Tube Site CMS

![PHP 8.1+](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![Price](https://img.shields.io/badge/price-%240-2ea44f)
![License](https://img.shields.io/badge/license-source--available-blue)
![Release](https://img.shields.io/github/v/release/tubepresscms/tubepress?label=latest)
![Site languages](https://img.shields.io/badge/site%20languages-30-informational)

**TubePress** is a complete, free CMS for building and running self‑hosted adult tube sites: video management with FFmpeg transcoding, bulk import, member accounts with free channel subscriptions and moderated member uploads, ad zones, SEO tooling, an installable mobile app and a built‑in content catalogue — on a plain PHP + MySQL stack you fully control. No ionCube, no encoded files, no framework, no Node.js build step.

> **Name note:** this project is **not affiliated** with the legacy "TubePress" WordPress/YouTube gallery plugin (tubepress.com, 2006‑era). This TubePress is a standalone, self‑hosted CMS for adult video sites, published at **[tubepress.io](https://tubepress.io)**.

**[Website](https://tubepress.io)** · **[Giga demo](https://giga.tubepress.io)** · **[Simply demo](https://simply.tubepress.io)** · **[Hentai Noir demo](https://hentai.tubepress.io)** · **[Download](https://tubepress.io/download)** · **[Documentation](https://tubepress.io/documentation)** · **[Guides](https://tubepress.io/guides)** · **[Compare](https://tubepress.io/compare)** · **[Changelog](https://tubepress.io/changelog)**

![TubePress demo](assets/screenshot-hero.webp)

## Why TubePress

- **Video pipeline built in** — videos of any size, sent in pieces that go on after a lost connection; FFmpeg installed in one click on a server that has none; transcoding with admin‑defined formats and renditions (keep the original as the top quality, or drop it once converted to save storage), a short preview clip made from each video and played when a visitor hovers it (optional, for the videos you already have too), timeline previews on the progress bar of the player, optional watermark and intro burn‑ins, multi‑server storage.
- **Content catalogue** — over 2.1 million catalogue items (1.5M+ videos, 565k+ photo galleries) available for one‑click, per‑item import, so a new site is never empty.
- **AI assistant (MCP server)** — connect Claude, ChatGPT, Claude Code, Cursor or any app that speaks the Model Context Protocol, and run your site in your own words: import videos, change the look, write texts, find out what needs your attention. Built in and free: you choose what each app may do, it asks before it deletes or buys, and most changes can be undone. See the [guide](https://tubepress.io/documentation/ai-assistant).
- **Live editor, down to the code** — change your site while you look at it: click a part to open its settings, drag the sections of a page into the order you like, or open the HTML and the CSS of any part and edit them beside the result, on one part or on all the ones like it. Visitors see nothing before you save, a mistake in the code never reaches the site, and theme updates keep your changes. It works with every theme. See the [guide](https://tubepress.io/documentation/appearance).
- **Bulk import, upload, tagging & categories** — CSV/JSON feeds with mapping, scheduling and safe re‑runs, a drag‑and‑drop bulk uploader that turns any number of local video files into videos in one go (titles, thumbnails, durations and preview clips filled in automatically), and bulk editing that adds or removes tags, categories, channels and pornstars on a whole selection of videos or albums — or on every result of a search — in one step.
- **Backup sources** — give a video several players: embed codes from other hosts or video files you upload (other parts, versions or mirrors, converted like the main video). Visitors switch between them with one click under the player, without reloading the page, so a video stays watchable when a host removes or blocks it.
- **Ad system built in** — dozens of placement zones across pages and player (VAST‑compatible pre/mid/post‑roll slots and on‑pause banners), managed from the admin.
- **Member accounts** — registration, favorites, watch history and comments: the audience layer, on your own domain.
- **Channel subscriptions** — members follow the channels they like, for free, and get a feed of their new videos with "New" badges; you see subscriber counts per channel. A channel page can list the official links of its creator: site, shops and social networks. Hand a channel to a member and they run it from your site: its videos, picture, description and links.
- **Member uploads** — optional and moderated: members send their own videos through a guided, resumable upload page (large files, phones, flaky connections), or submit a video hosted elsewhere with its embed code, and you approve or reject each one from a review queue, with an email to the member either way. Members edit, hide and delete their own videos; you choose what they may do, for everybody or for one member, and changes to a video already online can wait for your approval.
- **Native CTR ranking** — impressions and clicks measured per video and fed back into listing order; no external recommendation service required.
- **SEO by default** — VideoObject / BreadcrumbList schema, XML sitemaps, hreflang, clean canonical URLs, server‑rendered HTML.
- **Multilingual** — 30 interface languages shipped; per‑entity translation tooling, with optional AI translation of videos, albums, pages, categories, tags, performers and channels.
- **Photo galleries & albums** — first‑class image content type alongside video.
- **Installable mobile app (PWA)** — visitors can add your site to their home screen with your own name, icon and colours; it opens full screen and shows a clean offline page instead of a browser error. No app store involved.
- **Compliance tooling** — optional Age Gate plugin (multiple modes, RTA labeling), per‑video reporting with a moderation queue, editable legal pages, role‑based admin/moderator accounts.
- **Themes & plugins** — three free themes ship with every install: Giga (the default theme), Simply and Hentai Noir; optional premium themes and plugins on the marketplace; theme API and plugin system, with readable PHP throughout.
- **Optional AI add‑ons** — credit‑priced title and description rewriting — at import, or on videos and albums already on your site, one by one or in bulk, with the original text kept — and entity translation, on top of the free core; credits are topped up with cryptocurrency.
- **Self‑hosted, portable, yours** — plain PHP 8.1+ and MySQL/MariaDB on almost any hosting: Apache, nginx or LiteSpeed, at the root of a domain or in a folder, with or without URL rewriting. A web wizard sets it up in minutes, and an update that cannot finish puts the site back as it was.

## Requirements

| Component | Minimum |
|---|---|
| PHP | **8.1+** (8.4 recommended) with pdo_mysql; mbstring, curl, zip, fileinfo and GD are recommended |
| Database | MySQL 5.7.8+ or MariaDB 10.3+ |
| Web server | Apache, nginx or LiteSpeed (URL rewriting recommended, not required) |
| Media | FFmpeg to convert videos: one click in the admin installs it when the server has none |
| HTTPS | Recommended everywhere; required for the installable mobile app |

## Install in five minutes

1. Download the ZIP from [tubepress.io/download](https://tubepress.io/download) and upload it to your server.
2. Create an empty MySQL database and user.
3. Open your domain — the 5‑step web installer starts automatically.
4. Enter database details, create your admin account, pick site name and language.
5. Import content (CSV/JSON or the built‑in catalogue) and go live.

Full walkthrough: [documentation](https://tubepress.io/documentation) · [how to start an adult tube site](https://tubepress.io/guides/how-to-start-an-adult-tube-site).

## Pricing & license

- The **core CMS is free**, for unlimited sites of your own — no trials, no feature gates, no per‑domain fees.
- **The bundled themes are free too** — Giga (the default theme), Simply and Hentai Noir ship with every install. Premium add‑ons — the PicsXXX theme and the Age Gate, CTR Ranking, Backup Pro, White Label, Domain Changer and Anti‑AdBlock plugins — are optional one‑time purchases, and the content catalogue and the AI features are credit‑priced; credits are topped up with cryptocurrency.
- TubePress is **source‑available, not open‑source**: the PHP you deploy is fully readable and auditable, but the software remains proprietary and may not be redistributed or resold. See [LICENSE](LICENSE.md) and the [terms](https://tubepress.io/terms).

## FAQ

**Is it really free?** Yes — the full core, for your own sites, without limits on videos or domains. The bundled themes (Giga, Simply and Hentai Noir) are free as well; premium add‑ons, catalogue imports and AI features are optional and paid with credits.

**Is it open source?** No. The code is readable PHP (no ionCube, nothing encoded), which is why we say *source‑available* — but it is proprietary software, not OSI open source, and this repository is a publishing mirror rather than a development tree.

**Does it come with content?** Optionally: the built‑in catalogue offers videos and galleries for per‑item import. Bring‑your‑own‑content workflows (single or bulk uploads, feeds, sponsors, moderated uploads from your members) are fully supported — see [where to get content](https://tubepress.io/guides/get-content-for-tube-site).

## Contributing & support

This repository is a **read‑only mirror** for releases and documentation pointers. Issues and discussions are disabled, and **pull requests are closed automatically** — see [CONTRIBUTING](CONTRIBUTING.md). For questions or support, use [tubepress.io/contact](https://tubepress.io/contact). Security reports: see [SECURITY](SECURITY.md).

## Legal

TubePress is professional software for the legal adult industry. Operators are responsible for compliance in their jurisdictions (age verification, 18 U.S.C. 2257 record‑keeping, DMCA/NCII takedown duties, and similar). The CMS ships the supporting surfaces — age gating, reporting and moderation queues, editable legal pages — and the [guides](https://tubepress.io/guides) cover the operational side in depth. Intended for lawful use by adults (18+).

---

© TubePress — [tubepress.io](https://tubepress.io)
