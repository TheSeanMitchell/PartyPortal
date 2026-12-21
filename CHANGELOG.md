# Changelog

## v3.6.0 — Far more party videos, and the calendar open to the world (20 Dec 2026)

Asked for on 19 December: "we really want to see the numbers jump ... the "Live Rock" the "Swim Bikini Runway",
"Festival Mainstage" and/or similar categories jump to much higher numbers. A lot higher. Much much higher." -
"Quality over quantity, like it has been so far." And: Party Portal open to the world, not only Las Vegas.

### The wall: 2,239 -> 6,180 videos, 491 -> 1,265 channels
Searched on 20 December: 17,022 long videos across eight lanes. Kept only full sets and full shows from the people
who own them (the artists, the festivals, the clubs, the fashion houses and the media that film the shows), never
clips, reactions or re-uploads, and never a slow-motion edit or a close-up. Every kept video was then played inside
this site's own page on 20 December: 3,941 played, 13 refused to play outside YouTube and were left out.

| Lane | Videos before | Videos now |
|---|---|---|
| Rock Live | 383 | 643 |
| Swim & Bikini Runway | 253 | 383 |
| Fashion Week Runway | 119 | 499 |
| Festival Mainstage | 172 | 1,472 |
| Cercle & Scenic | 181 | 476 |
| Arena Concerts | 51 | 132 |
| Club & Boiler Room | 167 | 1,101 |
| Rave, DnB & Hard Techno | 79 | 640 |

- New full-concert sources for Rock Live: Pinkpop's own archive, Resurrection Fest, Bloodstock and Qello Concerts.
- Swim & Bikini Runway: full Miami Swim Week, Paraiso and Art Hearts shows.
- Rock Live, Swim, Fashion, Rave and Arena Concerts come up more often on the wall.
- channels.json is 990 KB (254 KB as sent to a browser; was 95 KB). The page and the curator read it as before:
  curate.py checked all 1,265 channels on the new file and kept them all.

### The calendar: open to the world
- 11 more cities from 19hz: Chicago, Seattle, Toronto, Vancouver, Atlanta, Denver, Washington DC, Boston, Detroit,
  Phoenix and Portland, each night at 9 pm local time (Bay Area and Texas now 40 nights each).
- The Where row starts with Worldwide; Las Vegas is last. Measured on a full build on 20 December: 1,268 events and
  46 festivals - Worldwide 490, Las Vegas 688, Miami 74, Ibiza 3.
- curate.py now walks the whole catalogue over the day instead of the same first part each run.
- The service worker is party-portal-v10, so phones pick up the new page on their next visit.

## v3.5.0 — The whole Las Vegas calendar: shows, burlesque, comedy & magic, attractions (7 Dec 2026)

Asked for on 7 December: "every live venue, ticketed event, attraction, burlesque shows, and every type of event we
can scan through and find in Las Vegas ... It really needs to have full 100 percent coverage of all Vegas events."

### What the calendar was missing (measured on 7 Dec)
- The calendar read 54 Concerts.Vegas listings and the nightclub / dayclub calendars: 769 Las Vegas events at 63
  venues. Whole resorts were never read - Luxor, Excalibur, Flamingo, the LINQ, Sahara, Horseshoe, Mandalay Bay's
  show room, Caesars' Spiegeltent, Rio's comedy and burlesque rooms, MGM Grand's show rooms, Planet Hollywood's V
  Theater and Chippendales rooms - so the nightly shows, burlesque revues, comedy clubs, magic rooms and attractions
  that make up most of what happens on the Strip each night were not on it.

