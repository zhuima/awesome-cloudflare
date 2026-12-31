<div align="center">
  <h1 align="center">Awesome Cloudflare <img src="https://img.shields.io/github/stars/zhuima/awesome-cloudflare?label=Stars" alt="stars"></h1>

  Dieses Repository enthält nur Open-Source-Tools, die auf Cloudflare basieren, und bietet unabhängigen Entwicklern in der frühen Erkundungsphase eine zeitsparende und sorgenfreie Tool-Sammlung, die kontinuierlich aktualisiert wird...

  [Chinesisch](./README.md) / [Englisch](./README-EN.md) / [Spanisch](./README-ES.md) / [Deutsch](./README-DE.md)

  ![awesome-cloudflare](./docs/awesome-cloudflare-en.svg)
</div>

# [<img src="https://img.techrk1688.eu.org/file/e44951f61086ae4dc9591.png" width="250" align="right" alt="Cloudflare">](https://www.cloudflare.com)
>
> [![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&vCenter=true&multiline=true&random=false&height=80&lines=Ausgew%C3%A4hlte+Internet+Beacon;+Cloudflare+Open-Source-Projekte%3B+Anleitungen%2C+Blogs+und+andere;+Ressourcen+aufgelistet.)](https://git.io/typing-svg)

Cloudflare, auch bekannt als der Cyber-Bodhisattva, bietet Dienste für Content Delivery Networks (CDN), DDoS-Minderung, Internetsicherheit und verteilte Domain Name Server (DNS), die zwischen den Besuchern und den Hosting-Anbietern der Cloudflare-Nutzer stehen und als Reverse-Proxy für Websites fungieren.

**Aufnahmekriterien:**

- Unterstützt, aber nicht beschränkt auf unabhängige Entwickler, um die Entwicklungseffizienz zu verbessern
- Unterstützt, aber nicht beschränkt auf unabhängige Entwickler, um Kosten zu senken
- Einfach und bequem genug

Willkommen zu PRs und Issues für Updates. Bei Problemen während der Bereitstellung oder des Betriebs können Sie ein Issue erstellen oder uns für Beratung kontaktieren.

## Online-Version

[Großartige Cloudflare-Online-Navigation](https://cloudflare.chuhai.tools)

## Inhaltsverzeichnis

- [](#)
  - [Online-Version](#online-version)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [Bildhosting](#bildhosting)
  - [E-Mail](#e-mail)
  - [Blog](#blog)
- [Gerüst](#gerüst)
  - [Kurzlinks](#kurzlinks)
  - [Tunnel](#tunnel)
  - [Beschleunigung](#beschleunigung)
  - [Dateifreigabe](#dateifreigabe)
  - [Objektspeicher](#objektspeicher)
  - [Geschwindigkeitstest](#geschwindigkeitstest)
  - [Ueberwachung](#ueberwachung)
  - [Entwicklerwerkzeuge](#entwicklerwerkzeuge)
  - [Artikel](#artikel)
  - [Sonstiges](#sonstiges)
  - [Tutorials](#tutorials)
  - [Gruppe](#gruppe)
  - [Mitwirkende](#mitwirkende)
  - [Sternenhistorie](#sternenhistorie)

## Bildhosting

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [Telegraph-Image-Hosting](https://github.com/missuo/Telegraph-Image-Hosting) | Nutzt Telegraph für kostenloses Bildhosting | | Nicht mehr gewartet |
| [cf-image-hosting](https://github.com/ifyour/cf-image-hosting) | Unbegrenztes kostenloses Bildhosting auf Telegraph, gehostet auf Cloudflare. | | Nicht mehr gewartet |
| [img-mom](https://github.com/beilunyang/img-mom) | Basierend auf Cloudflare Workers, leicht und völlig kostenlos, unterstützt mehrere Bildhosting-Dienste (Telegram/Cloudflare R2/Backblaze B2, weitere in Unterstützung), schnelle Bereitstellung. Schnelle Selbstbereitstellung mit Wrangler. | | Wird gewartet |
| [workers-image-hosting](https://github.com/iiop123/workers-image-hosting) | Bildhosting basierend auf Cloudflare Workers, Daten gespeichert in KV | | Wird gewartet |
| [Telegraph-Image](https://github.com/cf-pages/Telegraph-Image) | Kostenlose Bildhosting-Lösung, Alternative zu Flickr/imgur. Nutzt Cloudflare Pages und Telegraph. | <https://im.gurl.eu.org/> | Wird gewartet |
| [cloudflare-worker-image](https://github.com/ccbikai/cloudflare-worker-image) | Bildverarbeitung mit Cloudflare Worker, abhängig von Photon, unterstützt Skalierung, Zuschneiden, Wasserzeichen, Filter und andere Funktionen. | | Wird gewartet |
| [tgState](https://github.com/csznet/tgState) | Nutzt Telegram als Speichersystem für externe Dateilinks, keine Beschränkungen für Dateigröße und -format. | <https://tgstate.vercel.app> | Wird gewartet |
| [roim-picx](https://github.com/roimdev/roim-picx) |Ein kostenloses Bildbett basierend auf CloudFlare Pages und R2. |  |Wird gewartet|
| [CloudFlare-ImgBed](https://github.com/MarSeventh/CloudFlare-ImgBed)  | Ein kostenloser Image-Hosting-Dienst basierend auf dem Cloudflare Workers Tech-Stack, mit einem ästhetischen und benutzerfreundlichen modernen Frontend. Er unterstützt verschiedene Bereitstellungsmethoden wie Cloudflare und Docker sowie zahlreiche Speichermedien wie Telegram, Discord, S3, R2, Hugging Face und WebDAV, ohne Einschränkungen bei Dateiformat oder -größe. | <https://cfbed.1314883.xyz/> | In Wartung |
| [PixR2](https://github.com/WangQueXL/PixR2) | Mehrfacheinstiegs-Bildhost- und Verwaltungsplattform basierend auf Cloudflare Workers + R2 |   | Wird gewartet |
| [Pixtale](https://github.com/aslost/pixtale) | Wasserfall-Fotoalbum auf Basis von Cloudflare Workers, mit Synchronisierung zum automatischen Sichern von Fotos vom Computer in die Cloud. Unterstützt lokalen Speicher, Objektspeicher, Hugging Face und weitere Speicherarten. | <https://pixtale.mornglow.top> | Wird gewartet |

## E-Mail

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [vmail](https://github.com/oiov/vmail) | 📫 Open-Source-Tool für temporäre E-Mails, unterstützt das Senden und Empfangen von E-Mails. | <https://vmail.dev/> | Wird gewartet |
| [smail](https://github.com/akazwz/smail) | Temporärer E-Mail-Dienst | <https://smail.pw/> | Wird gewartet |
| [Email.ML](https://email.ml/) | Ein temporärer E-Mail-Dienst, der im Cloudflare-Netzwerk läuft | | Nicht offen Quelle |
| [cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email) | Erstellung temporärer E-Mails mit Cloudflare's kostenlosen Diensten | <https://temp-email.dreamhunter2333.xyz/> | Wird gewartet |
| [mail2telegram](https://github.com/TBXark/mail2telegram) | Ein Telegram Bot basierend auf Cloudflare Email Routing Worker, der E-Mails in Telegram-Nachrichten umwandelt. Ermöglicht die Erstellung eines temporären E-Mail-Bots mit unbegrenzten Adressen. | | Wird gewartet |
| [zmail](https://github.com/zaunist/zmail) | Z-Mail - Ein minimalistischer temporärer E-Mail-Dienst, der auf CloudFlare-Seiten, Worker und D1 SQL basiert und den Empfang von Anhängen unterstützt. | <https://mail.mdzz.uk/> | Wird gewartet |
| [Alle](https://github.com/bestruirui/Alle) | KI-gesteuerter E-Mail-Aggregations-Client mit Verifizierungscode-Extraktion und Link-Klassifizierung. Bietet temporären E-Mail-Dienst. Basierend auf Cloudflare Workers + Next.js, serverlose Bereitstellung mit nur einer Domain. | | Wird gewartet |
| [FreeTempMail](https://github.com/PennyJoly/FreeTempMail) | Ein sauberer und minimalistischer permanenter kostenloser temporärer E-Mail-Dienst. Schützt Benutzerdaten, unterstützt i18n-Internationalisierung, sofort einsatzbereit. Mit NuxtPro-Template und Cloudflare entwickelt. | <https://mail.aitre.cc> | Wird gewartet |
| [Flowmails](https://github.com/wms-why/flowmails-email-worker) | Verwalteter E-Mail-API-Dienst. Empfangs-Worker + Routing-Regeln + D1 + R2 + Email Routing laufen im eigenen Cloudflare-Konto. Der Base-Tarif ist dauerhaft kostenlos (2 benutzerdefinierte Domains), Pro 9,9 $/Monat. Eingehendes Routing, Posteingang und -ausgang, benutzerdefinierte Domain-Bindung, REST- und Webhook-Automatisierung; Email Services wird direkt von Cloudflare ohne Aufschlag abgerechnet – kein SMTP, keine Drittanbieter-Abhängigkeit. KI-Entwürfe & -Antworten folgen in Q3 2026. | <https://flowmails.net> | Wird gewartet |
| [MailySend](https://github.com/GagnDeep/mailysend) | Selbst gehostete E-Mail-Plattform mit einer Resend-kompatiblen API: transaktionaler Versand, Newsletter, Automatisierungen, Posteingänge und Zustellbarkeitsanalysen. Auf Workers, D1, R2, KV, Queues, Durable Objects und Email Routing, alles im eigenen Konto. | <https://mailysend.com/> | Wird gewartet |
| [Ownlist](https://github.com/pfstr/ownlist) | Serverloser Newsletter im eigenen Cloudflare-Konto: Anmelde- und Einbettformular, Abmeldung per Klick, Versand über eine Warteschlange, RSS-zu-E-Mail; die Abonnenten liegen in der eigenen D1-Datenbank, Versand über eine beliebige E-Mail-API. | | Wird gewartet |
| [awesome-cloudflare-email](https://github.com/hikerell/awesome-cloudflare-email) | Eine kuratierte Liste von Projekten für Cloudflare Email Routing und Email Sending: Team-Webmail, Versand-APIs, Newsletter, Postfächer für KI-Agenten, Helpdesks, temporäre E-Mail und Bibliotheken. | | Wird gewartet |
| [BurnerMail](https://github.com/anxkhn/burnermail) | Selbst gehostete Einwegadressen mit Cloudflare Workers und Email Routing. Speichert Nachrichten in D1 und Anhänge in R2. Eine Weiterleitung an eine bestätigte Gmail-Adresse ist möglich. Für echte Bestätigungscodes keine öffentliche Demo verwenden. | <https://labs.anaskhan.me/burnermail/> | Wird gewartet |
| [Cloudmail (ferdousbhai)](https://github.com/ferdousbhai/cloudmail) | Selbst gehosteter E-Mail-Dienst für eigene Domains mit Cloudflare Workers, D1, R2 und Durable Objects (MIT). Unterstützt Catch-all-Adressen und Absenderfilter. Für den Versand an nicht verifizierte Adressen über Cloudflare Email Sending ist ein kostenpflichtiger Workers-Tarif erforderlich. | <https://ferdousbhai.com/cloudmail> | Wird gewartet |
| [rssbot](https://github.com/prdai/rssbot) | Selbst gehosteter RSS-zu-E-Mail-Dienst. Ein stündlicher Cron ruft RSS-, Atom- und RDF-Feeds ab und sendet pro neuem Eintrag eine E-Mail. KV speichert gesendete Einträge, der Versand läuft über Cloudflare Email Sending. Vor der Bereitstellung die Beispieladresse und die KV-Bindung ersetzen. | | Wird gewartet |
| [Outlook Mail Hub](https://github.com/clouddrive-code/outlook-mail-hub) | Selbst gehostete Konsole (GPL-3.0) auf Cloudflare Workers und D1 für autorisierte Outlook-Postfächer über Microsoft Graph. Token und Freigabelinks für E-Mails vertraulich behandeln. | | Wird gewartet |

## Blog

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [cloudflare-workers-blog](https://github.com/gdtool/cloudflare-workers-blog) | Ein Blog-Programm, das auf Cloudflare Workers läuft, verwendet Cloudflare KV als Datenbank, keine anderen Abhängigkeiten. Kompatibel mit der Geschwindigkeit von statischen Blogs und der Flexibilität von dynamischen Blogs, einfach einzurichten. | <https://blog.gezhong.vip/> | Wird gewartet |
| [cloudflare-workers-blog](https://github.com/kasuganosoras/cloudflare-worker-blog) | Dynamisches Blog-System, implementiert mit Cloudflare Workers + Github, nutzt Edge Computing, kein Server erforderlich | | Scheint nicht gewartet zu werden |
| [microfeed](https://github.com/microfeed/microfeed) | Ein selbst gehostetes, leichtgewichtiges Content Management System (CMS) auf Cloudflare. Mit microfeed können Sie verschiedene Inhalte (wie Audio, Video, Fotos, Dokumente, Blog-Posts und externe URLs) einfach als Web, RSS und JSON veröffentlichen. Perfekt für technisch versierte Personen, die ihr eigenes CMS hosten möchten, ohne einen eigenen Server zu betreiben. | <https://www.microfeed.org/> | Wird gewartet |
| [emaction.frontend](https://github.com/emaction/emaction.frontend) | Basierend auf Cloudflare D1, GitHub-Stil Reactions Like-Funktion, dieses Projekt ist das Frontend. | <https://emaction.cool/> | Wird gewartet |
| [emaction.backend](https://github.com/emaction/emaction.backend) | Basierend auf Cloudflare D1, GitHub-Stil Reactions Like-Funktion, dieses Projekt ist das Backend. | <https://emaction.cool/> | Wird gewartet |
| [Gins-Blog](https://github.com/IchimaruGin728/Gins-Blog) | Eine leistungsstarke, Agentic-First-Blog-Plattform im Cloudflare-Ökosystem. Unterstützt MCP und Zero-Touch-Deployment über OpenClaw. | <https://blog.ichimarugin728.com> | Wird gewartet |
| [HostlessWP](https://github.com/hostlesswp/hostlesswp) | Migriert bestehende WordPress-Websites zu Cloudflare Workers: PHP 8.3 als WebAssembly, MySQL über Hyperdrive und Medien in R2/S3-kompatiblem Speicher. Core, Themes und Plugins bleiben erhalten. GPL-2.0. | <https://hostlesswp.com/> | Wird gewartet |
| [AueXUE](https://github.com/AIOVTUE/AueXUE) | Dynamischer Blog mit Cloudflare D1 und R2, Verwaltung von Beiträgen, Alben, Links und Seiteninhalten sowie einem Obsidian-Plugin zum Veröffentlichen und Teilen. | <https://aiovtue-blog.pages.dev/> | Wird gewartet |

# Gerüst

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [nextflare](https://github.com/ccbikai/nextflare) | Next.js App, die mit Lemon Squeezy auf Cloudflare läuft. | <https://nextflare-template.pages.dev/> | Wartung |
| [Waline On Worker](https://github.com/wuyilingwei/Waline_On_Worker) | Cloudflare-Workers-Backend für das Kommentarsystem Waline, Daten liegen in D1, ohne eigenen Server. Kompatibel mit dem @waline/client-Frontend und dem @waline/admin-Panel, mit Social Login, 2FA, Spam-Filterung über Akismet und LLM, RSS sowie Datenimport und -export. |  | Wird gewartet |
| [Lunora](https://github.com/anolilab/lunora) | Typsicheres Echtzeit-Backend-Framework für Cloudflare Workers + Durable Objects. Definiere ein Schema und schreibe query/mutation/action-Funktionen; Clients erhalten Ende-zu-Ende typisierte Daten mit Live-Subscriptions, optimistischen Updates und einer Offline-Queue. Convex-artige DX, Vite-first, in deinem eigenen Cloudflare-Konto. | <https://lunora.sh> | Wartung |
| [TANSHIP Template](https://tanship.app) | Kostenpflichtige TanStack-Start-SaaS-Vorlage für Cloudflare Workers mit Better Auth, Creem/Stripe/PayPal, Drizzle/D1, Resend, Workers AI und chinesischen/englischen Routen. Einmaliger Kauf mit dauerhafter Lizenz. | <https://tanship.app> | Wird gewartet |
| [SaaSy Land](https://github.com/saasyland/saasyland.com) | Full-Stack-SaaS-Starterkit mit TanStack Start (React 19), der Quellcode von saasyland.com, auf Cloudflare Workers mit D1, KV, R2 und Analytics Engine, verwaltet mit Cloudflares cf-CLI. Better Auth (E-Mail und Passwort, Anmeldung mit GitHub und Google, Zwei-Faktor-Authentifizierung, Rollen und Admin-Konsole), Zahlungen über Polar als Merchant of Record, E-Mails über Resend, Drizzle ORM, Fumadocs-Dokumentation, 9 Sprachen, Playwright-End-to-End-Tests und 100 % Testabdeckung. Website-Code unter MIT (ohne redaktionelle Inhalte und Grafiken); die CLI, die neue Projekte erzeugt, ist kostenpflichtig. | <https://saasyland.com> | Wird gewartet |
| [a7S Builder](https://github.com/A7s-AI/a7s-builder) | Kostenloses, MIT-lizenziertes, Agent-natives Full-Stack-Starterkit für KI-Produkte und SaaS auf Basis von TanStack Start und Cloudflare (Workers mit Static Assets, D1, R2, Containers / `@cloudflare/sandbox`, Email Service und optionalem Turnstile), vollständig verwaltet mit Cloudflares offizieller `cf`-CLI und `cloudflare.config.ts` (ohne wrangler). Bietet `start.md`-gestütztes Scaffolding, 10 bedarfsgesteuerte Module, lokale Vorschau ohne Docker für $0, Magic-Link-/Passwort-/Google-Anmeldung, getrennte Einzel- und Team-Guthabenbücher, Zahlungen über Waffo Pancake/Dodo Payments/Stripe (Abos, Credit-Pakete, Einmalkäufe), externe `/api/v1/media/*`- und `/mcp`-Endpunkte, 8 Sprachen sowie optionale A7s-Analytics-Integration. | <https://builder.a7s.ai> | Wird gewartet |
| [MCP Server Kit](https://github.com/debanhq/mcp-server-kit) | Open-Source-Vorlage (MIT) in TypeScript für Remote-MCP-Server auf Basis des offiziellen MCP TypeScript SDK v2 und Hono: Streamable HTTP (MCP 2026-07-28, kompatibel mit Clients für 2025-11-25 / 2025-06-18), OAuth-2.1-Resource-Server (RFC-9728-Metadaten, Prüfung von JWT-Signatur und Audience, Scopes pro Tool), eine Codebasis für Cloudflare Workers (Beispieldaten in KV) oder Node / Docker, offizielle MCP-Konformitätstests in CI. |  | Wird gewartet |
| [PayOnceKit / astro-offline-license-starter](https://github.com/LiuZhiXiong/astro-offline-license-starter) | Astro-5-Vorlage für offline nutzbare Web-Apps auf Cloudflare Pages. Der MIT-lizenzierte Kern bietet lokale Speicherung mit IndexedDB und Offline-Lizenzprüfung. Die Lizenzausstellung über Pages Functions, Zahlungswebhooks von Creem und die Geräteverwaltung gehören zur kostenpflichtigen Version. | <https://kit.xiaomidi.fun> | Wird gewartet |
| [cloudflare-pages-blog](https://github.com/clouddrive-code/cloudflare-pages-blog) | Persönliches Blog (MIT) auf Cloudflare Pages und D1 mit Markdown-Beiträgen, Themes, Gästebuch und Übersetzung über Workers AI. | <https://notebook.kz.ci/> | Wird gewartet |
| [Edgequill](https://github.com/u-things/edgequill) | Open-Source-Headless-CMS (MIT) für KI-Agenten auf Cloudflare Workers, D1 und R2. Agenten und Menschen schreiben Entwürfe, ein Mensch gibt jeden Entwurf über einen signierten Vorschaulink frei, und jede Website behält ihre eigenen Templates. |  | Wird gewartet |

## Kurzlinks

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [Linkrovia](https://github.com/enjoydarts/linkrovia) | URL-Kürzer zum Selbsthosten mit Cloudflare Workers und D1. Erfasst Klicks und leitet Besucher je nach Gerät, Land oder Sprache weiter. | <https://linkrovia.com> | Wird gewartet |
| [minrl](https://github.com/anxkhn/minrl) | Open-Source-URL-Kürzer auf Cloudflare Workers und KV (GPL-3.0) mit eigenen Kurzpfaden, QR-Codes und Linkverwaltung. | <https://labs.anaskhan.me/minrl/> | Wird gewartet |
| [url-shortner-go-wasm](https://github.com/prdai/url-shortner-go-wasm) | URL-Kürzer in Go, zu WebAssembly kompiliert, für Cloudflare Workers (MIT). Speichert Links in KV, erzeugt IDs mit CRC32 und legt Links über eine API mit Authentifizierung an. | | Wird gewartet |

## Tunnel

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [Cloudflared-web](https://github.com/WisdomSky/Cloudflared-web) | Cloudflared-web ist ein Docker-Image, das cloudflared CLI und eine einfache Web-UI integriert, um Cloudflare-Tunnel leicht zu starten/stoppen. | | Wird gewartet |
| [VPN Builder](https://github.com/NikiTea/vpn-builder) | Desktop-App für die Bereitstellung von BPB Worker Panel auf Cloudflare Pages mit KV und dem CDN von Gcore. Konten bei Cloudflare und Gcore sind erforderlich. | <https://nikitea.github.io/vpn-builder/> | Wird gewartet |

## Beschleunigung

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [gh-proxy](https://github.com/hunshcn/gh-proxy) | Beschleunigungsprojekt für GitHub Release, Archive und Projektdateien, unterstützt Clone. Verfügbar als serverlose Version auf Cloudflare Workers und als Python-Version. | <https://gh.api.99988866.xyz/> | Wird gewartet |
| [githubbox](https://github.com/dferber90/githubbox) | Öffnet jedes GitHub-Repository schnell in CodeSandbox. | | Scheint nicht gewartet zu werden |
| [gh-proxy](https://github.com/crazypeace/gh-proxy) |Ein Projekt zur Beschleunigung von GitHub-Versionen, Archiven und Projektdateien. Unterstützt api.github.com und git.io. | <https://ghproxy.lvedong.eu.org/> |Gepflegt|
| [cf-proxy-ex](<https://github.com/1234567Yang/cf-proxy-ex>) |Cloudflare Super-Proxy, Einrichten eines kostenlosen Proxys mit dem Cloudflare-Worker. | <https://y.demo.wvusd.homes/> |Wird gepflegt|
| [cloudflare-docker-proxy](https://github.com/ciiiii/cloudflare-docker-proxy) | Ein Projekt namens cloudflare-docker-proxy, das ein Docker Hub-Registry-Proxy ist, das auf Cloudflare Worker läuft. |  | In Wartung |
| [CF-Workers-docker.io](https://github.com/cmliu/CF-Workers-docker.io) | Dieses Projekt ist ein auf Cloudflare Workers basierendes Docker-Image-Proxy-Tool. Es kann Anfragen an das offizielle Docker-Image-Repository weiterleiten, Zugriffsrestriktionen lösen und den Zugriff beschleunigen. | <https://docker.fxxk.dedyn.io/> | In Wartung |
| [cf-workers-proxy](https://github.com/jonssonyan/cf-workers-proxy) | Der HTTP-Reverse-Proxy von Cloudflare Workers unterstützt theoretisch das Proxying aller blockierten Domänennamen. Sie müssen lediglich die Umgebungsvariable PROXY_HOSTNAME auf den blockierten Domänennamen setzen. |  | In Wartung |
| [gemini-balance-do](https://github.com/zaunist/gemini-balance-do) | Basierend auf Cloudflare Worker und Durable Objects implementiert dieses Projekt ein Gemini-API-Relay (Multi-Key-Lastenausgleich) für stabilen US-IP-Zugriff auf Gemini. | https://github.com/zaunist/gemini-balance-do | Wird gewartet |

## Dateifreigabe

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [pastebin-worker](https://github.com/SharzyL/pastebin-worker) | Ein auf Cloudflare Workers basierender Open-Source-Pastebin, der "Text" oder "Dateien" über URL teilt. Unter dem kostenlosen Plan von CF: erlaubt 100.000 Lesevorgänge pro Tag, 1.000 Schreib- und Löschvorgänge, Größenbeschränkung unter 25 MB, leicht genug für den eigenen Gebrauch. Es hat auch eine "Löschzeit-Einstellung" und "Passwort"-Funktion, die es ermöglicht, Ihren Paste nach einer bestimmten Zeit automatisch zu löschen. Ideal für das Teilen von Dateien und Texten auf Twitter. | <https://shz.al/> | Wird gewartet |
| [FileWorker](https://github.com/yllhwa/FileWorker) | Online-Clipboard/Dateifreigabe, die auf Cloudflare Worker läuft | | Wird gewartet |
| [dingding](https://github.com/iiop123/dingding) | Ein Dateiübertragungstool, das auf Cloudflare Workers basiert, Dateien werden in Cloudflare KV gespeichert | | Scheint nicht gewartet zu werden |
| [K-Vault](https://github.com/katelya77/K-Vault) | Serverlose aggregierte Cloud-Disk auf Basis von Telegram und Cloudflare. Unterstützt R2, S3, Discord, HuggingFace, Webhook-Direktupload, Inhaltsmoderation und benutzerdefinierte Domains. | | Wird gewartet |
| [ZeroLink](https://github.com/yclgkd/ZeroLink) | Zero-Knowledge-Sicherheitsübertragungstool. Kein Konto erforderlich, Ende-zu-Ende-verschlüsselt, Server kann nicht entschlüsseln. Unterstützt Password / Passkey Dualmodus für die sichere Weitergabe von Passwörtern, API-Tokens, Wiederherstellungscodes, privaten Nachrichten und sensiblen Dateien. Basiert auf Cloudflare Workers + Durable Objects + R2. | <https://zerolink.dev> | Wird gewartet |
| [ClipSync](https://github.com/zlylong/clipsync) | Synchronisiert Texte und Bilder aus der Zwischenablage und überträgt Dateien zwischen Linux, Windows und Android. Cloudflare Workers und Durable Objects leiten die Ende-zu-Ende-verschlüsselten Daten weiter. | | Wird gewartet |
| [fusen](https://github.com/souvikinator/fusen) | Kommentarfunktion für HTML-Berichte und Prototypen von Programmierassistenten. Seiten und Kommentare lassen sich mit Workers und Durable Objects im eigenen Cloudflare-Konto veröffentlichen. Wer den Link hat, kann ohne Anmeldung kommentieren. MIT-Lizenz. | <https://getfusen.dev> | Wird gewartet |

## Objektspeicher

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [awesome-object-storage](https://github.com/mixpeek/awesome-object-storage) | Umfassender Vergleich von S3-kompatiblen Objektspeicher-Anbietern, einschließlich Cloudflare R2. Behandelt Preise, Fallstricke und Migrationskosten. | | Wird gewartet |
| [Nubbo](https://nubbo.app/) | Webanwendung für Einzelpersonen und Teams zur Dateiverwaltung in Cloudflare R2 und anderen S3-kompatiblen Speicherdiensten. | <https://nubbo.app/> | Wird gewartet |
| [BucketPilot](https://bucketpilot.io) | Buckets in Cloudflare R2, Amazon S3 und Google Cloud Storage durchsuchen, sichern und migrieren. Kommerzieller Dienst mit 14-tägiger kostenloser Testphase. Dateien lassen sich danach weiterhin kostenlos ansehen und herunterladen. Kein öffentlicher Quellcode für den Dienst gefunden. | <https://bucketpilot.io> | Wird gewartet |

## Geschwindigkeitstest

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [CloudflareSpeedTest](https://github.com/XIU2/CloudflareSpeedTest) | Viele ausländische Websites verwenden Cloudflare CDN, aber die für Besucher aus dem chinesischen Festland zugewiesenen IPs sind nicht benutzerfreundlich (hohe Latenz, viele Paketverluste, langsame Geschwindigkeit). Obwohl Cloudflare alle IP-Bereiche veröffentlicht hat, ist es mühsam, die passende IP aus so vielen herauszufinden, daher gibt es diese Software. | | Wird gewartet |
| [SpeedTest](https://speed.cloudflare.com/) | Offizielles SpeedTest-Tool. | | Läuft |
| [ip-check](https://github.com/lovegitgit/ip-check) | Ein Python-basiertes Cloudflare-CDN-Geschwindigkeitstest-Tool, das mehrere Arten der IP-Eingabe unterstützt (Textdateien, IPv4/IPv6, Ports, bevorzugte Domains usw.), benutzerdefinierte Ports sowie Filterung nach IP-Standort und IP-Organisationsname. | | Wird gewartet |

## Ueberwachung

| Name | Funktionen | Online-Adresse | Status |
| --- | --- | --- | --- |
| [UptimeFlare](https://github.com/lyc8503/UptimeFlare) | Ein serverloses Website-Überwachungstool basierend auf Cloudflare Worker. Es unterstützt die Überwachung von Ports für mehrere Protokolle, einschließlich HTTP/HTTPS/TCP. Es kann geografisch spezifische Überprüfungen aus Hunderten von Städten weltweit durchführen, mit anpassbaren Anforderungsparametern und Regeln zur Validierung der Antwort, anpassbar für verschiedene Überwachungsszenarien. | <https://uptimeflare.pages.dev/>| In Wartung |
| [cf-workers-status-page](https://github.com/eidam/cf-workers-status-page) | Überwachen Sie Ihre Website, zeigen Sie den Status (einschließlich täglicher Historie) an und erhalten Sie Slack-Benachrichtigungen, wenn sich der Status der Website ändert. Verwendet Cloudflare Workers, CRON-Auslöser und KV-Speicher. | <https://status-page.eidam.dev/> | In Wartung |
| [xugou](https://github.com/zaunist/xugou)| Ein auf CloudFlare basierendes Website- und Server-Überwachungstool. | https://xugou.mdzz.uk/ | In Wartung |
| [deploy-mcp](https://github.com/alexpota/deploy-mcp) | Universeller Deployment-Tracker für KI-Assistenten mit Live-Status-Badges und Deployment-Überwachung, einschließlich Cloudflare Pages-Unterstützung. | https://deploy-mcp.io | Aktiv |
| [FlareWatch](https://github.com/saminnet/flarewatch) | Uptime-Monitoring, Cron-Heartbeats und eine Statusseite, die kostenlos auf Cloudflare Workers laufen. Prüft Websites, APIs, TCP-Ports, DNS-Einträge und den Ablauf von Domains und sendet Alarme an Slack, Discord, Telegram und mehr. | <https://demo.flarewatch.app/> | Wird gewartet |
| [upbeat](https://github.com/Jubstaaa/upbeat) | Animierte UptimeRobot-Statusseite mit schreibgeschütztem API-Schlüssel und ohne Datenbank. Mit 90-Tage-Verfügbarkeit, Antwortzeiten, Vorfällen, Badges und Atom-Feed. Läuft auf Workers, Vercel oder Docker. | <https://status.webgooh.tech> | Wird gewartet |
| [edge-pulse](https://github.com/ridloabelian/edge-pulse) | 100 % Free-Tier-Multi-Edge-Server- und HTTP-Uptime-Monitor auf reinen Web-Standard-APIs ohne Laufzeitabhängigkeiten. Läuft auf Cloudflare Workers + D1 (sowie Vercel/Netlify/Deno + Turso oder Node 22) mit 365-Tage-Rollups, Vorfall-Zeitleiste, SVG-Status-Badges und Webhook-Alarmen. MIT-Lizenz. | | Wird gewartet |
| [Uptime](https://github.com/just-every/run-uptime) | Prüft Websites und APIs regelmäßig mit Cloudflare Workers. Du bestimmst, wie viele fehlgeschlagene Prüfungen in Folge einen Vorfall auslösen und wie viele erfolgreiche ihn wieder schließen. MIT-Lizenz. | [Lokal ausführen](https://justevery.com/uptime/#keep-h) | Wird gewartet |
| [EdgePulse Monitor](https://github.com/bugkerb/edge-pulse-monitor) | HTTP-Verfügbarkeitsmonitor auf Cloudflare Workers (MIT). Die quelloffene Lite-Version prüft per Cron Triggers alle fünf Minuten eine URL und protokolliert Status und Latenz. | <https://edge-pulse-saas.pages.dev/> | Wird gewartet |
| [Fyr](https://github.com/stellar-pxl/fyr) | HTTP-Verfügbarkeitsmonitor und Statusseite ohne Laufzeitabhängigkeiten auf Cloudflare Workers + D1 (MIT). Wird über eine einzelne `monitors.json` konfiguriert und bedient eine oder mehrere benutzerdefinierte Domains mit 90-Tage-Verlauf, JSON-API, SVG-Badges und Slack-/Discord-/Webhook-Alarmen im kostenlosen Tarif. | <https://status.reportbin.dev> | Wird gewartet |

## Entwicklerwerkzeuge

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [Claudius](https://github.com/PMDevSolutions/Claudius) | Bindet einen Claude-Chat per Skript oder React-Komponente in Websites ein. Ein Cloudflare Worker verwahrt den API-Schlüssel für Anthropic auf dem Server und begrenzt die Anfragerate mit KV. | <https://claudius-playground.pages.dev> | Wird gewartet |
| [Reylo](https://github.com/reylosql/reylo) | Importiert SQL-Dateien in TypeScript und leitet die Typen von Parametern und Ergebnissen ab. Unterstützt Cloudflare D1 und SQLite in Durable Objects. | <https://reylo.dev/docs/d1> | Wird gewartet |
| [Elsinore TikTok Shop Alerts](https://github.com/yeongjunyoo/elsinore-tiktok-shop-alerts) | Lokaler MCP-Server und Integrationsvorlagen unter MIT-Lizenz für den lesenden Zugriff auf Preis-, Aktions- und Sortimentsänderungen bei TikTok Shop in den USA über die Elsinore-API. Laut Autor nutzt der Onlinedienst Cloudflare Workers und D1. | <https://elsinore.app/tiktok-shop-mcp> | Wird gewartet |
| [t3flare](https://github.com/spiritledsoftware/t3flare) | Inoffizielle, experimentelle T3-Code-Umgebung unter MIT-Lizenz zum Selbsthosten von Programmieragenten mit Cloudflare Workers, Durable Objects und Containern nach Bedarf. Ein kostenpflichtiger Workers-Tarif ist erforderlich. | | Wird gewartet |
| [legends-cloudflare](https://github.com/avalonreset/legends-cloudflare) | CLI für Cloudflare DNS unter MIT-Lizenz. Sie sichert DNS-Einträge, zeigt geplante Änderungen einzelner Einträge an, prüft vorab den Hash des Plans und liest das Ergebnis zur Kontrolle aus. | <https://cto-legends.com/modules/legends-cloudflare> | Wird gewartet |
| [Audio Visualizer Online](https://github.com/soler-yang/webcodecs-audio-visualizer-starter) | Browserbibliothek zur Analyse von Audiowellenformen und zum SVG-Export. Die Bibliothek und die Beispiele stehen unter der MIT-Lizenz. Laut Autor nutzt der Online-Editor Cloudflare Pages und R2. | <https://audiovisualizeronline.com/> | Wird gewartet |
| [sidecart](https://github.com/tao-clstr/sidecart) | CLI unter MIT-Lizenz für die Einbindung von Whop in den Shopify-Checkout über Cloudflare Workers. Sie richtet Zahlungswebhooks ein, sichert das Theme und kann Änderungen zurücknehmen. | | Wird gewartet |
| [VeriSwarm](https://github.com/noy23777/veriswarm) | Webprüfwerkzeug für Cloudflare Workers unter MIT-Lizenz. Prüft HTTP-Antworten, Seiteninhalte und Website-Manifeste, validiert JSON anhand eines Schemas und protokolliert die Schritte in einer Hashkette. Modelle lassen sich optional einbinden. | <https://veriswarm.usesitemirror.com> | Wird gewartet |
| [cf-pages-agentic-markdown](https://github.com/nexuslinkproductions/cf-pages-agentic-markdown) | Abhängigkeitsfreie Cloudflare-Pages-Functions-Middleware und statischer Generator unter MIT-Lizenz für `Accept: text/markdown`-Aushandlung, `X-Markdown-Tokens`, `/llms.txt`, `/llms-full.txt` und RFC-9727-`/.well-known/api-catalog`-Discovery mit SPA-Fallback-Schutz. | [Beispiele](https://github.com/nexuslinkproductions/cf-pages-agentic-markdown/tree/main/examples) | Wird gewartet |
| [Herdlake](https://github.com/herdlake/herdlake) | Synchronisiert Änderungen aus Cloudflare D1, SQLite-basierten Durable Objects und Turso mit DuckLake für datenbankübergreifende SQL-Abfragen. Die Rust-Engine (AGPL-3.0) läuft als eigener Dienst mit PostgreSQL. Eine gehostete Variante ist verfügbar. | <https://herdlake.com/d1-analytics> | Wird gewartet |
| [miuAgent](https://github.com/tianshanghong/miuagent) | Browser-Arbeitsumgebung für DeepSeek Harness (MIT) mit lokalem OPFS-Speicher, Bash-kompatiblem Terminal, Offline-Python-Sandbox und PDF-Vorschau. Das Gateway läuft auf Cloudflare Workers. Modellaufrufe benötigen eine Netzwerkverbindung. | <https://miuagent.com> | Wird gewartet |
| [Cloudflare Edge Shield](https://github.com/pluginmd/cloudflare-edge-shield) | Bot-Schutz für Cloudflare Workers (MIT). Wertet Informationen über verifizierte Bots, Anfragenzähler in Durable Objects und Turnstile-Prüfungen aus, um automatisierten Datenverkehr nach Regeln zuzulassen oder einzuschränken. | [Integrationsanleitung](https://github.com/pluginmd/cloudflare-edge-shield/blob/main/docs/INTEGRATION.md) | Wird gewartet |
| [cf-workers-d1-preflight](https://github.com/arnabm14/production-guardrails-cli/tree/main/tools/cf-workers-d1-preflight) | Offline-CLI für Cloudflare Workers, Pages Functions und D1 (MIT). Warnt vor der Bereitstellung vor möglichen SQL-Grenzwertüberschreitungen, fehlendem `nodejs_compat` und potenziell fest hinterlegten Zugangsdaten in der Wrangler-Konfiguration. | | Wird gewartet |
| [edgepolar-webhooks](https://github.com/Matteo-Manzoni/edgepolar-webhooks) | Abhängigkeitsfreier Prüfer für Polar.sh Standard Webhooks auf Cloudflare Workers (MIT), auf Basis von Web Crypto, mit einem atomaren D1-Protokoll, damit wiederholte Zustellungen den Handler normalerweise nicht zweimal ausführen. | | Wird gewartet |
| [AgentRoute](https://github.com/adityawirawan002/agentroute) | API und MCP-Server auf Cloudflare Workers (MIT) für Tauschangebote auf EVM-Netzwerken und Solana, netzübergreifende Routen und unsignierte Transaktionen. Nutzer signieren selbst. Bei der Ausführung können Routing- oder Vermittlungsgebühren anfallen. | | Wird gewartet |
| [cloudflare-workers-pseo-kv-starter](https://github.com/buibuibui9527/cloudflare-workers-pseo-kv-starter) | Beispiel für Cloudflare Workers zur Reduzierung wiederholter KV-Schreibvorgänge (MIT). Eine Markierung in der Cache API gilt standardmäßig sechs Stunden im jeweiligen Rechenzentrum. Bei fehlerhaften Quelldaten kann der Worker den letzten gültigen Wert aus KV verwenden. | | Wird gewartet |
| [google-auth-edge](https://github.com/andyleeboo/google-auth-edge) | Abhängigkeitsfreie Web-Crypto-Bibliothek für Cloudflare Workers (MIT) für Google Cloud OAuth2, Cloud Run OIDC sowie Multi-Projekt-Prüfung von Firebase-ID-Tokens und Session-Cookies, mit KV-Caching und CI-Tests auf echtem `workerd`. | [npm](https://www.npmjs.com/package/google-auth-edge) | Wird gewartet |
| [apple-auth-edge](https://github.com/andyleeboo/apple-auth-edge) | Abhängigkeitsfreie Web-Crypto-Bibliothek für Cloudflare Workers (MIT) für Apple APNs, App Store Connect, StoreKit 2 JWS (angepinnte Apple Root CA-G3 x5c-Kette) und Sign in with Apple. | [npm](https://www.npmjs.com/package/apple-auth-edge) | Wird gewartet |
| [fcm-edge](https://github.com/andyleeboo/fcm-edge) | Edge-nativer Firebase-Cloud-Messaging-HTTP-v1-Client für Cloudflare Workers (MIT) mit KV-Token-Caching, begrenzter Parallelität beim Massenversand und Klassifizierung ungültiger Tokens. | [npm](https://www.npmjs.com/package/fcm-edge) | Wird gewartet |
| [cf-region-proxy](https://github.com/prdai/cf-region-proxy) | HTTP-Proxy für Cloudflare Workers und Durable Objects (Apache-2.0). Unterstützt Standorthinweise oder Vorgaben zum Rechtsraum. Ein Hinweis garantiert keinen bestimmten Ausgangsstandort. | | Wird gewartet |
| [drizzle-cloudflare-kv-cache-adapter](https://github.com/BitByBit-B3/drizzle-cloudflare-kv-cache-adapter) | Cloudflare-KV-Adapter für den Abfrage-Cache von Drizzle ORM (MIT). Implementiert die Cache-Schnittstelle von Drizzle für leselastige Abfragen auf Workers und D1, ohne zusätzliches Redis. | <https://drizzle-kv-cache.bbyb.dev/> | Wird gewartet |
| [cf-pr-preview-action](https://github.com/BitByBit-B3/cf-pr-preview-action) | GitHub Action, die für jeden Pull Request eine eigene Cloudflare-Vorschau erstellt (MIT), mit separatem Worker, D1, KV und R2. Führt Migrationen aus, kann Entwicklungsdaten synchronisieren und räumt beim Schließen des PR auf. | <https://cf-pr-preview.bbyb.dev> | Wird gewartet |
| [DutyMeter MCP Server](https://github.com/folkkey/dutymeter-mcp-server) | Selbst betreibbarer MCP-Server auf Cloudflare Workers (MIT). Schätzt Einfuhrzölle, Mehrwertsteuer und Gesamtkosten internationaler Bestellungen anhand von EZB-Wechselkursen. | <https://mcp.dutymeter.com/> | Wird gewartet |
| [crypto-cloudflare-agent](https://github.com/harbourlark/crypto-cloudflare-agent) | TypeScript-Agent für Marktdaten mit Cloudflare Agents SDK, Workers und Durable Objects (MIT). Ruft Geld- und Briefkurse mehrerer Börsen sowie Orderbücher von Hyperliquid ab und unterstützt Preisalarme. | | Wird gewartet |
| [TxGuard](https://github.com/idioma/txguard) | MCP-Dienst auf Cloudflare Workers (MIT) zur Simulation von EVM- und Solana-Transaktionen vor der Signatur mit Hinweisen auf mögliche Token-Risiken. Einige Abfragen sind kostenpflichtig. | | Wird gewartet |
| [SwapRail](https://github.com/idioma/swaprail) | Dienst für DEX-Kurse und Routing über mehrere Blockchains auf Cloudflare Workers (MIT). Liefert Token-Preise, Tauschangebote und Transaktionsparameter über MCP und REST. Einige Funktionen sind kostenpflichtig. | | Wird gewartet |

## Artikel

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [workers](https://igdux.com/workers) | Sammlung von hervorragenden Projekten auf Cloudflare Workers. | | Aktiv |
| [accelerate-and-secure-with-cloudflared](https://nova.moe/accelerate-and-secure-with-cloudflared/) | Ein Blog, der hauptsächlich lehrt, wie man Cloudflare Argo Tunnel (cloudflared) verwendet, um Ihre Website zu beschleunigen und zu sichern. | | Aktiv |
| [jsonbin](https://www.owenyoung.com/blog/jsonbin/) | Bereitstellung eines JSON as a Storage Service auf Cloudflare Workers. | | Aktiv |
| [cronbin](https://www.owenyoung.com/blog/cronbin/) | Bereitstellung eines Cron-Dienstes mit Dashboard auf Cloudflare Workers. | | Aktiv |
| [using-cloudflare-worker-proxy-google](https://xiaowangye.org/posts/using-cloudflare-worker-proxy-google/) | Verwendung von Cloudflare Worker als Proxy für Google-Sites. | | Aktiv |
| [Use-Cloudflare-Zero-Trust-protect-your-web-applications](https://jiapan.me/2023/Use-Cloudflare-Zero-Trust-protect-your-web-applications/) | Verwendung von Cloudflare Zero Trust zum Schutz Ihrer Webanwendungen. | | Aktiv |
| [Nextjs-app-router-with-cloudflare-r2](https://juejin.cn/post/7306723921717166131) | Wie man Cloudflare R2 Storage im app/ Verzeichnis von Next.js 13 verwendet. | | Aktiv |
| [cloudflare-webssh-zerotrust](https://josephcz.xyz/technology/network/cloudflare-webssh-zerotrust/) | Aufbau von WebSSH mit Cloudflare ZeroTrust. | | Aktiv |
| [Kostenlose CAPTCHA-Alternative](https://www.cloudflare.com/zh-cn/products/turnstile/) | Offizielles Produkt, kostenlose CAPTCHA-Alternative. | | Aktiv |
| [Nachrichten an Telegram über Cloudflare Page Functions senden](https://liujiacai.net/blog/2024/05/07/telegram-bot-functions/) | Dieser Artikel erklärt, wie man Seitenfunktionen als GitHub- | | Aktiv |
| [Erstellen einer Blog-AI-Zusammenfassung mit Cloudflare Workers](https://mabbs.github.io/2024/07/03/ai-summary.html) | Einführung der Blog-AI-Zusammenfassung mithilfe der Cloudflare Workers+Workers AI+D1-Datenbank.| | Aktiv |
| [RSS-Abonnement-Push-System mit Cloudflare Worker, Hono und Telegram Bot API bauen](https://calpa.me/blog/build-rss-subscription-push-system-with-cloudflare-worker-hono-telegram-bot-api/) | Ausführliche Anleitung zum Einsatz von Cloudflare Worker, Hono Framework und Telegram Bot API, um ein serverloses System zu bauen, das RSS-Feeds überwacht und Updates an Telegram-Kanäle pusht. Vollständig serverlos, geeignet für Einzelentwickler und kleine Teams, unterstützt geplante Aufgaben und Duplikatvermeidung. | |Aktiv|
| [ohstatus](https://github.com/oddinpay/ohstatus) | Formschöne Statusseite & Uptime-Monitor. Sofort einsatzbereit für den Produktivbetrieb. | <https://status.oddinpay.com/> | Aktiv |
| [Warum ist meine DNS-Änderung noch nicht sichtbar? (Chinesisch)](https://anagnoraxis.com/builds/network-check/dns-record-propagation/) | Vergleicht autoritative und rekursive DNS-Antworten anhand der Cloudflare-Dokumentation und unterscheidet zwischengespeicherte Einträge von Konfigurations- und Verbindungsproblemen. | | Aktiv |

## Sonstiges

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [silk-privacy-pass-client](https://chromewebstore.google.com/detail/silk-privacy-pass-client/ajhmfdgkijocedmfjonnpjfojldioehi) | Offizielles Cloudflare-Plugin zur Lösung häufiger CAPTCHA-Überprüfungen. Nach der Installation treten keine CAPTCHA-Überprüfungen mehr auf. | | Wird gewartet |
| [WARP-Clash-API](https://github.com/vvbbnn00/WARP-Clash-API) | Dieses Projekt ermöglicht es Ihnen, WARP+ über ein Abonnement zu nutzen, unterstützt Clients wie Clash, Shadowrocket usw. Das Projekt enthält eine Funktion zum Sammeln von WARP+ Traffic, sodass Ihr WARP+ Traffic nicht mehr begrenzt ist (jede 18 Sekunden 1GB Traffic), und es verfügt über eine IP-Optimierungsfunktion. Unterstützt Docker compose für eine einfache Ein-Klick-Bereitstellung, um Ihren eigenen WARP+ High-Speed-Knoten zu genießen! | | Wird gewartet |
| [ip-api](https://github.com/ccbikai/ip-api) | Schnelle Einrichtung einer Schnittstelle zur Abfrage von IP-Adressen und geografischen Informationen mit Cloudflare Workers / Vercel Edge / Netlify Edge. | <https://html.zone/ip> | Wird gewartet |
| [ChatGPT-Telegram-Workers](https://github.com/TBXark/ChatGPT-Telegram-Workers) | Einfache Bereitstellung Ihres eigenen Telegram ChatGPT-Bots auf Cloudflare Workers, mit detaillierten Video- und Textanleitungen, einfacher Aufbau, auch für Anfänger geeignet. | | Wird gewartet |
| [RSSWorker](https://github.com/yllhwa/RSSWorker) | RSSWorker ist ein leichtes RSS-Abonnement-Tool, das auf Cloudflare Worker bereitgestellt werden kann. | | Wird gewartet |
| [deeplx-for-cloudflare](https://github.com/ifyour/deeplx-for-cloudflare) | Bereitstellung von DeepLX auf Cloudflare. | <https://deeplx.mingming.dev/> | Wird gewartet |
| [sub_converter_convert](https://github.com/zzNeutrino/sub_converter_convert) | Tool zur Konvertierung von ssr/v2ray Abonnement-Links. | | Scheint nicht gewartet zu werden |
| [telegram-counter](https://github.com/iamshaynez/telegram-counter) | Ein Telegram-Backend, geschrieben mit reinem Cloudflare Worker und D1-Datenbank, praktisch für das Aufzeichnen von Check-ins jederzeit und überall. | | Scheint nicht gewartet zu werden |
| [Cloudflare-No-Tracked](https://github.com/fwqaaq/Cloudflare-No-Tracked) | Zum Entfernen von Tracking-Links von Bilibili und Xiaohongshu, auch verfügbar als tg bot Version | <https://notracked.fwqaq.us/> | Wird gewartet |
| [dnschecker](https://dnschecker.org/) | Von Cloudflare offiziell empfohlen, überprüft die DNS-Auflösung | | Aktiv |
| [blockedinchina](https://www.comparitech.com/privacy-security-tools/blockedinchina/) | Von Cloudflare offiziell empfohlen, überprüft, ob Domains in China blockiert sind | | Aktiv |
| [Serverless Cloud Notepad](https://github.com/s0urcelab/serverless-cloud-notepad) | Ein auf Cloudflare basierendes Cloud-Notepad, einfach einzurichten, praktisch für den temporären Texttransfer und unterstützt Markdown-Syntax und Verschlüsselung. | | Scheint nicht gewartet zu werden |
| [prisma-with-cloudflare-d1](https://www.prisma.io/docs/orm/overview/databases/cloudflare-d1) | Dieser Artikel beschreibt, wie Sie Prisma verwenden, um mit der Cloudflare D1-Datenbank zu interagieren. Zuerst werden die Grundkonzepte und die Architektur von Prisma vorgestellt, dann wird erläutert, wie Sie eine Verbindung zur Cloudflare D1-Datenbank herstellen und Abfragen durchführen. Abschließend werden einige praktische Tipps und Best Practices für die Verwendung von Prisma mit der Cloudflare D1-Datenbank bereitgestellt. | | Aktiv |
| [cohere2openai-cf-worker](https://github.com/ckt1031/cohere2openai-cf-worker) | Ein einfacher Cloudflare Worker, der die Cohere API in die OpenAI API umwandelt, kann leicht auf Cloudflare Workers bereitgestellt werden. | | Wird gewartet |
| [cohere2openai](https://github.com/beanqi/cohere2openai) | Cloudflare Worker, der die Cohere API in die OpenAI API umwandelt. | | Wird gewartet |
| [locnode](https://github.com/minlearn/locnode) | Selfhosted light federated community app läuft auf Cloudflare, die erste App dieser Art, die auf CF läuft. | <https://locnode.com/> | Wird gewartet |
| [Siri Ultra](https://github.com/fatwang2/siri-ultra) |Der Assistent läuft auf Cloudflare Workers und kann mit jedem LLM-Modell arbeiten.|  | In Wartung|
| [GitPush](https://github.com/fatwang2/gitpush) |Ein auf Cloudflare Workflow, Workers AI und Email Routing basierendes GitHub-Projekt-Update-Abonnement-Tool. Sie können GitHub-Projekte abonnieren und Benachrichtigungen per E-Mail mit KI-generierten Zusammenfassungen der Updates erhalten.| | In Wartung|
| [CloudFlare Radar](https://radar.cloudflare.com/scan) | Überprüfen Sie die Technologie-Stack einer Webseite. | | Wird gewartet |
| [wr.do](https://github.com/oiov/wr.do) | Ein auf Cloudflare basierendes Multi-Tenant-DNS-Verteilungssystem. Open-Source und bietet kostenlose DNS-Auflösung und Kurzlink-Generierung an. |  https://wr.do |Aktiv |
| [cloudflare-proxy-sites](https://github.com/seadfeng/cloudflare-proxy-sites) | Ein Cloudflare Workers-Web-Proxy mit Subdomain-Zugriffsmethode. | [Demo](https://www.proxysites.ai.serp.ing/) | Aktiv |
| [web-archive](https://github.com/Ray-D-Song/web-archive) | Basierend auf Cloudflare ist ein kostenloses Tool zum Archivieren und Teilen von Webseiten. Es enthält ein Browser-Plugin und einen Dienst, der auf Cloudflare-Seiten läuft. | https://github.com/Ray-D-Song/web-archive | Aktiv |
| [melody-auth](https://github.com/ValueMelody/melody-auth) | Ein OAuth- und Authentifizierungssystem basierend auf Cloudflare Workers, D1 und KV. | <https://auth.valuemelody.com/> | Aktiv |
| [Cloudflare-KV-Manager](https://github.com/som3canadian/Cloudflare-KV-Manager) | Das fehlende Tool für Ihre Cloudflare KV. Eine vollständigere und einfachere Lösung zum Verwalten von Cloudflare KV-Speicher. Enthält eine Weboberfläche und eine kleine Python-Bibliothek. | <https://kv-demo.somecanadian.com> | Aktiv |
| [CF-TOOLS](https://github.com/MainPoser/cf-tools) | Integrieren Sie gängige Entwicklungstools, KI-Assistenten usw. | <https://cf-tools.tianyao.qzz.io/> | Wird aktualisiert |
| [subpool-worker](https://github.com/illusionlie/subpool-worker) | Leichtgewichtiger Abonnement-Pool-Dienst zum Verwalten und Verteilen von Proxy-Abonnement-Links. |  | Aktiv gepflegt |
| [AWS-AccessBridge](https://github.com/Rexezuge-CloudflareWorkers/AWS-AccessBridge) | AWS Multi-Accounts-Verwaltung und Anmeldung | <https://aws-access-bridge.220cbb9e01920558e6d2862ebf66b298.workers.dev/> | Aktiv gepflegt |
| [Cloudflare-Clist](https://github.com/ooyyh/Cloudflare-Clist) | Ein alist-ähnlicher aggregierter Speicherverwaltungsdienst auf Basis von Cloudflare Workers | <https://down.ohyraw.qzz.io> | Aktiv gepflegt |
| [sync-your-cookie](https://github.com/jackluson/sync-your-cookie) | Browser-Erweiterung zum Synchronisieren von Cookies mit Cloudflare KV oder GitHub Gist. Unterstützt LocalStorage, Auto Merge und Auto Push Regeln für verschiedene Websites, protobuf-verschlüsselte Übertragung und Verwaltungspanel. | | Wird gewartet |
| [myip](https://github.com/hoa-js/examples/tree/master/myip) | IP-Informationserkennungs-Website basierend auf Cloudflare Workers. Unterstützt One-Click-Bereitstellung, erstellt mit hoajs. | <https://myip.hoa-js.com/> | Wird gewartet |
| [2fa](https://github.com/hoa-js/examples/blob/master/2fa/index.js) | 2FA-Generierungs-Website basierend auf Cloudflare Workers. Unterstützt One-Click-Bereitstellung, erstellt mit hoajs. | <https://2fa.hoa-js.com/> | Wird gewartet |
| [tempnote](https://github.com/hoa-js/examples/blob/master/tempnote/tempnote.js) | Temporäre Notiz-Website basierend auf Cloudflare Workers & KV. Generiert zufällige Notizadressen, responsives Design, unterstützt benutzerdefinierte Notizadressen, One-Click-Bereitstellung, erstellt mit hoajs. | <https://tempnote.hoa-js.com/> | Wird gewartet |
| [CloudNav-](https://github.com/sese972010/CloudNav-) | Navigation, die auf Cloudflare gehostet werden kann, mit Chrome-Plugin für One-Click-Bookmarking. Leichtgewichtige Navigation, fokussiert auf Praktikabilität. | | Wird gewartet |
| [memos-worker](https://github.com/souvenp/memos-worker) | Notizen- und Wissensbasis powered by Cloudflare. Vollständige Markdown-Unterstützung, Dateianhänge, öffentliche Freigabe, Telegram-Integration, leistungsstarke Organisation, Wissensbasis, hochgradig anpassbar, extreme Leistung und niedrige Kosten, Datensouveränität. | | Wird gewartet |
| [whisper_cloudflare](https://github.com/thun888/whisper_cloudflare) | Online-Audio-Transkriptionstool basierend auf Whisper-Modell, auf Cloudflare bereitgestellt. Konvertiert Audiodateien in Text und unterstützt SRT-Untertitelgenerierung. | | Wird gewartet |
| [micro-notepad](https://github.com/thun888/micro-notepad/) | Mini-Notizblock, Cloudflare-Worker-Implementierung von [pereorga/minimalist-web-notepad](https://github.com/pereorga/minimalist-web-notepad). | | Wird gewartet |
| [cf-page-publish-mcp](https://github.com/Actrue/cf-page-publish-mcp) | Cloudflare-Seitenveröffentlichungs-MCP-Tool, das HTML-Seiten auf Cloudflare Workers veröffentlichen kann. Kann über MCP mit KI verbinden. | | Wird gewartet |
| [ShotOG](https://github.com/nicepkg/shotog) | Open-Source OG-Bildgenerierungs-API auf Cloudflare Workers. 8 Vorlagen, Stapelgenerierung, benutzerdefinierte Schriftarten, Edge-Rendering ~50ms. | <https://shotog.2214962083.workers.dev> | Wird gewartet |
| [Keep My Claw](https://github.com/Ryce/keepmyclaw) | Verschlüsseltes Cloud-Backup-Tool für KI-Agenten, basierend auf Cloudflare Workers + D1 + R2. Unterstützt automatische geplante Backups, clientseitige AES-256-Verschlüsselung und Wiederherstellung auf jedem Gerät mit einem Befehl. Entwickelt für OpenClaw-Arbeitsbereiche. | <https://keepmyclaw.com> | Wird gewartet |
| [Cloudflare-WeChat-Notifier](https://github.com/krapnikkk/Cloudflare-WeChat-Notifier) | WeChat-Benachrichtigungsbrücke auf Basis von Cloudflare Workers + Hono + D1 + Queues. Unterstützt QR-Login, Webhook-Eingang, asynchrone Zustellung, Wiederholungen, Dashboard und Protokolle. | | Wird gewartet |
| [Voice to Instrument](https://voicetoinstrument.com?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Kostenloses KI-Tool, das Sprachaufnahmen in Instrumentalspuren wie Klavier, Gitarre oder Schlagzeug umwandelt. | <https://voicetoinstrument.com?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Wird gewartet |
| [TrySchedule](https://www.tryschedule.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Kostenloser Online-Zeitplanersteller, der ohne Anmeldung schnelle Planung und Freigabe von Zeitplänen ermöglicht. | <https://www.tryschedule.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Wird gewartet |
| [Period Calculator](https://www.aiperiodcalculator.com/) | KI-gestützter Zyklus- und Periodenrechner für Tracking, Vorhersagen und verwandte Informationen. | <https://www.aiperiodcalculator.com/> | Wird gewartet |
| [2FAuth Worker](https://github.com/nap0o/2fauth-worker) | Sicherheitsorientiertes 2FA/TOTP-Verwaltungssystem mit Unterstützung für Cloudflare Workers und Docker, inklusive PWA, Offline-Codes und Mehrkanal-Backups. | <https://2fauth.pp.ua> | Wird gewartet |
| [Nano Banana 2](https://nanobananas2.org) | KI-Bildstudio mit Cloudflare R2 und Turnstile für Prompt-basierte Bildgenerierung und Bildbearbeitung, einschließlich Werbung, Poster und E-Commerce-Visuals. | <https://nanobananas2.org> | Wird gewartet |
| [D2Down](https://d2down.com?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Kostenloses Hochgeschwindigkeits-Tool zum Herunterladen und Konvertieren von Online-Videos für YouTube, TikTok und weitere Plattformen. | <https://d2down.com?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Wird gewartet |
| [TOPUPlive](https://www.topuplive.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink) | Online-Aufladeplattform für Mobilfunk, Live-Dienste, Spiele und Geschenkkarten mit mehr als 3.000 Produktkategorien. | <https://www.topuplive.com/?utm_source=github&utm_medium=directory&utm_campaign=backlink> | Wird gewartet |
| [AI Maze Generator](https://github.com/s87343472/ai-maze-generator) | Online-Labyrinthgenerator und Spiel auf Cloudflare Workers mit 10 Labyrinthmodi, täglichen Herausforderungen, Ranglisten, benutzerdefinierter Generierung und PDF-Export. | <https://ai-mazegenerator.com> | Wird gewartet |
| [GetWeb](https://github.com/ZhangShengFan/GetWeb) | Online-Tool zum Verpacken von Webseiten als Windows-EXE mit Cloudflare Workers, GitHub Actions und Electron. Unterstützt benutzerdefinierte Icons, Build-Historie und mehrere GitHub-Tokens. | <https://jishuguai.cc.cd/> | Wird gewartet |
| [Slitherlinks](https://slitherlinks.com) | Kostenlose Online-Slitherlink-Plattform mit über 1900 Rätseln, täglichen Herausforderungen, globalen Ranglisten und Cloudflare Workers + D1 Stack. | <https://slitherlinks.com> | Wird gewartet |
| [Flashify](https://flashify.app?utm_source=github&utm_medium=directory&utm_campaign=backlink-2026q1) | KI-gestützte Lernplattform, die PDFs in hochwertige Anki-Karteikarten mit exportierbaren Decks umwandelt. | <https://flashify.app?utm_source=github&utm_medium=directory&utm_campaign=backlink-2026q1> | Wird gewartet |
| [OmniConvert](https://github.com/s87343472/omni-convert) | Kostenloser Online-Konvertierungsbaukasten auf Cloudflare Pages + Workers. Unterstützt Dateikonvertierung, Einheitenumrechnung, PWA, mehrsprachige Oberfläche und API/MCP-Zugriff. | <https://tools.sagasu.art> | Wird gewartet |
| [Dualmark](https://github.com/dodopayments/dualmark) | Open-Source-AEO-Infrastruktur (Answer Engine Optimization). Der `@dualmark/cloudflare`-Adapter umschließt jeden Upstream-Worker und liefert KI-Crawlern (GPTBot, ClaudeBot, PerplexityBot, +16 bekannte UAs) am Edge via HTTP-Content-Negotiation sauberes Markdown, Menschen erhalten HTML — gleiche URL, zwei Formate. Apache 2.0, mit npm provenance signiert. | <https://dualmark.dev> | Wird gewartet |
| [Agora Cosmica](https://github.com/chipmates/agoracosmica) | Bildungsplattform zum Selbsthosten auf Cloudflare Pages + 4 Workers (LLM-Proxy, Audio-Proxy, Community, Statistik) + R2. 30 historische Persönlichkeiten aus Philosophie, Wissenschaft, Kunst, Mystik und Aktivismus für Geschichten, Dialoge und Räte mit mehreren Persönlichkeiten. AGPL-3.0, BYOK-LLM, keine Tracking-Cookies, kein Profiling. | <https://agoracosmica.org> | Wird gewartet |
| [EdgeSonic](https://github.com/wuyilingwei/edgesonic) | Subsonic-kompatibler Musik-Streaming-Server, der vollständig auf Cloudflare Workers läuft, ohne dauerhaft laufenden Host. Metadaten liegen in D1 und Audio in R2, WebDAV / S3 werden ebenfalls als Speicher-Backends unterstützt; funktioniert mit nativen Clients wie DSub und Symfonium und bringt eine Weboberfläche zum Bearbeiten von Tags und Verwalten der Bibliothek mit. | <https://edgesonic-demo.wuyilingwei.workers.dev> | Wird gewartet |
| [Renewlet](https://github.com/zhiyingzzhou/renewlet) | Selbstgehostetes Abonnement-Ledger mit Verlängerungserinnerungen, wiederkehrenden Zahlungen, Budgets, Kalender-Feeds, öffentlichen Statusseiten und Mehrkanal-Benachrichtigungen. Bereitstellung auf Cloudflare Workers + D1 + R2 + Cron Triggers, Docker wird ebenfalls unterstützt. | <https://demo.renewlet.cc/><br>Demo: `demo@renewlet.local` / `renewlet-demo` | Wird gewartet |
| [EdgeEver](https://github.com/tianma-if/edgeever) | Serverless Open-Source-Evernote-Alternative auf Cloudflare Workers + D1 + R2. Null Server, im Free-Tier hostbar, klassisches Drei-Spalten-Layout, MCP/AI-Agenten, Multi-Geräte-Sync, Web Clipper und native Clients. | <https://demo.edgeever.org> | Wird gewartet |
| [EdgeChat](https://github.com/aozorae/Edgechat) | Leichtgewichtiges Chat-System auf Basis von Cloudflare Workers + Durable Objects + D1 + KV + R2, mit öffentlichen/privaten Gruppen, Direktnachrichten, Echtzeit-Messaging, Datei-Uploads, Admin-Dashboard und bidirektionaler Telegram-Anbindung. | <https://edgechat-demo.wcjxxgaq.workers.dev> | Wird gewartet |
| [mdgate/converters](https://github.com/mdgate/converters) | Reine TypeScript-Konverter fuer DOCX, PDF, Office, iWork, HWP, E-Mail und 150+ Dateitypen. Laeuft in Cloudflare Workers, Node und Browsern. Kein Python, kein WASM, keine nativen Addons. | <https://convert.mdgate.dev> | Wird gewartet |
| [Plinth](https://github.com/soulpool90-png/plinth) | Open-core Forms, Catch und Schema auf Cloudflare Workers + D1. | <https://plinthrun.com> | Wird gewartet |
| [Open Bio Page](https://github.com/open-bio-page/open-bio-page) | White-Label-Link-in-Bio-Seiten: eine JSON-Datei pro Person, vorgerendert als statische Seiten auf GitHub Pages, mit einer Admin-API, die standardmäßig auf Cloudflare Workers (Free-Plan) läuft. MIT-lizenziert, ohne kostenpflichtigen Tarif. | <https://openbio.page/> | Wird gewartet |
| [RedirectForge](https://redirectforge.thememend.com/) | Kostenloses Web-Tool, das Redirect-Regeln zwischen Apache .htaccess, nginx, Netlify, Vercel, Next.js und Cloudflare (Bulk Redirects CSV / Pages _redirects) konvertiert, plus einen Shopify-Redirect-CSV-Linter. Läuft auf Cloudflare Workers; keine Anmeldung nötig. | <https://redirectforge.thememend.com/> | Aktiv |
| [SuperCI](https://github.com/supercorp-ai/superci) | Führt GitHub Actions im eigenen Cloudflare-Konto aus: ein Container pro Job und ein Worker als Steuerung. Unterstützt auch AWS und Modal. MIT-Lizenz. | <https://superci.dev/> | Wird gewartet |
| [Fullbleed](https://github.com/fullbleed-engine/fullbleed-node) | Erzeugt PDFs aus HTML/CSS oder Komponenten in Cloudflare Workers mit gebündelter WebAssembly-Engine und Schriften. Enthält eine bearbeitbare Rechnungsvorlage und Ausgabeprüfungen. MIT-Lizenz. | <https://docs.fullbleed.dev/guides/cloudflare-pdf/> | Wird gewartet |
| [Replayowl](https://github.com/replayowl/replayowl) | Selbst gehostete Aufzeichnung und Wiedergabe von Website-Sitzungen auf Cloudflare Workers. Sitzungsdaten in D1/Postgres, Aufzeichnungen in R2/S3 und Maskierung von Eingaben im Browser. AGPL-3.0. | <https://replayowl.com/> | Wird gewartet |
| [Bibo](https://github.com/Peiiii/bibo) | Selbst gehosteter persönlicher KI-Arbeitsbereich: Chat, Aufgaben und Dateien auf Workers/Durable Objects, Linux-Sandboxes bei Bedarf und dauerhafte Dateien in R2. Erfordert Workers Paid und Sandbox/Containers. | <https://bibo.bot> | Wird gewartet |
| [万象棋谱 WXHub](https://wxq.whatsyour.fun) | Inoffizielle Spielhilfen für Honor of Kings: ACE auf Cloudflare: Helden- und Gegenstandsübersichten, Team-Editor, Aufstellungssimulator und Buff-Lexikon. Kostenlos und ohne Anmeldung. | <https://wxq.whatsyour.fun> | Wird gewartet |
| [cfpanel](https://github.com/pxhzaii/cfpanel) | Browser-Verwaltungsoberfläche auf Cloudflare Pages für DNS, Workers/Pages, KV, R2, D1 und API-Tokens sowie Ressourcenbindungen, Umgebungsvariablen und erneute Bereitstellung. |  | Wird gewartet |
| [inst-cf](https://inst.sh) | Werkzeug zur Systemneuinstallation mit einer Bereitstellungsvorlage für eine Verwaltungsoberfläche auf Cloudflare Workers und dem Installationsskript inst.sh. | <https://inst.sh> | Wird gewartet |
| [cf-work-deployer](https://github.com/happymy/cf-work-deployer) | Stellt öffentliche GitHub-Projekte aus dem Browser auf Cloudflare Workers bereit, liest die Konfiguration und erstellt KV/D1/R2-Ressourcen. Mit Versionsverlauf und Rollback; selbst hostbar und ohne lokale Wrangler-Installation. | <https://dp.heipi.dpdns.org/> | Wird gewartet |
| [CF Manager](https://github.com/hefy2027/cf-manager) | Cloudflare-Verwaltung für mehrere Konten mit Workers/Pages, DNS, KV/D1/R2, Workers AI und Browser Rendering. Mit selbst gehostetem Express- oder Pages/Hono-Backend und OpenAI-kompatibler API. MIT-Lizenz. | <https://mgrcf.pages.dev/admin/> | Wird gewartet |
| [CloudSSH](https://github.com/newbietan/CloudSSH) | Web-SSH-Terminal auf Workers, Durable Objects und TCP Sockets mit Sitzungstabs, Schlüsselauthentifizierung, SFTP/trzsz, Sprungservern und KI-Betriebsassistent mit menschlicher Bestätigung. | <https://ssh.newbietan.cn> | Wird gewartet |
| [ai-token-checkin-workers](https://github.com/DewellNaa/ai-token-checkin-workers) | Automatisiert tägliche Check-ins für KI-Programmierassistenten mit Cloudflare Workers, Cron und KV sowie OAuth-Token-Erneuerung, Feishu-Benachrichtigungen und Statusprüfungen. MIT-Lizenz. | <https://github.com/DewellNaa/ai-token-checkin-workers> | Wird gewartet |
| [Waflare](https://github.com/ridloabelian/waflare) | Selbst gehostetes WhatsApp-OS auf einem einzelnen Cloudflare Worker + Durable Objects + D1 ohne Laufzeitabhängigkeiten: 24h-CRM-Posteingang, Dual-Mode-MCP-Server mit 28 Tools (Streamable HTTP + stdio/Glama), Workers AI Whisper/TTS-Sprachpipeline und Cloudflare Plexi E2EE Key-Transparency-Auditor. MIT-Lizenz. | <https://ridlo.id/waflare> | Wird gewartet |
| [siteprobe](https://github.com/saimulft/siteprobe) | Abhängigkeitsfreier Security-Header-Checker und Website-Scanner mit rund 100 Prüfungen zu Sicherheit, SEO und Geschwindigkeit; läuft als CLI oder Bibliothek auf Cloudflare Workers, Node, Deno und Bun. | <https://oss.saimulislam.com/siteprobe/> | Wird gewartet |
| [redirect-lint](https://github.com/saimulft/redirect-lint) | Prüft Redirect-Ketten in `_redirects`-Dateien von Cloudflare Pages: findet Schleifen, Ketten und Konflikte und verkürzt jede Kette auf einen Sprung. | <https://oss.saimulislam.com/redirect-lint/> | Wird gewartet |
| [ploq-server](https://github.com/specialith/ploq-server) | Sync-Server für Ploq, Echtzeit-Zusammenarbeit für MuseScore. Ein Worker, ein Durable Object pro geteilter Partitur, D1 für Konten und R2 für die Partituren; mehrere Personen bearbeiten dieselbe Partitur gleichzeitig und sehen die Cursor der anderen. Deploy-to-Cloudflare-Button. AGPL-3.0-Lizenz. | <https://ploq.app> | Wird gewartet |
| [edge-funnel](https://github.com/ridloabelian/edge-funnel) | Serverlose First-Party-Content-Attribution und Same-Age-Kohortenanalyse (D+1/D+3/D+7) auf Cloudflare Workers + D1 + Cron Triggers. Cookie-freies Tracking mit <10ms Smart-Redirects, <2KB Collector-Skript und Umsatz-Attribution per Webhook. MIT-Lizenz. | | Wird gewartet |
| [edge-anything](https://github.com/ridloabelian/edge-anything) | Agentische Migrations- und Verhaltensparitäts-Engine für den Umzug bestehender Backends auf Cloudflare Workers, D1, KV, R2, Queues und Containers mit Nachweis gleicher Funktionalität. Ohne Laufzeitabhängigkeiten, inkl. CLI, MCP-Server und Agent Skills. MIT-Lizenz. | | Wird gewartet |
| [Ads Autonomous CLI](https://github.com/ridloabelian/ads-autonomous-cli) | Autonomer Multi-Agenten-KI-Marketingassistent auf Cloudflare Pages, Workers und Workers AI. Analysiert die Meta Ads Library mit 4 parallelen KI-Agenten (Copywriter, Analyst, Strategist, Auditor) in einem Web-Dashboard. MIT-Lizenz. | <https://main.ads-dashboard-4ce.pages.dev> | Wird gewartet |
| [Sentient Gateway](https://github.com/xyro-nyx/sentient/tree/main/gateway) | Kostenloses AI-Inference-Gateway auf Cloudflare Workers + KV (MIT-Lizenz), kompatibel mit OpenAI, Anthropic und MCP (18 Tools) ueber 20+ Free-Tier-Anbieter mit automatischem Quota-Swap, Headroom-Balancing und Cron-Wiederherstellung. | <https://thesentientproject.github.io/> | Wird gewartet |
| [FreeWeave](https://github.com/xjvmdutl/freeweave) | Open-Source-CLI (MIT), die Frontend, Backend, Datenbank, Speicher und Queues aus einer `stack.yaml` auf die Gratis-Pläne von Cloudflare (Workers, D1, R2, Queues, Durable Objects) und anderer Clouds verteilt, deployt und verbindet und vor dem Erreichen eines Gratis-Limits warnt. `npx freeweave demo` läuft ohne Konto. | <https://xjvmdutl.github.io/freeweave/> | Wird gewartet |
| [Hatch MCP](https://github.com/wized2/Hatch) | Selbst gehosteter Remote-MCP-Server auf deinem eigenen Cloudflare Worker mit KV: eigene Tools (Text oder HTTPS-API) über eine passwortgeschützte Admin-Seite hinzufügen, ohne neu zu deployen. Mit Notizen, Web-Abruf und GitHub-Tools. MIT-Lizenz. |  | Wird gewartet |
| [Second Brain](https://github.com/rahilp/second-brain-cloudflare) | Open-Source-MCP-Speicherserver (MIT), der in deinem eigenen Cloudflare-Konto auf Workers, D1 und Vectorize läuft. Einmal speichern und in Claude, ChatGPT, Cursor oder jedem MCP-Client wieder abrufen. | <https://www.thesecondbrain.dev> | Wird gewartet |
| [Alook](https://github.com/alookai/alook) | Open-Source-Teamchat (Apache-2.0) mit Kanälen, Direktnachrichten und optionaler Anbindung lokaler Programmierassistenten. Der Betrieb auf Cloudflare Workers mit Durable Objects, D1 und R2 erfordert einen kostenpflichtigen Workers-Tarif. | <https://alook.ai> | Wird gewartet |
| [Gatewall Audit Verify](https://github.com/ModyAssociates/gatewall-audit-verify) | CLI und ESM-Bibliothek unter MIT-Lizenz zur Offline-Prüfung täglicher NDJSON-Auditprotokolle, die Cloudflare Workers in R2 speichern. Prüft die Hashkette, die Reihenfolge der Zeitstempel, Mandantenkennungen und unzulässige Felder. | <https://gatewall.io> | Wird gewartet |
| [2FA](https://github.com/wuzf/2fa) | Selbst gehosteter Open-Source-Authenticator (MIT) auf Cloudflare Workers und KV. Unterstützt TOTP, HOTP, Steam Guard, automatisches Ausfüllen im Browser, Offline-Nutzung und externe Backups. | <https://2fa-dev.wzf.workers.dev><br>Demo-Passwort: `2fa-Demo.`<br>**Öffentliche Demo. Keine echten Schlüssel eingeben.** | Wird gewartet |
| [Cookoff Champs](https://github.com/hostedinthebarn/cookoffchamps) | Open-Source-App (MIT) für Blindabstimmungen bei Kochwettbewerben in der Familie: Der Veranstalter fotografiert jedes Gericht und druckt ein QR-Poster, die Gäste scannen es und stimmen ab, ohne zu wissen, wer was gekocht hat. Danach werden die Plätze drei, zwei und eins enthüllt. Basiert auf Workers, D1, R2 und Turnstile; eine eigene Kopie lässt sich selbst bereitstellen. | <https://cookoffchamps.com> | Wird gewartet |
| [Seonix free SEO tools](https://seonix.ai/tools) | 14 kostenlose SEO-Tools ohne Anmeldung, mit OpenNext auf Cloudflare Workers bereitgestellt. Sie prüfen Weiterleitungen, Sitemaps, strukturierte Daten und den Zugriff von KI-Crawlern und erstellen robots.txt und llms.txt. Kein öffentlicher Quellcode für den Dienst gefunden. | <https://seonix.ai/tools> | Wird gewartet |
| [VideoTranslator.org](https://videotranslator.org/) | Videoübersetzung und Synchronisation auf Cloudflare Workers, Workers AI, D1 und R2. Der [SRT-Übersetzer](https://videotranslator.org/tools/srt-translator) übersetzt ohne Anmeldung 50 Untertitel, mit kostenlosem Konto 500 pro Datei. Für vollständige Videos sind Guthaben oder ein Monatsabo erforderlich. Kein öffentlicher Quellcode für den Dienst gefunden. | <https://videotranslator.org/> | Wird gewartet |
| [zero-fee-storefront-kit](https://github.com/chaladshop/zero-fee-storefront-kit) | Werkzeuge für Shops mit digitalen Produkten. Die MIT-Version enthält ein Beispiel für Cloudflare Workers, ein D1-Schema, eine Python-CLI und einen MCP-Server zur Prüfung von Produktkatalogen und Stripe-Webhooks. Der vollständige Checkout, signierte Downloads und der E-Mail-Versand erfordern die kostenpflichtige Version. | <https://www.chaladshop.store> | Wird gewartet |
| [Paper Generals](https://github.com/hehehai/papergenerals) | Xiangqi, Schach und Shōgi im Browser. Cloudflare Workers und Durable Objects verwalten die Spielräume in Echtzeit. Der Code steht unter Apache-2.0. Für Grafiken und weitere Materialien gelten eigene Bedingungen. | <https://papergenerals.com> | Wird gewartet |
| [Shengyu](https://github.com/HuaBofeng/neteasemusic-cloudflare) | Inoffizieller Webclient für NetEase Cloud Music auf Cloudflare Workers mit statischen Inhalten, Suche und Wiedergabelistenverwaltung. Nutzt standardmäßig eine externe API eines Drittanbieters. | <https://music.blueni.dpdns.org/> | Wird gewartet |
| [FlareTune](https://github.com/arctan303/FlareTune) | Persönlicher Musikserver auf Cloudflare Workers. D1 indexiert die Musikbibliothek, ein privater R2-Bucket speichert Audiodateien und Cover. | <https://flaretune.arcinks.com/> | Wird gewartet |
| [Brave Sync Server](https://github.com/zlylong/brave-sync-server) | Selbst gehosteter Synchronisierungsserver für den Brave-Browser auf Cloudflare Workers. Jede Synchronisierungskette nutzt ein eigenes Durable Object mit SQLite. | | Wird gewartet |
| [BetterRewards](https://github.com/betterrewards/betterrewards) | Partnerprogramm-Verwaltung für SaaS und mobile Apps (MIT). Berechnet Provisionen aus bestätigten Zahlungen und unterstützt Auszahlungen per PayPal oder Wise sowie CSV-Exporte zur manuellen Bearbeitung. Für den Eigenbetrieb sind ein kostenpflichtiger Workers-Tarif und PostgreSQL nötig. Eine gehostete Version ist kostenpflichtig erhältlich. | <https://betterrewards.network> | Wird gewartet |
| [social0-cf](https://github.com/indiefleet/social0-cf) | Plant Beiträge für Bluesky, X, LinkedIn, Threads, Instagram, Facebook-Seiten und TikTok für eine Person. Läuft auf Cloudflare Workers mit D1, R2 und Durable Objects (AGPL-3.0). R2 erfordert eine hinterlegte Zahlungskarte. Beiträge über die X-API kosten zusätzlich. | [Anleitung zum Selbsthosten](https://docs.social0.app/docs/self-host) | Wird gewartet |
| [willtoon-service](https://github.com/willtoon-app/willtoon-service) | Der Code hinter willtoon.com, einer Website, die Comics übersetzt und die Übersetzung wieder in die Seite setzt (AGPL-3.0). Die API und das Relay für KI-Agenten laufen auf Cloudflare Workers, mit einem Durable Object pro Nutzer; R2 speichert Projekte, die bereits im Browser verschlüsselt wurden. Die GPU-Arbeit läuft auf Modal, die Konten auf Supabase. Öffentlich zum Lesen und Prüfen, nicht für eine Ein-Klick-Bereitstellung. Jeden Monat kostenlose Credits; weitere Credits kosten Geld. | <https://willtoon.com> | Wird gewartet |


## Tutorials

| Name | Merkmale | Online-Adresse | Status |
| --- | --- | --- | --- |
| [cloudflare-quickstart](https://github.com/zgimszhd61/cloudflare-quickstart) | Ein Schnelleinstiegsführer, der Ihnen hilft, mit Cloudflare Workers zu beginnen. | | Wird aktualisiert |
| [cloudflare-tunnel](https://dmesg.app/cloudflare) | Eine Reihe von technischen Blogs darüber, wie man Cloudflare Zero Trust verwendet, um ein großes internes Netzwerk zu erstellen und Probleme mit blockierten Servern zu lösen. | | Wird aktualisiert |
| [cloudflare-worker-gmail-resend-enterprise-email](https://cleanclip.cc/zh/developer/cloudflare-worker-gmail-resend-enterprise-email) | Cloudflare + Gmail + Resend: Holen Sie sich in zehn Minuten ganz einfach eine kostenlose Firmen-E-Mail. |  | Wird aktualisiert |
| [Cloudflare setup and troubleshooting guide (Korean)](https://futureinfra.ai/blog/cloudflare) | Koreanische Anleitung zu DNS, Proxy und TLS bei Cloudflare sowie zur Prüfung von Fehlern 520–526 und der Verbindung zum Ursprungsserver. | <https://futureinfra.ai/blog/cloudflare> | Wird gewartet |
| [Durable Objects Party Room Pattern](https://gist.github.com/victorjones2027/1be7f9a1f58ebbac0668277c38b3212a) | Referenzmuster für rundenbasierte Echtzeit-Partyräume mit Cloudflare Durable Objects WebSocket Hibernation und SQLite-Snapshots, inklusive Reconnect-Schutz, 2-Stunden-Alarm-TTL-Bereinigung und maskierter Broadcasts. | <https://imposter.pikugo.com/> | Wird gewartet |

## Gruppe

[Eine Gruppe](https://t.me/indiehackertools)

## Mitwirkende

<a href="https://github.com/zhuima/awesome-cloudflare/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=zhuima/awesome-cloudflare" />
</a>

## Sternenhistorie

[![Sternverlauf Diagramm](https://api.star-history.com/svg?repos=zhuima/awesome-cloudflare&type=Timeline)](https://star-history.com/#zhuima/awesome-cloudflare&Timeline)
