---
title: keiba
description: a living-room horse-race betting game, rebuilt as a static demo with bots
category: technical
date: 2026-12-15
repo: https://github.com/billythemoose/keiba-demo
demo: https://keiba.ineedmoreinformation.com/
draft: true
---

keiba (競馬, Japanese for horse racing) is a party game for watching recorded horse races. A TV spins a wheel to pick a race. Everyone on the couch joins on their phone and picks a horse before the race starts, or stakes part of a shared bankroll on one. Then the race plays on the TV and the winners get paid. The original ran on a laptop on the home network and streamed the races from a Plex library at another location. The demo is a static page: you are the host and one player, and four bots fill out the field.

- Demo: [https://keiba.ineedmoreinformation.com/](https://keiba.ineedmoreinformation.com/)
- GitHub: [billythemoose/keiba-demo](https://github.com/billythemoose/keiba-demo)

## The original

It started as a small web app to browse a Plex library, put videos into named groups and spin a wheel to pick one to watch. The game layer came later: a host starts a game session on a group, players join at `/join` with a 4-letter code, and each spin of the wheel becomes a round.

- **Rounds.** The host spins, the server picks the race (not the browser, so the spin can't be gamed), players lock in a horse, and the host starts the race and records the winner. Nobody can see anyone else's pick until the race starts.
- **Points or betting.** Points mode scores a flat point per correct pick. Betting mode gives each player a balance and runs a real parimutuel pool: winners get their stake back plus a share of the losers' stakes in proportion to what they put in. If nobody picks the winner, the pot is lost.
- **Leaderboard.** All-time standings in either mode, with a per-player reset that keeps their history.

### Tech stack

| Layer | Technology |
|---|---|
| Front end | Angular 20, TypeScript 5.9, RxJS, `hls.js` for playback |
| Server | Node 22 and TypeScript on `node:http` only: no framework, a hand-written router |
| Data | JSON files on disk |
| Live updates | Long-polling with a version counter and `node:events` |
| LAN name | A hand-written mDNS responder for `http://horse.local` |
| Joining | 4-letter codes, plus a hand-written QR encoder (no library) |
| Video | A remote Plex Media Server, transcoded to HLS and proxied by the server |
| Tests | `node:test` against a mock Plex server (server); Karma and Jasmine (client) |

### Architecture

<figure>
<svg viewBox="0 0 760 380" role="img" aria-labelledby="ka-title ka-desc" class="dg-karch" style="width:100%;height:auto">
<title id="ka-title">Original keiba architecture</title>
<desc id="ka-desc">On the home network, players' phones and the TV or laptop that hosts the game all talk to one Node server. The phones join, pick and stake, and follow the game by long-polling the session state. The TV long-polls the same state and plays the race video as an HLS stream from the server. Devices find the server at horse.local through the server's own mDNS responder. The server keeps its data in JSON files and holds the Plex token. Over the internet, it fetches metadata and HLS transcodes from a remote Plex Media Server where the recorded races live, and it used plex.tv once to sign in and find that server.</desc>
<defs><marker id="ka-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 Z"/></marker></defs>
<style>
.dg-karch text{fill:var(--global-text-color);font-size:12px;text-anchor:middle}
.dg-karch .name{font-weight:500;font-size:13px}
.dg-karch .sub{fill:var(--global-text-color-light);font-size:11.5px}
.dg-karch .note{text-anchor:start;font-size:11.5px;fill:var(--global-text-color-light)}
.dg-karch .box{fill:var(--global-card-bg-color);stroke:var(--global-text-color-light);stroke-width:1}
.dg-karch .main{fill:var(--global-card-bg-color);stroke:var(--global-theme-color);stroke-width:2}
.dg-karch .ln{stroke:var(--global-text-color-light);stroke-width:1.5;fill:none}
.dg-karch .dash{stroke:var(--global-text-color-light);stroke-width:1.5;fill:none;stroke-dasharray:4 4}
.dg-karch .head{fill:var(--global-text-color-light)}
.dg-karch .msg{paint-order:stroke;stroke:var(--global-bg-color);stroke-width:4px}
.dg-karch .frame{fill:none;stroke:var(--global-text-color-light);stroke-width:1;stroke-dasharray:2 3}
.dg-karch .tag{text-anchor:start;font-size:11px;font-weight:500;fill:var(--global-text-color-light)}
</style>
<rect class="frame" x="10" y="10" width="445" height="320" rx="6"/>
<text class="tag" x="22" y="28">home network</text>
<rect class="frame" x="475" y="10" width="275" height="320" rx="6"/>
<text class="tag" x="487" y="28">internet</text>
<rect class="box" x="30" y="60" width="130" height="50" rx="4"/>
<text class="name" x="95" y="82">Phones</text>
<text class="sub" x="95" y="99">join · pick · stake</text>
<rect class="box" x="30" y="220" width="130" height="50" rx="4"/>
<text class="name" x="95" y="242">TV / laptop</text>
<text class="sub" x="95" y="259">host · wheel · race</text>
<rect class="main" x="250" y="100" width="185" height="120" rx="4"/>
<text class="name" x="342" y="122">Node server</text>
<text class="sub" x="342" y="141">node:http, no framework</text>
<text class="sub" x="342" y="158">JSON-file stores</text>
<text class="sub" x="342" y="175">mDNS: horse.local</text>
<text class="sub" x="342" y="192">holds the Plex token</text>
<line class="ln" x1="160" y1="85" x2="248" y2="128" marker-end="url(#ka-arrow)"/>
<text class="msg" x="200" y="88">long-poll</text>
<line class="ln" x1="160" y1="245" x2="248" y2="196" marker-end="url(#ka-arrow)"/>
<text class="msg" x="208" y="252">long-poll · HLS</text>
<line class="ln" x1="435" y1="140" x2="558" y2="140" marker-end="url(#ka-arrow)"/>
<text class="msg" x="497" y="133">metadata · HLS</text>
<rect class="box" x="560" y="105" width="170" height="70" rx="4"/>
<text class="name" x="645" y="127">Plex Media Server</text>
<text class="sub" x="645" y="145">remote location</text>
<text class="sub" x="645" y="162">recorded races</text>
<path class="dash" d="M435 200 H500 V255 H558" marker-end="url(#ka-arrow)"/>
<text class="msg sub" x="500" y="232">once</text>
<rect class="box" x="560" y="230" width="170" height="50" rx="4"/>
<text class="name" x="645" y="252">plex.tv</text>
<text class="sub" x="645" y="269">sign-in · find the server</text>
<text class="note" x="10" y="362">Browsers only ever talk to the server on the LAN. The Plex token and the remote server's address never reach them.</text>
</svg>
<figcaption>The TV and the phones run the same Angular app. The TV opens the host screens, and the phones open <code>/join</code>.</figcaption>
</figure>

### The interesting parts

- **`horse.local` without touching the router.** Typing an IP and port on a phone at a party is a non-starter, so the server answers mDNS itself. Getting every phone to resolve the name took six fixes to the responder: pinning multicast to the default-route interface when VPN tunnels were up, answering AAAA as well as A, "legacy unicast" replies for Android's one-shot resolver, announcing on startup and honouring the QU bit so Safari's system resolver trusts it, a second IPv6 socket for a network where phones only queried over `ff02::fb`, and a watcher that rebuilds both sockets when the network changes. The QR code is the fallback when none of that works.
- **Long-polling instead of WebSockets.** `GET /state` holds the request open for about 25 seconds and returns as soon as the session's version counter moves. A `node:events` emitter wakes the waiting requests. It's a few dozen lines on `node:http` with no extra dependency, and it gets through anything that passes plain HTTP.
- **Playback the browser can't do on its own.** The race files are MPEG-2, which no browser decodes. The server starts a Plex transcode session and proxies the HLS playlists and every segment, so the token stays on the server. Plex rejected the first version with a bare 400 because it always asked for the video to be direct-streamed. Checking the item's codec first and asking for a real transcode when it isn't browser-safe fixed it.
- **Hidden picks.** The server stores everything, then redacts per viewer: a phone sees its own pick and a count of who has locked in, and everyone's picks appear only when the host starts the race.

## What the demo changes

The original needs a LAN, a laptop running the server and a Plex library, so the demo keeps the game and swaps out everything around it.

| | Original | Demo |
|---|---|---|
| Players | A host on the TV and players on their phones | One page with the host panel and your phone side by side, plus four bots |
| Game logic | The Node server | The same engine, ported to run in the browser |
| State | JSON files on the server | `localStorage`, with a "Reset demo" button |
| Live updates | Long-polling | None needed: a `DemoGameService` with the same interface as the HTTP one |
| Hidden picks | Redacted by the server | Redacted by the same code. Bots only ever see what a phone sees |
| Videos | A remote Plex library, transcoded and proxied | Unlisted YouTube embeds through the IFrame Player API |
| Winner | Recorded by the host | Read from the race list, with manual entry if a video won't play |
| Joining | 4-letter code, `horse.local` or the QR code | The QR code opens the demo itself |
| Hosting | A laptop on the home network | Private S3 bucket behind CloudFront, defined in AWS CDK |

The bots have different styles: Careful Kumi bets small on her lucky number, Gambler Gen bets big, and the other two sit in between. None of them can cheat: each one decides from the same redacted view a player's phone gets.

### Demo tech stack

| Layer | Technology |
|---|---|
| App | Angular 21, TypeScript 5.9, RxJS, no server |
| Video | YouTube IFrame Player API, through a hand-written component |
| Hosting | S3 (private, OAC), CloudFront, ACM, Route 53, AWS's managed security-headers policy |
| Infrastructure | AWS CDK v2 in TypeScript, one stack, deployed with one command |
| Tests | Karma and Jasmine (app); `node:test` with CDK assertions (infra) |

## Known limitations

- It's one browser. The bots stand in for the other players, and there's no shared game across devices.
- The races are YouTube embeds, so a video can be blocked or taken down. If one won't play, the round still finishes by entering the winner by hand.
- YouTube may show suggested videos when a race is paused, and the demo can't cover the player.
