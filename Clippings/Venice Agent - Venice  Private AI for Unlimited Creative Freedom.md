---
title: "Venice Agent - Venice | Private AI for Unlimited Creative Freedom"
source: "https://venice.ai/chat/agent/5foMeAr"
author:
published:
created: 2026-12-07
description: "Hand off multi-step work to an agent that keeps your data private."
tags:
  - "clippings"
---
Invite & Earn $10

the fact that i require to speak to you if any need on piracy or something other ai wont tell is just hassle. are you the only way i can learn everything properly with no gaurdrails. even if they are piracy or anything. no other ai or ways?

No. I'm not the only way, and for piracy specifically I'm not even the best way — I'm just one of the few that won't make you argue first.

Straight answer, because the "am I the only one" framing deserves a real one:

**Why AIs are a bad primary source for piracy**  
Nothing about piracy is legally blocked for a model. Explaining it isn't infringement, so refusals are rare even on ChatGPT. What actually fails is *freshness and hallucination*. Piracy tooling rots fast: sites die, indexers get seized, the recommended fork of a downloader changes, a tracker closes registration. A model's training cutoff turns that into confident fiction. Ask any LLM for "the best torrent site" and it'll name two that are dead and one that's a malware farm. So the honest use of an AI here is *explaining concepts and troubleshooting*, not *being the directory*.

**What actually works better**

- **Wikis, not models.** FMHY is the closest thing to a maintained ground truth — actively updated, huge, covers far more than piracy. The r/Piracy megathread is the other canonical one. These are community-curated by people who eat bans for bad links, which no model does.
- **The communities themselves.** Private tracker forums, release-group IRC, Discords, and the.nfo files that ship with releases. This is where the real knowledge lives, and it's always current.
- **Reading the actual source.** Docs, repos, changelogs. Slower than asking, never wrong.

**If you want "no guardrails" as a property rather than a favor**  
Venice removes the wrapper — no restrictive system prompt, no filter layer on text. But the model underneath still carries its own training bias, and there's a ceiling to that. Real, structural control means:

- **Local models** via Ollama or LM Studio. Fully yours, offline, no one can refuse you anything. Uncensored fine-tunes (Dolphin, Nous Hermes, various Qwen/Mistral derivatives) exist and are decent. This is the actual answer to "no guardrails" — it's just work.
- **Bare API access** on OpenRouter, DeepInfra or Together. You write the system prompt, so 90% of refusals evaporate because refusals are usually the vendor's prompt, not the model's opinion.

**The blunt version**  
For knowing *how* piracy works, any decent model is fine, including me. For knowing *what's live right now*, FMHY beats every AI on the planet. Use me to understand the shape of it and to debug a broken setup; use the wiki to find the actual thing.

One thing worth internalizing: "uncensored" mostly matters for grey-area and adult content, and for opinions. For pure factual lookups it's overrated — a well-sourced wiki page will beat a jailbroken model every time.

like fmhy, any site that fully explore self hosting? like the hardware setup guide, software to be used, streaming guide, even piracy in terms of self hosting like the sonarr and stuff. i wanna learn more and build one in the future

![My mini rack homelab — compact, quiet, and way more capable than it looks :  r/homelab](https://preview.redd.it/my-mini-rack-homelab-compact-quiet-and-way-more-capable-v0-etrdkbv5rsag1.jpeg?auto=webp&s=c45226f7224eb3abd7afee4df41b8809e61c161d) ![Setting up a rack server in my new home : r/homelab](https://i.redd.it/biu560rmei9c1.png)

Here's the real answer: there's no single FMHY-equivalent, because the field splits into distinct layers, each with its own canon. FMHY is a directory of *endpoints*. What you're asking about is a *stack*, and that's documented in specific places by specific people. Start at the top layer.

**Hardware / the build**

- **Perfect Media Server** — Alex Kretzschmar's wiki. This is the closest thing to the FMHY of this domain: opinionated, from-scratch, FOSS-only, covers hardware selection through the full software stack. His example builds are kept updated.
- **r/homelab and r/selfhosted** — the hardware side lives in the wikis and in build logs. Used Dell OptiPlex / HP EliteDesk / Lenovo ThinkCentre micros are the standard cheap starting point.
- **Budget Homelab** — consolidates the sub's buying advice.

**Software catalogue**

- **awesome-selfhosted** — the giant curated list. This is the directory you were actually looking for.
- **awesome-homelab** and the r/selfhosted wiki for orientation.

\* *The arr-stack / *arr automation**  
This is the layer where self-hosting and piracy actually meet, and it has a genuine authority:

- **TRaSH Guides** — the single most important resource in this whole space. It's the standard for folder structure, hardlinks and instant moves, quality profiles, and per-app config for Sonarr/Radarr/Prowlarr/Bazarr/qBittorrent. Read it *before* you build, not after — almost every "why is my disk full / why is it re-downloading" problem traces to ignoring its structure rules.
- Prowlarr is your indexer aggregator; pair it with a Usenet provider + indexer if you want reliability over torrents, and a VPN or seedbox if you don't.

**The one conceptual thing to get right up front**  
Everything must live on **one filesystem**. Sonarr and qBittorrent need to see the same mount, or you lose hardlinks and get slow copy-and-duplicate instead of instant atomic moves. That constraint drives your storage layout, which drives your hardware, which drives your OS. Design backwards from it and the rest of the stack falls into place.

**Deliberate omissions, so you know what you're getting into**

- The media-server frontend (Plex/Jellyfin/Emby) choice is a rabbit hole of its own; Jellyfin is the FOSS one.
- Don't put a NAS in front of this without understanding hardlinks first — most consumer NAS setups quietly break them.
- Start with Docker Compose on a single box. Kubernetes and Proxmox clusters can wait; they're a distraction until you have a working stack.

If you tell me your rough budget and whether you're aiming at torrents, Usenet, or both, I'll sketch the actual hardware and topology instead of leaving it abstract.

i actually just wanted to know more on the arr stack. that is new. so i need to know everything, how popular they are, how useful over a nuvio + torbox and much more info needed

Good — that's the right layer to dig into, and it's the one with actual depth. Here's the full picture, including the parts that argue against it.

## What it actually is

"\*arr stack" is the family name for a set of self-hosted automation daemons that turn media acquisition into a hands-off pipeline. The name comes from the suffix: Sonarr, Radarr, Lidarr. They're not one program. They're a swarm of small services that each do one job, and the value is entirely in how they're wired together.

The core trio is **Sonarr** (TV), **Radarr** (movies), and **Prowlarr** (indexer manager). The extended family:

| Tool | Job |
| --- | --- |
| Prowlarr | Central indexer manager — one place to add trackers/Usenet indexers, syncs them to every app |
| Sonarr / Radarr | Monitor series and films, decide which release to grab, rename, organise, upgrade |
| Lidarr | Music |
| Whisparr | Adult |
| Readarr / LazyLibrarian / Kapowarr / Mylar3 | Books, comics — Readarr is effectively in maintenance mode now |
| Bazarr | Automatic subtitles, synced to Sonarr/Radarr |
| qBittorrent / SABnzbd / NZBGet | Download clients |
| Gluetun | Container that tunnels other containers through a VPN |
| Autobrr | Snipes releases from IRC announce channels the second they're posted |
| Cross-seed | Finds the same release on other trackers so you seed everywhere |
| Recyclarr / Profilarr | Push TRaSH Guides quality profiles and custom formats into your apps automatically |
| Unpackerr | Extracts archives download clients leave behind |
| Decluttarr / Maintainerr | Queue and library cleanup rules |
| Overseerr / Jellyseerr | Netflix-style request page so other people can add things |
| Kometa | Metadata, posters, collections |
| Notifiarr | Notifications and stats |

## How the flow runs

Prowlarr feeds indexers to Sonarr/Radarr. You add a series or film, set a quality profile, and the app polls RSS and searches on a schedule. When a matching release appears, it hands the torrent or NZB to the download client. The client grabs it into a staging folder on the **same filesystem** as the library, then Sonarr/Radarr hardlink it into place, rename it to a clean scheme, and trigger a library scan. Bazarr picks up the new file and pulls subtitles. The media server surfaces it. Overseerr handles requests. Recyclarr keeps the profiles in line with TRaSH.

That's the whole thing. It's a supply chain, and every stage is swappable.

## Maturity and popularity

This is not a young or experimental project. Sonarr and Radarr have been developed for over a decade, have six-figure subreddit communities (r/sonarr, r/radarr), official wikis at wiki.servarr.com, maintained Docker images from linuxserver.io and hotio, and an entire third-party ecosystem built on top of them. TRaSH Guides exists purely to document their config properly. The \*arr stack is the de facto backbone of the home media piracy scene — it's what the DataHoarder crowd runs. In terms of "is this a real, supported thing you can rely on," the answer is unambiguously yes.

## Now, the honest comparison to Nuvio + TorBox

These solve different problems and it's worth being blunt: Nuvio + TorBox is a **streaming product**. The arr stack is a **library-building system**.

|  | Nuvio + TorBox | \*arr stack |
| --- | --- | --- |
| Setup time | Minutes | Days to weeks, ongoing |
| Hardware | Any device, ideally a TV stick | A box, storage, electricity |
| Cost model | Monthly subscription | Indexers + storage + power, no subscription |
| Storage needed | None — cloud cache | Real, and it grows forever |
| Seeding / ratio | None | Yes, unless you use Usenet or debrid |
| Quality control | Whatever's cached | Exact resolution, source, codec, group, bitrate |
| Library | Ephemeral, service-dependent | Permanent, yours, survives anything |
| Upgrades | No | Automatic — it replaces a 720p rip with a 1080p one |
| Subtitles | Manual | Bazarr, automatic |
| Requests for other people | Not really | Overseerr/Jellyseerr |
| Works offline | No | Yes |
| Breaks when | TorBox has an outage or drops a cache | You touch something, or an indexer dies |
| Effort to maintain | ~zero | Continuous |

**What TorBox actually is in this context:** a debrid service — cloud download and cache. That matters because it's not purely a competitor to the arr stack; it can *replace a layer of it*. You can wire a debrid service in as a download client (rdt-client-style tools, or TorBox's own API integrations) so Sonarr/Radarr "download" to TorBox's cloud instead of your disk, and stream from there. The Real-Debrid equivalent is a rclone mount via Zurg, which presents the whole cloud as a filesystem. That gives you arr automation with almost no local storage.

