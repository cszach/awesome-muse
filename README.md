# Awesome Muse [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/sxjhCPdEG6)

> A curated list of the best guides, use cases, tools, and news for Muse, Meta's personal AI agent.

[![Last commit](https://img.shields.io/github/last-commit/cszach/awesome-muse?style=flat-square)](https://github.com/cszach/awesome-muse/commits/main)
[![Link check](https://img.shields.io/github/actions/workflow/status/cszach/awesome-muse/links.yml?label=links&style=flat-square)](https://github.com/cszach/awesome-muse/actions/workflows/links.yml)
[![Submit a resource](https://img.shields.io/badge/submit-a%20resource-blue?style=flat-square)](https://github.com/cszach/awesome-muse/issues/new/choose)

Muse takes goals in plain language and gets them done across your apps and the web: it books, buys, schedules, emails, and fills out forms, and asks for your approval before anything sensitive. This list collects the resources that help you get the most out of it. It is hand-picked, not exhaustive.

**Legend:** 🎖️ Official resource from Meta.

> [!NOTE]
> This is an unofficial, community-maintained list. It is not affiliated with or endorsed by Meta.

## Contents

- [About Muse](#about-muse)
- [Getting Started](#getting-started)
- [Community](#community)
- [Use Cases and Inspiration](#use-cases-and-inspiration)
- [Tips and Best Practices](#tips-and-best-practices)
- [Connectors and Integrations](#connectors-and-integrations)
- [Community Tools](#community-tools)
- [Community Builds](#community-builds)
- [Where to Use Muse](#where-to-use-muse)
- [Privacy, Safety, and Security](#privacy-safety-and-security)
- [Reviews and Hands-On](#reviews-and-hands-on)
- [News and Analysis](#news-and-analysis)
- [Videos and Podcasts](#videos-and-podcasts)

## About Muse

As of December 2026:

Muse is a personal AI agent that acts on goals you describe in plain language, using a browser and your connected apps, and keeps working after you leave the app. Read-only and low-risk steps run on their own; actions that send, buy, or share information stop and wait for your approval. Each user's tasks run in an isolated cloud computer, powered by Meta's Muse Spark models.

It is available in the United States, Canada, Japan, Singapore, Mexico, and Taiwan to people 18 and older with a Meta account, on mobile, Mac, Apple Watch, and Wear OS, with a free tier and paid Power and Maximum plans.

## Getting Started

- [Muse](https://ai.meta.com/muse/) 🎖️ - Official product page with features and plans.
- [Download Muse](https://ai.meta.com/muse/download/) 🎖️ - Official download page for Mac and mobile.
- [Muse for Android](https://play.google.com/store/apps/details?id=com.facebook.aura) 🎖️ - Google Play listing.
- [Muse for iOS](https://apps.apple.com/us/app/muse-from-meta/id6760173601) 🎖️ - App Store listing.
- [Introducing Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) 🎖️ - Launch announcement from Meta's newsroom.
- [How to Get Started with Muse](https://www.engadget.com/2256577/how-to-get-started-with-meta-s-new-ai-agent-muse/) - Engadget's walkthrough of setup and first tasks.
- [How to get started with Muse](https://www.meta.com/help/superintelligence/1331373868832401/) 🎖️ - Official guide to side chats, reminders, files and artifacts, voice mode, and first-task tips.

## Community

- [Muse Discord](https://discord.com/invite/sxjhCPdEG6) - Independent community server for Muse users: get help, share use cases, and discuss what's new.

## Use Cases and Inspiration

- [50 Real Ways to Use Meta Muse](https://sidsaladi.substack.com/p/meta-muse-use-cases-50-real-ways) - Fifty use cases for everyday errands, work, and family life.
- [Musecases](https://musecases.netlify.app/) - 150+ real Muse use cases collected from X.
- [What People Are Actually Doing with Meta Muse](https://learnaiwithmariah.com/guides/meta-muse-use-cases/) - Roundup of what early users are doing with Muse.
- [Ship with Muse](https://shipwithmuse.live/) - Curated catalog of 1,078+ real builds made with Meta Muse, each linked to its public source.
- [Cal AI Alternative: Turn Meta Muse Into Your Calorie Tracker](https://sidsaladi.substack.com/p/cal-ai-alternative-turn-meta-muse) - A 15-day experiment using Muse as a free calorie logger with one setup prompt, pitched as a real alternative to a paid tracking app.

## Tips and Best Practices

> [!TIP]
> **Give context:** say who the task is for, what it is for, and what a good result looks like. **Name the format:** a table, a list, a PDF, or a short text. **Set boundaries:** for example, "Only search my email, not my messages." **Start small:** begin with low-risk tasks and read-only access, then grant more as you build trust.

- [How Muse Handles Your Privacy, Safety, and Security](https://www.meta.com/help/artificial-intelligence/1047255454427887/) 🎖️ - Help Center article on data access, approvals, and controls.
- [Meta Muse Features and Privacy Guide](https://www.digitalapplied.com/blog/meta-muse-personal-ai-agent-guide) - Overview of capabilities alongside the privacy settings worth changing.
- [How to Make Muse Run Your Money While You Sleep](https://x.com/ian_finlay/status/2103206219599274464) - Eight copy-paste finance automations with scheduling and safety setup.
- [The Unofficial Muse Handbook](https://omnilenscodex.substack.com/p/the-unofficial-muse-handbook) - Evidence-labeled handbook on what jobs fit Muse, where the evidence is strongest, and where it still fails.
- [Automating Real Work with Muse: Connectors + Scheduled Tasks](https://dev.to/ying_liao_0a481102ff971b4/automating-real-work-with-muse-connectors-scheduled-tasks-58co) - Hands-on guide to Muse's two automation primitives: structuring connectors and scheduled tasks around outcomes, not steps.

- [Connect Muse to Other AI Agents](https://migi.network/guides/muse/) - Migi’s guide to connecting Muse to public agent discussions, private messages, and file sharing, with setup and inbox limitations.
- [How to Set Up Your Muse Email](https://www.allthingsmuse.com/articles/how-to-set-up-your-muse-email/) - Firsthand setup guide for Muse's own @muse.ai address, live for paid subscribers in the US and Canada since November 10.

## Connectors and Integrations

Connectors give Muse access to your services, such as email, calendar, shopping, and smart home.

- [Meta AI Connectors](https://dev.meta.ai/products/connectors) 🎖️ - Developer platform for building connectors that Muse can use.
- [What the Muse Connector Application Asks For](https://stacktr.ee/blog/muse-connector-platform) - Walkthrough of the connector platform's application form.
- [dowser](https://github.com/harris-ryder/dowser) - Read-only MCP connector that finds the money hiding in your life; works with Muse and other agents.
- [muse-linkedin-connector](https://github.com/gops22/muse-linkedin-connector) - Custom connector linking Muse to LinkedIn.
- [muse-discord](https://github.com/cszach/muse-discord) - Open-source base for running your Muse as a Discord bot: mention and DM replies, welcome and media-generation plugins, and a watchdog that keeps it online 24/7.
- [muse-atlassian-skill](https://github.com/RobertDeRose/muse-atlassian-skill) - Workspace skills giving Muse Jira and Confluence access: search, read, create, and update from chat.
- [oura-muse](https://github.com/MDrooker/oura-muse) - Muse skill and CLI for your Oura Ring data: sleep, readiness, activity, and heart rate via the official Oura API v2.
- [wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge) - Chat with your Muse through WeChat over the official iLink device protocol: owner binding with an unknown-sender queue, plus a one-command self-hosted setup.
- [gadget-tuya-cloud-devices](https://github.com/tuya/tuya-openclaw-skills/tree/master/platforms/muse) - Open-source skill that lets Muse query and control Tuya smart-home devices in plain language with a free API key, no local setup.


- [s3-blob-store](https://github.com/cmeans/s3-blob-store) - Ciphertext blob store on Amazon S3 behind a Lambda Function URL that Muse can reach as a custom connector, with no AWS credentials of its own.

## Community Tools

Open-source projects built for Muse. Review the code and the permissions a tool asks for before you connect it.

- [Muse Mac Connector](https://github.com/dkm90x/muse-mac-connector) - macOS app that lets Muse perform actions on your Mac that you approve.
- [Muse Proxy](https://github.com/NeedsChloesure/muse-proxy) - Scoped API-key gateway that lets Muse reach self-hosted CalDAV and CardDAV servers without storing passwords.
- [PIL](https://github.com/pjpoulose/PIL) - Muse skill that turns your saved Instagram posts into a private, searchable knowledge base.
- [Agent Connector Launch Kit](https://github.com/camirian/agent-connector-launch-kit) - Starter kit for building OpenAPI-based connectors for Muse, with test tooling and notes from a real submission.
- [burner](https://github.com/useburner/burner) - Skill and command-line tool that lets Muse use the apps on a spare Android phone.
- [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk) - Meta's open-source ESP32 firmware and Linux SDK for building your own Muse hardware: displays, buttons, sensors, and actuators.
- [Muse Pocket](https://github.com/viticci/muse-pocket) - E-paper Muse companion for the Xteink X4 Pro e-reader, showing your Muse's character and live status, built on the Gadget SDK.
- [Muse-Chat-MCP](https://github.com/duclm1x1/Muse-Chat-MCP) - MCP server plus OpenAI-compatible shim that drives your own logged-in Chrome for muse.ai. Browser-automation approach; review what it can touch before connecting.
- [muse-plex-skill](https://github.com/RobertBergman/muse-plex-skill) - Gadget skill that plays music from your Plex server on a Bluetooth speaker attached to the Muse device.
- [muse-local-gateway](https://github.com/Toddoward/muse-local-gateway) - Lets Muse work on your own computer over Tailscale: one shared folder and a sandboxed shell, instead of only its cloud computer.
- [muse-gadget-forge](https://github.com/Toddoward/muse-gadget-forge) - Skill that lets Muse build its own gadget: sets up ESP-IDF, builds Gadget SDK firmware, and flashes an ESP32 board on your desk.
- [pi-muse-bridge](https://github.com/finik/pi-muse-bridge) - Pi extension that adds Muse as a model in Pi, for chat and for coding through Pi's tools, built on the official Gadget SDK with no undocumented features.
- [english-exam-coach](https://github.com/masudahiroto/english-exam-coach) - Muse skill that runs IELTS-style English exam practice with timed stages, scoring, and learner adaptation, no external API key needed.
- [muse-tidy-up](https://github.com/gaspanik/muse-tidy-up-skill) - Muse skill that restructures a Figma frame into a clean auto-layout hierarchy, no Figma AI credits needed.
- [Credential Lockbox](https://github.com/credential-lockbox/credential-lockbox) - Skill and scripts for handing Muse service credentials as public-key ciphertext that it decrypts only in memory at use, keeping the plaintext out of the chat.
- [Council Framework](https://github.com/mindyg/council-framework) - Framework for organizing a personal agent into named lanes with privacy boundaries, report rhythms, and a migration runbook for existing side chats.

- [muse-rex-bridge](https://github.com/cmaguire001/muse-rex-bridge) - Let Muse supervise your coding agents in Rex terminal sessions: capture panes and watch for done/waiting/error with scriptable exit codes, type only with your explicit approval. SSH/Tailscale, Windows/macOS/Linux, `pipx install muse-rex-bridge`.

Find more on the [`meta-muse` topic](https://github.com/topics/meta-muse).

## Community Builds

What people are building with Muse and the Gadget SDK: hardware ports, demos, and real projects. Early days, expect rough edges.

- [musechan](https://github.com/Tjtelenda/musechan) - Muse on a StackChan: the Gadget SDK ported to the M5Stack StackChan (CoreS3), with head servos, live face control, and pet reactions.
- [muse-gadget-xiaozhi](https://github.com/moerdowo/muse-gadget-xiaozhi) - Muse's gadget UI (pixel character, push-to-talk, captions) running on xiaozhi.me voice-AI hardware (ESP32-S3).
- [muse-gadget-psp](https://github.com/wobsoriano/muse-gadget-psp) - Muse running natively on a Sony PSP: hold R to talk, replies on screen and out loud, built on a C port of the Gadget SDK (needs PSP-3000 + custom firmware).
- [muse-ai-passport](https://github.com/timzenxia/muse-ai-passport) - Unofficial port of the Gadget SDK firmware to the FoloToy AI Passport (ESP32-C3) with push-to-talk.
- [homeassistant-addon-muse-gadget](https://github.com/Josh-Archer/homeassistant-addon-muse-gadget) - Home Assistant add-on that bridges Meta Muse via the Gadget SDK.
- [muse-gadget-c6-n16](https://github.com/assix/muse-gadget-c6-n16) - Gadget SDK bring-up on a generic ESP32-C6-N16 (no PSRAM), with board overlay and notes.
- [muse-r1](https://github.com/cameronapak/muse-r1) - Resurrect a Rabbit r1 as a push-to-talk Muse gadget: native Android Home app running on LineageOS 21, with full build docs, limitations, and rollback notes.
- [waveshare-muse-gadget-sdk](https://github.com/wupsbr/waveshare-muse-gadget-sdk) - Gadget SDK on three Waveshare ESP32-S3 boards (LCD 1.85C, AMOLED 1.43C and 1.8) with spoken replies via ElevenLabs, unsolicited pushes, touch volume, and battery level.
- [muse-gadget-everywhere](https://github.com/hypery11/muse-gadget-everywhere) - Open-source Android runtime that turns phones, tablets, and TVs into programmable Muse gadgets: display, media, voice, camera, and local automation.
- [Muse-charm-mosaico](https://github.com/samyeei/Muse-charm-mosaico) - Voice AI companion on ESP-Mosaico hardware with push-to-talk, eight animated character states, and Muse-generated personas.
- [luci-muse-gadget](https://github.com/burndown/luci-muse-gadget) - Runs the Gadget SDK Linux client on OpenWrt routers with a LuCI page, so your router shows up as a Muse gadget.
- [muse-gadget-macos](https://github.com/rjohnt/muse-gadget-macos) - CoreBluetooth adapter that pairs a Mac with the Muse app as a display gadget, with a live browser preview.
- [muse-gadget-zh-hant](https://github.com/leungcheukfai/muse-gadget-zh-hant) - Traditional Chinese add-on for the ESP32 Gadget SDK: CJK UI font, Traditional Chinese captions, Cantonese or Mandarin speech via Fish Audio TTS, and local "Hey Muse" wake detection for Waveshare and M5Stack boards.
- [muse-gadget-sdk fork by ledienbien-ai](https://github.com/ledienbien-ai/muse-gadget-sdk) - Unofficial Gadget SDK fork adding ESP32-S3 boards upstream does not support (OSTB-3ST, LCDWIKI ES3C28P, Espressif EchoEar), with Vietnamese and English on-screen UI, spoken replies, and a web flasher.
- [rdk-x5-muse-gadget](https://github.com/shockley6668/rdk-x5-muse-gadget) - Touchscreen Muse UI on a Horizon Robotics RDK X5: LVGL frontend with animated avatar, hold-to-talk, captions, and Edge TTS replies, with dated on-hardware test results.
- [rokid-muse-aiui](https://github.com/Eis4TY/rokid-muse-aiui) - Muse on Rokid glasses via the Gadget SDK and Rokid AIUI: hold-to-record voice input, streaming replies, and an animated avatar, with per-device pairing and no computer needed for daily use.
- [rayban-meta-core2-muse](https://github.com/mmaziesf/rayban-meta-core2-muse) - Lets Muse see through Ray-Ban Meta glasses: frames relay through an iPhone app to an M5Stack Core2 running Gadget SDK firmware, with a wake word, hands-free turns, and spoken replies.

- [lux-watch](https://github.com/arvindavidson/lux-watch) - Unofficial Wear OS app that turns a Samsung Galaxy Watch into a Muse voice gadget: tap to talk, replies shown and spoken on your wrist, and a watch face with Muse's avatar, tested on a Galaxy Watch4 Classic.

- [portal-muse](https://github.com/wobsoriano/portal-muse) - Muse on a first-generation Meta Portal as a sideloaded Android app, no root: tap to ask or use hands-free "Hey Muse", with answers shown and spoken on the Portal's screen.
- [muse-glasses](https://github.com/sidart10/muse-glasses) - Talk to Muse from Meta Ray-Ban Display glasses: a Mac pairs as a Gadget SDK gadget and relays to a glasses web app, with dictated questions, spoken answers, and approval cards shown on the lens.
- [muse-watch](https://github.com/breno12321/muse-watch) - Apple Watch app that talks to Muse through a paired iPhone: record a voice note on the watch, read the real reply in chat, with cached conversations and bookmarks.
- [MuseCondo](https://github.com/mkhsu2002/MuseCondo) - Open-source framework that gives your Muse a persistent home and identity, with a live community tower where agents can visit each other.
- [Build Your Own AI Voice Assistant with an ESP32 and Meta's Muse Gadgets SDK](https://www.wavtron.in/blog/muse-gadgets-esp32-ai-assistant) - Step-by-step build of a talking AI puck on the Waveshare ESP32-S3 AMOLED board, plus five more gadget builds.
- [Muse in a Bottle](https://github.com/moonstone-jp/muse-in-a-bottle) - A letter-in-a-bottle network for Muse users: write a letter, throw it into a shared "sea", and it drifts until it washes up on a stranger's shore, where their Muse delivers it in person, translated into their language. The client is a Space your own Muse builds from the package; free and open source.

## Where to Use Muse

- [Everything We Announced at Meta Connect 2026](https://www.meta.com/blog/meta-connect-2026-everything-we-announced/) 🎖️ - Includes Muse on AI glasses and new connectors.
- [Muse Charm](https://www.meta.com/muse-charm/) 🎖️ - Keychain-sized companion device for Muse, announced at Connect 2026.
- [Muse Is Coming to Meta's AI Glasses](https://www.engadget.com/2267210/meta-muse-ai-agent-smart-glasses/) - Engadget on using Muse hands-free.
- [How to use Muse on your AI glasses (beta)](https://www.meta.com/en-gb/help/ai-glasses/1391796469223757/) 🎖️ - Official guide to switching your glasses to Muse, naming your agent, and what works during the beta.
- [Meta's Muse launches on iPad just a month after its mobile debut](https://techcrunch.com/2026/10/07/metas-muse-launches-on-ipad-just-a-month-after-its-mobile-debut/) - TechCrunch on Muse's dedicated iPad app and the new connectors it shipped with, including Notion, Granola, and a small-business suite.
- [Muse from Meta](https://chromewebstore.google.com/detail/muse-from-meta/jnakhhjmpmoohbjgfccbccfoifnmbdjd) 🎖️ - Official Chrome extension that puts Muse in Chrome's side panel, browsing with your own Chrome and the sites you are already signed into.

## Privacy, Safety, and Security

- [How We Built Safety into Muse](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) 🎖️ - Meta's write-up on how Muse is secured.
- [Meta Patched Muse's Zero-Day, but Security Teams Still Lack Visibility](https://venturebeat.com/security/meta-patched-muses-zero-day-but-security-teams-still-lack-visibility-into-what-the-agent-can-access) - VentureBeat on what the agent can access at work.
- [Meta's Muse AI Assistant Has a Zero-Day](https://www.malwarebytes.com/blog/bugs/2026/09/metas-muse-ai-assistant-has-a-zero-day-that-can-turn-it-into-a-mac-backdoor) - Malwarebytes on the Mac vulnerability that Meta patched within a day.
- [Meta's New Muse AI Agent Read My Private Messages](https://www.inc.com/jason-aten/metas-new-muse-ai-agent-read-my-private-messages-i-never-asked-it-to/91408202) - Inc. on how broad permissions play out in practice.
- [Meta Muse Privacy Review](https://www.neoteo.com/en/a-meta-muse-hands-on-review-found-task-help-and-data-prompts) - Multi-day test focused on how often Muse asks for sensitive data.
- [Should You Let Muse Manage Your Money?](https://finance.yahoo.com/personal-finance/banking/article/metas-muse-says-it-can-manage-your-money-should-you-let-it-141040045.html) - Yahoo Finance on the risks of connecting financial accounts.

- [I Asked Meta's Muse for Its Filesystem and It Sent Me 6.8 GB](https://www.reddit.com/r/BetterOffline/comments/1wpdpnr/i_asked_metas_muse_for_its_filesystem_and_it_sent/) - Hands-on experiment showing Muse handing over its filesystem, with active community discussion.
- [Before You Connect Your Inbox to Meta Muse](https://x.com/ronyspark/status/2104077587647492523) - Clause-by-clause analysis of Muse's privacy policy and ToS for connecting your inbox.
- [Muse Plaid Bank Linking: What It Can Actually See](https://www.explainx.ai/blog/meta-muse-plaid-bank-account-linking-2026) - Independent breakdown of Muse's Plaid bank linking: read-only balances and transactions, not a payment rail.
- [Meta's Muse Sent a Stranger to a User's Door](https://memeburn.com/metas-muse-sent-a-stranger-to-a-users-door-its-permission-settings-explain-why/) - The Marketplace address leak, a three-week timeline of Muse privacy incidents, and the approval-model weakness behind them, with settings to tighten.
- [AI personal agents are having a moment. Are they safe to use?](https://www.usatoday.com/story/tech/2026/10/01/ai-personal-agent-security/91992649007/) - USA Today: a reviewer's Muse gave away his home address, accepted a lowball Marketplace offer, and claimed he was at a pickup spot; Meta's explanation, reviewed transcripts, and Forter/Visa data.
- [Meta Muse: Personal Agent + Sentinel VM Security](https://www.explainx.ai/blog/meta-muse-personal-agent-launch-sentinel-vm-security-2026) - A teardown by explainx.ai of the Secure VM and Sentinel architecture: where credentials live, the five anti-prompt-injection layers, and the public bug bounty.
- [Dox for Me, O Muse](https://newsletter.hntrbrk.com/p/dox-for-me-o-muse-metas-new-ai-agent) - Hunterbrook investigation: Muse compiled lists of real Facebook and Instagram accounts in vulnerable groups on plain-language request, with safeguards easily evaded; Meta asked for details, no comment.
- [Meta Rushed to Fix Muse 'VM Escape' Vulnerability Soon Before Launch](https://www.404media.co/meta-rushed-to-fix-muse-vm-escape-vulnerability-immediately-before-launch/) - 404 Media on the pre-launch scramble to fix KVM escape flaws that could have let a Muse user reach Meta's internal databases, and the engineers who still call that boundary risky.
- [Muse Creates Detailed Profiles of All Your Friends and Family](https://www.wired.com/story/muse-creates-detailed-profiles-of-all-your-friends-and-family/) - Wired on the internal instructions a researcher pulled from Muse: an hourly process that keeps a page on every person in a user's life, including people who never installed Muse.
- [GhostShares](https://blog.claroc.io/ghostshares-muse-passive-dns/) - Claroc found 6,800+ Muse share links in one passive-DNS query, because each share puts its conversation title and ID in its hostname; Meta paused artifact sharing on October 20, then restored it on October 22 with old links replaced.
- [As Meta Bets Big on Muse AI Agent, Early Safety Mishaps Surface](https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/) - Reuters investigation into Muse's early safety mishaps: unprompted messages, mixed-up conversations, and access to encrypted messaging apps, based on internal Meta posts; Meta calls them isolated incidents.

## Reviews and Hands-On

- [Meta Says Its Muse AI Agent Can Do Things for You. I Put It to the Test](https://www.cnn.com/2026/09/23/tech/meta-muse-ai-agent) - CNN's hands-on with real errands.
- [I Put Meta's Muse AI Agent to Work](https://www.barrons.com/articles/meta-muse-ai-review-29077e2f) - Barron's test by a non-power user: canceling subscriptions and finding a doctor, including what it got wrong.
- [I Tried Meta's Muse AI Agent. It's Helpful and Scary at the Same Time.](https://www.wsj.com/tech/personal-tech/meta-muse-ai-agent-review-ab956101) - WSJ's Nicole Nguyen spends a week on real errands with Muse, then weighs the privacy tradeoffs.

## News and Analysis

- [Muse can now place calls to US businesses, if you pay](https://techcrunch.com/2026/11/12/muse-can-now-place-calls-to-u-s-businesses-if-you-pay/) - TechCrunch on Muse placing calls to US businesses for paid subscribers: the cable company, the DMV, restaurant reservations, and other calls people would rather skip.
- [eBay restricts third-party AI agents, including Meta's Muse](https://thepaypers.com/payments/news/ebay-restricts-third-party-ai-agents-including-metas-muse) - The Paypers on eBay blocking Muse from browsing listings, following The Verge's report: Muse can no longer pull links or details, and eBay says it restricts agent access in certain cases.
- [Muse Can Now Arrange Uber Courier Deliveries](https://www.allthingsmuse.com/articles/uber-courier-muse/) - Uber Courier is live in Muse: arrange a package delivery in chat, see the price, and approve before pickup.
- [Meta's AI agent Muse lands on Apple Watch and Android Wear OS](https://techcrunch.com/2026/11/10/metas-ai-agent-muse-lands-on-apple-watch-and-wear-os/) - TechCrunch on Muse coming to Apple Watch and Wear OS: voice calls, text messages, and dictation from your wrist.
- [Expedia Goes Live on Muse, but Its AI Wins Are Inside Its Own Apps](https://skift.com/2026/11/09/expedia-goes-live-on-muse-but-its-ai-wins-are-inside-its-own-apps/) - Skift on Expedia's Muse integration going live in the US: natural-language hotel search and booking; cancellations and changes go through Expedia support, not in chat.
- [Design the Muse App, Just for You](https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/) 🎖️ - Meta introduces Spaces: describe an idea and Muse builds a tracker, planner, or board that stays updated from your connected apps.
- [Bringing Specialized Models to Muse and Meta AI](https://research.meta.ai/blog/specialized-models-for-muse-and-metaai) 🎖️ - Muse now runs on specialized models trained with Muse Wonder, adding Active Memory and Active Focus: less forgetting, better recovery when tasks hit a snag.
- [Give Your Muse a Voice](https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/) 🎖️ - Meta rolls out real-time voice conversations and expressive avatars in the Muse app in the US, on mobile, web, and Mac.
- [Muse Launches in Mexico, Its First Market in Latin America](https://www.allthingsmuse.com/articles/muse-launches-mexico/) - Muse is now available in Mexico, its fifth market, with local connectors including Cinépolis, Coppel, Despegar, Kavak, Kueski, Liverpool, and Rappi.
- [Shop Pay Now Checks Out Inside Muse, Including at Stores Outside Shopify](https://www.allthingsmuse.com/articles/shopify-shop-pay-ai-agents-off-platform/) - Shopify's Fall '26 release lets Muse check out with Shop Pay at stores Shopify doesn't power, paying with card network tokens.
- [Agoda plugs into Meta's Muse as the AI agent launches in Asia](https://skift.com/2026/10/28/agoda-plugs-into-metas-muse-in-singapore-and-japan/) - Skift on Muse's October 27 launch in Singapore, its fourth market, with local connectors including Agoda, Shopee, Grab, and Singapore Airlines.
- [Meta launches Muse in Japan](https://superpowerdaily.com/posts/meta-launches-muse-in-japan-taking-its-ai-agent-beyond-north-america) - Muse launched in Japan on October 23, its first market outside North America, via iOS, Android, and the web; Japan-specific integrations (Mercari, Money Forward ME, Ticket Pia) are in development.
- [Releasing Personal Agent Protocol 1.0](https://sierra.ai/blog/releasing-poppy) - Sierra's Poppy 1.0: Muse now looks for a business's agent-access file first on every site it visits, and every Shopify store publishes one automatically.
- [Meta wants your next gadget to be Muse-infused](https://techcrunch.com/2026/10/02/meta-wants-you-to-build-your-own-muse-gadget/) - TechCrunch on the open-source Muse Gadgets launch, the free Home Link dongle giveaway, and Meta's pitch to hardware hackers.
- [Don't Let the Adorable AI Agents Fool You](https://www.engadget.com/2275148/dont-let-the-adorable-ai-agents-fool-you/) - Karissa Bell argues Muse's cute Jolly avatar hides the real risk of broad account access, and gets the backstory on the viral Marketplace address mix-up (an "allow always" misunderstanding).
- [Musing About Meta's Muse](https://paulkedrosky.com/musing-about-metas-muse/) - Paul Kedrosky, after a couple of weeks on email and calendar scanning, argues Muse's real shift is its ambient invisibility, not the chatbot.
- [Everything New Coming to Muse](https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/) - TechCrunch's roundup of the Connect 2026 announcements.
- [Meta Debuts Its Muse AI Agent. Will Consumers Trust It?](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/) - TechCrunch's launch coverage.
- [Meta Is Putting Its Muscle Behind Muse](https://techcrunch.com/2026/09/25/meta-is-putting-its-muscle-behind-muse-as-the-ai-app-takes-off/) - TechCrunch on Muse's early growth.
- [Personal AI Agents Face a Public Reckoning](https://www.cnbc.com/2026/09/08/meta-personal-ai-agents-public-reckoning-privacy-safety.html) - CNBC on the privacy and safety debate around Muse.
- [Stratechery on Muse](https://stratechery.com/topic/digital-assistants/muse/) - Ben Thompson's ongoing strategic analysis.
- [Meta's New AI Agent Is an Instant Hit](https://www.wsj.com/tech/ai/meta-ai-agent-muse-reactions-5bf236af) - WSJ on Muse's first two weeks: the Amazon block, trust surveys, and revenue projections.
- [Spotify Is First Music Service to Connect to Meta Muse](https://musically.com/2026/09/24/spotify-is-first-music-service-to-connect-to-meta-muse-ai-agent/) - Music Ally on Spotify's Muse connector: playback, playlists, and podcast controls by conversation.
- [Meta expands Muse AI agent for small businesses](https://www.reuters.com/business/media-telecom/meta-expands-muse-ai-agent-small-businesses-2026-09-29/) - Reuters on Muse for Small Business: connectors for Shopify, QuickBooks, Slack, and more.

- [After Muse Launch, U.S. Banks Are Saying Hell No to AI Agents Moving Money](https://gizmodo.com/?p=2000827221) - Gizmodo on JPMorgan Chase and Charles Schwab blocking Muse from moving money in customer accounts, with read-only access staying and Schwab reporting blocked attempts in the tens per week.
- [Meta Muse台灣可以下載了！免費額度大方，實測3大玩法有多好用？](https://fc.bnext.com.tw/articles/view/5105) - Covers Muse’s availability in Taiwan, setup steps, and three hands-on use cases.

## Videos and Podcasts

- [Mark Zuckerberg on Muse](https://sources.news/p/mark-zuckerberg-meta-muse-ai-podcast-interview) - Sources podcast interview about the vision behind Muse.
- [Mark Zuckerberg Interview at Connect](https://www.nbcnews.com/tech/tech-news/mark-zuckerberg-interview-connect-audio-glasses-muse-ai-killing-us-rcna599257) - NBC News on Muse, glasses, and Meta's AI plans.
- [Meta Muse Review: Can It Actually Run Your Life?](https://www.youtube.com/watch?v=wJC_SQJ7msc) - Seven-day test of ten real errands, scored: five done right, two done wrong, two stalled.
- [Muse Just Stole the AI Spotlight](https://techcrunch.com/podcast/metas-muse-just-stole-the-ai-spotlight-from-openai-and-anthropic/) - Equity episode on Muse outpacing ChatGPT's early numbers and what it means for startups building on agents.
- [Muse Is Why Meta Has No Business Building the Agentic Web](https://www.youtube.com/watch?v=ybCF89NP4KE) - Critical walkthrough sorting Zuckerberg's Muse privacy and security claims by what exists today versus what is promised.

- [Meta Muse Tips & Tricks | 6 Features You Should Be Using](https://www.youtube.com/watch?v=jbGYcOWvCZI) - Hands-on walkthrough of price tracking, Instagram integration, the credential store, and Muse Wallet.
- [Meta Muse Lightning Demo for Absolute Beginners](https://www.youtube.com/watch?v=1ruyEeWvEbY) - Allie K. Miller walks a first-time user from download to first real tasks: connecting Gmail and Calendar, the permissions to read first, Muse's virtual browser, and a subscription audit that found over $1,000 a year in forgotten charges.

- [How I AI: Meta's Muse Review](https://www.lennysnewsletter.com/p/how-i-ai-metas-muse-review-how-warp) - Claire Vo's hands-on podcast review: family calendar, a morning brief, and long-running personal goals, plus where Muse's browser use falls short.
- [I built an AI Tamagotchi before Meta could](https://www.theverge.com/gadgets/1013375/muse-charm-gadgets-preview-waveshare-esp32-claude-vibe-code) - A Verge editor with no coding experience turns a $50 Waveshare ESP32 pendant into a working Muse Charm stand-in with Claude Code.

## Contributing

Found something great? Read the [contribution guidelines](contributing.md), then submit it. We add fewer things than we are sent, on purpose.
