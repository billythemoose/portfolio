---
title: keiba
description: a living-room horse-race betting game
category: technical
date: 2026-12-15
demo: https://keiba.ineedmoreinformation.com/
draft: true
---

Keiba is a local-area-network prediction market platform where individuals can express their love of equestrian performance activities through the power of finance. 

I turned Japan World Cup into a betting game. 

The demo puts the whole thing on one page to simulate the experience.

- Demo: [https://keiba.ineedmoreinformation.com/](https://keiba.ineedmoreinformation.com/)

## How it started

My roommate and I found out about Japan World Cup through [a VideoGameDunky video](https://www.youtube.com/watch?v=Npxw4Y7w9RE) and immediately needed more information on it. We went to Amazon, figured out there were multiple "seasons" of the game and that they ship straight from Japan. We made the smart decision and ordered the full set. 

My friends and I turned it into a drinking game where you can bet on the horses. Watch the introduction video, decide what horses you like, bet drinks on the horses and see who comes out on top. We hosted the videos on a local media server and would pull them up at whichever house was hosting the party. 

I wanted to see if I could create a mobile local server to host the betting portions of the game, similar to how Jackbox works but entirely offline without having to modify the local network. I've used mDNS in the past for backend system communication and wanted to see if it would work for this. It mostly worked in the end but the easiest solution was still having someone scan a QR code containing the server IP address: [getting every phone to find the server](#getting-every-phone-to-find-the-server).

The app itself started as a small web app to browse a Plex library, put videos into named groups and spin a wheel to pick one to watch. A host starts a game session on a group, players join at `/join` with a 4-letter code, and each spin of the wheel becomes a round.

- **Rounds.** The host spins, the server picks the race (not the browser, so the spin can't be gamed), players lock in a horse, and the host starts the race and records the winner. Nobody can see anyone else's pick until the race starts.
- **Points or betting.** Points mode scores a flat point per correct pick. Betting mode gives each player a balance and runs a real parimutuel pool: winners get their stake back plus a share of the losers' stakes in proportion to what they put in. If nobody picks the winner, the pot is lost.
- **Leaderboard.** All-time standings in either mode, with a per-player reset that keeps their history.

Most of it was built in about a week in September 2026, in 27 numbered stages, each with a "done when" check that had to pass before the next one started. The name-resolution work carried on into November and December.

## Tech stack

| Layer | Technology |
|---|---|
| Front end | Angular 20, TypeScript 5.9, RxJS. `hls.js` is the only dependency outside Angular |
| Server | Node 22 and TypeScript on `node:http` with a 100-line hand-written router. No runtime dependencies |
| Data | JSON files in `data/`, read and written with `fs` |
| Live updates | Long-polling with a per-session version counter and `node:events` |
| LAN name | A hand-written mDNS responder on `node:dgram`, about 750 lines |
| Joining | 4-letter codes, `http://horse.local`, and a hand-written QR encoder (about 440 lines, no library) |
| Video | A remote Plex Media Server, transcoded to HLS and proxied by the server |
| Tests | 57 server tests on `node:test`, against a mock Plex server and fake mDNS sockets; Karma and Jasmine on the client |

## Architecture

<figure>
<svg viewBox="0 0 760 410" role="img" aria-labelledby="ka-title ka-desc" class="dg-karch" style="width:100%;height:auto">
<title id="ka-title">keiba architecture</title>
<desc id="ka-desc">On the home network, players' phones and the TV or laptop that hosts the game all talk to one Node server. Phones find it as horse.local through the server's own mDNS responder, or by scanning a QR code that holds its IP address. The phones and the TV follow the game by long-polling the session state, and the TV plays each race as an HLS stream from the server. The server serves the Angular app and the API on port 80, keeps its data in JSON files and holds the Plex token. Over the internet, it fetches metadata and HLS transcodes from a remote Plex Media Server where the races live, and it used plex.tv once to sign in and find that server.</desc>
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
<rect class="frame" x="10" y="10" width="445" height="350" rx="6"/>
<text class="tag" x="22" y="28">home network</text>
<rect class="frame" x="475" y="10" width="275" height="350" rx="6"/>
<text class="tag" x="487" y="28">internet</text>
<rect class="box" x="30" y="55" width="140" height="56" rx="4"/>
<text class="name" x="100" y="78">Phones</text>
<text class="sub" x="100" y="96">/join · /leaderboard</text>
<rect class="box" x="30" y="265" width="140" height="56" rx="4"/>
<text class="name" x="100" y="288">TV / laptop</text>
<text class="sub" x="100" y="306">wheel · race · host</text>
<rect class="main" x="255" y="95" width="185" height="160" rx="4"/>
<text class="name" x="347" y="117">Node server</text>
<text class="sub" x="347" y="137">node:http · 40 routes</text>
<text class="sub" x="347" y="154">app + API on port 80</text>
<text class="sub" x="347" y="171">JSON files in data/</text>
<text class="sub" x="347" y="188">long-poll /state</text>
<text class="sub" x="347" y="205">mDNS responder</text>
<text class="sub" x="347" y="222">holds the Plex token</text>
<line class="ln" x1="170" y1="72" x2="253" y2="125" marker-end="url(#ka-arrow)"/>
<text class="msg" x="222" y="88">long-poll</text>
<line class="dash" x1="170" y1="98" x2="253" y2="200" marker-end="url(#ka-arrow)"/>
<text class="msg sub" x="196" y="160">mDNS</text>
<text class="msg sub" x="196" y="175">or QR</text>
<line class="ln" x1="170" y1="290" x2="253" y2="235" marker-end="url(#ka-arrow)"/>
<text class="msg" x="222" y="292">long-poll · HLS</text>
<line class="ln" x1="440" y1="145" x2="558" y2="145" marker-end="url(#ka-arrow)"/>
<text class="msg" x="499" y="138">metadata · HLS</text>
<rect class="box" x="560" y="110" width="170" height="70" rx="4"/>
<text class="name" x="645" y="132">Plex Media Server</text>
<text class="sub" x="645" y="150">another house</text>
<text class="sub" x="645" y="167">the race videos</text>
<path class="dash" d="M440 225 H505 V280 H558" marker-end="url(#ka-arrow)"/>
<text class="msg sub" x="505" y="257">once</text>
<rect class="box" x="560" y="255" width="170" height="50" rx="4"/>
<text class="name" x="645" y="277">plex.tv</text>
<text class="sub" x="645" y="294">sign-in · find the server</text>
<text class="note" x="10" y="392">Browsers only ever talk to the server on the LAN. The Plex token and the remote server's address never reach them.</text>
</svg>
<figcaption>The TV and the phones run the same Angular app. The TV opens the host pages; the phones only ever need <code>/join</code> and <code>/leaderboard</code>.</figcaption>
</figure>

- **The server** is one Node process with no framework. A 100-line router matches the 40 API routes, and any other `GET` falls through to a static file server that serves the Angular build with a single-page-app fallback. It listens on the development port and, when it has the privileges, on port 80 too, so `http://horse.local` needs no port. The mDNS responder and the port-80 listener are both wrapped so a failure in either one only logs a warning.
- **Data** is a JSON file per concern (groups, tags, the game, the Plex connection). In the game file, rounds and picks form a log that a reset never touches. A player's current score and balance are separate fields, and the all-time leaderboard is worked out from the log, so resetting a score never erases history.
- **The game rules live on the server.** It picks the race, so a browser can't rig the wheel, and it redacts the game state per viewer: a phone sees its own pick and a count of who has locked in, and nobody sees anyone else's pick until the host starts the race. Betting mode settles a parimutuel pool, with each payout rounded down so the total never exceeds the pot.
- **Live updates are long-polls.** `GET /state?since=<version>` returns at once if the session has moved on. Otherwise it waits, for up to 25 seconds, on a `node:events` emitter that every change to the session fires. It's a 41-line module with no dependency, and it works on any network that passes plain HTTP. Every waiting request listens for the client hanging up, because writing to a closed response is exactly what crashed the server once already (see below).
- **Plex sits behind the server.** The server signs in to the Plex account once, asks plex.tv where the shared server is, and proxies everything after that: metadata, posters, direct streams and HLS transcodes. Every request to Plex goes through one function. On a network failure, it rediscovers the server, with a 30-second cooldown, a cap of five tries, and one shared attempt however many requests fail at once, and then retries the request.

### A round, end to end

<figure>
<svg viewBox="0 0 760 610" role="img" aria-labelledby="kr-title kr-desc" class="dg-kround" style="width:100%;height:auto">
<title id="kr-title">A round, end to end</title>
<desc id="kr-desc">The host's TV asks the server to start a round, and the server picks a race the session hasn't seen this cycle. Each phone's waiting long-poll returns with the new state. A phone locks in a horse and a stake, and the TV's long-poll returns a count of locked-in picks without showing them. The host starts the race, and every phone's state now shows all the picks. The TV requests the race as HLS. The server starts one Plex transcode session and proxies the playlists and segments, so the token stays on the server. When the video ends, the TV returns to the wheel and records the winner from the race's firstPlace tag. The server settles the pool, and each phone's long-poll returns its result.</desc>
<defs><marker id="kr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 Z"/></marker></defs>
<style>
.dg-kround text{fill:var(--global-text-color);font-size:12px;text-anchor:middle}
.dg-kround .name{font-weight:500;font-size:13px}
.dg-kround .sub{fill:var(--global-text-color-light);font-size:11.5px}
.dg-kround .box{fill:var(--global-card-bg-color);stroke:var(--global-text-color-light);stroke-width:1}
.dg-kround .main{fill:var(--global-card-bg-color);stroke:var(--global-theme-color);stroke-width:2}
.dg-kround .life{stroke:var(--global-text-color-light);stroke-width:1;stroke-dasharray:3 4}
.dg-kround .call{stroke:var(--global-text-color);stroke-width:1.5}
.dg-kround .reply{stroke:var(--global-text-color-light);stroke-width:1.5;stroke-dasharray:5 3}
.dg-kround .head{fill:var(--global-text-color-light)}
.dg-kround .msg{paint-order:stroke;stroke:var(--global-bg-color);stroke-width:4px}
</style>
<rect class="box" x="25" y="16" width="130" height="34" rx="4"/><text class="name" x="90" y="38">TV (host)</text>
<rect class="main" x="225" y="16" width="130" height="34" rx="4"/><text class="name" x="290" y="38">Server</text>
<rect class="box" x="425" y="16" width="130" height="34" rx="4"/><text class="name" x="490" y="38">Phone</text>
<rect class="box" x="605" y="16" width="130" height="34" rx="4"/><text class="name" x="670" y="38">Plex</text>
<line class="life" x1="90" y1="50" x2="90" y2="596"/><line class="life" x1="290" y1="50" x2="290" y2="596"/><line class="life" x1="490" y1="50" x2="490" y2="596"/><line class="life" x1="670" y1="50" x2="670" y2="596"/>
<line class="call" x1="90" y1="88" x2="288" y2="88" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="81">POST /rounds · spin</text>
<text class="msg sub" x="190" y="104">server picks the race, no repeats</text>
<line class="reply" x1="290" y1="138" x2="488" y2="138" marker-end="url(#kr-arrow)"/><text class="msg" x="390" y="131">state v+1 · round open</text>
<text class="msg sub" x="390" y="154">the phone's waiting long-poll returns</text>
<line class="call" x1="490" y1="188" x2="292" y2="188" marker-end="url(#kr-arrow)"/><text class="msg" x="390" y="181">POST /picks · horse 4, stake 20</text>
<line class="reply" x1="290" y1="226" x2="92" y2="226" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="219">3 of 5 locked in</text>
<text class="msg sub" x="190" y="242">picks still hidden</text>
<line class="call" x1="90" y1="280" x2="288" y2="280" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="273">POST /start-race</text>
<line class="reply" x1="290" y1="314" x2="488" y2="314" marker-end="url(#kr-arrow)"/><text class="msg" x="390" y="307">every pick revealed</text>
<line class="call" x1="90" y1="354" x2="288" y2="354" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="347">GET /hls/… playlist</text>
<line class="call" x1="290" y1="384" x2="668" y2="384" marker-end="url(#kr-arrow)"/><text class="msg" x="480" y="377">start one transcode session</text>
<line class="reply" x1="670" y1="414" x2="292" y2="414" marker-end="url(#kr-arrow)"/><text class="msg" x="480" y="407">HLS playlists and segments</text>
<line class="reply" x1="290" y1="444" x2="92" y2="444" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="437">proxied, token stays here</text>
<path class="call" d="M90 476 H120 V500 H94" fill="none" marker-end="url(#kr-arrow)"/>
<text class="msg" x="128" y="492" style="text-anchor:start">video ends → back to the wheel</text>
<line class="call" x1="90" y1="536" x2="288" y2="536" marker-end="url(#kr-arrow)"/><text class="msg" x="190" y="529">PATCH /winner</text>
<text class="msg sub" x="190" y="552">from the race's firstPlace tag</text>
<line class="reply" x1="290" y1="576" x2="488" y2="576" marker-end="url(#kr-arrow)"/><text class="msg" x="390" y="569">settled · you won +60</text>
</svg>
<figcaption>Game updates reach the TV and the phones as answers to a <code>GET /state?since=&lt;version&gt;</code> each browser already had open. During a race, the TV also sends Plex keep-alive reports through the server.</figcaption>
</figure>

## Problems along the way

### Getting every phone to find the server

Typing an IP address and a port on a phone at a party is a non-starter, so the server answers mDNS for `horse.local` itself. The first version answered A queries for the host's IPv4 address over multicast, and that was it. It took six fixes, each found on a real device, before every phone could resolve the name:

1. **Multicast went out on the wrong interface.** The laptop had several VPN tunnel interfaces up next to the Wi-Fi. With group membership left unpinned, the OS could join the multicast group on a tunnel, so other devices' queries never reached the socket. Tests on the laptop itself still passed, because multicast loopback let it hear its own queries. The responder now pins membership and the outgoing interface to whichever interface holds the default route.
2. **Dual-stack clients hung.** The responder only answered A queries. A client that also asked for AAAA waited for an IPv6 answer that never came and gave up after several seconds, even though it already had the IPv4 address. `curl -4` worked instantly while plain `curl` timed out. It now answers AAAA too.
3. **Android looked unfixable, and wasn't.** At first this seemed like a platform gap: Android's browsers don't resolve `.local`. They do, since Android 12, through the system resolver. The catch is that Android sends a one-shot query from a random port and only listens for a direct reply. RFC 6762 calls that "legacy unicast": the reply has to echo the query ID and question, leave the cache-flush bit clear and cap the TTL at 10 seconds. The responder only ever replied to the multicast group, which a one-shot querier never hears.
4. **Then Safari broke.** With Android fixed, Safari and Edge on iOS, and every browser on the Mac, still couldn't open `horse.local`, while `curl` and `dscacheutil` on the same Mac resolved it instantly. WebKit doesn't ask the system resolver the way `curl` does. It goes through Apple's `mDNSResponder` daemon, which doesn't trust a device that only ever answers when asked. `dns-sd -G v4v6 horse.local`, which takes the same path, returned nothing. The fix was to behave like a real Bonjour device: announce the records on startup and periodically (RFC 6762 §8.3), and honour the "unicast reply preferred" bit on the first query for a name (§5.4).
5. **A different Wi-Fi network, and phones went quiet again.** A temporary listener showed the phones' queries arriving only over IPv6 link-local multicast (`ff02::fb`), and the responder only listened on IPv4. It now runs an IPv6 socket alongside, and if a network has no IPv6 that socket just logs a warning.
6. **Switching networks killed it until a restart.** Group membership was set once at startup. After a network change the kernel dropped it, and nothing re-joined. A watcher now fingerprints the default-route interface and its addresses every 5 seconds and rebuilds both sockets when they change.

A later hardening pass went further: a socket pair per LAN interface (on macOS, multicast only reaches the socket that joined on the interface it arrived on), re-joining the group every 60 seconds so switches and access points doing IGMP snooping keep forwarding mDNS, a unicast copy of every multicast reply, TTL-0 "goodbye" records on shutdown and network changes so phones drop a stale address immediately, probing for another device already using the name, and a self-check that runs `dns-sd -G` every minute. The result shows up in the join banner, which tells players to scan the QR code when the name doesn't look healthy.

| Client | How it resolves `.local` | What the responder needed |
|---|---|---|
| iPhone (every iOS browser is WebKit) and every browser on the Mac | Apple's `mDNSResponder` daemon | Announcements, and unicast replies to QU queries |
| Android 12 and later (Chrome, Firefox) | A one-shot query from a random port | Legacy unicast replies |
| Anything dual-stack | Asks for A and AAAA together | An AAAA answer |
| Phones on a network where mDNS is IPv6-only | Queries to `ff02::fb` | An IPv6 socket |
| Android 10 and 11 | No `.local` support | Nothing possible: QR code or IP |
| Windows | Only with Bonjour installed | Nothing possible: QR code or IP |

### What no responder can fix

Some limits sit in the network or the phone, and no amount of server code gets around them. Working through the options settled the design:

- **Wi-Fi gear decides whether multicast arrives.** Access points often drop or rate-limit it to save airtime, enterprise controllers can block mDNS outright, and some consumer and mesh routers have firmware bugs that stop it reaching Wi-Fi clients.
- **A normal DNS name doesn't help Apple devices.** iPhones and Macs only ever resolve `.local` over mDNS, so a DNS server can't serve `horse.local` to them. It would need a second name, like `horse.lan`.
- **Phones get their DNS server from the router.** Without changing the router, the only way to point a phone somewhere else is per phone. On Android, that means switching the Wi-Fi network to a static IP address. Android's "Private DNS" only accepts a hostname with a public certificate, and phones with a custom DNS-over-HTTPS provider bypass the local network's DNS altogether.
- **There's no HTTPS on a LAN.** A certificate a phone trusts needs a public name or a home-made certificate authority installed on every phone: a profile and a manual trust toggle on iOS, and most Android browsers ignore user-installed authorities anyway. So the app is plain `http://`, which turns off browser features that need a secure context. One of them broke playback: `crypto.randomUUID()` doesn't exist over plain HTTP on a LAN address, so the player's transcode session ID failed when the app was opened at `horse.local` or the IP. It now builds the UUID from `crypto.getRandomValues()`.

The rules were no extra hardware and no changes to the router or to anyone's phone. Under those rules, every DNS-based option was out: a record on the router, the laptop acting as the network's DNS server, phones pointed at the laptop by hand, or an iOS DNS profile. mDNS is the only way to get a name. So the design pairs hardened mDNS with a **QR code** on the join banner that holds the plain IP address (`http://<LAN IP>:<port>/join?code=ABCD`). It needs no DNS at all, and phone cameras open it directly. The encoder is hand-written: byte mode, error-correction level M, versions 1 to 10, with the Reed–Solomon codes checked against the specification's published values. In the end that's the easiest way in for most people: scan the code.

### Playing the races in a browser

- **Silent audio, then no video.** The first file to need it, an anime episode, played its picture with no sound: its `eac3` audio is something no mainstream browser decodes. So the server asks Plex to transcode into HLS. Native HLS only works in Safari, which brought in `hls.js`, the project's one exception to "built-ins only". Later, the race videos themselves failed with a bare `400 Bad Request` from Plex. They're MPEG-2, which no browser plays, and the server had always asked Plex to pass the video through unchanged and convert only the audio. It now checks each file's video codec first and asks for a full transcode when the browser can't play it.
- **Transcode sessions are real work on someone else's machine.** Plex kills a session after 180 seconds without "timeline" reports, so the player sends them as a keep-alive and stops the session when you leave. `hls.js` retries a slow playlist load with the same session ID, and each retry restarted the transcode, so the server now starts each session exactly once however many times it's asked. Testing this live, over and over, slowed the shared server down for everyone using it. That's why the HLS proxy now has its own test suite against a mock Plex server.
- **One disconnect could crash the whole server.** Every seek, retry or page change in `hls.js` closes a stream mid-transfer. An unhandled `error` event on those streams took the Node process down. Two separate `Content-Length` mismatches also corrupted HTTP framing badly enough to crash the development proxy. Streams are now piped through a wrapper that handles errors, the server ignores Plex's `Content-Length` on HLS responses, and the request handler has a catch-all. The long-poll endpoint repeats the same disconnect check, since holding requests open on purpose brings that risk straight back.
- **Knowing when a race ends.** The player had no event handling at all at first. A single `ended` listener now sends the host back to the wheel and can record the winner automatically. It's attached once, not every time playback is set up, so retries can't stack duplicate listeners.

### Designing for phones

The host is always on a laptop or the TV, and everyone else is always on a phone. The app started with no responsive styles at all, and a real phone is what found the worst of the problems, not a desktop browser.

- **"I have to zoom out to see the page."** The navigation was one row of six links and a status badge that never wrapped. Its width pushed past the screen on a phone. Below 640 pixels the nav is now a menu with only the two pages a player needs, Join Game and Leaderboard. The front page is `/join`.
- **The bet form looked like it was built for a desktop, because it was unstyled.** The stake field sat in a `<label>` outside the page's `<form>`, so none of the form styles applied to it.
- **The leaderboard** is a nine-column table on a laptop and stacked cards on a phone, with buttons at least 44 pixels tall. The horse picker reflows for any number of horses.

### Smaller ones

- **A status badge that froze for good.** The Plex status badge polled every 30 seconds, but its error handler sat outside the RxJS `switchMap`, so one failed request ended the polling permanently.
- **A save that never happened.** The tag editor's number fields used `ngModel`, which hands back a JavaScript number. The save code called `.trim()` on it, threw a `TypeError` that nothing reported, and never sent the request.
- **`undefined` isn't `null`.** Players saved before betting mode existed had no `balance` field, which would have turned into `NaN` on the first payout. The stores now fill in missing fields on every read, and the file fixes itself the next time it's written.

## Known limitations

- It's plain HTTP, so browser features that need a secure context are out.
- mDNS stops at the edge of the local network segment. A network that filters multicast, Android 10 and 11, and Windows without Bonjour all need the QR code or the IP address.
- `http://horse.local` without a port needs port 80, which means running the server with elevated privileges. Without them it still works on its own port.
- There are no accounts. The phone menu hides the host pages, but anyone on the network can open them.
- The laptop is the whole system. If it sleeps, the game stops.
- Video comes over the household's internet connection, and transcoding runs on someone else's server.

## The demo

The original needs the laptop, the home network and the media server. [The demo](https://keiba.ineedmoreinformation.com/) runs the same game engine in the browser instead, with bots in place of the friends and unlisted YouTube embeds in place of the media server.