### Now read (each answered with events on 7 Dec)
- 27 more venue listings: Luxor (Atrium Showroom, Blue Man Theater, Bodies), Excalibur (Thunderland Showroom,
  Excalibur Arena, 4-D Theater), Flamingo (Bugsy's Cabaret, Flamingo Showroom), the LINQ (Jimmy Kimmel's Comedy
  Club, the Magician's Room, Mat Franco Theater), Planet Hollywood (Chippendales Theater, V Theater / Saxe Theater),
  Caesars (Spiegeltent - Absinthe), Rio (Comedy Cellar, The Empire Strips Back), MGM Grand (KA, David Copperfield,
  the Underground Theater, Brad Garrett's), Mandalay Bay (Michael Jackson ONE), Tuscany (Copa Room), Alexis Park,
  Silver Sevens (Delirious Comedy Club), Durango (Agave Ballroom), the Ahern, BattleBots Arena, the Strat Theater,
  Harrah's Showroom.
- Cirque du Soleil's O (Bellagio) and Mystere (Treasure Island), which have no venue page of their own.
- Two pages each of the Sahara, Horseshoe, LINQ, Paris and Luxor show listings, the comedy, magic, burlesque, adult
  and attractions listings and this week's listing - for Magic Mike Live, the Laugh Factory, the High Roller,
  Jabbawockeez and every smaller room.
- Measured: 1,138 Las Vegas events at 97 venues (was 769 at 63), gathered in under a minute.

### Three new groups under "Venues" in the Las Vegas view
- **Burlesque & adult shows** - Absinthe, Chippendales, Fantasy, Magic Mike Live, Rouge, X Burlesque, Zombie
  Burlesque, Thunder from Down Under, The Empire Strips Back, RuPaul's Drag Race Live.
- **Comedy & magic** - the comedy clubs (Jimmy Kimmel's, Comedy Cellar, Laugh Factory, Brad Garrett's, Delirious,
  Wiseguys), Penn & Teller, Mat Franco, Criss Angel, Carrot Top, Mac King, Jabbawockeez, the Magician's Room.
- **Attractions** - the High Roller, BattleBots, Bodies, Real Bodies, the 4-D Theater.
- A show is placed by its own name first; a room only when the name says nothing. Every show room new to the
  calendar counts as Theaters & shows, never Concerts & arenas. Excalibur's Tournament of Kings is a dinner show, not
  a sports tournament.
- Nightly shows still take three lines (the next three dates, "and N more"), so the new rooms never flood a day.

### Also
- Service worker cache party-portal-v9, so phones pick up the new page.
- Known gaps: the Eiffel Tower Experience, King Tut and Titanic appear only deep in Concerts.Vegas' monthly listings
  and are not reached yet; Concerts.Vegas' Downtown Las Vegas Events Center listing answers with no events.

## v3.4.2 — No repeats: an ended video moves on in its lane (29 Nov 2026)

Asked for on 29 November: a one-video bikini or fashion channel could end and come round again while the other
three tiles played their multi-hour shows - "a single video repeating numerous times while the others play".

### The wall never replays a video back to back
- When a tile's video ends - a one-video channel, or a playlist at its last video - the tile moves on to another
  channel of the same lane (a bikini runway stays a bikini runway, a rock set a rock set, a DJ set a DJ set), and
  starts on a video this device has not seen lately - never the one that just played.
- Playlists play through their list once and no longer loop back to the start; mid-list they carry on as before.
- Unchanged: the wall's mix (live rock, a DJ / party lane, a bikini runway and one free tile), the held wall
  across resizes and reloads, and skip keeping the sound with the tile that had it.
- Measured in a hidden browser: 17 ends fired across all four tiles - every one moved to another channel of the
  same lane with a new video, a mid-playlist end stayed, the mix held, sound and mute stayed where they were.

### Also
- Service worker cache party-portal-v8, so phones pick up the new page.

## v3.4.1 — Twice the live rock, more bikini runway (27 Nov 2026)

Asked for on 26 November: "a solid doubling" of the rock and bikini lanes so they "never run out of LIVE ROCK and
BIKINI videos" - female models only in swim and fashion, and the same high bar. Only channels.json changes.

### Rock: 166 -> 383 videos
- 217 new full live concerts and full festival sets, every one an official upload: WDR Rockpalast 61, Wacken Open Air 54, Hellfest 37, ARTE Concert at the rock festivals (Hellfest, Summer Breeze, M'era Luna) 31, KEXP full performances 24, the bands' own channels 10.
- Blues and hard rock, punk and post-punk, indie, stoner and doom, folk and medieval rock, metalcore, death and
  black metal - at most one or two sets per band.
- Left out on purpose: techno DJ sets, pop, soul and reggae shows, "3 songs" excerpts, multi-band compilations,
  talk and line-up streams, and a second set by a band already added.

### Bikini runway: 150 -> 241 videos, women only
- 91 new full swimwear runway shows (Miami Swim Week, Paraiso, DCSW, Gran Canaria Swim Week, Mercedes-Benz
  Fashion Week Swim, Art Basel), each looked at by eye: female models only, no children.
- Back in after a second look: Omni Beach Swimwear (Miami Swim Week 2025) - the whole show seen through its preview
  frames, women only (a designer's bow at the end). Still out: PALMAS 2026 and four FashionStock multi-designer
  showcases (men walk in them; a child in one).
- Left out: shows with men or co-ed labels, children on the runway, multi-designer showcases, talks, and shows
  that will not play outside YouTube.

### Fashion: 102 -> 119 videos, women only
- 17 new women's couture and ready-to-wear shows: Elie Saab 6, Zimmermann 5, Valentino 4, Zuhair Murad 2.

### Checked
- Every new video played in the embed test on theseanmitchell.github.io (329 of 336 tested played; the rest,
  3 known controls among them, were left out); none is age-restricted.
- channels.json: valid, each channel's playlist matches its videos, every 3.4 channel unchanged, no men's show
  added back. The page mixes rock + party + swim on every one of 10 visits, with 0 console errors.

## v3.4 — The Vegas ticket section, female-only swim and fashion, the wall held (Argus 1.0.3, 27 Nov 2026)

Asked for on 26 November: an "expansive upcoming ticket section" for Las Vegas, filled across the screen
(the NFR, Christmas concerts, special events, what is about to go on sale); female models only in the bikini
and fashion lanes; a new page order; and in Argus's side tab a wall that holds its videos and their places,
with skip keeping the sound where it was.

### The Vegas ticket section (was the Vegas On-Sale Radar)
- A full-width grid, Las Vegas only, never empty, in three parts:
  - **Just announced** - shows that first appeared in the calendar in the last 7 days. The bot now keeps a
    first-seen time for each show, carried over from the events.json the workflow committed before. The
    first build after this upload has nothing to compare with, so nothing is "new" yet - and the page says
    so in plain words.
  - **Going on sale soon** - real on-sale and presale dates from dated announcements, and from Ticketmaster
    when the optional `TICKETMASTER_API_KEY` is set (the best source; see HOW TO INSTALL).
  - **Coming up in Las Vegas** - the major ticketed shows of the next 90 days (arenas, stadiums, Sphere, the
    big theaters and residencies, festivals), each with its date and time (Las Vegas time), venue and
    ticket link, sorted by date: **54 / 170 / 304 in the next 7 / 30 / 90 days** at the build of 27 Nov.
- Filters: NFR, holiday, New Year's Eve, special, sports, concert, theater; 7 / 30 / 90 days; Show more.
  On 27 Nov: NFR 33, holiday 24, New Year's Eve 11, special 4.
- The Wrangler National Finals Rodeo (3-12 Dec, Thomas & Mack Center) and its events: Cowboy Christmas,
  the Downtown Hoedown, the NFR nightly parties and the NFR-week country concerts. Christmas shows such as
  Trans-Siberian Orchestra, Debbie Gibson's Winterlicious, the Las Vegas Philharmonic's "A Very Vegas
  Christmas" and Lindsey Stirling's Snow Waltz. Shows entered by hand from official pages drop themselves
  once past, and give way when the calendar lists the same show that day.
- The calendar also reads Concerts.Vegas's Thomas & Mack Center, sports and Sphere pages and Lee's Family
  Forum; parking listings are skipped, and a multi-day pass listed beside its own nights is left out.
- `health.json` (version 3.4.0) has a `tickets` block with these counts; events.json carries the
  first-seen times.

### Female models only (the bikini and fashion lanes)
- Every SWIM and FASHION video was read (title, channel, full description); all 210 SWIM videos and the
  58 FASHION videos in doubt were also looked at frame by frame. Only shows with female models stay.
- **SWIM 210 → 150 videos**: shows where men walk, menswear and co-ed labels, multi-designer showcases not
  known to be women only, and the shows where a child walks. **FASHION 148 → 102**: men's shows, and shows
  where a man walks or the label is co-ed. Catalogue: 445 channels / 2,017 videos → 440 / 1,911.
- **Coming in a follow-up (channels.json only):** the doubling of the LIVE ROCK and BIKINI lanes (ROCK
  toward 332, SWIM toward 420, with new official, embeddable full shows at the same bar as before), and a
  second look at the swim shows taken out only because they could not be confirmed women only - each one
  comes back if it is.

### The page order
- Videos, then On The Horizon, then the Vegas ticket section, then the Top 10, then the news (with LIVE
  VIDEO off the Top 10 leads, as before).

### The wall is held (Argus's side tab)
- The four tiles - each video, its place in the video and which tile has the sound - are kept for the visit
  (sessionStorage `pp:wall`) through every layout change and reload: shrink the side tab to phone size and
  the heard video carries on in the phone player; widen it again and the same four come back, the heard one
  first, each near where it was; a reload (Argus's F11) brings back the same four with the same tile heard.
- Only Shuffle, new channel and next video change a video. A new visit still deals a fresh four.

### Skip keeps mute
- Next video or new channel on a silent tile brings the new video in silent; the sound stays with the tile
  that had it.

### Also
- `sw.js` cache `party-portal-v7`, so every installed copy picks up 3.4.

## v3.3 — Every Las Vegas venue, the Vegas On-Sale Radar, 210 swim runway videos (Argus 1.0.3, 26 Nov 2026)

Asked for on 23 November: a calendar with "EVERY event" at the Fontainebleau and at every Las Vegas venue,
club, dayclub and arena; near the bottom of the page, an alert "when MAJOR events are about to go on sale";
and at least 100 bikini and fashion show videos each (then "the bikini list going to 200 even").

### Las Vegas, every venue (On The Horizon)
- **Las Vegas events in the next 30 / 60 / 120 days: 250 / 290 / 311 → 334 / 484 / 688, at 60 venues
  (was 33)** - the arenas and stadiums (T-Mobile Arena, MGM Grand Garden Arena, Allegiant Stadium, Sphere,
  Michelob ULTRA Arena), the theaters (BleauLive Theater, Dolby Live, The Colosseum, Encore Theater, the
  Venetian, the Pearl, House of Blues, Brooklyn Bowl, The Smith Center, the showrooms) and the clubs and
  dayclubs (LIV, Omnia, Hakkasan, Tao, Marquee and Marquee Dayclub, Zouk, XS).
- Read from Concerts.Vegas venue pages (51 venues, their schema.org event data: the real venue and start
  time), No Cover Nightclubs calendars (29 clubs and dayclubs), Wynn Nightlife's own XS calendar and 19hz
  (and Ticketmaster with the optional key). Each source stands alone - one failing never empties the
  calendar - the same show from two sources is shown once, and a show that plays every night shows its
  next three dates ("+N more dates").
- **The 🎰 Las Vegas view:** only Las Vegas, by Tonight / This weekend / Next 30 days, by venue type
  (nightclubs, dayclubs, concerts & arenas, theaters & shows, festivals, sports) and by venue. Every time is
  Las Vegas time (PST in winter, PDT in summer), and each event links to its ticket page and the venue's
  own page.
- Fixed from 3.2: Concerts.Vegas had renamed its venue pages, so some shows carried the wrong venue, and
  every show had one fixed time; Las Vegas and Los Angeles club nights (19hz) now carry their real
  Pacific time; "Stratosphere" no longer counts as Sphere.
- Not read, because their terms forbid automated collection: the Fontainebleau, Tao Group, Zouk, Drai's
  and Fremont Street Experience sites and Ticketmaster's web pages (Ticketmaster only through its API key).
  3.2's Eventbrite Las Vegas listing is turned off for the same reason (on the live site it gave 0 events).
  Not on any calendar the bot may read yet: LIV Beach, Azul, Tao Beach, AYU, Encore Beach Club, Drai's,
  Jewel, On The Record and Discopussy.

### The Vegas On-Sale Radar (near the bottom)
- Major Las Vegas shows about to go on sale, or just on sale: the event, the venue, the on-sale date and
  time (Las Vegas time), the presale when it is published, the ticket page and the announcement, a
  countdown; newest announcements first, "NEW" for 48 hours, each kept until a week after its on-sale.
- Without keys it reads TicketNews and Google News on-sale searches and keeps only announcements that give
  a date (on 26 November: P!NK at Sphere). With the optional free Ticketmaster key it also lists
  Ticketmaster's official public on-sale and presale times for Las Vegas.

### The screens
- **Full screen pauses the rest:** when one video goes full screen (TAB, ARGUS, the ⛶ button or the
  player's own), every other silent screen pauses; when it comes back, the ones that were playing carry on
  (a live stream rejoins live). A full screen that is refused leaves nothing paused.
- A silent screen scrolled out of sight pauses and carries on when it is seen again; while the page is
  hidden every silent screen pauses (as in 3.2). The screen with the sound always plays.
- **Every wall of four** (with no station, search or shared link) holds at least one rock screen, one
  rave / DJ / party screen and one swim-runway screen; the fourth is free and every visit deals a fresh
  set (10 test visits: the mix every time, 0 repeats from one visit to the next). Shuffle and 🔀 keep it.

### More to watch
- **Swim & bikini runway 16 channels / 73 videos → 46 / 210**; fashion shows 31 / 148, every one checked
  again; the whole catalogue 419 / 1,884 → **449 / 2,021**.
- The new shows are the organisers' own uploads - Miami Swim Week The Shows (FashionStock), Art Hearts
  Fashion, Gran Canaria Swim Week (Moda Cálida), FashionTV, Miami Swim Week TV, Australian Fashion Week -
  long-form runway shows only, each read by title, channel and description (compilations, re-uploads,
  try-ons, castings, age-restricted videos and anything else unsuited left out) and checked playing on the
  live site. Ten older swim videos that fell short of that bar were taken out.

### For Argus and any other host
- README "The Argus contract": the pause rules and the tile mix.
- `health.json`: version 3.3.0, the Las Vegas counts (30 / 60 / 120 days, venues), every calendar source's
  count, and the on-sale radar's sources and whether the Ticketmaster key is set.

## v3.2 — Four big screens first, a Top 10 like NUZU's, a LIVE VIDEO switch, a winter calendar (Argus 1.0.3, 21 Nov 2026)

Asked for on 21 November ("video, then headlines, then calendar"; "match NUZU its news ability"; the top
bar "to mirror NUZU"). Includes v3.1 (below), which was never uploaded.

### The page, top to bottom
- **Four big screens** (a 2×2 block filling the width the 10-tile wall used, each about 2.5× bigger,
  never taller than one screen) → **Top 10 Most Reported** → **On The Horizon** → all the news tabs.
  Phones keep the single player. With LIVE VIDEO off, the headlines lead.
- **Top 10 · Most Reported:** two columns of five, ranked by how many outlets report each story, then
  newest; at most two per tab. Each shows its tab, the number of outlets, the source and the other
  outlets reporting it, **Read ↗** and **↓ Go to story**. The 🔥 now means a story at least two outlets
  report in the last 24 hours (before, every story under 36 hours had it - all 136).
- **▸ Watch** on a headline that names an artist or brand with a channel here puts that channel on screen.
- **New Year's Eve:** a countdown to your own midnight above the calendar, and a button that shows the
  world's NYE parties and celebrations.

### The top bar, like NUZU's
- ★ SAVED · UPDATED … AGO · LIGHT · LIVE VIDEO · 🎉 PARTY MODE · ↻ SHUFFLE · ? · INSTALL - the same
  switches, in the same order and look, as NUZU 2.4.
- **LIVE VIDEO** (key **V**): off hides and stops every player; remembered (`pp:video`; nothing saved =
  ON); `?video=off` / `?video=on` for one visit. In Argus, Party Portal keeps its own memory, so it
  opens with video on and remembers the choice.

### The screens
- Each screen has **⏭** (the next video in its playlist) and **🔀** (a new channel in that screen; the
  one you are listening to keeps its sound). One screen always comes from the core lanes (swim and
  fashion, rock, clubs and festivals, live cams), and every visit deals a different set.
- While the page is hidden (another browser tab, or Argus showing another tab) the silent screens pause;
  the one being heard keeps playing. Back in view, videos carry on and live streams rejoin live.

### News like NUZU's
- A much wider net: about 250 feeds (was 145) - more outlets for every tab plus short topic searches -
  so the same story is seen from many outlets and counted. The same story is grouped across outlets with
  NUZU's method (the outlet's name dropped from the headline, light stemming, within 24 hours) and every
  story carries the other outlets that report it.
- Measured on one recording of the feeds (21 Nov), the old bot and the new one on exactly the same news:
  stories reported by two or more outlets **22 → 91**, by three or more **7 → 31**.
- Filters re-checked on that recording, every removal read: shopping and Black Friday posts, gift guides,
  horoscopes, promo codes, ticket how-to and resale posts, press releases, record-store product listings,
  sports "World Tours", TV shows and copy-paste sites never reach the page. Ticket news (presales,
  prices confirmed, sell-outs) stays.
- `health.json` each build: feeds read and failed, stories, multi-outlet stories, the calendar, channels.

### More to watch
- **Swim & bikini runway** 12 channels / 60 videos → **16 / 73**; **fashion shows** 13 / 74 → **31 / 148**;
  **live rock** 13 / 81 → **29 / 166**. The whole catalogue: 381 channels / 1,712 videos → **419 / 1,884**.
- The same bar as 3.0: official uploads only (the show, the broadcaster - WDR Rockpalast, ARTE Concert,
  KEXP, Wacken - the fashion house's own channel, the band's own channel), long-form, and every new video
  checked playing on the live site (172 played; one that refused to embed was left out). Picks were read
  by hand: re-uploads and acts that are not rock were taken out.
- No age-restricted official show came up, so no "Watch on YouTube" cards were needed. Vimeo was checked:
  its swim-week runway videos are by independent videographers (mostly 2012-2018), not the shows' own
  organisers, so none were added.

### The winter calendar
- **29 new dates, each from the organiser's, city's or tourism board's own page:** New Year's Eve in
  Sydney, Tokyo, Hong Kong, Bangkok, Dubai, Berlin, Paris, London, Rio, New York (Times Square), Miami,
  Las Vegas and Los Angeles; the Australian and New Zealand summer (Beyond The Valley, Lost Paradise,
  Field Day, Wildlands, Laneway in four cities, Pitch, Rhythm and Vines, Northern Bass); the Thailand season
  (Wonderfruit, Tomorrowland Thailand, EDC Thailand); Tulum (ANYMA presents ÆDEN; Zamna and Day Zero were
  already there and are confirmed). 52 festivals in all (was 23); festivals that run through New Year's Eve
  appear under the NYE filter.
- Left out until they are announced: Auckland's Sky Tower NYE (its 2026 page is not up), the Full Moon
  Party (no official calendar), Afterlife Tulum, Falls Festival (on hiatus), Origin Fields, Juicy Fest, FOMO.

### For Argus and any other host
- README: "The Argus contract" - the saved keys, the URL options, the TAB/ARGUS message, the accent
  hand-in, the held video, and the Argus tests to run.

## v3.1 — Held videos, TAB and ARGUS full screen, four bigger screens (Argus 1.0.2, 14 Nov 2026)

Asked for in the 13 November notes for Argus 1.0.2. Every point below was measured in a hidden
Edge on this page, with stand-in YouTube players (no network): the old page and the new one.

### The video you are listening to is held when the window changes size
- **Before:** crossing the phone/desktop line (600 px wide) threw every player away and dealt a new
  set, so a video you were listening to was lost the moment Argus's side tab was dragged wider or
  narrower.
- **Now:** once a video's sound is on, it is **held**. Made wide, it becomes the first wall tile and
  the wall fills in around it; made narrow, it becomes the phone player - the same video, at the
  same spot (measured: 7 s in on the phone, 11 s on the wall after), its sound still on. Live
  streams rejoin live. With no sound on, a resize deals a fresh set exactly as before.
- A video that is **full screen** is never pulled out by a resize any more: the switch waits until
  full screen ends (before, the resize crossed the same line and destroyed the player on screen).

### Full screen at every width
- The phone player had **no** full-screen button; it has one now.
- Inside Argus each video has two: **TAB** (fills Argus's side tab) and **ARGUS** (Argus gives the
  tab its whole window). In any ordinary browser the single ⛶ button stays as it was.

### Four bigger screens
- The desktop wall shows **4** videos instead of 10, so each is bigger. A phone still shows one.

### Argus's colours
- Inside Argus, on Party Portal's Onyx, the colour of the Argus theme in use is handed in for the
  accent (selected chips and the like). On Argus's own Onyx nothing changes: Party Portal's Onyx
  already is Argus Onyx.

Files changed: `index.html` only.

## v3.0 — Neon + Onyx, 1,724 verified videos in 392 playlist channels, a worldwide calendar, 12 news tabs (8 Nov 2026)

Every number below was measured: the old and new code were run on the same recorded news and
calendar pages, and both pages were opened in a real browser (Edge) at desktop and phone size.

### Two looks, one switch
- **Neon** (default) keeps the Party Portal pink / cyan / purple / gold, on a brighter deep-violet
  base with glass panels, glow and a neon rule under the top bar.
- **Onyx** dark mode uses exactly the NUZU 2.3 / Argus Onyx colours: true black, neutral greys,
  colour only as markers, white-on-red LIVE labels.
- The *Dark* switch in the top bar (or `T`) remembers the choice on the device (`pp:theme`).
  `?theme=dark` / `?theme=light` force a look for one visit, so Argus can open Onyx later.
- **Contrast:** 36 of 1,670 text elements failed WCAG AA before (2.2%); now **0** in both looks, on
  desktop and phone. No text is smaller than 12 px any more (149 calendar labels were 8.3 px on phones).
- The gold shimmering cards stay, in both looks, but now mark real headliners and festivals: they
  were 115 of the first 150 calendar cards (77%), now about 1 in 14.

### Videos: why you kept seeing the same ones, and 4x more of them
- **Why:** 5 of the 10 wall slots were always live cams, and there were only 5 cams, so the same
  cams showed on every visit; single videos always started at 0:00; nothing was remembered
  between visits; and the 2.x catalogue had stopped growing (`channels.json` last changed 27 Jul:
  the YouTube key the old curator needed was never set). Measured: 3 of 10 tiles repeated from one
  launch to the next.
- **Now — playlist channels:** every non-live channel is a playlist of about 6 verified videos from
  one official source (or a lane mix). Each time a channel is shown it starts on a random video this
  device hasn't seen lately, then plays on through its list; the tile label follows the video that is
  playing. A theme-weighted shuffle picks channels across all lanes (at most 2 tiles per lane), the
  device remembers the last ~160 channels and ~600 videos shown, and long sets start at a random
  point. Measured on **10 consecutive visits: 100 tiles, 100 different videos, 100 different
  channels, 0 repeats** (2.x: 3 of 10 tiles repeated on every visit).
- **1,724 videos in 392 channels across 19 lanes** (was 153 single videos in 16): Cercle & Scenic
  181, Festival Mainstage 172, Retro MTV & Spring Break 171, Club & Boiler Room 167, Live World Cams
  96, Pool & Beach Parties 94, Hip-Hop Live 90, Rock Live 81, Rave/DnB/Hard Techno 79, Latin 75,
  Melodic Techno 75, Fashion Week Runway 74, Anjuna Open Air 68, Swim & Bikini Runway 61,
  Carnival & Street Parties 60, Afro House 60, Psytrance 57, Arena Concerts 51, 24/7 Radio 12.
  A broken video is skipped inside its channel instead of losing the tile; 2.x favourites and
  `?ch=` links to single videos open the channel that now holds that video.
- **Every one checked:** uploaded by the official channel of the event, venue, label, broadcaster
  or the artist (fan re-uploads removed, e.g. the 2025 VS show and the MTV Spring Break specials,
  whose uploaders were not the rights holders); exists and is embeddable (YouTube oEmbed); plays as
  an embed on theseanmitchell.github.io itself (all 1,614 candidates were loaded as embeds on the
  live domain in a browser: 5 refused and were dropped); long-form; live cams and radio actually live. The old
  catalogue had 10 dead videos (including the Bourbon Street and Times Square cams), 1 that refused
  embedding and 15 dead playlists - all gone.
- **Stations are back**: one chip per lane with its count, plus Favorites and search. Keys 1-9,
  `F`, `pp:station` and the calendar's "Watch on the wall" work again (in 2.x they did nothing).
- **Deep links fixed:** `?ch=` featured the wrong channel on desktop (the wall was redrawn when
  `channels.json` arrived); the page now waits for the catalogue and draws the wall once.
- **`curate.py` needs no key any more.** Every run it checks each channel (oEmbed; the public watch
  page for live cams and radio; playlist pages), drops dead ones (an offline live stream after 2
  runs in a row), and refills Live World Cams from official cam operators when that lane runs low.
  It refuses to write if a run would drop more than 15% at once. The YouTube-key growth path stays
  as an option, now limited to official channels.

### On The Horizon
- Big ‹ › buttons, scroll-snap, edge fades, a "More →" hint, a thicker coloured scrollbar, arrow
  keys / drag / mouse-wheel scrolling, a live count, and **View all** (grid with "Show more").
- Filters with counts: **When** (Tonight, This weekend, This month), **Where** (Las Vegas, Ibiza,
  Miami, LA, NYC, Worldwide), **Type** (Festival, Club, Dayclub, Concert, Residency).
- **24 festivals with dates their organisers announced** (EDC Orlando, Art Basel Miami Beach,
  Zamna and Day Zero Tulum, Rio Carnival, Mardi Gras, EDC Mexico, Tomorrowland Winter, Ultra Miami,
  Coachella, Tomorrowland Brasil, Rolling Loud, EDC Las Vegas, Cercle Festival, Sonar,
  Glastonbury, Ultra Europe, UNTOLD, Creamfields, Notting Hill Carnival, Burning Man and more).
  Editions not yet announced (Tomorrowland Belgium, Lollapalooza, Sziget 2027) are left out rather
  than guessed. Each one drops off by itself after it ends (all 2026 entries in 2.x had expired).
- New sources next to the Vegas club and concert calendars: Discotech (Miami clubs, schema.org
  data), 19hz.info (LA, Miami, Bay Area, Vegas, Texas electronic listings), Eventbrite nightlife
  pages (NYC, LA, Miami, Vegas, London, Ibiza; filtered to parties). Each source is isolated, past
  events drop, duplicates merge. Measured on the same recording: **300 Las Vegas-only events ->
  497 events + 24 festivals** (Las Vegas 324, Miami 67, LA 43, NYC 11, worldwide 51, Ibiza 1 while
  its clubs are closed for winter).

### Party & Culture News
- **12 tabs with counts:** EDM & Dance, Techno & House, Festivals, Nightlife & Clubs, Las Vegas,
  Ibiza & Global, Rock, Hip-Hop, Pop & Tours, Fashion & Swim, Retro & Culture, Tickets & Lineups.
- **113 outlets + 33 topic feeds** (was 78 feeds, several duplicated): added Billboard, Pollstar,
  IQ, JamBase, Kerrang!, Revolver, Louder, Blabbermouth, XXL, Complex, Vibe, Revolt, AllHipHop, The
  FADER, Vogue, WWD, Harper's Bazaar, ELLE, Business of Fashion, SI Swimsuit, Far Out, Dazed, i-D,
  PAPER, VICE, MTV, the Las Vegas Review-Journal, Vital Vegas, Las Vegas Sun, Miami New Times,
  LA Weekly, Remezcla, The Guardian Music and more. Feeds Google News no longer serves were
  replaced by the publishers' own RSS or removed.
- Short, high-signal keywords per tab. On the same recorded feeds the keyword gate matched
  **17% -> 49%** of headlines, and **403 -> 1,352** headlines passed every filter.
- **Promo / junk filter** (from NUZU 2.3): ticket how-tos and resale, promo codes, betting,
  horoscopes, puzzle answers, shopping deals, sponsored posts, "how to watch" guides and
  press-release wires. On 5,093 recorded headlines it removed 35 (0.7%), each one read by hand.
- 60 -> 140 stories per refresh, at least a few in every tab; publisher logos only for rated
  outlets (unknown ones caused 404 errors in the console).

### Also
- Canonical, Open Graph, README and `_config.yml` used `theseamitchell` (missing "n"); fixed.
- Service worker v4: data files are network-first and stored once under their plain name (2.x
  added a new cache entry for every visit).

## v2.7 — Every major Vegas venue in "On The Horizon" + Party Mode parity

### The whole city, not just the clubs
"On The Horizon" now pulls in **every major Vegas concert venue** alongside the No Cover club/dayclub calendar — Sphere, T-Mobile Arena, Allegiant Stadium, the Colosseum at Caesars, Dolby Live & MGM Grand Garden, the theaters at Virgin Hotels, Resorts World, Planet Hollywood, House of Blues, Brooklyn Bowl, Fontainebleau and more — plus arena **sports** (Golden Knights, etc.). Concerts, residencies, stadium shows, and Sphere nights all render as **gold mega cards** with a 🎟️ **Get Tickets** button; routine club nights stay standard unless a headliner is playing. New event types: `sphere`, `arena`, `stadium`, `concert`, `theater`, `residency`, `sports` — each with its own badge.

### Resilient, future-proof multi-source scraper
The bot now aggregates from **many calendars at once**, each fetched independently (try/except), so if one source is down the others still fill the feed — the "overlay" redundancy you asked for. Two parsers power it:
- **Per-venue slug parser** (`concerts.vegas`) — same battle-tested approach as No Cover: the artist + date live in the event URL, so it survives page redesigns. Adding a venue is one line.
- **Universal JSON-LD parser** — reads schema.org `Event` data (name/date/venue/tickets) from *any* venue's official page. Drop a URL in `VG_JSONLD_SOURCES` and it just works — that's the future-proofing.

All sources merge + de-dupe into `events.json`; seeded now with ~30 real venue events (Kenny Chesney & Backstreet Boys at Sphere, AC/DC & Foo Fighters at Allegiant, Kelly Clarkson at the Colosseum, Summer Walker at T-Mobile, and this week's lineup) on top of the live club calendar — 148 events in total.

### Party Mode — full parity with the main page
Audited and confirmed Party Mode shares the main page's loved volume system: same click-to-solo / click-again-to-mute toggle, same random-start playlists, same curated channel set. Added a glowing **🔊 Audio** badge on the active tile so it's obvious which wall has sound — matching the main grid's speaker indicator.

## v2.6 — Autonomous channel agent, EARLIER finally fixed, gold rails, US festivals

### Channel automation (the road to 999, hands-free)
- New **`curate.py`** agent runs in the daily Action. With a `YOUTUBE_API_KEY` it:
  - **Prunes** dead / private / non-embeddable / **under-2-minute** / low-view videos (kills the 45-second-promo problem) — never touching live cams, radio, or playlists.
  - **Grows** the catalogue by searching on-theme queries for **long-form** (>20 min), embeddable, popular sets and adding a few new channels per run, deduped, toward a 999 cap.
- Channels now live in **`channels.json`** so the agent can edit them. `index.html` loads it and **falls back to its built-in list if anything's off**, so the wall can never break. Hard sanity gates + a `.bak` backup protect against bad runs.
- **To activate:** add a `YOUTUBE_API_KEY` repo secret (free Google Cloud key). Without it the agent no-ops and nothing changes.

### Victoria's Secret short-clip fix
- Removed the VS playlist that was surfacing 45-second promos. The full **VS 2025 show (4K)**, **VS Swim Special**, and **SI Swimsuit** runways remain — all long-form. (Once the agent is on, this kind of thing gets caught automatically.)

### News — EARLIER actually works now
- The real bug: the per-source cap I added was keeping each outlet's **5 newest** items (all today), so yesterday got deleted every run. Fixed with a **per-source-per-day** cap (each outlet can fill both days) plus a **balanced two-day selection** — verified yesterday now survives a today-heavy flood.
- Strengthened the party-positive filter: deaths, shootings, crashes, and court/feud noise are now blocked (the screenshot's Oliver Tree and pool-shooting items are gone).

### Calendar + polish
- Added 6 major **US festivals** to On The Horizon: Outside Lands, HARD Summer, North Coast, Imagine, Lost Lands, Portola (gold cards, ticket links).
- Theme/naming pass: retired generic names like "Rock N Roll Channel #2" → "Rock N' Roll — Encore," "Retro Rock — Deep Cuts," "EDM Radio — Underground," etc.

## v2.5 — Gold mega-events, news source overhaul + working EARLIER, playlists & random-start

### "On The Horizon" — mega events get the gold treatment
- Festivals and **headliner** Vegas shows (Deadmau5, Marshmello, Chainsmokers, Odesza, Diplo, Kaskade, Don Toliver, Meek Mill, Tiësto, Martin Garrix, and ~40 more) now render in a **gold, shimmering card** with a ★ and a "Headliner" tag — clearly special vs. the routine nightly events.
- The standalone **Vegas Nightlife** directory section was **removed** — those events now live in the unified On The Horizon feed, so it was redundant.

### News feed — real fix for EARLIER + source diversity
- **EARLIER now works like NUZU.** The column was empty because the UI bucketed by a rolling 24-hour window; it now buckets by **calendar day** (your local time), so yesterday's stories show up immediately (and are ranked by how many sources covered them).
- **Source flooding fixed.** One outlet (Resident Advisor) was filling 34 of 55 slots. Added a **per-source cap** (max 5 per outlet) with **regional-subdomain normalization** (fr/de/es.ra.co all count as one), so no single source dominates — and yesterday's stories stop getting pushed off the list.
- **Way more sources.** The roster went from ~31 to **48 outlets** spanning EDM, rock, hip-hop, festivals, and nightlife (Loudwire, Ultimate Classic Rock, Brooklyn Vegan, Consequence, HipHopDX, EDM Identity, EDM Sauce, Data Transmission, When We Dip, Ibiza Spotlight, Music Festival Wizard, Time Out, and more).
- **Tighter on-topic filtering + better categories.** Expanded the keyword/blocklist (drops court/feud/health/politics noise) and added **Vegas, Rock, and Hip-Hop** news categories so the feed mirrors the whole site.

### Channels — playlists + random start (no more stale revisits)
- Non-live channels start on a **random video** on each load; bumped the Encore Beach Club playlist and added official **playlist** channels that auto-rotate: **Tomorrowland 2025 Live Sets (99 sets)**, Tomorrowland 2022, a Monstercat/NCS bass mix, and UKF Drum & Bass. Playlists also self-heal if any single video gets removed.
- 126 → **131 channels**.

## v2.4 — Live Vegas events in "On The Horizon" + clickable event cards, Summer Fashion

### Vegas events feed (the big one)
- **Every Strip club & dayclub event now flows into "On The Horizon"**, merged chronologically with the festival countdowns — one unified upcoming-events feed, soonest first. Real lineups scraped from No Cover Nightclubs (Zouk, XS, Omnia, Marquee, Tao, Hakkasan, LIV, Jewel, Encore Beach Club, Marquee Dayclub, Tao Beach, Liquid, Palm Tree, LIV Beach, AYU, Tailgate + EBC At Night).
- **Each event is a clickable digital card** → opens a detail modal with the artist, venue, date/time, a **🎟️ Guest List & Tickets** button (straight to the event's No Cover page), a **▸ Watch** button (plays the artist on the wall if we have a matching channel, otherwise opens a YouTube set search), and an **About the artist** link.
- **Live + self-updating.** `bot.py` now scrapes all 16 venue calendars on every run (3×/day) and writes `events.json`; the GitHub Action commits it. Parsing is done off the event URL slugs (artist + venue + date), so it survives any page redesign. Seeded with 37 real events (Jun 13 – Jul 31, 2026); past events auto-drop, new ones roll in.
- The **Vegas Nightlife** venue directory from v2.3 stays as a quick "jump to a venue's calendar" strip.

### Summer Fashion
- The Fashion lane is now **Summer Fashion** and added 4 marquee swim/runway shows: **SI Swimsuit** Miami Swim Week 2024 + Swim Week 2025, **Victoria's Secret** The Show 2025 (4K), and the **VS Swim Special**. (Also fixed a duplicate Victoria's Secret tile.) Picked for being the most iconic, highest-production shows.

### Under the hood
- `events.json` carries a `city` field, so non-Vegas / nationwide concerts can be dropped in later (a Ticketmaster/Bandsintown key would let the bot pull those automatically).
- 122 → **126 channels**.

## v2.3 — Psytrance + Pool Party channels, NUZU-style news, Vegas nightlife, mute toggle

### New channel types (106 → 122)
- **🍄 Psytrance (new, 13)** — official *Full Set Movies* from Astrix, Ace Ventura and Liquid Soul at **Ozora** and **Boom Festival** (high-quality video + audio, stable official uploads). Added to the **🔥 Peak Hours** station.
- **🏖️ Pool Party (new, 4)** — daytime/poolside sets & aftermovies: your pick, Ushuaïa Ibiza (Opening 2025 + 2025 aftermovie), and an Encore Beach Club Las Vegas playlist.
- Removed the Keinemusik afro tile that got copyright-claimed (the "video unavailable" one).

### News feed — now styled like NUZU
- **Source logos** — every headline now shows the publisher's favicon (via the bot capturing each story's domain), with the 2-letter monogram as a fallback.
- **"🔥 N sources" ranking** — the bot clusters the same story across outlets and counts how many distinct sources reported it; the most-reported stories are badged and sorted to the top of each column.
- **Yesterday's biggest stories** — the bot now *merges the previous feed* on every run (48-hour window), so the **Earlier** column keeps yesterday's top stories instead of emptying out. (The Earlier column fills in automatically after the next scheduled bot run, since it needs a prior day of data to carry forward.)

### Vegas Nightlife directory
- New **Vegas Nightlife** section: 17 Strip clubs & pool parties (Zouk, XS, Omnia, Marquee, Tao, Hakkasan, LIV, Jewel, EBC + the dayclubs), each linking straight to its live **guest list** and **event calendar** on No Cover Nightclubs — always-current event links rather than dates that go stale.

### Fixes
- **You can re-mute now.** Clicking an unmuted tile (or the speaker button) toggles it back to muted, so you're no longer forced to keep audio playing on *some* channel. The auto-mute-others behaviour and auto-mute-on-new-channel are unchanged — works the same in Party Mode too.

## v2.2 — Big scenic-channel expansion + Vegas + fixes

### Channels (70 → 106)
- **+36 verified high-quality channels**, weighted to the scenic/immersive "Cercle vibe" (real, embeddable, mostly official 4K video with great audio):
  - **Cercle (+13)** — Ben Böhmer above Cappadocia, Boris Brejcha (Nîmes / Grand Palais / Fontainebleau), Sébastien Léger at the Pyramids, Tale Of Us & Stephan Bodzin at Piz Gloria, Jan Blomqvist at Tossa de Mar, Nina Kraviz at the Eiffel Tower, Maceo Plex on the Hudson, Amelie Lens at the Atomium, and more.
  - **Anjuna (+17, new category)** — official Anjunadeep / Above & Beyond open-air 4K sets (Ben Böhmer, Jody Wisternoff, Yotto, Eli & Fur, Marsh at Red Rocks, A&B Group Therapy).
  - **Afro House (+4, new category)** — Black Coffee / Keinemusik–style soulful sets.
  - **Melodic / Festival (+2)** — another Afterlife set and Dimitri Vegas & Like Mike's Tomorrowland 2025 mainstage.
- New chips for **Anjuna** and **Afro House**; **🌌 Immersive** station now spans Cercle + Melodic + Anjuna.

### "On The Horizon" — Las Vegas added (11 → 14)
- **iHeartRadio Music Festival** — Sep 18–19, T-Mobile Arena.
- **Metallica · Sphere** ("Life Burns Faster") — opens Oct 1.
- **F1 Las Vegas Grand Prix** — Nov 19–21, Las Vegas Strip.
- (Most other Sphere/club residencies have already wrapped for 2026; these are the confirmed upcoming marquee Vegas dates.)

### Fixes
- **YouTube controls were getting clipped in Party Mode.** The full-wall tiles were zoomed ~5% from their *center*, which cropped the top and bottom — and YouTube's volume slider lives at the bottom. The zoom is now anchored to the bottom edge, so the control bar (and volume slider) stays fully visible. Overlay labels also fade out on hover in both the wall and the main grid so they never sit over the player controls.
- **The archive.org clip wouldn't muted-autoplay** (browsers block unmuted autoplay and archive's player has no reliable mute flag). Replaced it with a real YouTube MTV Spring Break 2000 clip, so it now behaves exactly like every other tile.

## v2.1 — Channel expansion + ergonomics

### Channels (49 → 70)
- **+21 verified channels** across three new categories, each with real, embeddable, long-stable YouTube IDs:
  - **Cercle** (7) — scenic live DJ sets filmed at landmark locations (Above & Beyond in Guatapé, ARTBAT & Monolink at Cercle Odyssey, Argy at Jungfraujoch, Black Coffee, FKJ at the Bolivian salt flats, Disclosure b2b Mochakk).
  - **Melodic** (7) — Afterlife / Anyma-style immersive melodic techno, incl. the 4K drone Afterlife Budapest set.
  - **Rave** (7) — future-rave, big-room, hard-trance and trance-classics mixes, plus a rotating Future-Rave playlist.
- Two new station presets: **🌌 Immersive** (Cercle + Melodic) and Rave folded into **🔥 Peak Hours**.

### "On The Horizon" (4 → 11 festivals)
- Widened to 11 confirmed upcoming 2026 festivals with live countdowns + ticket links: Defqon.1, Ultra Europe, Tomorrowland, Lollapalooza, Untold, Sziget, Creamfields, Mysteryland, Burning Man, Ultra Japan, EDC Orlando. (Dates verified; fallow/past events excluded.)
- Countdown cards for festivals we stream (Tomorrowland, Ultra, Creamfields, EDC) are now **clickable to filter the wall** to that festival's channels.

### New standalone features
- **Share / deep-link** — every tile (and the mobile player) has a 🔗 share button that copies a `?ch=<id>` link or opens the native share sheet. Opening that link **features that channel** first.
- **Remembers your station** — your last selected station is restored on return (localStorage).
- **Number keys 1–9** jump straight to a station.
- **News category pills** — filter the culture feed by Festival / EDM / Nightlife / Concert / Culture / Fashion, with live counts.

### News quality
- **Near-duplicate clustering** in `bot.py`: collapses multiple rewrites of the same story (Jaccard ≥ 0.55 on significant words), keeping the highest-trust source — no more five-in-a-row repeats.

## v2.0 — Major upgrade

A theme-preserving overhaul. Same neon Party Portal look; lots more under the hood.

### Requested
- **New favicon** — a custom neon "portal" mark (gradient ring + live play triangle).
  Ships as `favicon.svg`, `favicon.ico`, `favicon-16/32.png`, plus `apple-touch-icon.png`
  and maskable PWA icons (`icon-192.png`, `icon-512.png`). Previously the site had **no**
  favicon at all.
- **Mobile = one channel at a time.** Below 600px the multi-video grid is replaced by a
  single full-width player with **Prev / Shuffle-Next**, swipe-to-change, a tap-to-unmute
  button, an optional auto-advance toggle, and a favorite star. **Party Mode is hidden on
  mobile.** (Before, mobile showed *no* video at all — the grid was simply `display:none`.)
- **Real news only.** Removed the hardcoded synthetic `FALLBACK` headlines from the page.
  The culture feed now renders strictly from `feed.json`; if it can't load, it shows an
  honest empty state with a retry button — never fake stories.

### News pipeline (rewritten `bot.py`, NUZU-grade)
- Pulls from trusted music/nightlife press using `site:` queries (Mixmag, DJ Mag, Resident
  Advisor, EDM.com, Dancing Astronaut, Billboard, Rolling Stone, Pitchfork, NME, and more)
  plus targeted festival / nightlife / city searches.
- Strips the trailing " - Source Name" from every headline.
- **Junk/spam filter:** drops tracking-code titles (e.g. `(Ys2A1erDKV)`), daily-digest /
  "print edition" pages, and absurdly long mashups.
- **Relevance gate:** specialist EDM outlets are accepted on-topic; broad outlets must match
  a party-culture keyword — this kills the celebrity/chart noise the old feed let through.
- **Source-trust tiers** (1/2/3) drive a small green/amber/grey dot next to each source.
- Writes `feed.json` only (never edits `index.html`); writes nothing if no real items pass.
- The shipped `feed.json` was re-cleaned from the existing real data (40 noisy → 10 on-topic).

### New features (all theme-consistent)
- **Stations & category filters** — All, Favorites, plus per-category chips (Festivals,
  Clubs, Artists, Rock, Retro, Concerts, Live Cams, Radio, Fashion) and two curated mixes:
  **🔥 Peak Hours** (Festival + Club) and **📼 Throwback** (Retro + Rock). Live counts on each.
- **Favorites** — star any channel; saved on-device (localStorage), filterable, one-tap.
- **Channel search** — type to filter the wall / mobile queue by name.
- **Per-tile controls** (desktop) — unmute (with auto-mute of the others), fullscreen, and
  favorite, on hover. Click any tile to unmute it.
- **Festival countdowns** — live ticking timers to confirmed 2026 festivals (Tomorrowland,
  Lollapalooza, Creamfields, Burning Man) with official ticket links. Glastonbury was
  intentionally excluded (2026 is its fallow year).
- **Keyboard shortcuts** — `S` shuffle, `P` Party Mode, `F` favorites, `/` search, `?` help,
  `Esc` close. A help overlay documents them.
- **Installable PWA** — web manifest, service worker, offline fallback page; an "Install"
  button appears when the browser offers it.
- **SEO/social** — Open Graph + Twitter Card meta, a branded 1200×630 share image
  (`og-image.png`), canonical URL, and JSON-LD.
- **Accessibility** — visible keyboard focus, `prefers-reduced-motion` support, ARIA labels.
- **New pages** — real `about.html`, `privacy.html`, `contact.html` (footer links used to be
  dead `#` anchors).
- **Hosting fix** — added `.nojekyll` and corrected `_config.yml` so `feed.json` and all
  assets are served (the old config excluded `feed.json`, which the page needs to fetch).

### Preserved
- The full neon visual identity, the 49-channel pool, the Party Mode video-wall packing
  algorithm, the culture ticker, and the TODAY/EARLIER news layout.