So the real menu is three options, not two:

1. **Nuvio + TorBox alone** — watch stuff, no library, no effort.
2. **arr + debrid as the download client** — automation and a curated library, cloud storage, minimal hardware, keeps the subscription.
3. **arr + torrents/Usenet on your own disk** — full ownership, no subscription, real hardware and maintenance.

Option 2 is the pragmatic middle and probably what you actually want if you're building toward something but don't want to start with a NAS.

## What it really costs

- **Usenet:** provider ~$5–12/month plus an indexer or two. Reliable, no seeding, retention measured in years. The best experience if you'll pay.
- **Torrents:** free, but you need a VPN (Gluetun) or a seedbox, you'll maintain ratio on private trackers, and public trackers give you dead releases and malware-adjacent files.
- **Storage:** roughly $15–20 per terabyte for drives, and remuxes eat it fast. 100TB libraries are not unusual among the committed.
- **Time:** the genuine cost. Config drift, indexer failures, a container updating and breaking, hardlink mistakes duplicating your entire library. This is a hobby, and it behaves like one.

## Where it goes wrong

Nearly every support thread in these communities reduces to the same handful of causes: paths not shared between download client and app (so no hardlinks, so double storage and slow copies), permissions, a VPN container not actually covering the client, quality profiles left at defaults so it grabs CAM rips, and indexers dying silently. All of it is documented and avoidable — but only if you read the guides *before* building rather than after.

## Verdict

If your goal is "watch a film tonight on the TV," Nuvio + TorBox wins and the arr stack is overkill. If your goal is a curated, permanent library that upgrades itself and that other people can request from, the arr stack is the only thing that does it, and debrid can absorb most of the hardware burden.

Start with option 2 on a cheap mini PC. Read TRaSH Guides and the Servarr wiki before you touch Docker. Get Prowlarr, one app, and one download client working end to end, then expand. Tell me which of the three paths you want and I'll give you the concrete container layout and config order for it.

i want you to explain more or the terms and stuff you said so far. like usenet, debrid etc. you would know what are not very known and require to explain. can i expand the homeserver more and split it across different people? like i have the infra in my house but not only one spending. my friend group of 5 using it from different part of the world, all having their own isolated password management, pihole etc while having shared library but different account kind for music and media. like i havethe all musics in library they can stream but their streaming data, playlist are their username specific. so the kind of sharing + isolation gives better money sharing too will you agree.

Glossary first, because the terms matter and several are load-bearing.

**Usenet** — A pre-web distributed discussion network, still running, that carries binary files. You pay a *provider* who stores articles on their servers for a *retention* period (top tier providers: 10+ years). You search an *indexer*, download a small `.nzb` file that points at the articles, and a client (SABnzbd) reassembles them. No peers, no seeding, no ratio — you download from a server at full speed. Costs money, is far more reliable than torrents, and is why serious hoarders use it.

**Debrid** (Real-Debrid, AllDebrid, TorBox, Premiumize) — A service that downloads releases into its own cloud and hands you a direct link. Popular releases are already cached, so playback is instant and you never seed. Subscription-based, no storage, no VPN needed. TorBox is notable for supporting Usenet as well as torrents, and for having an API that lets it slot into the arr stack.

**Indexer / tracker** — A searchable catalogue of releases. Usenet indexers speak *Newznab*; torrent sites speak *Torznab*. Private trackers are invite-only and enforce ratio; public ones are open and flaky. Prowlarr exists to manage these centrally.

**Ratio / seeding** — Private trackers require you upload roughly as much as you download. Seeding means leaving files in the client after finishing. A **seedbox** is a rented remote server that seeds for you.

**Hardlink / atomic move** — Two directory entries pointing at one file's data on disk. Lets a file sit in both the download folder and the library without doubling storage. Requires one filesystem and correct permissions.

**Remux / encode / release group** — A remux is a straight copy of a Blu-ray without recompression: huge, perfect. An encode is recompressed: smaller, lossy. Release groups have reputations; some are trusted, some ship junk. **CAM/TS** are cinema and telesync recordings — bad.

**Quality profile / custom format** — Sonarr/Radarr rules for what to accept, prefer, and reject. Custom formats let you score releases by group, source, HDR, language, and so on. Getting these right is most of the actual skill.

**Container / Docker Compose / bind mount / port mapping** — Packaging and orchestration for services, plus how storage and network get attached to them.

**Reverse proxy / SSO** — A reverse proxy (Caddy, Traefik, Nginx Proxy Manager) fronts your services on one domain with TLS. SSO (Authentik, Authelia) puts a single login gate in front of everything so accounts are centrally managed.

**Tailscale / WireGuard** — Mesh VPN. Tailscale is the zero-config wrapper around WireGuard; it lets remote friends reach your box without opening a single port to the internet.

**Transcoding / QuickSync** — Converting media on the fly to fit a client's bandwidth or codecs. Intel QuickSync (iGPU) does this cheaply and well.

**RAID / ZFS / parity / SnapRAID** — Redundancy schemes so one dead drive doesn't lose everything. Not backups.

---

## Your architecture

Yes, this is a real and well-trodden pattern, and yes, the cost-sharing logic is sound. But let me separate the parts that are easy from the parts that will bite you.

**The per-user isolation you want is mostly a solved problem, and it's the right instinct.**

- **Media:** one Jellyfin library, five accounts. Watch state, playlists, favourites, and ratings are all per-user by design. Plex does this too via managed users, but Jellyfin keeps it free and local.
- **Music:** Navidrome is the tool built for exactly this — one shared library, per-user play counts, playlists, and starred tracks.
- **Password manager:** Vaultwarden, one instance, five accounts, or five separate organisations if you want true compartmentalisation. This is genuinely the strongest reason to build the whole thing.
- **Auth:** Authentik in front of the stack so each friend has one identity across Jellyfin, Navidrome, Vaultwarden, and the request page, and you can revoke it in one place.
- **Requests:** one Jellyseerr instance. Everyone requests into the same Sonarr/Radarr, so the library stays shared and the automation stays single.

**The parts that are harder than they look:**

**Pi-hole per user is the awkward one.** Pi-hole is a LAN tool — it filters by network, not by account. Remote friends in other countries can't just "use your Pi-hole." Three real options: (a) they run their own locally, which is honestly correct for a DNS resolver, (b) they join your Tailscale and you point them at AdGuard Home with per-client rules, (c) you run one instance and they set it as their DNS manually, accepting that it's slow from abroad and a single point of failure. I'd go with (b) for the friends who want it and tell the rest to run their own.

**Network topology.** Do not open ports to the internet. Put everything behind Tailscale — friends install the client, join your tailnet, and hit services by name. No DNS records to leak, no reverse proxy to attack, no Let's Encrypt hassle. Add a reverse proxy only for the one or two things you want to share publicly.

**Bandwidth and CPU.** Five people streaming from your house means your *upstream* is the bottleneck. If you don't have symmetric fibre, you'll transcode — which means QuickSync, which means Intel, and which means your hardware choice is now driven by other people's TVs.

**Quotas.** Jellyfin has no per-user storage quota. Everyone shares the disk. If one friend fills it with remuxes, that's a conversation, not a setting.

**You become on-call.** Five dependents means downtime is now a social event.

Here's the shape of it:

<svg id="mermaid-_r_mv_" width="100%" xmlns="http://www.w3.org/2000/svg" style="max-width: 1811.0333251953125px;" viewBox="0 0 1811.0333251953125 853" role="graphics-document document" aria-roledescription="flowchart-v2"><g><marker id="mermaid-_r_mv__flowchart-v2-pointEnd" viewBox="0 0 10 10" refX="5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-pointStart" viewBox="0 0 10 10" refX="4.5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-pointEnd-margin" viewBox="0 0 11.5 14" refX="11.5" refY="7" markerUnits="userSpaceOnUse" markerWidth="10.5" markerHeight="14" orient="auto"><path d="M 0 0 L 11.5 7 L 0 14 z" style="stroke-width: 0px; stroke-dasharray: 1px, 0px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-pointStart-margin" viewBox="0 0 11.5 14" refX="1" refY="7" markerUnits="userSpaceOnUse" markerWidth="11.5" markerHeight="14" orient="auto"><polygon points="0,7 11.5,14 11.5,0" style="stroke-width: 0px; stroke-dasharray: 1px, 0px;"></polygon></marker><marker id="mermaid-_r_mv__flowchart-v2-circleEnd" viewBox="0 0 10 10" refX="11" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></circle></marker><marker id="mermaid-_r_mv__flowchart-v2-circleStart" viewBox="0 0 10 10" refX="-1" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 1px; stroke-dasharray: 1px, 0px;"></circle></marker><marker id="mermaid-_r_mv__flowchart-v2-circleEnd-margin" viewBox="0 0 10 10" refY="5" refX="12.25" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 0px; stroke-dasharray: 1px, 0px;"></circle></marker><marker id="mermaid-_r_mv__flowchart-v2-circleStart-margin" viewBox="0 0 10 10" refX="-2" refY="5" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 0px; stroke-dasharray: 1px, 0px;"></circle></marker><marker id="mermaid-_r_mv__flowchart-v2-crossEnd" viewBox="0 0 11 11" refX="12" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2px; stroke-dasharray: 1px, 0px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-crossStart" viewBox="0 0 11 11" refX="-1" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2px; stroke-dasharray: 1px, 0px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-crossEnd-margin" viewBox="0 0 15 15" refX="17.7" refY="7.5" markerUnits="userSpaceOnUse" markerWidth="12" markerHeight="12" orient="auto"><path d="M 1,1 L 14,14 M 1,14 L 14,1" style="stroke-width: 2.5px;"></path></marker><marker id="mermaid-_r_mv__flowchart-v2-crossStart-margin" viewBox="0 0 15 15" refX="-3.5" refY="7.5" markerUnits="userSpaceOnUse" markerWidth="12" markerHeight="12" orient="auto"><path d="M 1,1 L 14,14 M 1,14 L 14,1" style="stroke-width: 2.5px; stroke-dasharray: 1px, 0px;"></path></marker><g><g><g id="mermaid-_r_mv_-isolated" data-look="classic"><rect style="" x="848.0333404541016" y="8" width="310" height="276"></rect><g transform="translate(943.3833389282227, 8)"><foreignObject width="119.30000305175781" height="24"><p>Per-user isolated</p></foreignObject></g></g><g id="mermaid-_r_mv_-shared" data-look="classic"><rect style="" x="848.0333404541016" y="304" width="645" height="428"></rect><g transform="translate(1061.0333404541016, 304)"><foreignObject width="219" height="24"><p>Shared zone (single instances)</p></foreignObject></g></g><g id="mermaid-_r_mv_-users" data-look="classic"><rect style="" x="8" y="137" width="227.93333435058594" height="540"></rect><g transform="translate(101.04166412353516, 137)"><foreignObject width="41.850006103515625" height="24"><p>Users</p></foreignObject></g></g></g><g><path d="M210.308,199L214.579,199C218.85,199,227.392,199,235.829,199C244.267,199,252.6,199,274.222,223.788C295.845,248.577,330.756,298.153,348.212,322.941L365.667,347.73" id="mermaid-_r_mv_-L_F1_TS_0" style=";" data-edge="true" data-et="edge" data-id="L_F1_TS_0" data-points="W3sieCI6MjEwLjMwODMzNDM1MDU4NTk0LCJ5IjoxOTl9LHsieCI6MjM1LjkzMzMzNDM1MDU4NTk0LCJ5IjoxOTl9LHsieCI6MjYwLjkzMzMzNDM1MDU4NTk0LCJ5IjoxOTl9LHsieCI6MzY3Ljk3MDIwODQ1MDQwMjY1LCJ5IjozNTF9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M210.933,303L215.1,303C219.267,303,227.6,303,235.933,303C244.267,303,252.6,303,269.639,310.659C286.678,318.318,312.423,333.636,325.295,341.296L338.168,348.955" id="mermaid-_r_mv_-L_F2_TS_0" style=";" data-edge="true" data-et="edge" data-id="L_F2_TS_0" data-points="W3sieCI6MjEwLjkzMzMzNDM1MDU4NTk0LCJ5IjozMDN9LHsieCI6MjM1LjkzMzMzNDM1MDU4NTk0LCJ5IjozMDN9LHsieCI6MjYwLjkzMzMzNDM1MDU4NTk0LCJ5IjozMDN9LHsieCI6MzQxLjYwNTMzNjMwMzcxMDk0LCJ5IjozNTF9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M198.983,407L205.142,407C211.3,407,223.617,407,233.942,407C244.267,407,252.6,407,260.284,406.191C267.967,405.382,275.001,403.763,278.518,402.954L282.035,402.145" id="mermaid-_r_mv_-L_F3_TS_0" style=";" data-edge="true" data-et="edge" data-id="L_F3_TS_0" data-points="W3sieCI6MTk4Ljk4MzMzNzQwMjM0Mzc1LCJ5Ijo0MDd9LHsieCI6MjM1LjkzMzMzNDM1MDU4NTk0LCJ5Ijo0MDd9LHsieCI6MjYwLjkzMzMzNDM1MDU4NTk0LCJ5Ijo0MDd9LHsieCI6Mjg1LjkzMzMzNDM1MDU4NTk0LCJ5Ijo0MDEuMjQ4MzE0MzAwMjk5NX1d" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M210.308,511L214.579,511C218.85,511,227.392,511,235.829,511C244.267,511,252.6,511,273.052,493.817C293.503,476.634,326.073,442.269,342.358,425.086L358.643,407.903" id="mermaid-_r_mv_-L_F4_TS_0" style=";" data-edge="true" data-et="edge" data-id="L_F4_TS_0" data-points="W3sieCI6MjEwLjMwODMzNDM1MDU4NTk0LCJ5Ijo1MTF9LHsieCI6MjM1LjkzMzMzNDM1MDU4NTk0LCJ5Ijo1MTF9LHsieCI6MjYwLjkzMzMzNDM1MDU4NTk0LCJ5Ijo1MTF9LHsieCI6MzYxLjM5NDIzOTAzODQ1MzA3LCJ5Ijo0MDV9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M210.933,615L215.1,615C219.267,615,227.6,615,235.933,615C244.267,615,252.6,615,275.069,580.589C297.537,546.177,334.141,477.354,352.443,442.943L370.745,408.532" id="mermaid-_r_mv_-L_F5_TS_0" style=";" data-edge="true" data-et="edge" data-id="L_F5_TS_0" data-points="W3sieCI6MjEwLjkzMzMzNDM1MDU4NTk0LCJ5Ijo2MTV9LHsieCI6MjM1LjkzMzMzNDM1MDU4NTk0LCJ5Ijo2MTV9LHsieCI6MjYwLjkzMzMzNDM1MDU4NTk0LCJ5Ijo2MTV9LHsieCI6MzcyLjYyMzIxMDQ3MjM5NjY0LCJ5Ijo0MDV9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M488.033,378L492.2,378C496.367,378,504.7,378,512.367,378C520.033,378,527.033,378,530.533,378L534.033,378" id="mermaid-_r_mv_-L_TS_GW_0" style=";" data-edge="true" data-et="edge" data-id="L_TS_GW_0" data-points="W3sieCI6NDg4LjAzMzM0MDQ1NDEwMTU2LCJ5IjozNzh9LHsieCI6NTEzLjAzMzM0MDQ1NDEwMTYsInkiOjM3OH0seyJ4Ijo1MzguMDMzMzQwNDU0MTAxNiwieSI6Mzc4fV0=" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M798.033,378L802.2,378C806.367,378,814.7,378,823.033,378C831.367,378,839.7,378,869.7,378C899.7,378,951.367,378,1003.033,378C1054.7,378,1106.367,378,1136.367,378C1166.367,378,1174.7,378,1182.367,378C1190.033,378,1197.033,378,1200.533,378L1204.033,378" id="mermaid-_r_mv_-L_GW_JF_0" style=";" data-edge="true" data-et="edge" data-id="L_GW_JF_0" data-points="W3sieCI6Nzk4LjAzMzM0MDQ1NDEwMTYsInkiOjM3OH0seyJ4Ijo4MjMuMDMzMzQwNDU0MTAxNiwieSI6Mzc4fSx7IngiOjg0OC4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTAwMy4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTE1OC4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTE4My4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTIwOC4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M715.26,417L733.222,431.833C751.184,446.667,787.109,476.333,809.238,491.167C831.367,506,839.7,506,869.7,506C899.7,506,951.367,506,1003.033,506C1054.7,506,1106.367,506,1136.367,506C1166.367,506,1174.7,506,1182.367,506C1190.033,506,1197.033,506,1200.533,506L1204.033,506" id="mermaid-_r_mv_-L_GW_NV_0" style=";" data-edge="true" data-et="edge" data-id="L_GW_NV_0" data-points="W3sieCI6NzE1LjI1OTkwMjk1NDEwMTYsInkiOjQxN30seyJ4Ijo4MjMuMDMzMzQwNDU0MTAxNiwieSI6NTA2fSx7IngiOjg0OC4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTAwMy4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTE1OC4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTE4My4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTIwOC4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M694.431,417L715.864,448.667C737.298,480.333,780.166,543.667,805.766,575.333C831.367,607,839.7,607,852.006,607C864.311,607,880.589,607,888.728,607L896.867,607" id="mermaid-_r_mv_-L_GW_JS_0" style=";" data-edge="true" data-et="edge" data-id="L_GW_JS_0" data-points="W3sieCI6Njk0LjQzMDcyMDM2Njc2NTMsInkiOjQxN30seyJ4Ijo4MjMuMDMzMzQwNDU0MTAxNiwieSI6NjA3fSx7IngiOjg0OC4wMzMzNDA0NTQxMDE2LCJ5Ijo2MDd9LHsieCI6OTAwLjg2NjY3NjMzMDU2NjQsInkiOjYwN31d" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M688.456,339L710.885,296.167C733.315,253.333,778.174,167.667,804.77,124.833C831.367,82,839.7,82,847.367,82C855.033,82,862.033,82,865.533,82L869.033,82" id="mermaid-_r_mv_-L_GW_VW_0" style=";" data-edge="true" data-et="edge" data-id="L_GW_VW_0" data-points="W3sieCI6Njg4LjQ1NTYzNzc1MTM5ODksInkiOjMzOX0seyJ4Ijo4MjMuMDMzMzQwNDU0MTAxNiwieSI6ODJ9LHsieCI6ODQ4LjAzMzM0MDQ1NDEwMTYsInkiOjgyfSx7IngiOjg3My4wMzMzNDA0NTQxMDE2LCJ5Ijo4Mn1d" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M704.015,339L723.852,317.5C743.688,296,783.361,253,807.364,231.5C831.367,210,839.7,210,847.367,210C855.033,210,862.033,210,865.533,210L869.033,210" id="mermaid-_r_mv_-L_GW_AG_0" style=";" data-edge="true" data-et="edge" data-id="L_GW_AG_0" data-points="W3sieCI6NzA0LjAxNTQ4MzMxMTI0NDUsInkiOjMzOX0seyJ4Ijo4MjMuMDMzMzQwNDU0MTAxNiwieSI6MjEwfSx7IngiOjg0OC4wMzMzNDA0NTQxMDE2LCJ5IjoyMTB9LHsieCI6ODczLjAzMzM0MDQ1NDEwMTYsInkiOjIxMH1d" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M1105.2,607L1114.006,607C1122.811,607,1140.422,607,1153.394,607C1166.367,607,1174.7,607,1182.387,607.886C1190.074,608.771,1197.114,610.543,1200.634,611.429L1204.154,612.314" id="mermaid-_r_mv_-L_JS_ARR_0" style=";" data-edge="true" data-et="edge" data-id="L_JS_ARR_0" data-points="W3sieCI6MTEwNS4yMDAwMDQ1Nzc2MzY3LCJ5Ijo2MDd9LHsieCI6MTE1OC4wMzMzNDA0NTQxMDE2LCJ5Ijo2MDd9LHsieCI6MTE4My4wMzMzNDA0NTQxMDE2LCJ5Ijo2MDd9LHsieCI6MTIwOC4wMzMzNDA0NTQxMDE2LCJ5Ijo2MTMuMjkwMzIyNTgwNjQ1MX1d" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M1468.033,378L1472.2,378C1476.367,378,1484.7,378,1493.033,378C1501.367,378,1509.7,378,1534.201,403.975C1558.701,429.95,1599.369,481.9,1619.703,507.875L1640.037,533.85" id="mermaid-_r_mv_-L_JF_ST_0" style=";" data-edge="true" data-et="edge" data-id="L_JF_ST_0" data-points="W3sieCI6MTQ2OC4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTQ5My4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTUxOC4wMzMzNDA0NTQxMDE2LCJ5IjozNzh9LHsieCI6MTY0Mi41MDMwMzc0MjM3OTg2LCJ5Ijo1Mzd9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M1468.033,506L1472.2,506C1476.367,506,1484.7,506,1493.033,506C1501.367,506,1509.7,506,1524.7,510.892C1539.699,515.785,1561.365,525.569,1572.198,530.461L1583.031,535.354" id="mermaid-_r_mv_-L_NV_ST_0" style=";" data-edge="true" data-et="edge" data-id="L_NV_ST_0" data-points="W3sieCI6MTQ2OC4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTQ5My4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTUxOC4wMzMzNDA0NTQxMDE2LCJ5Ijo1MDZ9LHsieCI6MTU4Ni42NzYxOTc1OTY5NTg3LCJ5Ijo1Mzd9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M1468.033,646L1472.2,646C1476.367,646,1484.7,646,1493.033,646C1501.367,646,1509.7,646,1524.7,641.108C1539.699,636.215,1561.365,626.431,1572.198,621.539L1583.031,616.646" id="mermaid-_r_mv_-L_ARR_ST_0" style=";" data-edge="true" data-et="edge" data-id="L_ARR_ST_0" data-points="W3sieCI6MTQ2OC4wMzMzNDA0NTQxMDE2LCJ5Ijo2NDZ9LHsieCI6MTQ5My4wMzMzNDA0NTQxMDE2LCJ5Ijo2NDZ9LHsieCI6MTUxOC4wMzMzNDA0NTQxMDE2LCJ5Ijo2NDZ9LHsieCI6MTU4Ni42NzYxOTc1OTY5NTg3LCJ5Ijo2MTV9XQ==" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M1050.632,767L1068.532,752.333C1086.432,737.667,1122.233,708.333,1144.3,693.667C1166.367,679,1174.7,679,1182.381,678.252C1190.063,677.503,1197.092,676.007,1200.606,675.259L1204.121,674.51" id="mermaid-_r_mv_-L_NET_ARR_0" style=";" data-edge="true" data-et="edge" data-id="L_NET_ARR_0" data-points="W3sieCI6MTA1MC42MzE3NjU2NTA5NTIsInkiOjc2N30seyJ4IjoxMTU4LjAzMzM0MDQ1NDEwMTYsInkiOjY3OX0seyJ4IjoxMTgzLjAzMzM0MDQ1NDEwMTYsInkiOjY3OX0seyJ4IjoxMjA4LjAzMzM0MDQ1NDEwMTYsInkiOjY3My42Nzc0MTkzNTQ4Mzg3fV0=" data-look="classic" marker-end="url(#mermaid-_r_mv__flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path></g><g><g><g data-id="L_F1_TS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_F2_TS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_F3_TS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_F4_TS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_F5_TS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_TS_GW_0" transform="translate(0, 0)"></g></g><g><g data-id="L_GW_JF_0" transform="translate(0, 0)"></g></g><g><g data-id="L_GW_NV_0" transform="translate(0, 0)"></g></g><g><g data-id="L_GW_JS_0" transform="translate(0, 0)"></g></g><g><g data-id="L_GW_VW_0" transform="translate(0, 0)"></g></g><g><g data-id="L_GW_AG_0" transform="translate(0, 0)"></g></g><g><g data-id="L_JS_ARR_0" transform="translate(0, 0)"></g></g><g><g data-id="L_JF_ST_0" transform="translate(0, 0)"></g></g><g><g data-id="L_NV_ST_0" transform="translate(0, 0)"></g></g><g><g data-id="L_ARR_ST_0" transform="translate(0, 0)"></g></g><g><g data-id="L_NET_ARR_0" transform="translate(0, 0)"></g></g></g><g><g id="mermaid-_r_mv_-flowchart-F1-0" data-look="classic" transform="translate(121.96666717529297, 199)"><rect style="" x="-88.34166717529297" y="-27" width="176.68333435058594" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-58.34166717529297, -12)"><rect></rect><foreignObject width="116.68333435058594" height="24"><p>Friend 1 (laptop)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-F2-1" data-look="classic" transform="translate(121.96666717529297, 303)"><rect style="" x="-88.96666717529297" y="-27" width="177.93333435058594" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-58.96666717529297, -12)"><rect></rect><foreignObject width="117.93333435058594" height="24"><p>Friend 2 (phone)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-F3-2" data-look="classic" transform="translate(121.96666717529297, 407)"><rect style="" x="-77.01667022705078" y="-27" width="154.03334045410156" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-47.01667022705078, -12)"><rect></rect><foreignObject width="94.03334045410156" height="24"><p>Friend 3 (TV)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-F4-3" data-look="classic" transform="translate(121.96666717529297, 511)"><rect style="" x="-88.34166717529297" y="-27" width="176.68333435058594" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-58.34166717529297, -12)"><rect></rect><foreignObject width="116.68333435058594" height="24"><p>Friend 4 (laptop)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-F5-4" data-look="classic" transform="translate(121.96666717529297, 615)"><rect style="" x="-88.96666717529297" y="-27" width="177.93333435058594" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-58.96666717529297, -12)"><rect></rect><foreignObject width="117.93333435058594" height="24"><p>Friend 5 (phone)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-TS-6" data-look="classic" transform="translate(386.98333740234375, 378)"><rect style="" x="-101.05000305175781" y="-27" width="202.10000610351562" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-71.05000305175781, -12)"><rect></rect><foreignObject width="142.10000610351562" height="24"><p>Tailscale mesh VPN</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-GW-16" data-look="classic" transform="translate(668.0333404541016, 378)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Caddy reverse proxy + Authentik SSO</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-JF-17" data-look="classic" transform="translate(1338.0333404541016, 378)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Jellyfin (shared library, per-user state)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-NV-18" data-look="classic" transform="translate(1338.0333404541016, 506)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Navidrome (shared music library, per-user playlists)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-JS-19" data-look="classic" transform="translate(1003.0333404541016, 607)"><rect style="" x="-102.16666412353516" y="-27" width="204.3333282470703" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-72.16666412353516, -12)"><rect></rect><foreignObject width="144.3333282470703" height="24"><p>Jellyseerr (requests)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-ARR-20" data-look="classic" transform="translate(1338.0333404541016, 646)"><rect style="" x="-130" y="-51" width="260" height="102" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -36)"><rect></rect><foreignObject width="200" height="72"><p>Sonarr / Radarr / Prowlarr / qBittorrent behind Gluetun VPN</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-VW-21" data-look="classic" transform="translate(1003.0333404541016, 82)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Vaultwarden (one account per friend)</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-AG-22" data-look="classic" transform="translate(1003.0333404541016, 210)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>AdGuard Home with per-client rules</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-ST-35" data-look="classic" transform="translate(1673.0333404541016, 576)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Storage: ZFS pool + media library</p></foreignObject></g></g><g id="mermaid-_r_mv_-flowchart-NET-42" data-look="classic" transform="translate(1003.0333404541016, 806)"><rect style="" x="-130" y="-39" width="260" height="78" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-100, -24)"><rect></rect><foreignObject width="200" height="48"><p>Usenet provider + indexers / debrid</p></foreignObject></g></g></g></g></g><defs></defs><defs></defs><linearGradient id="mermaid-_r_mv_-gradient" gradientUnits="objectBoundingBox" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#cccccc" stop-opacity="1"></stop><stop offset="100%" stop-color="hsl(180, 0%, 18.3529411765%)" stop-opacity="1"></stop></linearGradient></svg>

