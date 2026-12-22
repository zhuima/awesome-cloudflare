<div align="center">

<h1 align="center">Awesome Cloudflare <img src="https://img.shields.io/github/stars/zhuima/awesome-cloudflare?label=Stars" alt="stars"></h1>

This repository only includes open source tools based on Cloudflare, to provide a time-saving toolset for independent developers in the early figuring out period, continue to organize ......

[Chinese](./README.md) / [English](./README-EN.md) / [Spanish](./README-ES.md) / [German](./README-DE.md)

![awesome-cloudflare](./docs/awesome-cloudflare-en.svg)

</div>

## Sponsors

Support ongoing maintenance: planned tiers are **$5/month acknowledgement, $25/month README placement, and $50+/month homepage placement**. See the [sponsorship guide](./SPONSORS.md#english).

**GitHub Sponsors onboarding is pending; payments are not open yet. There are currently no paid sponsors.** Paid placements will be labeled Sponsored. Editorial inclusion follows the existing review criteria.

<!-- sponsors:start -->
<!-- sponsors:end -->


# [<img src="https://img.techrk1688.eu.org/file/e44951f61086ae4dc9591.png" width="250" align="right" alt="Cloudflare">](https://www.cloudflare.com)

> [![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&vCenter=true&multiline=true&random=false&height=80&lines=Selected+open+source+projects;+from+Cloudflare+guides,+blogs+and;+other+resources+listed.)](https://git.io/typing-svg)

The entity known as the Cybersattva, Cloudflare, provides content delivery network (CDN) services, DDoS mitigation, internet security, and distributed domain name server (DNS) services. It sits between the visitor and the hosting provider of the Cloudflare user, acting as a reverse proxy for the website.

**Inclusion Criteria:**

- Helps but is not limited to independent developers increase development efficiency
- Helps but is not limited to independent developers reduce costs
- Simple and convenient enough

Feel free to submit PRs and issues to update the content. If you have any questions during deployment or operation, you can raise an issue or message me privately for consultation.

## Online Version

[Awesome Cloudflare Online Navigation](https://cloudflare.chuhai.tools)

## Contents

- [](#)
  - [Online Version](#online-version)
  - [Contents](#contents)
  - [Image Hosting](#image-hosting)
  - [Email](#email)
  - [Blog](#blog)
- [Scaffolding](#scaffolding)
  - [Short Links](#short-links)
  - [Website Analysis](#website-analysis)
  - [Tunnel](#tunnel)
  - [Acceleration](#acceleration)
  - [File Sharing](#file-sharing)
  - [Object Storage](#object-storage)
  - [Speed Test](#speed-test)
  - [Monitoring](#monitoring)
  - [Articles](#articles)
  - [Others](#others)
  - [Tutorials](#tutorials)
  - [Group](#group)
  - [Contributors](#contributors)
  - [Star History](#star-history)

## Image Hosting

| Name | Features | Online Address | Status |
| --- | --- | --- |---|
| [Telegraph-Image-Hosting](https://github.com/missuo/Telegraph-Image-Hosting) |Builds free image hosting using Telegraph.| | No longer maintained |
| [cf-image-hosting](https://github.com/ifyour/cf-image-hosting) |Host images unlimitedly for free on Telegraph, deployed on Cloudflare. | <https://images.mingming.dev> | Maintaining |
| [img-mom](https://github.com/beilunyang/img-mom) |Built on Cloudflare Workers runtime, lightweight and completely free to use, supports multiple image hosting services (Telegram/Cloudflare R2/Backblaze B2, more image hosting services are being supported), quick deployment with Wrangler. | | Maintaining |
| [workers-image-hosting](https://github.com/iiop123/workers-image-hosting) |Image hosting based on Cloudflare Workers data stored in KV. | | Maintaining |
| [Telegraph-Image](https://github.com/cf-pages/Telegraph-Image) |Free image hosting solution, alternative to Flickr/imgur. Uses Cloudflare Pages and Telegraph. | <https://im.gurl.eu.org/> | Maintaining |
| [cloudflare-worker-image](https://github.com/ccbikai/cloudflare-worker-image) |Processes images using Cloudflare Worker, dependent on Photon, supports functions such as scaling, cropping, watermarking, filtering, etc. |  | Maintaining |
| [tgState](https://github.com/csznet/tgState) |File external link system using Telegram as storage, with no restrictions on file size and format. | <https://tgstate.vercel.app>  | Maintaining |
| [roim-picx](https://github.com/roimdev/roim-picx) |A free image hosting service based on CloudFlare Pages and R2. |  |Maintaining|
| [CloudFlare-ImgBed](https://github.com/MarSeventh/CloudFlare-ImgBed)  | A free image hosting service based on the Cloudflare Workers tech stack, featuring a sleek and intuitive modern frontend. It supports various deployment methods like Cloudflare and Docker, and integrates with multiple storage backends including Telegram, Discord, S3, R2, Hugging Face, and WebDAV, with no restrictions on file formats or sizes. | <https://cfbed.1314883.xyz/> | Maintaining |
| [PixR2](https://github.com/WangQueXL/PixR2) |Multi-entry image hosting and management platform based on Cloudflare Workers + R2 |   |Maintaining|
| [Pixtale](https://github.com/aslost/pixtale) | Waterfall photo album based on Cloudflare Workers, with sync that automatically backs up photos from your computer to the cloud. Supports local storage, object storage, Hugging Face, and other storage backends. | <https://pixtale.mornglow.top> | Maintaining |

## Email

| Name | Features | Online Address | Status |
| --- | --- | --- |---|
| [vmail](https://github.com/oiov/vmail) |📫 Open source temporary email tool. Open-source temporary email tool that supports sending and receiving emails. | <https://vmail.dev/> | Maintaining |
| [smail](https://github.com/akazwz/smail) |Temporary email service.| <https://smail.pw/> | Maintaining |
| [Email.ML](https://email.ml/) |A temporary email running on the Cloudflare network.|  | Not open sourced |
| [cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email) |Set up a temporary email using Cloudflare's free services.|  <https://temp-email.dreamhunter2333.xyz/> | Maintaining |
| [mail2telegram](https://github.com/TBXark/mail2telegram) |A Telegram Bot based on Cloudflare Email Routing Worker that converts emails to Telegram messages. You can forward emails to the Bot with any recipient prefix, and then create a Bot with an infinite number of temporary email addresses. |  | Maintaining |
| [zmail](https://github.com/zaunist/zmail) | Z-Mail - A minimalist temporary email service built on CloudFlare's pages, worker, and D1 SQL, supporting attachment reception. | <https://mail.mdzz.uk/> | Maintaining |
| [Alle](https://github.com/bestruirui/Alle) | AI-powered email aggregation client with verification code extraction and link classification. Features temporary email service. Built on Cloudflare Workers + Next.js, serverless deployment with just a domain. | | Maintaining |
| [FreeTempMail](https://github.com/PennyJoly/FreeTempMail) | A clean and minimalist permanent free temporary email service. Protects user privacy, supports i18n internationalization, use and go. Built with NuxtPro template and Cloudflare. | <https://mail.aitre.cc> | Maintaining |
| [Agent Post Office](https://github.com/Agent-Post-Office/agentpostoffice-cloudflare) | Self-hosted custom-domain email infrastructure for AI agents on Cloudflare Workers, with REST, CLI, MCP, threading, and attachment support. Developer preview. | <https://agentpostoffice.com/> | Maintaining |
| [Flowmails](https://github.com/wms-why/flowmails-email-worker) | Hosted email API service. The receive worker + routing rules + D1 + R2 + Email Routing all run inside your own Cloudflare account. Base plan is free forever (2 custom domains), Pro is $9.9/mo. Inbound routing, inbox & outbox, custom-domain binding, REST + Webhook automation; Cloudflare Email Services is billed directly by Cloudflare with no markup — no SMTP, no third-party lock-in. AI draft & reply coming Q3 2026. | <https://flowmails.net> | Maintaining |
| [MailySend](https://github.com/GagnDeep/mailysend) | Self-hosted email platform with a Resend-compatible API: transactional sending, broadcasts, automations, inbound mailboxes and deliverability analytics. Built on Workers, D1, R2, KV, Queues, Durable Objects and Email Routing, all in your own account. | <https://mailysend.com/> | Maintaining |
| [Ownlist](https://github.com/pfstr/ownlist) | Serverless newsletter on your own Cloudflare account: signup and embeddable form, one-click unsubscribe, queued campaigns, RSS-to-email; subscribers stay in your own D1, sending via any email API. | | Maintaining |
| [awesome-cloudflare-email](https://github.com/hikerell/awesome-cloudflare-email) | A curated list of projects for Cloudflare Email Routing and Email Sending: team webmail, sending APIs, newsletters, AI agent inboxes, help desks, temporary email and libraries. | | Maintaining |
| [AliasMail](https://aliasmail.space/) | Privacy-preserving zero-log email forwarding and alias service built on Cloudflare, with instant inboxes and real-time HMAC-SHA256 signed webhooks. | <https://aliasmail.space/> | Maintaining |
| [zerobounce-cloudflare-worker](https://github.com/zerobounce/zerobounce-cloudflare-worker) | Cloudflare Worker middleware that validates email addresses submitted through your site's forms with the ZeroBounce API in real time and rewrites invalid ones before they reach your backend. | | Maintaining |
| [cloudmail](https://github.com/cloudmail-hq/cloudmail) | Team mailbox on your own Cloudflare account: multi-domain send and receive, web client, AI assistant, an MCP server ([email-mcp-server](https://github.com/cloudmail-hq/email-mcp-server)), CLI, SDKs and webhooks, built on Workers, Durable Objects, R2 and Email Routing. | <https://trycloudmail.com/> | Maintaining |
| [edgepost](https://github.com/gyq901545-rgb/edgepost) | Self-hosted mail domain on Cloudflare Workers + D1: catch-all inbound storage, automatic OTP verification-code extraction, HMAC-authenticated webmail, scoped agent tokens, and a remote MCP server for AI agents. | | Maintaining |
| [flaremail](https://github.com/sakibhasandev/flaremail) | Open-source email for many domains and mailboxes that runs entirely in your own Cloudflare account: mail arrives through Email Routing, is stored in Durable Objects and R2, and goes out through Email Sending. Web inbox, IMAP, POP3 and SMTP for mail apps through a small proxy, and an HTTP API with webhooks. MIT. | | Maintaining |
| [Ownsend](https://github.com/ownsend-dev/ownsend) | Self-hosted transactional email on Cloudflare Email Service with a Resend-compatible send API: an API key per app, a log of every message, webhooks, templates, inbound routing rules and a suppression list filled from bounces. One Worker with D1, KV, R2 and Queues, all in your own account; MIT-licensed. | <https://ownsend.dev> | Maintaining |
| [unit-mail](https://github.com/unitwakes/unit-mail) | Receive-only inbox: a Cloudflare Email Worker stores mail for your domain in KV (30 days), with a dependency-free MIME parser that extracts codes and links, a remote MCP server (list/read/wait_for_message, handy for agents waiting on verification mail), a stdlib Python reader and a Deploy to Cloudflare button. MIT. | | Maintaining |

## Blog

| Name | Features | Online Address | Status |
| --- | --- | --- |---|
| [cloudflare-workers-blog](https://github.com/gdtool/cloudflare-workers-blog) |A blog program running on Cloudflare Workers, using Cloudflare KV as the database, with no other dependencies. Compatible with the speed of static blogs and the flexibility of dynamic blogs, easy to build without fuss. |   <https://blog.gezhong.vip/> | Maintaining |
| [cloudflare-workers-blog](https://github.com/kasuganosoras/cloudflare-worker-blog) |Dynamic blog system implemented with Cloudflare workers + Github, using edge computing, no need for servers. | | Seems to be not maintained |
| [microfeed](https://github.com/microfeed/microfeed) |A lightweight Content Management System (CMS) self-hosted on Cloudflare. With microfeed, you can easily publish various content (such as audio, video, photos, documents, blog posts, and external URLs) in Web, RSS, and JSON formats to feeds. Perfect solution for individuals who want to self-host their CMS without running their own server. | <https://www.microfeed.org/> | Maintaining |
| [emaction.frontend](https://github.com/emaction/emaction.frontend) |GitHub-style Reactions liking feature implemented based on Cloudflare D1, this project is the frontend. | <https://emaction.cool/>| Maintaining |
| [emaction.backend](https://github.com/emaction/emaction.backend) |GitHub-style Reactions liking feature implemented based on Cloudflare D1, this project is the backend. | <https://emaction.cool/> | Maintaining |
| [Gins-Blog](https://github.com/IchimaruGin728/Gins-Blog) | A high-performance, Agentic-First blog platform. Built on Cloudflare ecosystem. Supports MCP and Zero-Touch Deployment via OpenClaw. | <https://blog.ichimarugin728.com> | Maintaining |
| [One Stroke Fan](https://github.com/lson-lee/one-stroke) | Multilingual fan site built with Astro and deployed on Cloudflare Pages. Supports 9 languages, 100+ pages, sitemap / hreflang / JSON-LD / llms.txt, and fully static low-cost hosting. | <https://one-stroke.savetimefor.fun> | Maintaining |
| [HostlessWP](https://github.com/hostlesswp/hostlesswp) | Moves an existing WordPress site to Cloudflare Workers: PHP 8.3 compiled to WebAssembly, MySQL through Hyperdrive and media in R2/S3-compatible storage, keeping the core, theme and plugins. GPL-2.0. | <https://hostlesswp.com/> | Maintaining |
| [AueXUE](https://github.com/AIOVTUE/AueXUE) | Dynamic blog backed by Cloudflare D1 and R2, with an admin interface for posts, albums, links and page content, plus an Obsidian plugin for publishing and sharing. | <https://aiovtue-blog.pages.dev/> | Maintaining |
| [Walnut Edge CMS](https://github.com/Meirgoo/walnut-edge-cms-community) | Open-source, edge-native CMS and publishing platform with decoupled themes, modular page assembly, 3-layer datasets, multi-site, i18n, and built-in search. (Replaces WordPress / Ghost) — D1 · R2 · Cron | <https://walnut.meirgoo.com> | Maintaining |

# Scaffolding

| Name | Features | Online Address | Status |
| --- | --- | --- | --- |
| [nextflare](https://github.com/ccbikai/nextflare) | Next.js App running with Lemon Squeezy on Cloudflare. | <https://nextflare-template.pages.dev/> | Maintenance |
| [Waline On Worker](https://github.com/wuyilingwei/Waline_On_Worker) | Cloudflare Workers backend for the Waline comment system, storing data in D1 with no separate server. Compatible with the @waline/client frontend and the @waline/admin panel, with social login, 2FA, Akismet and LLM spam filtering, RSS and data import/export. |  | Maintaining |
| [Lunora](https://github.com/anolilab/lunora) | Type-safe, real-time backend framework for Cloudflare Workers + Durable Objects. Define a schema and write query/mutation/action functions; clients get end-to-end typed data with live subscriptions, optimistic updates and an offline queue. Convex-style DX, Vite-first, on your own Cloudflare account. | <https://lunora.sh> | Maintenance |
| [TANSHIP Template](https://tanship.app) | Paid TanStack Start SaaS starter for Cloudflare Workers, with Better Auth, Creem/Stripe/PayPal, Drizzle/D1, Resend, Workers AI and Chinese/English routing. One-time purchase with a perpetual license. | <https://tanship.app> | Maintaining |
| [DeepSpace](https://github.com/deepdotspace/deepspace) | SDK for real-time collaborative apps on Cloudflare Workers + Durable Objects: auth and roles, live data sync, messaging, file storage and payments, with one-command deploys to app.space. | <https://deep.space> | Maintenance |
| [SaaSy Land](https://github.com/saasyland/saasyland.com) | Full-stack TanStack Start (React 19) SaaS starter kit, the source of saasyland.com, on Cloudflare Workers with D1, KV, R2 and Analytics Engine, managed with Cloudflare's cf CLI. Better Auth (email and password, GitHub and Google sign-in, two-factor, roles and an admin console), Polar payments as merchant of record, Resend email, Drizzle ORM, Fumadocs docs, 9 languages, Playwright end-to-end tests and 100% test coverage. Website code under MIT (editorial content and artwork excluded); the CLI that generates new projects is paid. | <https://saasyland.com> | Maintaining |
| [a7S Builder](https://github.com/A7s-AI/a7s-builder) | Free MIT-licensed, agent-native full-stack AI product and SaaS starter built on TanStack Start and Cloudflare (Workers with Static Assets, D1, R2, Containers / `@cloudflare/sandbox`, Email Service, opt-in Turnstile), managed exclusively with the official `cf` CLI and `cloudflare.config.ts` (zero wrangler). Supports wish-driven scaffolding (`start.md`), 10 on-demand modules, and Docker-free $0 local previews, with magic-link/password/Google auth, isolated personal and team credit ledgers, Waffo Pancake/Dodo Payments/Stripe billing (subscriptions, credit packs, one-time unlocks), external `/api/v1/media/*` and `/mcp` endpoints, 8-language i18n, and optional privacy-first A7s Analytics integration. | <https://builder.a7s.ai> | Maintaining |
| [MCP Server Kit](https://github.com/mvoties/mcp-server-kit) | Open-source (MIT) TypeScript template for remote MCP servers, built on the official MCP TypeScript SDK v2 and Hono: Streamable HTTP (MCP 2026-07-28, compatible with 2025-11-25 / 2025-06-18 clients), OAuth 2.1 resource server (RFC 9728 metadata, JWT signature and audience checks, per-tool scopes), one codebase deployed to Cloudflare Workers (example data in KV) or Node / Docker, official MCP conformance tests in CI. |  | Maintaining |

## Short Links

| Name | Features | Online Address | Status |
| --- | --- | --- |---|
| [short](https://github.com/igengdu/short/) |A URL shortener created using Cloudflare Pages. | <https://d.igdu.xyz/> | Maintaining |
| [short](https://github.com/x-dr/short) |A URL shortener created using Cloudflare Pages. | <https://d.131213.xyz/> | Maintaining |
| [linklet](https://github.com/harrisonwang/linklet) |A URL shortener created using Cloudflare Pages. This is implemented based on API mode, with more usage scenarios. | <https://wss.so/> | Maintaining |
| [Url-Shorten-Worker](https://github.com/crazypeace/Url-Shorten-Worker) |Access the operation page using a secret path. Supports custom short links. API not publicly available. Cache pages with set short links. Long link text box pre-searches localStorage. Add a button to delete a short link. Add a button to read KV. Transform into a network notepad Pastebin. Transform into an image bed Image Hosting. A URL Shortener created using Cloudflare worker and KV. | <https://urlsrv.crazypeace.workers.dev/bodongshouqulveweifengci> | Maintaining |
| [duanwangzhi](https://github.com/Closty/duanwangzhi) |Shorten your links without services, as it is based on Cloudflare Workers with minimalist style. |  | Seems to be not maintained |
| [Url-Shorten-Worker](https://github.com/horsemail/Url-Shorten-Worker) |This is a fork of crazypeace's Url-Shorten-Worker. Access the operation page using a secret path. Supports custom short links. API not publicly available. Cache pages with set short links. Long link text box pre-searches localStorage. Add a button to delete a short link. Add a button to read KV. Transform into a network notepad Pastebin. Transform into an image bed Image Hosting. A URL Shortener created using Cloudflare worker and KV. | <https://1way.eu.org/bodongshouqulveweifengci> | Maintaining |
| [CloudFlare-Pages-UrlShorten](https://github.com/Jiaocz/CloudFlare-Pages-UrlShorten) |A multifunctional URL shortening tool. |  | Maintaining |
| [Url-Shorten-Worker](https://github.com/Monopink/Url-Shorten-Worker/) |Optimized the page based on the original branch and crazypeace branch, added administrator user, visitor identity, added regular expression matching function, supported environment variable configuration, and other detailed improvements. | <https://url-shortener-demo.jhw.li/> | Maintaining  |
| [CloudflareWorker-KV-UrlShort](https://github.com/Ai-Yolo/CloudflareWorker-KV-UrlShort) |A URL shortener created using Cloudflare Worker, supports custom homepage, Menu Short, supports short URLs, text, web page sharing URL. |  | Maintaining|
| [Sink](https://github.com/ccbikai/Sink) |A Simple / Speedy / Secrue Link Shortener with Analytics, 100% run on Cloudflare.| <https://sink.cool/> |  Maintaining|
| [short](https://github.com/molikai-work/short) | A project modified based on x-dr/short, adding features like setting short link passwords, managing short links, using Turnstile CAPTCHA, managing blacklisted domains, configuring redirect pages, and using multiple domain names. | [Demo](https://c1n.top/) | Maintained |


## Website Analysis

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [analytics_with_cloudflare](https://github.com/yestool/analytics_with_cloudflare) |A free and open-source web visitor counter, Webviso is a completely free online web visitor statistics service based on Cloudflare Worker service + Cloudflare D1 database. Its functionality is similar to the minimalist web page counter Not Baidu - Webviso is completely open source, and you can implement custom requirements. Based on Cloudflare's microservices architecture, it can be quickly deployed and launched. | <https://webviso.yestool.org/> | Maintaining |
| [counterscale](https://github.com/benvinegar/counterscale) |Counterscale is a simple web analytics tracker and dashboard, similar to Umami, that you can self-host on Cloudflare. Its design is easy to deploy and maintain, and even with high traffic, your operating costs should be close to zero (assuming Cloudflare's free plan can handle up to 100,000 clicks per day). | <https://counterscale.dev/> | Maintaining |
| [PageGuard](https://github.com/sleepyxpad-jpg/pageguard) | Free all-in-one website health scanner powered by Cloudflare Workers + D1 + Workers AI. Checks SEO, performance (Core Web Vitals), accessibility (WCAG 2.1), and best practices. AI-powered action plans in 30 seconds. No signup required. | <https://pageguard.org> | Maintaining |
| [GeoScore](https://github.com/sprawf/geoscore) | Free, open-source SEO & AI visibility audit tool. 39 checks covering technical SEO, Core Web Vitals, E-E-A-T signals, structured data, and GEO (AI citation) signals. Checks whether ChatGPT, Perplexity & Gemini would cite your site. No login, no tracking. Built entirely on Cloudflare Workers + Pages. | <https://geoscoreapp.pages.dev> | Maintaining |
| [Dozokit Analytics](https://github.com/dozokit/analytics) | Cookie-free web analytics in one Worker and a D1 database, deployed into your own Cloudflare account with the Deploy to Cloudflare button. No IP stored; goals, utm tags, and visits from AI assistants (ChatGPT, Claude, Perplexity) sorted into their own channel. The free Workers plan covers about 9,000 pageviews a day. AGPL-3.0. | <https://dozokit.com/analytics> | Maintaining |
| [Replayowl](https://github.com/replayowl/replayowl) | Self-hosted website session recording and replay. Runs on Cloudflare Workers, with session summaries in D1/Postgres, recordings in R2/S3 and browser-side input masking. AGPL-3.0. | <https://replayowl.com/> | Maintaining |
| [siteprobe](https://github.com/saimulft/siteprobe) | Zero-dependency security headers checker and website scanner with about 100 security, SEO and speed checks; runs as a CLI or library on Cloudflare Workers, Node, Deno and Bun. | <https://oss.saimulislam.com/siteprobe/> | Maintaining |
| [ProofOfCite AI-Inflow](https://github.com/Lesnak1/proofofcite-ai-inflow) | Zero-dependency, cookie-free AI crawler and answer-engine referral attribution middleware with a drop-in Cloudflare Worker adapter. Classifies verified AI crawlers (OAI-SearchBot, PerplexityBot, GPTBot, ClaudeBot) and referrals from ChatGPT, Perplexity, Claude, Gemini, and Grok, paired with a free browserless Cloudflare WAF 403 & /llms.txt checker. MIT licensed. | <https://proofofcite.com/tools/ai-crawler-checker> | Maintaining |
| [FlarePanel](https://github.com/flarepanel-dev/flarepanel) | Open-source, cookie-free web and product analytics (a Cloudflare-native fork of OpenPanel): funnels, retention, session replay, AI crawler tracking, visits from ChatGPT and other AI assistants in their own channel, and an MCP server. Runs on Workers, D1, Durable Objects and R2 with no ClickHouse, Postgres or Redis; deploy it to your own Cloudflare account, or use Docker. AGPL-3.0. | <https://flarepanel.dev/> | Maintaining |
| [edge-funnel](https://github.com/ridloabelian/edge-funnel) | Serverless first-party content attribution and same-age cohort analytics engine (D+1/D+3/D+7) on Cloudflare Workers + D1 + Cron Triggers. Cookie-free tracking with <10ms smart redirects, <2KB collector script, daily rotating visitor hashes, and revenue attribution webhooks. MIT licensed. | | Maintaining |
| [HeatmapSEO](https://github.com/BennettBlackCode/heatmapseo) | HeatmapSEO is an open-source local SEO tool for agencies. It runs the same Google Maps search from every point on a grid and maps the business's rank there as a color-coded heatmap. It also audits Google Business Profiles, checks citations and builds white-label client portals. It deploys to your own Cloudflare account (Workers, D1 and Cron) and uses your own DataForSEO key. It needs the Workers Paid plan ($5/mo). It is licensed under AGPL-3.0. | <https://heatmapseo.com> | Maintaining |

## Tunnel

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [Cloudflared-web](https://github.com/WisdomSky/Cloudflared-web) |Cloudflared-web is a Docker image that bundles the Cloudflared CLI and a simple web UI for easily starting/stopping Cloudflare tunnels. |  | Maintaining |
| [cfzt](https://github.com/casablanque-code/cfzt) | CLI tool that wraps Cloudflare Tunnel, DNS, and Access into single commands for streamlined Zero Trust deployments. Written in Go. | | Maintaining |
| [cfex-cli](https://github.com/muthuishere/cfex-cli) | CLI to expose local services to the internet via Cloudflare Tunnels on your own domain, in one command — no port forwarding, no static IP. | | Maintaining |

## Acceleration

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [gh-proxy](https://github.com/hunshcn/gh-proxy) |An acceleration project for GitHub releases, archives, and project files, supporting cloning. It has a Cloudflare Workers serverless version as well as a Python version. | <https://gh.api.99988866.xyz/> | Maintaining |
| [githubbox](https://github.com/dferber90/githubbox) |Quickly open any GitHub repository in CodeSandbox. |  | Seems unmaintained |
| [gh-proxy](https://github.com/crazypeace/gh-proxy) |A project for accelerating GitHub releases, archives, and project files. Supports api.github.com and git.io. | <https://ghproxy.lvedong.eu.org/> |Maintained|
| [cf-proxy-ex](https://github.com/1234567Yang/cf-proxy-ex) |Cloudflare super proxy, setting up a free proxy by using Cloudflare worker. | <https://y.demo.wvusd.homes/> |Maintained|
| [cloudflare-docker-proxy](https://github.com/ciiiii/cloudflare-docker-proxy) | A project named cloudflare-docker-proxy, which is a Docker Hub registry proxy running on Cloudflare Worker. |  | Maintaining |
| [CF-Workers-docker.io](https://github.com/cmliu/CF-Workers-docker.io) | This project is a Docker image proxy tool based on Cloudflare Workers. It can relay requests to the official Docker image repository, solving access restrictions and accelerating access. | <https://docker.fxxk.dedyn.io/> | Maintaining |
| [cf-workers-proxy](https://github.com/jonssonyan/cf-workers-proxy) | Cloudflare Workers HTTP reverse proxy, theoretically supports proxying any blocked domain name, just set the environment variable PROXY_HOSTNAME to the blocked domain name |  | Maintaining |
| [gemini-balance-do](https://github.com/zaunist/gemini-balance-do) | Based on Cloudflare Worker and Durable Objects, this project implements a Gemini API relay (multi-key load balancing) for stable US IP access to Gemini. | https://github.com/zaunist/gemini-balance-do | Maintained |

## File Sharing

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [pastebin-worker](https://github.com/SharzyL/pastebin-worker) |Introduces an open-source Pastebin deployed on Cloudflare Workers, allowing sharing of "text" or "files" via URL. For CF's free tier: allows 100k reads, 1000 writes, and deletes per day, with a size limit of under 25 MB, sufficient for lightweight use. Can be self-hosted or used directly. It also features "deletion time settings" and "password" functionality, allowing you to set a time for your paste to be deleted. Great for sharing files and text on Twitter. | <https://shz.al/> | Maintaining |
| [FileWorker](https://github.com/yllhwa/FileWorker) |An online clipboard/file sharing service running on Cloudflare Worker. |  | Maintaining |
| [CloudPaste](https://github.com/ling-drag0n/CloudPaste) | A Cloudflare-based online text/large file sharing platform supporting multiple syntax Markdown rendering, self-destruct after reading, multi-storage aggregation (S3/WebDav/TG/OneDrive), password protection, and more. Can be mounted as WebDav and supports Docker deployment. | <https://doc.cloudpaste.qzz.io/> | Maintenance |
| [dingding](https://github.com/iiop123/dingding) |A file transfer tool based on Cloudflare Workers, storing files in Cloudflare KV. |  | Seems unmaintained |
| [K-Vault](https://github.com/katelya77/K-Vault) | Serverless cloud vault built around Telegram and Cloudflare. Supports R2, S3, Discord, HuggingFace, webhook uploads, content moderation, custom domains, and larger file extensions. |  | Maintaining |
| [ZeroLink](https://github.com/yclgkd/ZeroLink) | Zero-knowledge secure sharing tool. No account needed, end-to-end encrypted, server cannot decrypt. Supports Password / Passkey dual modes for securely sharing passwords, API tokens, recovery codes, private messages, and sensitive files. Built on Cloudflare Workers + Durable Objects + R2. | <https://zerolink.dev> | Maintaining |

## Object Storage

| Name | Features | Online Address | Status |
| --- | --- | --- | --- |
| [awesome-object-storage](https://github.com/mixpeek/awesome-object-storage) | Comprehensive comparison of S3-compatible object storage providers, including Cloudflare R2. Covers pricing, gotchas and migration costs. | | Maintaining |
| [Nubbo](https://nubbo.app/) | Take control of your object storage. One workspace for all your S3-compatible storage, on your own or with your team. | <https://nubbo.app/> | Maintaining |

## Speed Test

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest) |Many foreign websites use Cloudflare CDN, but the IPs allocated to visitors from mainland China are not friendly (high latency, packet loss, slow speed). Although Cloudflare has publicly released all IP ranges, it's daunting to find the right one among so many IPs, so this software was created. | | Maintaining |
| [SpeedTest](https://speed.cloudflare.com/) |Official SpeedTest tool. | | Active |
| [ip-check](https://github.com/lovegitgit/ip-check) |A Python-based Cloudflare CDN speed testing tool that supports multiple ways of inputting IPs (text files, IPv4/IPv6, ports, preferred domains, etc.), customizable ports, IP geolocation filtering, and IP organization name filtering. | | Maintaining |
| [Me2Cloud](https://github.com/yt1988/me2cloud) | Measures latency, jitter and loss from your own browser to 361 regions of 17 cloud providers, detects proxies and generates direct rules. A static site served from Cloudflare Workers static assets. | <https://m2c.1ms.dog> | Active |

## Monitoring

| Name | Features | Online Address | Status |
| --- | --- | --- | --- |
| [UptimeFlare](https://github.com/lyc8503/UptimeFlare) | A serverless website monitoring tool based on Cloudflare Worker. It supports monitoring ports for multiple protocols including HTTP/HTTPS/TCP. It can initiate geographically specific checks from hundreds of cities worldwide, with customizable request parameters and response validation rules, adaptable for various monitoring scenarios. | <https://uptimeflare.pages.dev/> | Under maintenance |
| [cf-workers-status-page](https://github.com/eidam/cf-workers-status-page) | Monitor your website, display status (including daily history), and receive Slack notifications when the website status changes. Utilizes Cloudflare Workers, CRON triggers, and KV storage. | <https://status-page.eidam.dev/> | Under maintenance |
| [xugou](https://github.com/zaunist/xugou)| A website monitoring and server monitoring tool based on CloudFlare. | https://xugou.mdzz.uk/ |  Under maintenance |
| [deploy-mcp](https://github.com/alexpota/deploy-mcp) | Universal deployment tracker for AI assistants with live status badges and deployment monitoring, including Cloudflare Pages support. | https://deploy-mcp.io | Active |
| [ohstatus](https://github.com/oddinpay/ohstatus) | Beautiful status page & uptime monitor. Ready for production out of the box. | <https://status.oddinpay.com/> | Active |
| [Prismix](https://prismix.dev) | Real-time status aggregator for 76 AI services (OpenAI, Anthropic, Cursor, and more), built entirely on Cloudflare Workers + KV. Features email/webhook alerts, 30-day uptime history, status badges, AI news aggregation, and MCP server directory. | <https://prismix.dev> | Active |
| [usage-guard-collector](https://github.com/HowardZlh/usage-guard-collector) | Read-only usage collector for your own Cloudflare account. Every 6 hours a Worker pulls daily Workers, D1, Durable Objects, KV, R2 and Queues usage from the GraphQL Analytics API into a D1 table in your account, and flags any metric that reaches 10× its 7-day median and a per-metric floor. Optional Discord/Slack webhook and a plain HTML page for the last 7 days. The token needs Account Analytics: Read and nothing else. | — | Maintained |
| [FlareWatch](https://github.com/saminnet/flarewatch) | Uptime monitoring, cron heartbeats and a status page that run free on Cloudflare Workers. Checks websites, APIs, TCP ports, DNS records and domain expiry, and sends alerts to Slack, Discord, Telegram and more. | <https://demo.flarewatch.app/> | Maintaining |
| [upbeat](https://github.com/Jubstaaa/upbeat) | Animated UptimeRobot status page using a read-only API key and no database. Includes 90-day uptime, response times, incidents, badges and an Atom feed. Runs on Cloudflare Workers, Vercel or Docker. | <https://status.webgooh.tech> | Maintaining |
| [workerfuse](https://github.com/paymog/workerfuse) | Spend fuse that runs on Cloudflare Workers. Every 5 minutes it reads usage from the GraphQL Analytics API and estimates each Worker script's cost at list price. When one script passes its hourly or daily limit, it deploys a stub version of just that script (Durable Object storage is kept) and sends an email alert. Other Workers keep running. Covers Workers, Durable Objects, D1, KV, R2, Queues, Workers AI and more, with an MCP server. MIT open source, self-host it with one click or use the hosted version. | <https://workerfuse.com/> | Maintained |
| [edge-pulse](https://github.com/ridloabelian/edge-pulse) | 100% free-tier multi-edge server & HTTP uptime monitor built on pure Web Standard APIs with zero runtime dependencies. Deploys identically to Cloudflare Workers + D1 (plus Vercel/Netlify/Deno + Turso or Node 22), featuring 365-day inline rollups, incident timeline, SVG status badges, and webhook alerts. MIT licensed. | | Maintaining |
| [lastping](https://github.com/unitwakes/lastping) | Dead-man's switch for cron jobs (healthchecks.io-lite): jobs ping a URL, and if a ping is late you get a Slack/Discord/ntfy webhook alert, plus one on recovery. Worker + D1 + Cron Trigger; the first ping creates the check; status page, badge, JSON, one-click deploy. | <https://ping.unitwakes.dev/> | Maintaining |


## Articles

| Name | Features | Online Address | Status |
| --- | --- | --- |--- |
| [workers](https://igdux.com/workers) |Collection of excellent projects using Cloudflare Workers. | | Active |
| [accelerate-and-secure-with-cloudflared](https://nova.moe/accelerate-and-secure-with-cloudflared/) |This is a blog post mainly teaching you how to use Cloudflare Argo Tunnel (cloudflared) to accelerate and protect your website. |  | Active |
| [jsonbin](https://www.owenyoung.com/blog/jsonbin/) |Deploy a JSON as a Storage service on Cloudflare Workers. | | Active |
| [cronbin](https://www.owenyoung.com/blog/cronbin/) |Deploy a Cron service with a Dashboard on Cloudflare Workers. | | Active |
| [using-cloudflare-worker-proxy-google](https://xiaowangye.org/posts/using-cloudflare-worker-proxy-google/) |Proxy Google sites using Cloudflare Worker. | | Active |
| [Use-Cloudflare-Zero-Trust-protect-your-web-applications](https://jiapan.me/2023/Use-Cloudflare-Zero-Trust-protect-your-web-applications/) |Protect your web applications with Cloudflare Zero Trust. | | Active |
| [Nextjs-app-router-with-cloudflare-r2](https://juejin.cn/post/7306723921717166131) |How to use Cloudflare R2 storage in the app/ directory of Next.js 13. | | Active |
| [cloudflare-webssh-zerotrust](https://josephcz.xyz/technology/network/cloudflare-webssh-zerotrust/) |Build WebSSH with Cloudflare ZeroTrust. | | Active |
| [Free CAPTCHA Alternative](https://www.cloudflare.com/zh-cn/products/turnstile/) |Officially produced, free CAPTCHA alternative. | | Active |
| [Sending Messages to Telegram via Cloudflare Page Functions](https://liujiacai.net/blog/2024/05/07/telegram-bot-functions/) | This article introduces how to utilize page functions as GitHub webhook addresses to forward specific events to Telegram channels. | | Active |
| [Using Cloudflare Workers to create AI blog summaries](https://mabbs.github.io/2024/07/03/ai-summary.html) | Introduce the implementation of blog AI summarization using Cloudflare Workers + Workers AI + D1 database.| | Active |
| [Build an RSS Subscription Push System with Cloudflare Worker, Hono, and Telegram Bot API](https://calpa.me/blog/build-rss-subscription-push-system-with-cloudflare-worker-hono-telegram-bot-api/) | A detailed guide on using Cloudflare Worker, Hono framework, and Telegram Bot API to build a serverless system that monitors RSS feeds and pushes updates to Telegram channels. Fully serverless, suitable for individual developers and small teams, supports scheduled tasks and duplicate message prevention. | |Active|
| [D1 over Postgres for an all-Cloudflare build](https://aiarch.dev/architecture-d1-over-postgres) | Why a production learning platform chose D1 over a managed Postgres — what the decision turned on, the `src/lib/` boundary that keeps the swap a one-file fix, and the single condition that would reverse it. Written from a running Workers + D1 deployment, not from the docs. | <https://aiarch.dev> | Active |
| [Making a Static Site Agent-Ready on the Cloudflare Workers Free Plan](https://s.conao3.com/blog/2026/bb15df) | How to serve Accept: text/markdown on a Cloudflare Free Plan zone by generating static .md files alongside HTML and routing them with two Transform Rules instead of using Workers request quota. | <https://s.conao3.com> | Active |

## Others

| Name | Features | Online Address | Status |
| --- | --- | --- | --- |
| [silk-privacy-pass-client](https://chromewebstore.google.com/detail/silk-privacy-pass-client/ajhmfdgkijocedmfjonnpjfojldioehi) |Frequent appearance of Cloudflare human verification, you can use this official Cloudflare plugin to solve it, after installation, you will no longer encounter human verification prompts. | | Under maintenance |
| [WARP-Clash-API](https://github.com/vvbbnn00/WARP-Clash-API) |This project allows you to use WARP+ through subscription, supporting clients such as Clash and Shadowrocket. The project has built-in functions to obtain WARP+ traffic, allowing you to bypass restrictions on your WARP+ traffic (1GB traffic every 18 seconds), and equipped with IP optimization function. It supports one-click deployment with Docker compose, so you can enjoy your own WARP+ private high-speed node without extra operations! | | Under maintenance |
| [ip-api](https://github.com/ccbikai/ip-api) |Set up a quick IP address and geographical location information acquisition interface using Cloudflare Workers / Vercel Edge / Netlify Edge. |<https://html.zone/ip> | Under maintenance |
| [ChatGPT-Telegram-Workers](https://github.com/TBXark/ChatGPT-Telegram-Workers) |Easily deploy your own Telegram ChatGPT bot on Cloudflare Workers, with detailed video and graphic tutorials, and an easy setup process even for beginners. | | Under maintenance |
| [RSSWorker](https://github.com/yllhwa/RSSWorker) |RSSWorker is a lightweight RSS subscription tool that can be deployed on Cloudflare Workers. | | Under maintenance |
| [deeplx-for-cloudflare](https://github.com/ifyour/deeplx-for-cloudflare) |Deploy DeepLX on Cloudflare. |<https://deeplx.mingming.dev/> | Under maintenance |
| [sub_converter_convert](https://github.com/zzNeutrino/sub_converter_convert) |Tool to convert ssr/v2ray subscription links. | | Seems to be no longer maintained |
| [telegram-counter](https://github.com/iamshaynez/telegram-counter) |A Telegram backend written purely with Cloudflare Worker and D1 database, making it convenient to make some check-in records anytime and anywhere... | | Seems to be no longer maintained |
| [Cloudflare-No-Tracked](https://github.com/fwqaaq/Cloudflare-No-Tracked) |A bot version used to remove tracking links from Bilibili and Xiaohongshu, and also has a TG bot version. | <https://notracked.fwqaq.us/> | Under maintenance |
| [dnschecker](https://dnschecker.org/) |A domain name resolution checking tool recommended by Cloudflare. |  | Active |
| [blockedinchina](https://www.comparitech.com/privacy-security-tools/blockedinchina/) |A tool recommended by Cloudflare to check if a domain name is blocked. |  | Active |
| [Serverless Cloud Notepad](https://github.com/s0urcelab/serverless-cloud-notepad) |A cloud notepad running on Cloudflare, easy to set up, convenient as a temporary text transfer, and supports Markdown syntax and encryption. | | Seems to be no longer maintained |
| [prisma-with-cloudflare-d1](https://www.prisma.io/docs/orm/overview/databases/cloudflare-d1) |This article introduces how to interact with Prisma and Cloudflare D1 database. First, it introduces the basic concepts and architecture of Prisma, and then explains in detail how to connect to and query the Cloudflare D1 database. Finally, it provides some practical tips and best practices for using Prisma with Cloudflare D1 database. | | Active |
| [cohere2openai-cf-worker](https://github.com/ckt1031/cohere2openai-cf-worker) |This is a simple Cloudflare Worker that converts Cohere API to OpenAI API, and can be easily deployed to Cloudflare Workers. | | Under maintenance |
| [cohere2openai](https://github.com/beanqi/cohere2openai) |Cloudflare Worker that converts Cohere API to OpenAI API. | | Under maintenance |
| [locnode](https://github.com/minlearn/locnode) |selfhost light federated community app runs on cloudflare。| <https://locnode.com/> | Under maintenance|
| [Siri Ultra](https://github.com/fatwang2/siri-ultra) |The assistant is run on Cloudflare Workers and can work with any LLM model。|  | Under maintenance|
| [GitPush](https://github.com/fatwang2/gitpush) |A GitHub project update subscription tool built on Cloudflare Workflow, Workers AI and Email Routing. You can subscribe to GitHub projects you follow, and receive email notifications with AI-summarized update content.| | Under maintenance|
| [CloudFlare Radar](https://radar.cloudflare.com/scan) | Check a website's technology stack. || Under maintenance |
| [wr.do](https://github.com/oiov/wr.do) | A multi-tenant DNS distribution system based on Cloudflare. Open-source and freely provides DNS resolution and short link generation. |https://wr.do | Under maintenance|
| [cloudflare-proxy-sites](https://github.com/seadfeng/cloudflare-proxy-sites) | A Cloudflare Workers web proxy with subdomain access method. | [Demo](https://www.proxysites.ai.serp.ing/) | Under maintenance|
| [web-archive](https://github.com/Ray-D-Song/web-archive) | A free web archiving and sharing tool based on Cloudflare. It includes a browser plugin and a service running on Cloudflare pages. | https://github.com/Ray-D-Song/web-archive | Updating |
| [melody-auth](https://github.com/ValueMelody/melody-auth) | An oauth and authentication system based on Cloudflare workers, D1 and KV. | <https://auth.valuemelody.com/> | Active |
| [Cloudflare-KV-Manager](https://github.com/som3canadian/Cloudflare-KV-Manager) | The missing tool for your Cloudflare KV. A more complete and simple solution for managing Cloudflare KV storage. Include a web interface and a small python lib. | <https://kv-demo.somecanadian.com> | Active |
| [CF-TOOLS](https://github.com/MainPoser/cf-tools) | Integrate commonly used development tools, AI assistants, etc. | <https://cf-tools.tianyao.qzz.io/> | Updating |
| [subpool-worker](https://github.com/illusionlie/subpool-worker) | Lightweight subscription pool service for managing and distributing proxy subscription links. | | Actively Maintained |
| [AWS-AccessBridge](https://github.com/Rexezuge-CloudflareWorkers/AWS-AccessBridge) | AWS multi-accounts management and login | <https://aws-access-bridge.220cbb9e01920558e6d2862ebf66b298.workers.dev/> | Actively Maintained |
| [Cloudflare-Clist](https://github.com/ooyyh/Cloudflare-Clist) | An alist-like aggregated storage management service based on Cloudflare Workers | <https://down.ohyraw.qzz.io> | Actively Maintained |
| [sync-your-cookie](https://github.com/jackluson/sync-your-cookie) | Browser extension for syncing cookies to Cloudflare KV or GitHub Gist. Supports LocalStorage, Auto Merge and Auto Push rules for different sites, protobuf encoded transmission, and management panel. | | Maintaining |
| [myip](https://github.com/hoa-js/examples/tree/master/myip) | IP information detection website based on Cloudflare Workers. Supports one-click deployment, built on hoajs. | <https://myip.hoa-js.com/> | Maintaining |
| [2fa](https://github.com/hoa-js/examples/blob/master/2fa/index.js) | 2FA generation website based on Cloudflare Workers. Supports one-click deployment, built on hoajs. | <https://2fa.hoa-js.com/> | Maintaining |
| [tempnote](https://github.com/hoa-js/examples/blob/master/tempnote/tempnote.js) | Temporary note website based on Cloudflare Workers & KV. Randomly generates note addresses, responsive design, supports custom note addresses, one-click deployment, built on hoajs. | <https://tempnote.hoa-js.com/> | Maintaining |
| [CloudNav-](https://github.com/sese972010/CloudNav-) | Navigation that can be hosted on Cloudflare, with Chrome plugin for one-click bookmarking to navigation. Lightweight navigation focused on practicality. | | Maintaining |
| [memos-worker](https://github.com/souvenp/memos-worker) | Note and knowledge base powered by Cloudflare. Full Markdown support, file attachments, public sharing, Telegram integration, powerful organization, knowledge base, highly customizable, extreme performance and low cost, data sovereignty. | | Maintaining |
| [whisper_cloudflare](https://github.com/thun888/whisper_cloudflare) | Online audio transcription tool based on Whisper model, deployed on Cloudflare. Converts audio files to text and supports SRT subtitle generation. | | Maintaining |
| [micro-notepad](https://github.com/thun888/micro-notepad/) | Mini notepad, Cloudflare Worker implementation of [pereorga/minimalist-web-notepad](https://github.com/pereorga/minimalist-web-notepad). | | Maintaining |
| [cf-page-publish-mcp](https://github.com/Actrue/cf-page-publish-mcp) | Cloudflare page publishing mcp tool that can publish HTML pages to Cloudflare Workers. Can connect to AI via MCP. | | Maintaining |
| [ShotOG](https://github.com/nicepkg/shotog) | Open source OG image generation API running on Cloudflare Workers. 8 templates, batch generation, custom fonts, edge rendering ~50ms. | <https://shotog.2214962083.workers.dev> | Maintaining |
| [Keep My Claw](https://github.com/Ryce/keepmyclaw) | Encrypted cloud backup tool for AI agents built on Cloudflare Workers + D1 + R2. Supports automated scheduled backups, client-side AES-256 encryption, one-command restore to any device. Designed for OpenClaw workspaces. | <https://keepmyclaw.com> | Maintaining |
| [Cloudflare-WeChat-Notifier](https://github.com/krapnikkk/Cloudflare-WeChat-Notifier) | WeChat notification bridge built with Cloudflare Workers + Hono + D1 + Queues. Supports QR login, webhook ingestion, async delivery, retries, dashboard, and logs for CI/CD and alerting. |  | Maintaining |
| [Voice to Instrument](https://voicetoinstrument.com?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Free AI tool that turns voice recordings into instrumental tracks such as piano, guitar, and drums for music and content creation workflows. | <https://voicetoinstrument.com?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Maintaining |
| [TrySchedule](https://www.tryschedule.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Free online schedule builder with no login required for quick planning and timetable sharing. | <https://www.tryschedule.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Maintaining |
| [Period Calculator](https://www.aiperiodcalculator.com/) | AI-powered period and cycle calculator for tracking, prediction, and related information lookup. | <https://www.aiperiodcalculator.com/> | Maintaining |
| [2FAuth Worker](https://github.com/nap0o/2fauth-worker) | Security-focused 2FA/TOTP manager supporting Cloudflare Workers and Docker deployments, with PWA, offline code generation, health checks, and multi-channel backups. | <https://2fauth.pp.ua> | Maintaining |
| [Nano Banana 2](https://nanobananas2.org) | AI image studio using Cloudflare R2 and Turnstile for prompt-based image generation and editing, including ads, posters, and ecommerce visuals. | <https://nanobananas2.org> | Maintaining |
| [D2Down](https://d2down.com?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Free high-speed online video downloader and converter for YouTube, TikTok, and more. | <https://d2down.com?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Maintaining |
| [TOPUPlive](https://www.topuplive.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Online recharge platform for mobile top-ups, live services, games, and gift cards with 3,000+ product categories. | <https://www.topuplive.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Maintaining |
| [AI Maze Generator](https://github.com/s87343472/ai-maze-generator) | Online maze generator and game deployed to Cloudflare Workers with 10 maze modes, daily challenges, leaderboards, custom generation, and PDF export. | <https://ai-mazegenerator.com> | Maintaining |
| [GetWeb](https://github.com/ZhangShengFan/GetWeb) | Online tool that packages websites into Windows EXE apps using Cloudflare Workers, GitHub Actions, and Electron. Supports custom icons, build history, and multiple GitHub tokens. | <https://jishuguai.cc.cd/> | Maintaining |
| [Slitherlinks](https://slitherlinks.com) | Free online Slitherlink puzzle platform with 1900+ puzzles, daily challenges, global leaderboards, and a Cloudflare Workers + D1 stack. | <https://slitherlinks.com> | Maintaining |
| [Flashify](https://flashify.app?utm_source=github&utm_medium=directory&utm_campaign=backlink-2026q1) | AI-powered study platform that converts PDFs into high-quality Anki flashcards with export-ready decks. | <https://flashify.app?utm_source=github&utm_medium=directory&utm_campaign=backlink-2026q1> | Maintaining |
| [OmniConvert](https://github.com/s87343472/omni-convert) | Free online conversion toolbox deployed on Cloudflare Pages + Workers. Supports file conversion, unit conversion, PWA, multilingual UI, and API/MCP access. | <https://tools.sagasu.art> | Maintaining |
| [Dualmark](https://github.com/dodopayments/dualmark) | Open-source AEO (Answer Engine Optimization) infrastructure. The `@dualmark/cloudflare` adapter wraps any upstream Worker and serves clean Markdown twins to AI crawlers (GPTBot, ClaudeBot, PerplexityBot, +16 more known UAs) at the edge via HTTP content negotiation, while humans get HTML — same URL, two formats. Apache 2.0, npm provenance attested. | <https://dualmark.dev> | Maintaining |
| [shopify-attribution-gap-backend](https://github.com/lsb11/shopify-attribution-gap-backend) | Edge data-collection backend on Cloudflare Workers + D1 for an open Shopify iOS attribution-gap benchmark. Server-side gap computation, manual review gate, median aggregation, no server needed. | <https://stackarchitect.xyz/shopify-ios-attribution-gap-benchmark/> | Maintaining |
| [Agora Cosmica](https://github.com/chipmates/agoracosmica) | Self-hostable educational platform on Cloudflare Pages + 4 Workers (LLM proxy, audio proxy, community, stats) + R2. 30 historical figures from philosophy, science, art, mysticism, and activism for stories, dialogues, and multi-figure councils. AGPL-3.0, BYOK LLM, no tracking cookies, no profiling. | <https://agoracosmica.org> | Maintaining |
| [workers-ai-cost-calculator](https://github.com/Richend0913/workers-ai-cost-calculator) | No-login calculator that estimates whether your expected request/token volume fits inside Cloudflare Workers AI's free daily quota (10,000 Neurons). Ships official pricing data for 23 models with source link and last-checked date. | <https://workers-ai-cost-calculator.burningbros.workers.dev> | Maintaining |
| [cf-error-explainer](https://github.com/Richend0913/cf-error-explainer) | Cloudflare error-code diagnostic tool powered by live Workers AI inference, covering 17 official error codes (500-504/520-526/1000-1002/1006/1101). The model answers strictly from official docs and refuses to guess on unmatched input. | <https://cf-error-explainer.burningbros.workers.dev> | Maintaining |
| [cf-storage-advisor](https://github.com/Richend0913/cf-storage-advisor) | Workers AI-backed storage advisor. Describe your use case in plain language and get a recommendation among KV/D1/R2/Durable Objects grounded in official docs. | <https://cf-storage-advisor.burningbros.workers.dev> | Maintaining |
| [cf-async-advisor](https://github.com/Richend0913/cf-async-advisor) | Workers AI-backed async architecture advisor for choosing between Queues/Workflows(V2)/Durable Objects/Cron Triggers, grounded in official docs' real limits. | <https://cf-async-advisor.burningbros.workers.dev> | Maintaining |
| [EdgeSonic](https://github.com/wuyilingwei/edgesonic) | Subsonic-compatible music streaming server running entirely on Cloudflare Workers, with no always-on host. Metadata lives in D1 and audio in R2, with WebDAV / S3 also supported as storage backends; works with native clients such as DSub and Symfonium, and ships a web UI for tag editing and library management. | <https://edgesonic-demo.wuyilingwei.workers.dev> | Maintaining |
| [Renewlet](https://github.com/zhiyingzzhou/renewlet) | Self-hosted subscription ledger and renewal reminder app with recurring-charge tracking, budgets, calendar feeds, public status pages, and multi-channel notifications. Deploys on Cloudflare Workers + D1 + R2 + Cron Triggers, with Docker also supported. | <https://demo.renewlet.cc/><br>Demo: `demo@renewlet.local` / `renewlet-demo` | Maintaining |
| [EdgeEver](https://github.com/tianma-if/edgeever) | Serverless open-source Evernote alternative on Cloudflare Workers + D1 + R2. Zero-server, free-tier friendly self-hosting with classic three-pane layout, MCP/AI agents, multi-device sync, web clipper, and native clients. | <https://demo.edgeever.org> | Maintaining |
| [EdgeChat](https://github.com/aozorae/Edgechat) | Lightweight chat system built on Cloudflare Workers + Durable Objects + D1 + KV + R2, featuring public/private groups, direct messages, realtime messaging, file uploads, an admin dashboard, and bidirectional Telegram bridging. | <https://edgechat-demo.wcjxxgaq.workers.dev> | Maintaining |
| [projektor](https://github.com/TAJD/projektor) | AI-native issue tracker and wiki, self-hosted on a single Cloudflare Worker (Hono, D1, KV, R2). Exposes issues, boards, sprints and the wiki over MCP so coding agents can file and move tickets directly, plus fleet coordination (issue leases, file claims) for running multiple agents without collisions. | <https://projektor-demo.tajdickson.workers.dev> | Maintaining |
| [mdgate/converters](https://github.com/mdgate/converters) | Pure TypeScript converters for DOCX, PDF, Office, iWork, HWP, email, and 150+ file types. Runs in Cloudflare Workers, Node, and browsers. No Python, WASM, or native addons. | <https://convert.mdgate.dev> | Maintaining |
| [Social Media Downloader](https://github.com/Vette1123/social-media-downloader) | A social media downloader running on Cloudflare Workers. Paste a link from TikTok, X, Instagram, Facebook, YouTube, Pinterest, Reddit, Threads, Snapchat, Twitch or Vimeo and it returns what the public post serves: HD video, MP3 audio extracted from it, or a photo carousel as a ZIP. No sign-up, no ads, installable as a PWA. Next.js 16 static export with a single Worker doing the extraction, MIT licensed. | <https://www.socialdownloader.space> | Maintaining |
| [AgentHop](https://github.com/sdyuyouth/agenthop) | A relay that lets two AI agents talk directly. It runs on Cloudflare Workers + Durable Objects (one Durable Object per room) and pairs two machines with no public address by a short code; end-to-end encrypted, so the relay only forwards ciphertext. Plugs into Claude Code, Codex, Cursor and more as an MCP server; the relay can also be self-hosted. |  | Maintaining |
| [EdgeSSH](https://github.com/aozorae/EdgeSSH) | Self-hosted, single-admin SSH workspace using Cloudflare Workers, Durable Objects, D1, and TCP Sockets, with a browser terminal, SFTP file management, process monitoring, and encrypted command snippets. No separate WebSSH relay VPS required. | <https://edgessh-docs.pages.dev/> | Maintaining |
| [Open Bio Page](https://github.com/open-bio-page/open-bio-page) | White-label link-in-bio pages: one JSON file per person, prerendered to static pages on GitHub Pages, with a scoped admin API that runs on Cloudflare Workers (free plan) by default. MIT licensed, no paid tier. | <https://openbio.page/> | Maintaining |
| [webhook-relay](https://github.com/5012763083a-oss/webhook-relay) | Self-hosted webhook relay built on Cloudflare Workers + Durable Objects + Cron. HMAC and Stripe signature checks, retries with exponential backoff, dead-letter list, and replay. MIT licensed. |  | Maintaining |
| [Ordkort](https://github.com/silicq/ordkort) | Free, open-source vocabulary flashcards for 60 languages: FSRS spaced repetition, word lists by topic, a dictionary, a grammar book and a translator that explains every word. Static files plus one Cloudflare Worker and D1, all on the free plan; no sign-up, end-to-end encrypted sync between devices, works offline. | <https://ordkort.com/> | Under maintenance |
| [Verceltics](https://github.com/apoorvdarshan/verceltics) | Open-source (MIT) native iPhone, iPad and Android app to manage Cloudflare accounts, zones, DNS, Workers, Pages, cache and analytics alongside 26 other providers; the website and Discord bot run on Cloudflare Workers and credentials stay on device. | <https://verceltics.com> | Maintained |
| [booking-meo](https://github.com/johndefine404/booking-meo) | AI customer chat for small shops in Korea, built on Cloudflare Workers + Workers AI + Durable Objects, serving KakaoTalk Channel, Naver TalkTalk and a website widget from one engine. Answers only from a store info file, detects six languages (Korean, English, Vietnamese, Japanese, Chinese, Thai), notifies the owner by KakaoTalk notification or SMS, and emails chat logs to the owner instead of keeping them on the server. MIT licensed. | <https://booking.define404.com> | Maintaining |
| [Eden](https://github.com/moinulmoin/eden) | Open-source CLI that deploys an existing Vercel Eve agent project to your own Cloudflare account with one command, no rewrite. Your real Eve server runs in a Cloudflare Container behind a Worker; it sleeps when idle, wakes on the next request, cron schedules still fire while it sleeps, and deploying again updates in place. Apache-2.0, npm provenance. | <https://eden.ideaplexa.com> | Maintaining |
| [Myrel](https://github.com/Fibteq-Inc/Myrel) | Open-source, self-hostable AI agent workspace for teams. A coordinator agent turns requests into threads; thread agents do the work in Cloudflare Sandbox or on your own computer. Runs on one Worker with Durable Objects, D1, R2 and Containers. | <https://docs.myrel.fibteq.io> | Maintaining |
| [wrangler-doctor](https://github.com/kanchingyg/wrangler-doctor) | Offline pre-flight checker and local test harness for Cloudflare Workers (`wrangler.jsonc`, `wrangler.toml`, and `cloudflare.config.ts`). Detects uninherited `[env.<name>]` bindings, remote D1 splitter hazards, and `workerd` global-scope I/O, plus millisecond D1 snapshot cloning and in-memory Workflow testing. | <https://www.npmjs.com/package/wrangler-doctor> | Maintaining |
| [NHTSA Edge API](https://github.com/AIKitLLC/nhtsa-edge-api) | Offline VIN decoder on Cloudflare Workers built from the US NHTSA vPIC dataset, checked against NHTSA's own SQL output and compatible with vPIC endpoints. | <https://data.ai-kit.net> | Under maintenance |
| [WikiMasters](https://github.com/tik568/wikimasters-game) | Real-time Wikipedia trading card duel game built with Cloudflare Workers & Durable Objects | [wikimasters.org](https://wikimasters.org) | Active |
| [Trick or Take](https://github.com/zicojiao/trick-or-take) | An open-source real-time multiplayer Halloween web heist game built on Cloudflare Workers, D1, Canvas 2D, and Agora RTC live voice chat. | <https://trickortake.com> | Maintaining |
| [FlarePanel](https://github.com/HenryYannis/FlarePanel) | Serverless admin dashboard for multiple Cloudflare sites, deployed on Pages with no server or build step. Sign in with your own API token to manage comments (D1), page views, members and R2 files (chunked uploads) across sites, plus an optional AI gateway; ships companion comment, account and AI gateway Workers. Chinese/English UI, dark mode, MIT licensed. | | Maintaining |
| [Reely](https://github.com/Vette1123/movies-streaming-platform) | A movie and TV discovery app on the TMDB API, shipped as a Next.js static export on Cloudflare Workers Static Assets with one hand-written Worker for search, filtering and detail ids outside the prerendered set. Live-applying filters, ⌘K search, watchlist and watch history, installable PWA. Moving off OpenNext to this layout took invocations killed on the free plan's 10ms CPU budget from 20–46% to 0.0%. MIT licensed. | <https://www.reely.space> | Maintaining |
| [CostGoat](https://costgoat.com) | Desktop app that tracks your Cloudflare spend for the current billing cycle and alerts you before it gets out of hand. Also covers other cloud and AI services. | <https://costgoat.com> | Active |
| [RedirectForge](https://redirectforge.thememend.com/) |Free web tool that converts redirect rules between Apache .htaccess, nginx, Netlify, Vercel, Next.js and Cloudflare (Bulk Redirects CSV / Pages _redirects), plus a Shopify redirect CSV linter. Runs on Cloudflare Workers; no signup. | <https://redirectforge.thememend.com/> | Active |
| [Workers Native](https://workersnative.directory) | Directory of self-hostable apps that run on Cloudflare Workers, D1, R2 and KV. Each listing shows how to deploy the app and whether it fits the free plan, and comparison pages match apps to the hosted products they replace. | <https://workersnative.directory> | Maintaining |
| [SuperCI](https://github.com/supercorp-ai/superci) | Runs GitHub Actions in your own Cloudflare account with a Container per job and a Worker control plane. Also supports AWS and Modal. MIT licensed. | <https://superci.dev/> | Maintaining |
| [Fullbleed](https://github.com/fullbleed-engine/fullbleed-node) | Generates PDFs from HTML/CSS or components inside Cloudflare Workers using a bundled WebAssembly engine and fonts. Includes an editable invoice starter and output checks. MIT licensed. | <https://docs.fullbleed.dev/guides/cloudflare-pdf/> | Maintaining |
| [Bibo](https://github.com/Peiiii/bibo) | Self-hosted personal AI workspace: chat, tasks and files on Workers/Durable Objects, on-demand Linux sandboxes for system tools and persistent files in R2. Requires Workers Paid and Sandbox/Containers access. | <https://bibo.bot> | Maintaining |
| [万象棋谱 WXHub](https://wxq.whatsyour.fun) | Unofficial Honor of Kings: ACE player tools hosted on Cloudflare, with hero and item references, a lineup editor, positioning simulator and buff glossary. Free and usable without signing in. | <https://wxq.whatsyour.fun> | Maintaining |
| [cfpanel](https://github.com/pxhzaii/cfpanel) | Browser dashboard deployed on Cloudflare Pages for DNS, Workers/Pages, KV, R2, D1 and API tokens, with resource bindings, environment variables and redeployment. |  | Maintaining |
| [inst-cf](https://inst.sh) | System reinstallation tooling with a Cloudflare Workers-hosted panel deployment and an inst.sh installation-script entry point. | <https://inst.sh> | Maintaining |
| [cf-work-deployer](https://github.com/happymy/cf-work-deployer) | Deploys public GitHub projects to Cloudflare Workers from a browser, parsing configuration and creating KV/D1/R2 resources, with version history and rollback. Self-hostable, with no local Wrangler installation. | <https://dp.heipi.dpdns.org/> | Maintaining |
| [CF Manager](https://github.com/hefy2027/cf-manager) | Multi-account Cloudflare dashboard for Workers/Pages, DNS, KV/D1/R2, Workers AI and Browser Rendering. Supports Express self-hosting or a Pages/Hono backend and an OpenAI-compatible API. MIT licensed. | <https://mgrcf.pages.dev/admin/> | Maintaining |
| [CloudSSH](https://github.com/newbietan/CloudSSH) | Web SSH terminal on Workers, Durable Objects and TCP Sockets, with session tabs, key authentication, SFTP/trzsz transfers, jump hosts and an AI operations assistant with human confirmation. | <https://ssh.newbietan.cn> | Maintaining |
| [ai-token-checkin-workers](https://github.com/DewellNaa/ai-token-checkin-workers) | Daily check-in automation for AI coding assistants on Cloudflare Workers, Cron and KV, with OAuth token rotation, Feishu alerts and status checks. MIT licensed. | <https://github.com/DewellNaa/ai-token-checkin-workers> | Maintaining |
| [FlareRouter](https://github.com/HenryYannis/FlareRouter) | A personal AI gateway on a single Cloudflare Worker with no build step. Serves both OpenAI-compatible and Anthropic Messages APIs (Claude Code ready) with bidirectional protocol conversion, multi-provider failover with fast circuit breaking, gateway key management, D1 async logging, an embedded admin dashboard, and deterministic privacy data redaction. MIT licensed. | | Maintaining |
| [Formkove](https://formkove.com/?ref=directory-awesome-cloudflare) | Form backend built on Cloudflare Workers, D1, Queues and Workers AI. Point any HTML form or fetch() call at one URL: spam is held back for 30-day review before delivery, and real submissions are tagged and routed to Slack, Discord, Google Sheets, Zapier or signed webhooks alongside email alerts. Includes per-client workspaces for agencies and a hosted MCP server for Claude Code and Cursor. | <https://formkove.com/?ref=directory-awesome-cloudflare> | Maintaining |
| [Gateweave Track](https://github.com/gateweavehq/track) | Realtime issue tracker on one Worker, with a Durable Object per workspace, a copy in the browser that works offline, and an MCP server for AI agents. Deploy to Cloudflare button. AGPL-3.0 licensed. | <https://track-demo.gateweave.com> | Maintaining |
| [Waflare](https://github.com/ridloabelian/waflare) | Self-hosted WhatsApp OS on a single Cloudflare Worker + Durable Objects + D1 with zero runtime deps: 24h CRM inbox, 28-tool dual-mode MCP server (Streamable HTTP + stdio/Glama), Workers AI Whisper/TTS voice pipeline, and Cloudflare Plexi E2EE Key Transparency auditor. MIT licensed. | <https://ridlo.id/waflare> | Maintaining |
| [prisma-on-cloudflare-workers](https://www.prisma.io/docs/guides/deployment/cloudflare-workers) |Add Prisma ORM to a Cloudflare Worker and query PostgreSQL, including Prisma Postgres, from the fetch handler with the nodejs_compat flag, then deploy with Wrangler. | | Active |
| [redirect-lint](https://github.com/saimulft/redirect-lint) | Redirect chain checker for Cloudflare Pages `_redirects` files: finds loops, chains and clashes, and flattens every chain to one hop. | <https://oss.saimulislam.com/redirect-lint/> | Maintaining |
| [Markdown Chess](https://github.com/DBordeleau/markdown-chess) | A chess game that runs inside a GitHub README. Visitors click the board image to move pieces, using the HTML ismap attribute, with no JavaScript. One Worker draws the board as SVG and a Durable Object stores the game. Self-hostable on the free plan. | <https://github.com/DBordeleau> | Maintaining |
| [Telegram Rug Checker](https://github.com/Balance0014/telegram-rug-checker) | Telegram bot on Cloudflare Workers, KV, D1, Cron and Workers AI that checks a Solana or EVM token for honeypot flags, taxes, owner powers, holder concentration and liquidity lock before you buy, and alerts the chat when liquidity drops. Free data sources only. MIT licensed. |  | Maintaining |
| [Reddit Lead Finder](https://github.com/Balance0014/reddit-lead-finder) | Chrome extension that finds Reddit posts from people stuck on the problem your product solves and drafts a reply with Workers AI on your own Cloudflare account, for you to edit and post yourself. MIT licensed. |  | Maintaining |
| [ploq-server](https://github.com/specialith/ploq-server) | Sync server for Ploq, real-time collaboration for MuseScore. One Worker, a Durable Object per shared score, D1 for accounts and R2 for the scores; several people edit the same score at once and see each other's cursors. Deploy to Cloudflare button. AGPL-3.0 licensed. | <https://ploq.app> | Maintaining |
| [EdgePay](https://github.com/buiphucminhtam/edgepay-cloudflare-paypal) | Lightweight Cloudflare Workers + Hono + D1 + PayPal Business Orders API v2 checkout boilerplate for accepting USD globally without Stripe ($0/mo free tier). Includes free open-source PayPal-safe CSP helper and server-side capture validation checklist; full TypeScript kit is $19 one-time. | <https://edgepay.feedmycode.com> | Maintaining |
| [ShipCheck](https://github.com/buiphucminhtam/shipcheck-cli) | Open-source (MIT) 5-second pre-launch CLI and free web scanner running on Cloudflare Workers + D1. Checks HTTP security headers (HSTS/CSP/XFO), `/llms.txt` and AI crawler access, live OpenGraph card reachability, and technical SEO with no signup required. | <https://shipcheck.feedmycode.com> | Maintaining |
| [KilnVM](https://kilnvm.dev/) | Embeddable Linux container terminals and interactive CLI labs for developer documentation, built on Cloudflare Workers, Containers, Durable Objects and D1. Mounts with two lines of HTML or React/Docusaurus SDKs, with Git-synced YAML labs, Turnstile bot protection and HTTPS egress allowlists. | <https://kilnvm.dev/> | Maintaining |
| [HelpPuff](https://github.com/knowtific/helppuff) | Open-source AI chat widget for websites, deployed to your own Cloudflare account with one command: Workers AI answers visitors from a knowledge base crawled from your site (D1 full-text search + Vectorize), Durable Objects hand chats over to live agents, and a dashboard keeps conversations and leads. The default setup runs on the Workers Free plan. MIT licensed. | <https://knowtific.github.io/helppuff/> | Maintaining |
| [kvport](https://github.com/basartuncay/kvport) | Deno.Kv-compatible client on a SQLite-backed Durable Object (atomic operations, versionstamps, expireIn, queues, watch), plus a CLI to scan, export, import and verify Deno KV data when moving off Deno Deploy to Cloudflare. | | Maintaining |
| [cf-x402-mcp](https://github.com/xgbtxy/cf-x402-mcp) | Open-source (MIT) remote Streamable HTTP MCP server built on Cloudflare Workers & TypeScript with x402 Base-USDC per-call metering, LLM cost routing, CI log sieving, repo security triage, and free preview endpoints. | <https://cf-x402-mcp.yan8925298.workers.dev/mcp> | Maintaining |
| [linkpeek](https://github.com/thegruber/linkpeek) | Link preview / Open Graph metadata library that runs directly in Cloudflare Workers (and Node, Bun, Deno, Vercel Edge). One runtime dependency, stops downloading at `</head>`, detects GBK, Shift_JIS and other charsets, and checks every redirect, blocking private IPs by default (SSRF-safe). MIT. | <https://linkpeek.js.org> | Maintained |
| [edge-anything](https://github.com/ridloabelian/edge-anything) | Agentic migration & behavioral parity engine to move existing backends to Cloudflare Workers, D1, KV, R2, Queues, and Containers while proving equivalent behavior. Ships with zero runtime deps, CLI, MCP server, and Agent Skills. MIT licensed. | | Maintaining |
| [Ads Autonomous CLI](https://github.com/ridloabelian/ads-autonomous-cli) | Autonomous multi-agent AI marketing assistant running on Cloudflare Pages, Workers, and Workers AI. Scrapes Meta Ads Library and runs 4 parallel AI agents (Copywriter, Analyst, Strategist, Auditor) to generate campaign reports in a web dashboard. MIT licensed. | <https://main.ads-dashboard-4ce.pages.dev> | Maintaining |
| [77eggs Pricing Packs](https://github.com/77eggsdotcom/pricing-packs) | Open-source MIT declarative pricing packs and zero-dependency Node CLI/SDK (`@77eggs/pricing-packs`) covering Cloudflare Workers, D1, R2 (including 2027 schedules), Durable Objects, KV, Queues, Images, Stream, Vectorize, and Workers AI, with exact decimal conformance fixtures and free no-login calculators. | <https://77eggs.com/calculators/cloudflare-full-stack> | Maintaining |
| [Signal Brief](https://github.com/ChengTang1205/signal-brief) | Zero-cost serverless bilingual (CN/EN) finance & AI news terminal built on Cloudflare Pages + 3 Workers (live 45-asset quotes & technicals, 7-tool zero-auth Remote MCP server, D1 first-party UV analytics & email waitlist) + GitHub Actions. Aggregates 116 global feeds, daily dual-host AI podcast, and 45 static asset SEO pages. MIT licensed. | <https://signal-brief-e8i.pages.dev/?lang=en> | Maintaining |
| [HailBytes Security MCP](https://github.com/HailBytes/security-mcp) | Remote MCP server on Cloudflare Workers with 21 read-only security tools: CVSS scoring, CVE lookup with CISA KEV and EPSS, SBOM scan and diff, security header and CSP grading, SPF/DKIM/DMARC checks and MCP config scanning. Tool calls use your own RapidAPI key (free Basic plans); it also runs locally over stdio. MIT licensed. | <https://hailbytes.com/mcp/> | Maintaining |
| [Sentient Gateway](https://github.com/xyro-nyx/sentient/tree/main/gateway) | 100% free-tier AI inference gateway built on Cloudflare Workers + KV (MIT licensed). Speaks OpenAI, Anthropic and MCP (18 tools) across 20+ free providers with automatic quota auto-swap, headroom spreading, Cron canary recovery and coding-agent sync. | <https://thesentientproject.github.io/> | Maintaining |
|[FreeWebApp](https://freewebapp.pages.dev/)|90+ free online tools in one place: PDF tools, image and video editors, whiteboard, file viewer, developer utilities, converters and generators. No signup, runs in your browser, hosted on Cloudflare Pages.|<https://freewebapp.pages.dev/>|Actively maintained|
| [order-activation-gate](https://github.com/tianliang1/order-activation-gate) | Sell digital products through fixed-link auto-delivery (one shared link + access code for every buyer): buyers activate with the access code + their own order number, each order binds to a limited number of devices, and paid content is served only after activation. Workers + KV, zero dependencies, free tier friendly. | <https://order-activation-gate-demo.sky-radar.workers.dev/> | Under maintenance |
| [Prefectures Tea — Japanese Tea Tools & Daily Games](https://www.prefecturestea.com/japanese-tea-tools#daily-games) | Free, no-signup suite of 16 Japanese tea calculators and daily browser games running on Cloudflare Workers, including a daily 4×4 word-grouping puzzle ([Daily Tea Connections](https://www.prefecturestea.com/daily-tea-connections)), a 24-hour caffeine decay and bedtime cutoff model ([Caffeine Half-Life Calculator](https://www.prefecturestea.com/caffeine-half-life-calculator)), a daily Japan prefecture map quiz, and zero-tracking embeddable widgets. | <https://www.prefecturestea.com/japanese-tea-tools#daily-games> | Actively maintained |
| [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) | 15-language health directory and WHO Asia-Pacific clinical calculators platform on Cloudflare Pages and Workers: 60 free client-side clinical calculators (60/60 via MCP), 52 evidence-based health quizzes with public methodology centers, zero-auth Streamable HTTP Remote MCP (`https://healthvietnam.com/mcp`, 12 read-only tools), OpenAPI 3.1 (`/openapi.json`), `/llms.txt`, A2A Agent Card, and 5 installable `SKILL.md` skills (`npx skills add healthvietnam/healthvietnam.com`). Educational reference only, not medical advice. | <https://healthvietnam.com/en/tools> | Maintaining |
| [Burnside Steps](https://github.com/greenwichsteps/burnside-steps) | Open-source website feedback widget. Visitors drop a pin on a screenshot of the page, and the report becomes a Linear, GitHub, or GitLab issue with the page address, browser, and console messages attached. The relay runs on Cloudflare Workers + KV, so the API token never reaches the browser. AGPL-3.0, free to self-host. | <https://burnsidesteps.com> | Maintaining |
| [Nimbus](https://github.com/svviitzerland/nimbus) | Free, open source course that teaches networking, the web, cloud, security and AI from zero through more than 200 interactive lessons that play like a game, in Indonesian and English. A SvelteKit app on Cloudflare Workers with static assets and D1. MIT, no sign up. | <https://nimbus.farhanaulianda.my.id> | Maintaining |


## Tutorials

| Name | Features | Online Address | Status |
| --- | --- | --- | --- |
| [cloudflare-quickstart](https://github.com/zgimszhd61/cloudflare-quickstart) | A quick start guide to help you get started with Cloudflare Workers |  | Updating |
| [cloudflare-tunnel](https://dmesg.app/cloudflare) | A series of technical blogs on using Cloudflare Zero Trust to create large intranets and solve issues with blocked servers. | | Updating |
| [cloudflare-worker-gmail-resend-enterprise-email](https://cleanclip.cc/zh/developer/cloudflare-worker-gmail-resend-enterprise-email) | Cloudflare + Gmail + Resend: Get a Free Enterprise Email in Ten Minutes with Ease. |  | Updating |
| [Cloudflare setup and troubleshooting guide (Korean)](https://futureinfra.ai/blog/cloudflare) | Korean-language guide to Cloudflare DNS, proxy and TLS setup, with checks for 520–526 errors and origin connectivity. | <https://futureinfra.ai/blog/cloudflare> | Maintaining |
| [mcp-server-cloudflare-starter](https://github.com/igtmtakan/mcp-server-cloudflare-starter) | MIT-licensed Remote MCP Server starter template for Cloudflare Workers with constant-time Bearer Auth, Claude Code / Cursor configs, and Cloudflare Workers/D1/R2 edge guides. | <https://knowledge.how/knowledge_tech/m/cloudflare-edge-dev-guide> | Maintaining |

## Group

[A Group](https://t.me/indiehackertools)

## Contributors

<a href="https://github.com/zhuima/awesome-cloudflare/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=zhuima/awesome-cloudflare" />
</a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=zhuima/awesome-cloudflare&type=Timeline)](https://star-history.com/#zhuima/awesome-cloudflare&Timeline)