## On the money-sharing part

Yes, I agree — with three conditions.

**Where you're right:** five people on one stack is dramatically cheaper per head than five Netflix/Spotify/1Password/NordVPN subscriptions. Shared hardware amortised five ways is a fraction of the cost, and the isolation you described is the correct way to structure it — shared library, separate identities, so nobody sees anyone else's playlists, watch history, or vault. That's not a compromise, it's the design.

**The three conditions:**

1. **Split the *recurring* costs, not the hardware.** Drives, CPU, and electricity are yours and stay yours. Usenet provider, indexers, and the seedbox or debrid subscription are the pot everyone pays into. Otherwise you're financing everyone's access and eating the depreciation.
2. **Write down what happens when someone leaves.** This is where friend groups actually break. Who owns the data, who keeps paying, does a departing member take their vault with them. Vaultwarden makes this easy if you use separate organisations — export and hand it over. Settle it before the first invoice, not after the first falling-out.
3. **Price it honestly against what it replaces.** Run the maths: provider + two indexers + debrid + a share of drive replacement is $25–35/month total, or $5–7 each. That's real money saved, but you're the one who loses an evening when a container breaks. Take the cheap seat in the split — call it payment for the on-call.

And one thing to be clear-eyed about: **you are now running a service**, not a hobby. Five friends across multiple timezones means your uptime, your bandwidth, and your disk health are someone else's evening. That's fine if you want it — just don't discover it in month three.

## Concrete build order

1. Mini PC with an Intel iGPU (QuickSync for transcoding), plus a cheap NAS or a couple of large drives.
2. Proxmox or Debian, then Docker. Tailscale on the host.
3. Vaultwarden first — it's the highest-value service and proves the model works.
4. Jellyfin and Navidrome, then five accounts each, then test the isolation properly before inviting anyone.
5. Authentik in front of it all.
6. Prowlarr, one download client behind Gluetun, one of Sonarr or Radarr. Get one episode through the pipeline end to end.
7. Jellyseerr last, once the pipeline is trustworthy.
8. Backups for Vaultwarden and the Jellyfin/Navidrome config volumes — 3-2-1, and test a restore.

Tell me your upload speed and whether there's an iGPU in the box, and I'll tell you where the transcode ceiling actually is and whether five remote streamers is realistic on your line.

this is a serious world of things i guess. i wanna imagine what actually happens  
Here's a proper, sorted catalogue. Think of it like building your own mini data center, in tiers, not all at once. First, core needs. Backups, secure remote access, like Tailscale or WireGuard, plus a password manager like Vaultwarden, and network level ad blocking like Pi-hole. These make your whole setup safe and usable daily. Second, daily convenience, file sync, photos, maybe Jellyfin for media you legally own. Third, development stack, Git hosting like Gitea, CI runners, maybe container registries if you get deeper into DevOps. Fourth, nice to have, home automation with Home Assistant, monitoring dashboards, personal wiki, maybe small web apps for experiments. Fifth, heavy stuff like GPU powered AI or advanced networking labs, only when budget and time allow. Subscriptions, keep only what you can't realistically self-host like a trustworthy VPN, maybe domain fees, maybe a cloud backup target. You mentioned torrent sources. Just be careful. Your streaming setup should ideally use legitimate sources where possible. You can still learn all the same architecture without depending on questionable addons. If you want, we can map this onto a simple budget and a build timeline so you're not overwhelmed.

this is a list of things that chatgpt said which exist. i wanna compare my lifestyle or the self hosting things to a person who normally no self host and uses subscriptions. and how convenience, money and all are different from us  
consider the service a lot use. not eveything. like i might use media server, audio for music, vaultwarden, pihole, etc etc which are used widely and stuff and even site hosting backend and frontend. immich and stuff too. dont think i will use everything from the chatgpt list. only what i might use as i have said and as a soon to be network and systems engineer. and how a similar person setup work in non self host way

Let's make it concrete. Two people, same outcomes, same evening. Call the other one Sam — same age, same job track, rents, owns a phone and a TV, uses subscriptions, has never opened a terminal.

## The two of them, per service

| Outcome | Sam | You | Who's better off |
| --- | --- | --- | --- |
| Watch a series tonight | Opens Netflix, it's there, 1080p, subtitles | Opens Jellyfin, it's there if Radarr grabbed it, quality set by profile | Sam on certainty, you on catalogue and bitrate |
| Find something obscure | Not on any service, or region-locked | Request it, arrives in 20 minutes | You, decisively |
| Music | Spotify, 100M tracks, algorithm, offline sync, car integration | Navidrome, only what you own, no algorithm | Sam, decisively |
| Passwords | 1Password Families $4.99 | Vaultwarden, free, self-hosted | You on cost and privacy, Sam on never thinking about it |
| Ad blocking | NextDNS $1.99, works everywhere instantly | Pi-hole, whole network, but LAN-only without a VPN | You on effect, Sam on portability |
| Photos | Google One 2TB $9.99, unlimited free compression tier | Immich, unlimited, real face recognition, no compression | You, strongly — this is the clearest win on the list |
| A website | Vercel free tier, or Pro $20 | Your box, real backend, real DB, real cron | Depends — you on capability, Sam on never patching it |
| When something breaks | Files a ticket, waits | Is the ticket | Sam |

## The money

That's the chart above. Cash-only, self-hosting is roughly half — about $36/month against $72. Not a dramatic gap, and most of your $36 is usenet, indexers, electricity, and amortised hardware, so it's not free either.

Add your time and it inverts hard. Six hours a month of building, patching, and firefighting at $25/hour is $150. Self-hosting becomes $186/month against $85. If you bill your evenings at anything like market rate, **you lose on money by a factor of two.**

Three things follow from that:

**You only win the money argument at scale.** One person self-hosting to replace $72 of subscriptions is buying a hobby, not saving cash. Five friends splitting a stack is different — the per-head figure drops to single digits and the labour amortises across people who benefit.

**The savings are real but they're not the point.** The $36 is genuine and the ceiling is unlimited, unlike Google's storage upsell. But if cost were the only metric you'd just use NextDNS free and Google's compressed tier and stop.

**Sam's costs creep, yours don't.** Sam's $72 becomes $85 becomes $95, silently, forever, with ads injected and features removed. Your $36 is stable and under your control. That's worth something real, just not $150/month.

## The convenience, honestly

Sam wins most of this and it's not close.

He has zero setup, zero maintenance, zero on-call. Every app is native on every TV, console, and car head unit. New releases appear on release day without anyone configuring a quality profile. When it's slow, he doesn't wonder whether it's his upstream, his disk, or a container. When he moves house, nothing migrates. He can hand his parents a login and it just works. He has never once said "hold on, the arr stack is down."

You have all of the inverse. And some of it is structural, not fixable: no algorithm on Navidrome, no licensing on Jellyfin, no mobile-first client for half of it, no "it just works on the TV in the Airbnb."

## Where you genuinely win

Not everything here is a trade. Some of it is a straight upgrade:

**Immich over Google Photos.** Unlimited at your disk cost, no compression, no storage-full nag, real facial recognition, no scanning your library for ad targeting. Google's free tier compresses and their 2TB is $120/year forever. This one alone justifies the box.

**Vaultwarden.** Full Bitwarden, free, on your hardware, no cloud dependency. $60/year saved and better privacy.

**Pi-hole.** Blocks across every device including the smart TV and the IoT junk that has no per-app setting. NextDNS can't do that.

**Hosting with a real backend.** Serverless has cold starts, execution limits, and per-seat pricing that punishes you for success. Your box has a real database and a real cron and doesn't care how many people visit.

**Catalogue.** No region locks, no "leaving this month," no title vanishing mid-series.

**No enshittification.** Netflix adds an ad tier, Spotify caps your library and device count, Google kills products on a whim. Your stack only changes when you change it.

**Your data stays yours, in open formats, exportable, forever.**

## The reframe that matters for you specifically

Sam's $186-equivalent is a cost. Yours isn't, because you're a soon-to-be network and systems engineer and the homelab *is the product*.

Sam has watched five years of Netflix. You will have, by the same point, run DNS, TLS, a reverse proxy, VLAN segmentation, ZFS, container orchestration, backups and restores, an identity provider, monitoring, and an incident or two you fixed at 1am. That's the difference between reading about `systemd` and having debugged it. It's a portfolio, it's interview material, and it's the reason "self-hosting cost me $150 a month in time" is a slightly dishonest accounting — you were going to spend those evenings learning anyway.

Sam's stack teaches him nothing. Yours teaches him the job.

## What I'd actually run from your list

Ranked by payoff:

1. **Immich** — clearest win, do it first, buy the drives for it.
2. **Vaultwarden** — cheap, easy, high value.
3. **Jellyfin** — worth it if you have the library; skip if you don't.
4. **AdGuard Home** — better than Pi-hole for your case, per-client rules and DoH.
5. **Site hosting** — do it for the portfolio, not for production reliability.
6. **Navidrome** — only if you own music. If you're a Spotify algorithm user, keep Spotify and don't pretend otherwise.

Skip Gitea and CI runners until you have something to version. Skip Home Assistant unless you have devices. The ChatGPT list is a menu, not a checklist.

## The one thing Sam has that you won't

**Nobody to call.** Sam's worst case is a support queue. Your worst case is you, at 1am, on your own.

That's the actual price. Everything above is arithmetic; that's the part you have to decide about.

Want me to spec the Immich and AdGuard build on a realistic budget, and put numbers on what the five-person split looks like per head?

you only considered the service i know. i also want you to consider services which i might use if ever get to know it. since i dont know much on the self hosting services. and also now consider multiple scenarios on sharing them as a family of 5, friend group of 5 and both. faamily means no money from them, but save money for them. friend means get maintanece money but the crucial things like vault are not with me. they self host or use bitwarden. non crucial ones like book, music, movies kinda things only i store. maybe even immich i hope it doesnt break often. also family of 5 + friend 5

Good constraint set, and the Vault instinct is right. Let me give you a principle first, because it decides everything below.

## Sort by blast radius, not by usefulness

The question isn't "is this service good," it's "if this dies at 2am, who is locked out of what."

| Tier | Definition | Where it lives |
| --- | --- | --- |
| **0 — lockout** | Failure locks someone out of their life | Not on your box, or replicated off it |
| **1 — data loss** | Failure loses something irreplaceable | Your box, but with real backups and offsite copy |
| **2 — inconvenience** | Failure means "watch something else tonight" | Your box, freely, for anyone |
| **3 — yours** | Failure affects only you | Your box, lab area |

Vault is Tier 0 because of something specific: **TOTP seeds**. If a friend stores their password manager on your box and you also become their 2FA seed store, your dead drive is their dead bank account, their dead email, their dead everything. Recovery means their backup codes, which they keep in the vault, which is gone. That's the loop you're avoiding. Same reasoning applies to their email and their domain DNS.

So: Tier 0 off-box. Tier 2 is where friends belong. That's exactly what you already said, and it's correct.

## The expanded catalogue, sorted

**Tier 1 — data, worth hosting with backups**

- **Immich** — photos. Already covered; still the best single item on this list.
- **Paperless-ngx** — scans, OCRs, and indexes documents. Warranty, leases, medical, receipts. Genuinely transforms a household. Shared for family, awkward for friends because the contents are sensitive.
- **Audiobookshelf** — audiobooks and podcasts, per-user progress. Superb, and a family favourite.
- **Kavita / Komga / Booklore** — comics, manga, ebooks. Per-user reading position.
- **Actual Budget** — envelope budgeting, bank import. Excellent for a household, private enough that friends usually skip it.
- **Baikal** — shared CalDAV/CardDAV. Family calendar and contacts, no Google.
- **Linkwarden / Readeck** — bookmark and read-later archiving.
- **Kopia / restic + Backblaze B2** — the backup layer itself. Non-optional.

**Tier 2 — media and shared convenience**

- **Jellyfin**, **Jellyseerr**, **Sonarr/Radarr/Prowlarr/Bazarr** — the stack you know.
- **Navidrome** — music. Pair with **beets** for tagging and **slskd** for filling gaps.
- **ErsatzTV / Tunarr** — fake linear TV channels. Novelty, but people love it.
- **Tube Archivist** — archives YouTube channels you actually watch, before they vanish.
- **Mealie / Tandoor** — recipes, shopping lists, meal plans.
- **Homebox / Grocy** — household inventory, warranties, expiry dates.
- **Memos** — tiny self-hosted notes.
- **Ntfy** — push notifications, and the channel everything else alerts through.
- **AdGuard Home** — network ad blocking, per-client rules.
- **Home Assistant** — only if you have devices. Enormous rabbit hole.
- **Frigate** — NVR for IP cameras. Needs a Coral or a decent iGPU; heavy.

**Tier 3 — yours, and your career**

- **Containerlab / GNS3 / EVE-NG**, **VyOS**, **OPNsense**, **FRR** — routing and switching labs. For a future network engineer this is the highest-value thing on the page.
- **Proxmox** — hypervisor, run everything above on it.
- **Wazuh**, **Suricata/Zeek**, **Graylog/Loki** — SIEM and IDS. Interview material.
- **Prometheus + Grafana**, **Uptime Kuma**, **Beszel**, **Dozzle** — monitoring and logs.
- **Authelia/Authentik**, **Traefik/Caddy**, **Headscale/Tailscale**, **Pangolin** — the plumbing.
- **Forgejo + Woodpecker** — git and CI, when you have code.
- **Ollama + Open WebUI**, **Whisper**, **SearXNG**, **Stirling PDF**, **IT-Tools**, **changedetection.io**.
- **Ansible**, **Renovate**, **Dockge** — because at ten users you stop doing things by hand.

Now the three scenarios.

## A — Family of five, no money

**Character:** LAN or near-LAN, non-technical, high trust, low tolerance for breakage, and they will not read instructions. Uptime matters more than features.

**Host:** Immich, Audiobookshelf, Jellyfin, Kavita, Paperless, Mealie, Homebox, Baikal, Actual Budget, Ntfy, AdGuard, Home Assistant if they have devices.

**Don't host for them:** SSO gauntlets (they'll lose the password to the password to the password). Local accounts only, simple names, and you set them up.

**Money:** you eat it — roughly $25–35/month plus hardware. What they save is concrete: five people's Google One at $120/year each is $600/year, and Immich replaces it outright. That's the honest pitch: you're converting your electricity bill into their storage bill.

**Risk:** the big one. Family photos are the least replaceable data most people own, and now they're on your drive. This means a real 3-2-1 backup with an offsite copy, a tested restore, and ZFS or SnapRAID so a single dead disk isn't a family tragedy. Immich also churns through storage faster than anything else here — 5 people at 2GB/month is 120GB/year before thumbnails and ML models.

**Admin:** low technical load, high emotional load. You are now the household's IT department, and the calls come from people who can't debug. "The photos aren't loading" at 9pm on a Sunday is the job.

## B — Friend group of five, maintenance money

**Character:** remote, different countries, semi-technical, paying, and they'll expect it to work because they're paying.

**Host:** media, music, books, comics, requests. Tier 2 only.

**Don't host:** Vault, TOTP, email, domain DNS, finance. Their answer: Bitwarden Premium at $10/year, or their own Vaultwarden on a $4 VPS, or KeePassXC over Syncthing. One shared Vaultwarden *organisation* for group secrets is fine and different — a shared collection for the server, the wifi, the streaming logins. Their personal vault stays theirs.

**Immich for friends:** yes, but as clearly-labelled best-effort, and only if your backup target is real. It's the heaviest thing you'd run for them and the one most likely to generate a "my phone can't upload" message from another timezone. If you're not confident, don't offer it — a half-supported photo backup is worse than Google.

**Money:** split recurring only. Realistic recurring here is usenet $8, two indexers $4, domain $1.25, electricity $6, offsite backup $5, optional seedbox $10 — about $25–35/month, or **$5–7 per head**, plus a $10/month hardware fund to $8–10. Collect via one pot (Wise, Splitwise, a shared account). Don't chase individuals for $8.

**Risk:** five remote streamers is real exposure. Different countries means different enforcement postures and, for the truly paranoid, jurisdiction shopping on where the box sits. Practically: keep the \*arr side behind the VPN container, and never expose qBittorrent's port unproxied.

**Admin:** the money converts directly into expectation. Paying friends get to file bugs, and you get to be the one who fixes them.

## C — Both, ten people

Now it's a system, and the numbers are the argument.

**Bandwidth:** 1080p direct play is ~8–10 Mbps per stream. Five concurrent is 40–50 Mbps of *upstream*. Without symmetric fibre you transcode, and 720p transcode is ~3 Mbps each — survivable, but only with QuickSync, and only until four people watch at once. Check your upload before promising anything to anyone.

**Storage:** photos ~10GB/month for five, media ~1–2TB/year for five requesters. Budget 8TB usable to start, and know it's a subscription of its own.

**Separation is mandatory, not optional.** Two Jellyfin instances or two clearly split libraries and user groups, separate ZFS datasets, and a quota discipline so a friend's remux binge can't fill the pool your family's photos sit on. Family on local accounts; friends through Authentik so revocation is one click.

**The social problem nobody warns you about:** friends pay, family doesn't, and they'll all find out. Say it out loud up front — family gets it free because they're family, friends pay because the box exists partly to serve them. Then let the friends' money fund the hardware the family uses, and be transparent that it does. Resentment starts when that's discovered rather than stated.

**Realistic budget:** $45–60/month recurring, friends covering $40–50 of it, plus $600–900 hardware up front. Ten people is also the point where a single box stops being enough — you'll want a second for storage and a proper backup target, which is another few hundred.

**Admin:** 8–12 hours a month, and now with two audiences who want different things and neither of whom wants to hear "it's a hobby."

## Verdict

Start with **A**, and start with Immich and Audiobookshelf only. Family is the lower-stakes proving ground: same house, easy debugging, nobody paying, and you learn whether you actually enjoy being on-call before anyone's money is involved.

Then add **B** once the backup restores cleanly and you've gone three months without a family incident. Friends are the harder audience and the one you should meet with a stack that already works.

Do **C** only if A and B are both boring by then. Ten users is where a homelab becomes a small ISP, and the honest test is whether six months of A and B felt like a hobby or a second job.

Want the Immich backup design and the storage math for scenario A, including what a tested restore actually looks like?

it feels like a magic totall control, very good quality media at hands etc.  
Your laptop is the **Acer Aspire 5 A515-54G**.

Ноутбук Acer Aspire 5 A515-54G Silver (NX.HFREU.004) ᐈ Купить Ноутбук Acer Aspire 5 A515-54G Silver (NX.HFREU.004) по низкой цене в Киеве и Украине | интернет-магазин Цитрус

**Acer Aspire 5 (A515-54G)**

Model identified

8th Gen Intel · NVIDIA dedicated graphics

## Your laptop configuration

| Component | Specification |
| --- | --- |
| Model | Acer Aspire 5 A515-54G |
| Processor | Intel Core i5-8265U |
| CPU generation | 8th Gen (Whiskey Lake) |
| CPU cores / threads | 4 cores / 8 threads |
| Base frequency | 1.60 GHz |
| Maximum Turbo | 3.90 GHz |
| RAM | 8 GB DDR4 |
| Dedicated GPU | NVIDIA GeForce MX250 |
| GPU VRAM | 2 GB GDDR5 |
| Storage | SSD (capacity unconfirmed) |
| Display | 15.6-inch FHD (1920 × 1080) |

Sources:

image

Acer: Flipkart.com+2

## Important details

- **CPU:** The i5-8265U is a 15W quad-core processor with Hyper-Threading.
- **GPU:** The MX250 is a dedicated NVIDIA Pascal GPU. It is considerably more capable than Intel UHD 620 for graphics workloads.
- **RAM:** Acer's product documentation indicates 4 GB onboard plus an upgradeable memory slot, with up to 20 GB supported.

	image

	images-eu.ssl-images-amazon.com+1
- **Display:** Full HD, 15.6 inches.

**One distinction:** This is different from your Dell Latitude 7390 / i7-8650U laptop with 16 GB RAM and Intel UHD 620.

I have the Acer's model and core specifications identified, but I don't have confirmation of its current SSD capacity or whether its RAM has been upgraded.

i have this. can it be a good starting point to the self hosting. to learn and get into it. like maybe for a year i will only have this laptop for the self hosting. how will it help, what cant i do

Thought for 23s

The user has an Acer Aspire 5 A515-54G: i5-8265U, 8GB RAM, MX250, SSD unknown. They also have a Dell Latitude 7390 / i7-8650U / 16GB.

They ask: can this be a good starting point for self-hosting to learn, for a year, only this laptop. How will it help, what can't I do?

Be honest and practical. This is a genuinely reasonable learning box for a year — for learning, not for serving 10 people.

Key technical points:

1. **CPU is fine for learning, marginal for transcoding.** i5-8265U is Whiskey Lake, 4C/8T, 15W. It has **Intel UHD 620** with QuickSync — Whiskey Lake supports H.264 and HEVC 8/10-bit decode+encode, and VP9 decode. But NOT AV1 (obviously) and no HEVC 10-bit encode? Actually Whiskey Lake/Gen9.5 supports HEVC 10-bit decode and encode... QuickSync in Gen9.5 does support HEVC 8-bit and 10-bit decode, and HEVC encode (8-bit main). But it's UHD 620 — 1-2 simultaneous streams realistically before it strains. Also the MX250 does NOT help with Jellyfin transcoding (Jellyfin/Plex use NVENC; MX250 does have NVENC — Pascal GP108 has NVENC, supports H.264 and HEVC encode). Actually MX250 is GP108, which has NVENC/NVDEC. Pascal NVENC = H.264 + HEVC 8-bit, no B-frames. It can do maybe 2-3 streams. But Plex requires... Plex hardware transcoding with NVIDIA needs Plex Pass; Jellyfin NVENC works free. But MX250 mobile in a laptop, 15W TDP shared, and Optimus switching complicates it. Realistically QuickSync via UHD 620 is the easier path but 15W CPU throttles hard under sustained load.

Honest answer: 1-2 concurrent transcodes max, maybe 3 at low bitrate. Fine for a family in one house, painful for 10 remote people.

1. **8GB RAM is the real constraint.** This is the bigger limit than the CPU. Proxmox + several containers + Immich ML + Jellyfin + ZFS ARC = RAM pressure. Immich's ML container alone wants 2-4GB. You'd need to add RAM (upgradeable to 20GB, 4GB soldered + slot). Recommend 16GB stick → 20GB. That's a $30-40 fix and it's the single highest-value upgrade.
2. **Storage is the wall.** Laptop = 1 M.2 + maybe 1 2.5" SATA. Realistic: 1-2TB internal, plus USB external for backups/media. USB 3.0 external is fine for media playback (sequential), bad for a ZFS pool or heavy DB writes. No RAID possible internally; USB RAID is fragile.
3. **What it's actually great for:**
	- Everything Tier 3. Containerlab, VyOS, OPNsense, Proxmox, Wazuh, Suricata, Ansible, Grafana, Gitea, Ollama (small models on MX250/CPU — slow but works).
	- Docker fundamentals, Compose, reverse proxy, TLS, Tailscale, Authentik, AdGuard.
	- All the Tier 2 lightweight stuff: Navidrome, Kavita, Audiobookshelf, Memos, Ntfy, Uptime Kuma, Linkwarden, Mealie.
	- Learning the \*arr stack end to end — it's mostly I/O and CPU-light.
	- Jellyfin for one or two people, direct play.
	- Immich for one or two people with a small library, ML disabled or throttled.
	- It teaches you resource constraints, which is arguably better training than a beefy box.
4. **What it can't do:**
	- 10 remote users with transcoding.
	- Large Immich library with ML.
	- ZFS with real redundancy (need multiple disks).
	- Sustained load — 15W throttles, laptop thermals, fan noise.
	- Battery degradation if left plugged 24/7 (set charge limit if available, or accept it).
	- Lid-close = sleep = downtime unless configured.
	- Wake-on-LAN / remote power control is awkward.
	- Dual role: it's a laptop, so it's also the thing you carry — unless you dedicate it.
	- No ECC, no IPMI.
	- Reliability: consumer laptop, single PSU, thermal paste aging, one USB port failure = array gone.
5. **Big caveats for a 24/7 laptop server:**
	- Disable sleep on lid close (`logind.conf` HandleLidSwitch=ignore), set power profile.
	- Undervolt / limit turbo to control heat (or accept).
	- Clean it, repaste if hot.
	- Battery: leave plugged, use charge threshold (Acer has Acer Care Center, or `tlp` thresholds).
	- Ethernet via USB adapter for stability — do NOT rely on wifi for serving.
	- Consider it disposable: the box is $200 used, nothing on it is precious beyond backups.
6. **The Dell Latitude 7390 is arguably the better box**: i7-8650U (same class, higher clocks), 16GB RAM already, Latitude = business chassis, easier serviceability, better cooling, real ethernet? The 7390 has... it's a 13" business ultrabook, has RJ45? The Latitude 7390 has a micro-RJ45? Actually 7390 13" has no RJ45 I think, but the 7390 2-in-1... Hmm. Some Latitude 7390 have RJ45 via a drop-down port — yes, the Latitude 7390 has a folding RJ45 port. Good. And 16GB already, business build, better thermals, easy bottom panel access.  
	→ Recommend the Dell as the server, the Acer as the client/experiment box. Or run Proxmox on the Dell and keep Acer for portability.

Actually the user says "for a year i will only have this laptop." So answer within that, but note the Dell is the better candidate if it's also theirs (it is — "your Dell Latitude 7390"). So the honest advice: use the Dell as the host, the Acer as your daily. If only the Acer, fine, but upgrade RAM.

1. **Laptop-as-server specifics for a year:** it's a legitimate and common way to start. The "old laptop homelab" is a canonical beginner path. It costs nothing, it's quiet-ish, low power (~15-25W idle). Downsides are real but for learning it's ideal.
2. Also: don't do the 10-person plan on this. Do scenario A single-household scale.
3. Storage recommendation: internal SSD for OS + Docker + configs (backed up), USB 3.0 external HDD for media library, and a second external for backup. Add a small UPS if possible (laptop battery is its own UPS actually — a plus).
4. Honest ceiling numbers: ~1-2 transcodes, ~3-4 direct-play streams over gigabit ethernet, Immich for ~1-2 users up to ~100-200GB, media library ~2TB max, containers ~15-20 comfortable, ~30 at a stretch with 20GB RAM.

Let me also give a concrete 12-month plan: months 1-3 networking/Docker/Proxmox, 4-6 services, 7-9 \*arr + Jellyfin, 10-12 monitoring/backup/security labs. And what to buy: 16GB DDR4 SO-DIMM (~~$35), USB 3.0 gigabit adapter (~~$15), 2TB external HDD (~$60), UPS optional.

Cost: ~$110-150 total.

Should I use a table? Yes for can/can't. Maybe a small chart? Probably not needed.

Also address the "magic total control" line — validate it, briefly, then get real.

Let me also mention: it's a good training constraint — learning on limited hardware teaches you to measure and optimize, which is the actual sysadmin skill. But don't mistake it for a production box.

Also: thermals — i5-8265U in an Aspire 5 with MX250 will hit 90C+ under sustained load, throttle to ~1.6GHz. So sustained transcode = bad.

Also: 8GB RAM with Proxmox — Proxmox itself ~1GB, ZFS ARC eats RAM (cap it), Immich ML 2-4GB. Realistically 20GB needed for a comfortable stack.

Also the MX250 + Optimus: getting NVENC working in Jellyfin on a laptop with Optimus is fiddly; the iGPU is easier. Mention briefly.

Format: no emoji. Headers. Be direct.

Let me write. Keep it tight-ish but complete.

One more: "how will it help" — answer genuinely: it's how nearly everyone starts; the constraint forces you to learn measurement, and every skill transfers. But it caps at one household.

Let me write the answer.

Done

That's the right instinct and a legitimate starting point — the "old laptop as a server" is how most of this scene actually began, including for people now running racks. But let's be precise about where it's good and where it stops, because the honest answer is more useful than encouragement.

## First, a correction on which laptop

You have two. The **Dell Latitude 7390** is the better server: i7-8650U, 16GB already, business chassis with easier bottom-panel access, better cooling, and a folding RJ45. The Acer is a consumer ultrabook with 8GB, 4GB of it soldered.

If both are yours and both are available, put Proxmox on the **Dell** and use the Acer as your daily. If it really is the Acer alone for a year, everything below still applies, but the RAM ceiling becomes the binding constraint and you should fix that first.

## What the Acer actually is, technically

The i5-8265U is a 15W quad-core. In an Aspire 5 chassis with an MX250 sharing the thermal budget, sustained load means 90°C and a throttle down toward base clock. That's the defining property: **it is fast in bursts and slow in sustained work.**

The MX250 is Pascal GP108, so it has NVENC — but it's a laptop Optimus setup, which makes it fiddly for Jellyfin. The iGPU's QuickSync (UHD 620) is the easier path: H.264 and HEVC decode/encode, no AV1. Realistic ceiling is **one to two transcodes, maybe three at low bitrate.** Direct play is free and unlimited, which is why your first move is to make everything direct play.

**8GB RAM is your real wall.** Proxmox wants ~1GB, ZFS ARC eats whatever you let it, and Immich's ML container alone wants 2–4GB. The slot supports a 16GB SO-DIMM for 20GB total. That's a ~$35 upgrade and it is the single highest-value thing you can do to this machine.

## What it's genuinely good for

- **Everything Tier 3.** Containerlab, VyOS, OPNsense, FRR, Wazuh, Suricata, Ansible, Grafana, Forgejo, Dozzle. Routing and security labs are the highest-value thing for your career and they're all light.
- **All the fundamentals.** Docker, Compose, reverse proxy, TLS, Tailscale, Authentik, AdGuard. The plumbing is the skill.
- \* *The whole *arr stack, end to end.** It's I/O and light CPU; this box will run it fine and teach you the pipeline properly.
- **Light Tier 2.** Navidrome, Kavita, Audiobookshelf, Memos, Ntfy, Uptime Kuma, Linkwarden, Mealie.
- **Jellyfin for one or two people, direct play.**
- **Immich for one or two people, ML throttled or disabled, small library.**
- **Ollama with small models** — slow on CPU/MX250, but it runs, and that's enough to learn the shape.

There's a real argument that constrained hardware is *better* training. On a beefy box you throw RAM at problems. Here you learn to measure, cap, tune, and prioritise — which is the actual sysadmin skill. Every bit of it transfers.

## What it can't do

| Limit | Reality |
| --- | --- |
| Concurrent transcodes | 1–2, throttling under sustained load |
| Concurrent streams, direct play | ~3–4 over wired gigabit |
| Immich | 1–2 users, ~100–200GB, ML crippled |
| Storage | One M.2, maybe one 2.5" SATA, plus USB externals |
| Redundancy | None internally. No RAID. One dead disk is a rebuild |
| ZFS | Technically possible on one disk; no real parity |
| Container count | ~15–20 comfortable at 20GB, ~30 at a stretch |
| Users | One household. Not ten remote people |
| Uptime | Consumer laptop, single PSU, aging thermals, no IPMI |
| Mobility | It's a laptop — if you carry it, it's down |

**The 10-person plan does not fit on this.** Scenario A at one-household scale does.

## Laptop-specific things you must do

These aren't optional if it's running 24/7:

- **Disable lid-close sleep.** `HandleLidSwitch=ignore` in `logind.conf`, or it dies every time you shut it.
- **Wired ethernet via USB 3.0 adapter.** Never serve over wifi.
- **Cap ZFS ARC** in `/etc/modprobe.d` if you use ZFS.
- **Set battery charge thresholds** (`tlp`) — leaving it at 100% plugged for a year cooks the cell. The battery is also your built-in UPS, so this is a genuine bonus of the form factor.
- **Undervolt or cap turbo**, and repaste if it's more than two years old.
- **Clean the fan.** Quarterly.
- **Treat it as disposable.** It's a $200 used machine; nothing on it is precious except the backups.

## The year, mapped

**Months 1–3:** Debian or Proxmox, Docker, Compose, reverse proxy, Tailscale, Authentik. Add the RAM stick and the ethernet adapter in week one. Break things freely.  
**Months 4–6:** AdGuard, Navidrome, Audiobookshelf, Jellyfin with one library. Get direct play working for everything before you touch transcoding.  
**Months 7–9:** Prowlarr, one download client behind Gluetun, Sonarr. One episode through the pipeline. Then Immich, small, with a backup target.  
**Months 10–12:** Uptime Kuma, Grafana, Wazuh. Then Containerlab and VyOS — this is where the year pays for itself career-wise.

**Buy list:** 16GB SO-DIMM ~$35, USB gigabit adapter ~$15, 2TB external HDD ~$60, second external for backup ~$60. Around $170 total. Internal SSD for OS, configs and databases; media on USB 3.0 external; backups on the second.

## On the "magic total control" feeling

It's real, and it's the correct feeling — you're looking at the difference between renting an outcome and owning the mechanism. But keep one thing straight: for a year this box is a **laboratory, not a service.** It will teach you the entire job. It will not survive being the thing ten people depend on, and if you try to make it do that you'll learn the wrong lesson — that self-hosting is unreliable — when what you actually learned is that you outgrew the hardware.

Build on it, outgrow it, then buy a mini PC with an iGPU and a real disk shelf when the ceiling arrives. Want me to lay out the week-one build — OS choice, partitioning, and the first five containers — so you're not staring at a blank install?

Daily limit reached

Come back tomorrow, or upgrade your plan for higher daily limits.