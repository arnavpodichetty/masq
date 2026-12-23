# Changelog

## 1.14.0 — 2026-12-22

Every player gets a mask of their own.

**Changed**
- **Eight illustrated masks replace the two line drawings.** Sunny, Imp, Gilt, Pierrot,
  Beak, Queen, Bauta and Gatto: porcelain, red lacquer, gold leaf and leather, each lit
  from the top left with real eye holes and painted detail. They differ in outline, not
  just colour, so the table can tell them apart at a glance.
- **A player keeps their mask.** It follows the player's id rather than their seat, so
  removing someone no longer hands everyone after them a new face. The Jester's own mask
  is the one that cracks on the reveal.
- Layout is unchanged: each mask fills the same box the old one did, and Jester Mode's
  hat still sits on top.

## 1.13.0 — 2026-08-22

Three of the four typefaces are replaced, and the last one gets some weight.

**Changed**
- **Cinzel, Cinzel Decorative and EB Garamond are gone.** Rialto put a real
  marquee over the door in 1.12.9 and left the rest of the game set in the stack
  every design tool reaches for when it wants to look expensive. Each of the three
  is replaced by the face that does its particular job better, and the three
  entries below are what that came to.
- **UI labels are Zodiak** — 76 call sites, every button, heading and tile title.
  This is the one that changes the app's character most, and it cost nothing to
  fit: Zodiak's x-height is 498 against Cinzel's 500, so not one size, line-height
  or container had to move.
- **Body copy is Gambetta** — 67 call sites. EB Garamond's x-height is 400 per
  1000 units, the smallest of any serif that could reasonably set text, which at
  the app's commonest body size of 13px left 5.2px of lowercase to read in pale
  type on near black. Gambetta is 452, so the same 13px now sets what EB Garamond
  would have needed about 14.7px to match, and it keeps the old-style warmth that
  made the original choice right in the first place.
- **The revealed word and the named jester are Stardom** — 11 call sites, counting
  the lobby title's fallback. Deco capitals cut from the same 1930s signage as
  Rialto, and the only one of the three that is purely a display face: it is never
  set below 16px.
- **The small tracked labels are heavier.** Archivo stays — it is a good grotesque
  and the one face here that was never the obvious pick — but all 51 of its real
  typographic uses sit between 8px and 12px under `.28em` of tracking, where weight
  400 is too thin to hold. They are 500 now. The fifteen 22px instances are
  untouched, because they are not text: they are the `×` that closes a modal.
- **Four labels had never named a weight** and were landing on Cinzel 500 by way of
  CSS weight matching, which is also the only reason that file was ever downloaded.
  They ask for 500 outright now.
- **The font payload is smaller and mostly first-party.** Cinzel shipped as four
  static weights at 25.9KB each; Zodiak and Gambetta are single variable files
  covering every weight the app asks for. Latin webfont bytes drop from about 154KB
  to 100KB self-hosted plus 29KB of Archivo, and Google Fonts goes from seven files
  to two. The three new faces are the official `.woff2` from Fontshare, unconverted
  and unsubset, under the ITF Free Font License, which permits commercial use and
  self-hosting outright; the license travels with them in `fonts/`.

## 1.12.9 — 2026-08-22

The name over the door is lit like a marquee.

**Changed**
- **The lobby's MASQ is set in Rialto NF.** Cinzel Decorative still sets every
  other flourish in the game — the revealed word, the named jester, the version
  block in Settings — and it is the right face for those: engraved capitals, the
  program held in the hand. The one word at the top of the lobby was doing a
  different job, though. It is the sign out front, and it now reads as one:
  Rialto is Nick Curtis' revival of a 1930s theatre marquee, inline caps carrying
  the light-bulb line down the middle of every stroke.
  It is cut shorter and narrower than what it replaces, so held at the old 22px
  it read as the smaller title of the two. It is set at 27px with letter-spacing
  opened to `.06em`, which puts the word back at about the width it had between
  the two 36px buttons it sits between. The weight drops to 400 because the
  family ships a single style — asking for 700 got synthetic bold, which
  thickens the stroke until the inline closes up and the marquee goes solid.
  The file ships unmodified, as a 42KB TTF rather than a subset WOFF2: the
  1001Fonts FFC license allows commercial use but forbids altering the files,
  and both subsetting and format conversion alter them. It is preloaded and set
  `font-display: swap`, so the header paints in the fallback and reflows once
  instead of waiting on it. The license text travels with it in `fonts/`.

## 1.12.8 — 2026-08-18

The word list comes out onto the table, the jester count reaches the whole
cast, and the Trial's icons catch up with the lobby's.

**Added**
- **The word list opens from The Trial.** The reveal screen has had a drawer of
  the round's whole category since the jester's guess was added, but only the
  jester ever needed it and only after the round was over. The same drawer now
  opens from a pill beside the How It Works heading, where everyone is already
  looking at the same screen — the one list on the table nobody has to be
  handed the phone to read. It rides the heading line rather than taking a row
  of its own, which costs the screen a pixel and a half: the clock below claims
  whatever the steps leave over, and on a short phone a row of its own would be
  the difference between a clock on screen and a clock under the fold. It only
  appears when Show Category is on — the list names the category as plainly as
  the chip on the reveal screen does, and printing one while hiding the other
  would give it away regardless.

**Changed**
- **There can be as many jesters as there are players.** The count stopped one
  short of the table, on the reasoning that a round needs someone to fool. A
  table that wants every player bluffing at once can have it now — the reveal
  handles it as it always would, naming every jester and printing no cast list,
  because there is no rest of the company to print.
- **The Trial's four step icons are redrawn on the lobby's grid.** They were the
  last of the old 32x32 set — a stick figure, two lopsided faces and a bare
  arrow — sitting a screen away from icons rebuilt at 24x24 with a single
  outlined shape and one accent mark each. The four now read as one hand with
  the rest: a bubble still asking, two bubbles answering each other, a ballot
  going into the box, and Role Mode's own domino mask being lifted off.
  Two of them had also been stroked in `var(--m-brand)` over tiles that stay
  dark in every theme, so in light mode they were drawing dark gold on near
  black; each icon now carries the fixed tint its tile is built around.
- **The screenshot shows Duel Mode.** `masq.png` — the README's image and the
  link preview for every share of the site — was taken when the lobby had two
  mode tiles, so the mode 1.12.7 brought out of hiding was missing from the
  first picture anyone sees of the game. Retaken at 960x1800, with the
  dimensions and alt text in `index.html` following it.

## 1.12.7 — 2026-08-17

The mode for two comes out of hiding, and the screen list is rebuilt.

**Changed**
- **Movies/TV is a new list of 608 titles**, up from 467, replaced wholesale
  rather than added to. It leans harder on what people have actually seen
  lately — anime, streaming series, and the last few years of releases — where
  the old list ran heavily to older films.
  Removing a title also drops any crossing kept against it, which needs no
  action: crossings are swept against the catalog on load, so a word that no
  longer exists is forgotten rather than lingering as a stray.
- **Six titles had been spelled two ways** — `Pokémon`, `GoodFellas`, `[REC]`,
  `Les Misérables`, `Mamma Mia!` and `Moulin Rouge!` — once in the role catalog
  and again, differently, in the word list. Each spelling is a separate key in
  the poster map, so each of the six was fetched and stored twice. The role
  catalog now uses the same spelling the word list does. `Les Misérables`
  mattered most: it is pinned to a specific TMDB id, pins are matched by exact
  string, and the accented spelling missed the pin entirely and fell back to a
  popularity search.
- **Duel Mode is a tile in the lobby now**, sitting beside Role Mode and Word
  Mode and selectable the moment the game opens. It had been reachable only by
  knowing to tap the creator's name in the Credits, which meant the players
  most likely to want a round for two were the least likely to find one. The
  Help screen lists it with the other modes rather than waiting until it has
  been found — there is no longer a secret there to keep.
- **A saved duel survives a reload.** The lobby restored every setting but this
  one: a duel came back as Role Mode, because the mode was checked against an
  unlock that a refresh had already cleared. With nothing to check against, it
  is restored like the other two.
- **The README and the page's no-script copy describe the game as it stands.**
  The README listed two game modes; the copy inside `index.html` — the only
  text a crawler that never runs the scripts will find — listed four Word Mode
  categories, having missed Numbers when 1.12.5 added it. Both name all three
  modes and all five word categories now.

**Removed**
- **The unlock that hid Duel Mode**, and everything that served it: the session
  flag, the tap target on the creator's name, the tile's condition, and the
  reset that dropped a saved duel on load. Muse is untouched — still found on
  the ampersand in the same card, still forgotten on refresh.

**Fixed**
- **Fifteen titles had been showing the wrong film.** Posters resolve by
  popularity, which on a bare title hands back whatever is trending rather than
  the one people mean: `X-Men` came back as the 1992 cartoon, `Taxi Driver` as
  a 2021 Korean series, `Taken`, `Love Actually`, `The Equalizer` and `The
  Purge` as television, `Beetlejuice` as its animated spin-off, `Poltergeist`
  and `Planet of the Apes` as their remakes, `Bambi` as a 1948 series, and
  `Kingsman` as the prequel rather than the film that started it. Each is
  pinned to an id now, as are `Peter Pan`, `101 Dalmatians`, `Alice in
  Wonderland` and `Miracle`, which had resolved to a live-action or unrelated
  version instead of the one the rest of the catalog is drawn from.
- **The version at the foot of Settings matches the top of this file again.**
  1.12.6 added its entry without moving `APP_VERSION`, so Settings read 1.12.5
  while What's New read 1.12.6 — the disagreement the single constant exists to
  prevent.

## 1.12.6 — 2026-08-17

Zoom had been cancelling itself out.

**Fixed**
- **Ctrl + and Ctrl − do something now.** The phone was scaled to fit the
  viewport, and browser zoom works by changing the viewport, so the fit undid
  the zoom to the pixel: every level from 100% to 300% put the same 555 by 1040
  block of pixels on screen. The fit now divides the zoom back out before it
  measures, which holds it steady and leaves the zoom itself to come through.
  Sizing moved from a transform to CSS zoom on the way, because a transform
  leaves the layout box at its old size — the page never learned the phone had
  grown, so nothing scrolled and anything past the bottom edge simply could not
  be reached. The page scrolls when the phone outgrows the window.
  One case is unchanged: browsers remember zoom per site, and a page that loads
  at a remembered level reads it as its own 100%. Zoom set on a previous visit
  still needs one press of the keys to take hold.

## 1.12.5 — 2026-08-12

A category with nothing to picture and nothing to hint at.

**Added**
- **Numbers, a Word Mode category.** Every integer from 0 to 100, then 200, 500
  and 1000 — 104 in all. It carries no artwork and no jester hints, and needs
  neither: the answer is the whole card, and there is no clue to give about 47
  that isn't the number itself. Written to the same six places in `app.js` every
  other word category is, so it appears in the picker, in View All Words where
  its entries can be crossed out, and in the round builder.
  Meant for Duel Mode above all, where two players hold different words from one
  category and question each other — numbers give that a scale to argue along,
  and the three round jumps past 100 keep the top of the range from bunching up.

**Fixed**
- **The jester's word pool counts rather than spells.** The list a jester picks
  their guess from is sorted, and sorted as text it read 1, 10, 100, 11, 12, 2 —
  fine for every category that existed until now, useless for this one. The sort
  is numeric-aware, which changes nothing elsewhere: it only takes effect on
  digits, and no other entry in the game leads with one.

## 1.12.4 — 2026-08-12

Who made this, and how many people are playing it.

**Added**
- **Google Analytics on the site.** The tag loads asynchronously, so a slow or
  blocked request never holds up the game, and nothing in the app reads back
  from it. It counts arrivals at the page and little else: Masq is one screen
  that never changes its URL, so moving from setup to the pass-and-play cards to
  the reveal leaves no trace. Anything finer — how many people who land actually
  start a round — would need events wired into the screen changes themselves.

**Changed**
- **The shared preview image is the game as it looks now.** `masq.png` was the
  setup screen from before Role Mode's description was rewritten, before the
  category list settled on its current five, and before every settings icon was
  redrawn — old enough to advertise a version nobody can play. Retaken from the
  live build at the framing the old one used, then cropped in to the interface,
  which leaves it 963×1804. `og:image:width` and `og:image:height` say so.
- **The preview's alt text describes the preview.** `og:image:alt` and
  `twitter:image:alt` both promised a player card showing the secret word with
  the role beneath it. The file behind them has been the setup screen the whole
  time, so the description went to screen readers and to Search attached to a
  picture that was never there. Both now say what the image shows.
- **The README credits read like the Credits screen.** That screen has long
  listed Arnav Podichetty under `Creator & Code`, Richard Chen under
  `Creator & Concept`, and Esha Bansiya under `Contributions`. The README had
  flattened the three into a single sentence — two creators and a contributor,
  with no word on who did what. Each has their own sentence now, and the two
  creators are the bolded names.

## 1.12.3 — 2026-08-12

A name and a face in the search results.

**Added**
- **`favicon.ico`, `icons/favicon-96.png` and `icons/apple-touch-icon.png`**,
  all three rendered from `icons/favicon.svg`, which until now was the only
  icon the site had.
  A browser tab takes an SVG happily; Google Search is written around the
  formats of the `.ico` era and looks for `/favicon.ico` at the root whether or
  not a page points at one — ours answered 404, which is why the result carried
  a blank globe. The `.ico` holds 16, 32 and 48px, the PNG is 96px, and Apple's
  is 180px on the app's own dark background rather than the transparency the
  others keep, since iOS lays a home-screen icon on whatever is behind it.
- **`WebSite` structured data naming the site Masq.** Search fell back to
  printing `masq.games` above the result because nothing on the page claimed a
  name it trusted: `og:site_name` has said Masq since 1.11.4, but it is a hint
  that loses to the URL, and the `VideoGame` block names the game rather than
  the site. This is the one signal that settles it, and it only counts on the
  home page at the root of a domain.

**Changed**
- **The icons live in `icons/`**, which takes the repo root back down to the
  files that have to be there. `favicon.ico` is the one left behind, and on
  purpose: every other icon is found through a `<link>` tag naming it, but that
  filename is asked for at the root by convention whether a page points at it
  or not, and a 404 there is the whole reason the result came back blank.
- The icon files are load-bearing URLs now, so the README says not to rename
  them: Search stops trusting a favicon that moves around.

Both take days to weeks to show up — Search recrawls a favicon on its own
schedule, and the domain itself is a day old. The result on screen today is
also still quoting the title from before 1.11.4, so what is up there now
predates every part of that release.

## 1.12.2 — 2026-08-11

Spiral Static goes back on the record, and the word list says what it's for.

**Added**
- **View All Words explains a crossing.** The screen opened straight onto ten
  collapsed categories with nothing to say what tapping a word did, and a
  crossing outlives the tab — it's the one list here that keeps a decision after
  the phone is put down. A line under the title now says it: open a category,
  tap a word to cross it out, crossed words are never dealt, and they stay
  crossed on that device until they're tapped again or the category is reset.

**Changed**
- **Spiral Static is a Showbiz track, not a B-side.** It was sitting in the
  B-Sides bucket, which is for songs that only ever came off a single; this one
  is on the record. It's the thirteenth entry under Showbiz now, and as a decoy
  it belongs to Showbiz too — the fake roles for each album are the songs on
  every *other* album, so the move takes it out of the running against B-Sides
  and puts it in against everything else.
- **Its sleeve comes from the album rather than a per-song override.**
  `MASQ_MUSE_TRACKS` exists only for B-sides, each of which needs the single it
  came off; the entry left behind there was one `fetch-albums.js` would no
  longer write, since it builds that map from the B-Sides list. Removed, so the
  song falls through to Showbiz's sleeve — the same picture the override was
  already pointing at, which is how it went unnoticed. Nothing changes on
  screen.
- **How to Play says what the two modes are for.** Recorded late: this shipped
  in 1.12.2 and went unwritten until 1.12.5. The Setup card now draws *a
  category* at random rather than the ambiguous "one". Role Mode says the role
  is unique, that the mode is meant to be played with the word hidden so the
  questions stay about roles, and that Show Word turns it into something closer
  to Word Mode. Word Mode names Jester Hints as the one clue a jester can be
  handed. And a **Duel Mode** card explains the two-player game — a different
  word each from one category, questions back and forth, first to name the
  other's word wins — shown only once the mode has been found, since naming it
  any earlier would give away what the lobby is hiding.

## 1.12.1 — 2026-08-11

Both secrets go back into hiding.

**Changed**
- **Muse and Duel Mode are found again every time.** Neither unlock is written
  down any more: it lasts as long as the tab, and a refresh puts both back where
  they were hidden. This undoes the saved unlock 1.9.0 added for Muse and the
  one 1.12.0 shipped for Duel — the entries above describe what those releases
  did, which is why they still say the unlock is remembered. Any flag a previous
  release saved is simply never read again, so an unlocked device goes back to
  locked on its next visit.

**Fixed**
- **The page no longer flashes a wall of text on reload.** The copy inside
  `<div id="root">` is what a crawler reads, so it has to be in the HTML before
  the scripts run — which meant it painted for as long as React took to arrive
  from the CDN, and a hard reload showed it every time. It now waits 1.2s before
  fading in, and React clears the container long before that on any normal load.
  Held at zero opacity rather than `display:none` on purpose: hidden text counts
  for nothing, and this has to stay content a reader would actually get if the
  scripts never landed.

## 1.12.0 — 2026-08-11

A mode for two, and this file readable from inside the game.

**Added**
- **Duel Mode**, hidden until it's found. Two players, one category, a different
  word each, and you take turns asking questions until one of you can name what
  the other is holding. No jester and no roles: a Movie/TV Show Genres duel
  deals two genres, a Biomes duel two biomes, a Locations duel two locations —
  the category's own entries, never the roles inside them. Every category is
  playable, the word-only ones included. The round ends by turning both words
  over; nothing is scored, because the two of you already know who got there
  first.
- **It's unlocked by tapping the creator's name** in the Credits, under its own
  saved flag — finding Muse doesn't hand over the mode, and finding the mode
  doesn't hand over Muse. Until then the lobby shows the two tiles it always
  has. A saved duel is ignored if the mode is ever locked again, rather than
  leaving the lobby in a mode with no tile to leave it by.
- **Settings → What's New**, which reads this file inside the game. Fetched when
  the screen is opened rather than shipped in a script tag: 53KB on every load,
  for a screen most players never open, costs more than the feature is worth.
  Opened from a page sitting on disk the fetch isn't permitted at all, so that
  case says so and offers the copy on GitHub.
- **`ICON_DUEL`** — two sabres crossed, sparking where they meet, drawn to the
  same rules as the tiles beside it.

**Changed**
- **Every jester option is dimmed in a duel** — Jester Gets Role, Jesters Know
  Each Other, Jester Hints, and Show Word, which a duel forces on because the
  word is the whole card. There is no jester to disguise, to introduce, or to
  hand a clue. An option left switched on by a Role Mode round reads as off
  rather than as a live switch that does nothing, and the lobby summary stops
  naming it.
- **One `APP_VERSION` constant** behind the number at the foot of Settings and
  the one beside What's New, which had been written out separately and could
  have disagreed on screen.

## 1.11.4 — 2026-08-11

The page can be read by a search engine.

**Added**
- **The page now says something without JavaScript.** The whole game is drawn by
  script, so `<body>` was one empty `<div>` — a crawler that doesn't run JS read
  a title, a description and nothing else, which is nothing to match a search
  against. Inside that div there is now a heading, what the game is, how a round
  goes, the categories, and answers to the two questions anyone asks first. It
  is cleared the instant `createRoot().render()` mounts, so no player sees it;
  it is the same claim the app makes, not a second pitch written for search
  engines. Zero indexable words became 282.
- **`robots.txt` and `sitemap.xml`.** Neither is required for a site of one
  page — Google can hardly fail to find the root of a domain — but the sitemap
  gives Search Console something to report against, and `robots.txt` is where
  crawling gets controlled if there is ever a second page.
- **A `canonical` link and a `VideoGame` block of JSON-LD.** Three URLs serve
  this game — the apex, `www`, and the old Pages address — and the canonical
  says which one earns the credit rather than splitting it three ways.
- **`max-image-preview:large`**, which lets a result carry a full-size image
  instead of a thumbnail.

**Changed**
- **The title and description are written for someone who has never heard of
  Masq.** "Masq — Social Deduction Party Game" is a good name and a bad search
  result: nobody types `masq`, because nobody knows it exists. Both now lead
  with the words people do type — free, party game, one phone, no app.
- **The X card is `summary`, not `summary_large_image`.** `masq.png` is a
  534x1000 portrait phone shot and the large card crops to about 2:1, so
  everyone who shared the game got a band from the middle of the screenshot.
  The small card crops square, which a portrait image survives. Worth revisiting
  if a 1200x630 card is ever drawn for it.
- `og:site_name`, the image's dimensions, and alt text on both preview images,
  so a scraper can lay the card out without fetching the file first.

## 1.11.3 — 2026-08-11

The game moves to masq.games.

**Added**
- **The game lives at [masq.games](https://masq.games).** `www.masq.games`
  redirects to it, and so does the old `arnavpodichetty.github.io/masq/`, so
  every link ever shared still lands on the game. Served over HTTPS on a Let's
  Encrypt certificate, with plain HTTP redirected up to it.
- **A `CNAME` file at the repo root**, holding the domain. DNS only gets a
  browser as far as GitHub's front door — every Pages site answers on the same
  four addresses — and this file is what tells GitHub which site a request for
  `masq.games` is asking for. It's the one file here that isn't part of the
  game, and deleting it would take the domain down while leaving the site up at
  its old address.

**Changed**
- **The share card points at the new domain.** `og:image` and `twitter:image`
  still named the `github.io` URL, which resolves only by redirect, and a
  scraper fetching a preview isn't obliged to follow one — the image could
  simply have failed to appear. An `og:url` now names the canonical address
  too, so a link shared from anywhere is credited to `masq.games`.
- **The README lists one place to play.** It had offered the Pages URL and a
  Vercel mirror; there is one address now, and it's the one on the tin.

## 1.11.2 — 2026-08-11

A longer timer, and the options put in order.

**Changed**
- **The time limit reaches 15 minutes**, up from 10, and both arrows now walk the
  whole dial: no limit, 1, 2 … 15, and round to no limit again. The ceiling is a
  single constant rather than a number written separately into the stepper and
  the bounds check, which is how a maximum ends up disagreeing with itself.
- **Show Progressive Jester Odds moved out of Settings and into Jesters**, where
  it reads **Show Odds** and sits directly above the percentages it uncovers. It
  appears only once Progressive is the selected pick mode: the odds were always a
  Progressive-only reading, so in Settings it was a switch kept a screen away
  from the only thing it could change.
- **Game Options reordered** — Show Category, Jester Gets Role, Show Word,
  Jesters Know Each Other, Jester Hints.
- **The Timer Sound Effect row matches the toggles around it.** Its title was the
  last one still set in EB Garamond 16px while every other title-and-subtitle
  toggle — Show Category, Random Count, Jester Hints — uses Cinzel 15px, and its
  subtitle sat a point under theirs.

**Fixed**
- **The `+` on the time dial did nothing at "No limit."** It resolved `0` back to
  `0`, so the only way off ∞ was `−`, which jumped straight to 10; `−` then
  floored at 1 and never came back around. Neither arrow was a dead end after the
  other had been pressed, which is why it went unnoticed — but each had a corner
  it couldn't leave. Both now move through every value.

## 1.11.1 — 2026-08-10

Food becomes Food/Drinks.

**Changed**
- **The Food category is now Food/Drinks.** It has poured drinks since the
  catalog was rebuilt — `Boba Milk Tea`, `Espresso`, `Matcha`, `Soda`, `Iced
  Tea`, `Lemonade`, `Hot Chocolate`, `Milkshake`, `Smoothie` — and the name was
  the last thing still pretending otherwise. The card label above the word reads
  **Food / Drink**, alongside the **Movie / TV** it already sat next to.
- **`src/artwork/dishes.js` is now `src/artwork/food.js`**, on `window.MASQ_FOOD`
  and `window.MASQ_FOOD_CREDITS`, with `dishFor` becoming `foodFor`. The map
  stopped being about dishes the moment it began carrying the word list — `Toast`
  and `Milk` are not dishes — and every other artwork file is already named for
  the category it serves. The Credits screen says **Food photographs** to match.
  Releases below this one keep the old name, because that is what the file was
  called at the time.

**Fixed**
- **A renamed category no longer takes the table's settings with it.** Both the
  saved lobby and the crossed-out word list key off the category name, so on its
  own the rename would have emptied the picker back to the opening categories
  and — with the sweep added in 1.11.0 — deleted every word ever crossed out of
  Food. Old names are now mapped to current ones on the way in, and the map is
  kept rather than cleared out later: a device that hasn't been opened in a year
  still has the old name written in it.

## 1.11.0 — 2026-08-10

Word Mode gets pictures, and two more categories get hints.

**Added**
- **Every Word Mode round now shows a picture of the answer.** Food, Animals and
  Objects put the photo on the card above the word, the way Movies/TV has always
  shown a poster, and the results screen shows it too once the round word is
  uncovered. A disguised jester gets their fake word's picture, never the real
  one — the same rule the poster has always followed.
- **`src/artwork/objects.js`**, 262 object photographs, and
  **`tools/fetch-objects.js`** to regenerate it. Objects needed a bigger table of
  hand-pinned answers than any catalog before it, because everyday words are
  taken: `Ring`, `Bolt`, `Tablet`, `Monitor` and a dozen more are disambiguation
  pages, and `Microwave`, `Radio`, `Sponge`, `Vacuum` and `Chalk` all resolve to
  the idea rather than the thing — radio masts, a sea sponge, a 19th-century
  vacuum pump, a chalk cliff.
- **786 hints across the Objects catalog** and **444 across Animals**, three for
  each word. Objects draws on a vocabulary of 103 — `Ceramic`, `Bristly`,
  `Squishy`, `Boxy`, `Stargazing`, `Laundry` — and Animals on 191, which is the
  widest of the three: `Tuxedoed`, `Cackling`, `Breaching`, `Wallowing`.
- **Animals grew from 100 words to 148** and **Objects from 100 to 262.** Eight
  animals went (`Alpaca`, `Bison`, `Elk`, `Gazelle`, `Panther`, `Rat`, `Toad`,
  `Tortoise`) and 56 arrived, from `Axolotl` and `Narwhal` to `Cockroach` and
  `Woodpecker`. Objects lost only `Mouse`, to `Computer Mouse`, and gained 163 —
  `Chandelier`, `Sewing Machine`, `Fire Extinguisher`, `Yo-yo`, `Zipper`.

**Changed**
- **The animal and food photo maps now serve both modes.** An animal is a Biomes
  role and an Animals word; a food is a Cuisines role and a Food word; the
  photograph is the same either way. So each map is the union of the two lists —
  animals 176 to 260, food 240 to 407 — rather than two maps drifting apart.
- **929 photographs are now credited by name** on the Credits screen, in three
  lists rather than two.
- **`fetch-cuisines.js` only refuses on two *roles* sharing a photograph.** That
  check exists because a Cuisines round deals several foods at once and two
  identical cards spoil it; a Food word is the whole round on its own. Which is
  just as well, since the two lists sometimes name one food twice — `Creme
  Brulee` and `Crème Brûlée`, `Mac and Cheese` and `Macaroni and Cheese` — and
  there is only one photograph of it.
- All three Wikipedia fetchers learned the same four credit-tidying rules, since
  the same boilerplate turns up in all three catalogs: Commons' "no
  machine-readable author provided, X assumed", "the original uploader was X at
  Y Wikipedia", a bracket holding an email, and the doubled `Unknown author
  Unknown author` that comes of two fields answering the same way.

**Fixed**
- **Crossed-out words are swept against the catalogs on load.** A crossing for a
  word a release has since dropped was inert but permanent, sitting in
  `localStorage` on that device for good — the eight animals and one object this
  release retired would have haunted every table that had crossed them out. Only
  ever a sweep: with no catalogs to check against, nothing is called stray.
- Photographs that pictured the idea rather than the thing: `Popcorn` was
  unpopped kernels, `Rice` a paddy field, `Turkey` the country's flag, `Ribs` a
  rib cage, `Hot Chocolate` the British soul band, and `Chicken`, `Duck`, `Crab`,
  `Lobster`, `Shrimp` and `Salmon` were all the living animal. Fruit that was
  still on the tree — `Avocado`, `Cantaloupe`, `Pear`, `Pineapple`, `Olives`,
  `Lemon`, `Lime` — is now fruit on a plate.
- Photographs that were a collage, a diagram or a painting rather than a
  photograph: `Beetle`, `Hummingbird`, `Ostrich`, `Lemur` and `Kimchi` led with
  montages; `Bell`, `Earrings`, `Sewing Machine` and `Speaker` with labelled
  diagrams; `Blanket`, `Coat` and `Bandage` with paintings, one of them a Greek
  vase. `Rooster` and `Chicken` shared one photograph of both birds together.
- Photographs under licences the game doesn't ship: eight were GFDL-1.2-only —
  the leads for `Apple`, `Broccoli`, `Salad`, `Baboon`, `Mosquito`, `Sandals`,
  `Vase` and `Green Beans` — one was Free Art Licence (`Bear`) and one
  Copyrighted-free-use (`Oatmeal`).

**Removed**
- **The parked Historical Eras catalogs**, and the branches that read them. The
  category has been commented out of `data_roles.js`, the word pool, the picker
  and the round builder for some time, but `isHistoricalRound` was still live and
  still feeding a colour and a card label that no round could reach. Git has the
  drafted catalog if it comes back.

## 1.10.0 — 2026-08-09

Jester Hints, so a Word Mode jester has something to work with.

**Added**
- **Jester Hints.** A Word Mode jester was told the category and nothing else,
  which left them guessing at two hundred words — so with this on they're dealt
  one of the round word's three hints. `Pizza` might come up as `Cheesy`, `Baked`
  or `Party`; `Clam Chowder` as `Creamy`, `Warm` or `Comfort`. It
  prints on the jester's card under their role, in gold rather than the crimson the
  fellow-jesters block uses — it's the one thing on that card that helps rather
  than condemns.
- **606 hints across the Food catalog**, three for each of its 202 words, from a
  vocabulary of 76: `Crunchy`, `Saucy`, `Steamed`, `Fudgy`, `Wobbly`, `Sizzling`,
  `Brunch`, `Comfort`, `Party` and the rest. Three per word so the same word
  doesn't play the same way twice, and so a lucky draw and an unlucky one both
  exist.
- **The Food category was rebuilt around them** — 100 words to 202. Twelve went
  (`Bao`, `Barbecue`, `Club Sandwich`, `Deviled Eggs`, `Goulash`, `Jelly`,
  `Maple Syrup`, `Paella`, `Pie`, `Pierogi`, `Risotto`, `Steak`) and 114 arrived,
  from `Banh Mi` and `Xiao Long Bao` to `Cotton Candy` and `Sloppy Joe`. Drinks
  are in it now: `Boba Milk Tea`, `Espresso`, `Matcha`, `Soda`.
- **The hint catalog is keyed by category, then by word.** Six words live in both
  Food and Animals — `Chicken`, `Crab`, `Duck`, `Lobster`, `Shrimp`, `Turkey` —
  and a flat map would hand an Animals round the food's hints, telling the jester
  their chicken was `Roasted` for `Dinner`.
- **`src/data_words.js`**, holding the word-only catalogs and the hints, on
  `window.MASQ_WORDS`. They had outgrown the data file — Food alone is 202 words
  and 606 hints — and they belong to nothing else in it: a word-only category has
  no roles, so none of the fake-role machinery there applies to it, and the hints
  are keyed by the very categories the word lists define.

**Changed**
- **`src/data.js` is now `src/data_roles.js`**, keeping the role catalogs and
  dropping from 730 lines to 413. The pair names itself: roles in one file, words
  in the other. All four fetchers read the renamed file, and `fetch-posters.js`
  now loads both — the genre catalog is in one and the Movies/TV word list that
  shares its posters is in the other.
- The hint is drawn once for the round and shared by every jester in it, not
  dealt one each — two jesters comparing notes would otherwise be holding two
  thirds of the answer between them.

**Changed**
- The option is on by default, since being unable to win as the jester is the
  complaint it exists to answer. It dims in Role Mode, where a role is already a
  clue of its own, and while **Jester Gets Word** is on, because a disguised
  jester believes their fake word — handing them a clue would tell them the one
  thing the disguise exists to hide.
- A word with no hints deals no hint. Animals, Objects, Movies/TV and every
  custom category play exactly as they did until their hints are written.

## 1.9.3 — 2026-08-08

No animal appears in two biomes.

**Changed**
- **No animal appears in two biomes.** Nine of them did — `Rattlesnake` sat in
  Desert, Prairie and Chaparral at once, `Rat` in Cave System, House and the
  City — which is the one thing a Biomes role must not do: naming your animal is
  how you prove you know the biome, and an animal that lives in three of them
  proves nothing. Each kept the biome it reads strongest in and the other slots
  were rewritten: Cave System takes a `Swiftlet`, House loses the vermin and
  becomes eight pets (`Hamster`, `Parakeet`), Chaparral takes `Mule Deer` and
  `Tarantula`, Prairie a `Meadowlark`, Taiga a `Grizzly Bear` where Temperate
  Forest keeps the black one, Temperate Forest a `Porcupine`, and the City a
  `Skunk`. 176 animals, 176 of them distinct.
- **Swamp and Freshwater River stop sharing a cast.** They had `Beaver` and
  `Heron` in common outright, and `Otter` against `River Otter` — different
  strings for what a player would describe the same way. The river keeps all
  three; the swamp takes `Crayfish`, `Egret` and `Muskrat`.
- Twelve new photographs to match, from the same Wikipedia lead images as the
  rest, with their photographers added to Settings → Credits. `Meadowlark` is
  pinned to `Western meadowlark`, the genus article carrying no lead image at
  all, and the striped skunk's photograph turns out to be by Tom Friedel — whose
  author line is a bare link to his own site, the same case as the harpy eagle's.
- The fake roles a disguised jester is handed still draw from other biomes, which
  is the trick and not a repeat.

## 1.9.2 — 2026-08-08

The Jesters row in the lobby reads as a count again.

**Changed**
- The Jesters row in the lobby reads as a count again. It had been naming the
  selection mode alongside it — `1 Jester · Progressive` — which spent the row on
  a setting that doesn't change what the row is for. `· Random Count` still
  shows, because that one changes what the number means.

## 1.9.1 — 2026-08-08

A comment pass over the whole source.

**Changed**
- A comment pass over the whole source — `src/app.js`, `src/data.js`,
  `index.html` and all four fetchers. Comments that restated the line below them
  are gone; what's left says why the code is shaped the way it is, which is the
  part that isn't recoverable by reading it. The fetchers lost the most: each one
  now opens with what it writes and what it refuses to write, rather than a
  running commentary on its own control flow.

## 1.9.0 — 2026-08-08

The table you set up is still standing when you come back to it.

**Added**
- **The lobby is saved**, under `masq.settings` — game mode, category picks,
  jester count and how jesters are drawn, the random-count range, the time limit,
  the sound toggle, every round option, and light or dark. A group that plays
  Word Mode on a three-minute clock plays that way again next Friday, and none of
  it was a decision about a single round. Written as one blob rather than a key
  each: the fields are read together at startup and written together on any
  change, and half a restored lobby is worse than a default one. Anything in
  storage that isn't a known field is ignored; anything missing or unusable falls
  back to its opening value.
- **Crossed-out words outlast the tab**, under `masq.disabledWords`. Whoever
  doesn't want to explain that word to their family doesn't want to cross it out
  again tomorrow. Checked for shape only, never against the catalogs — a crossing
  names a word in a category, either of which can be renamed or retired out from
  under it, and one that no longer matches anything is looked up by name and
  quietly never fires.
- **The Muse unlock is remembered**, under `masq.museUnlocked`. Finding a secret
  once should be enough; a refresh shouldn't hide it again. One flag, written the
  moment it's found and never unwritten — it isn't a setting, it's something that
  happened.

**Changed**
- **Progressive is the default jester selection.** Across an evening it passes
  the jester around the table, which is what most groups expect a random draw to
  feel like and what a truly random one keeps failing to do.
- The stage is painted in the saved theme before React mounts, so a light-mode
  table no longer watches the screen go dark and back again on every load.
- Still deliberately per-session: the round itself, and the progressive jester's
  running weights. A cycle in progress is not a setting, and the Jesters screen
  says outright that it starts over.

**Fixed**
- **A custom category can no longer be named after a built-in that isn't on
  screen.** The name check ran against the categories currently listed, and Muse
  isn't listed until it's found — so a custom `Muse` was accepted, then found
  first everywhere a round is dealt, leaving the real category unreachable and
  two identical tiles in the picker with nothing in the app to undo it but
  renaming your own.
- Restored category picks are checked against what exists *now* rather than what
  existed when they were saved. A custom category can be renamed or deleted, and
  Muse can be locked, between one visit and the next; a name that no longer
  stands for anything would still be drawn to deal a round and would quietly deal
  Locations instead. A list that lost everything it named falls back to the
  categories the game opens with, since an empty picker has nothing to deal.

## 1.8.2 — 2026-08-08

Photographer credits read like names again.

**Fixed**
- **The photographer credits read like names again.** Commons' author field is a
  free-text box, and the tidier in `fetch-animals.js` and `fetch-cuisines.js` was
  leaving the box behind with the name still in it. It now strips talk-page
  signatures in any language rather than only English, interwiki `User:`
  prefixes, `(photographer)` disambiguators, footnote markers, email addresses
  and contact notes, requests about how to be credited, and where the picture was
  posted — none of which is who took it.
- `Own work` and bare licence tags are emptied rather than printed. They answer
  where a picture came from, not who made it, and they reach the author line only
  when that line held nothing readable. Emptying them trips the missing-name
  check, so the run stops and asks for a real one instead of shipping a credit
  that names nobody.
- Fourteen credits that no rule could read are named outright in the override
  tables, with the reason beside each: a photograph one person took and another
  cropped (which Commons writes into a single field, in either order), a collage
  crediting "his respective owners", an author line that's a link to the
  photographer's own site, and an account whose signature is in Hebrew while the
  attribution line beside it holds the name he asks for.

## 1.8.1 — 2026-08-08

B-Sides, and songs in track order.

**Added**
- **B-Sides**, a Muse album that was never an album — 27 tracks that shipped on
  singles, in one bucket. They get sleeves of their own through a new
  `MASQ_MUSE_TRACKS` map, because unlike a record's songs, no two of them came
  off the same release. `resolveMuseTrack` ranks the single first, the
  compilation second, and the studio album last: streaming reissues scatter a
  B-side across bonus editions, and a B-side wearing `Absolution` would read as
  an Absolution round.

**Changed**
- Songs sit in track order rather than alphabetically. Every other catalog is
  sorted because nothing orders it; a record's running order is how people who
  know it know it.
- Album titles resolve on a prefix match rather than an exact one, so a bucket
  key like `B-Sides` can borrow `Hullabaloo Soundtrack`'s sleeve without the
  fetcher calling it a miss.
- 11 keys, 140 songs.

**Removed**
- The unlock note that appeared in Credits, and — for the moment — the saved
  unlock behind it. Both were reworked rather than dropped; 1.9.0 brings the
  saved unlock back without the note.

## 1.8.0 — 2026-08-07

Muse, a category that stays hidden until someone finds it.

**Added**
- **Muse**, a secret role category. The word is a studio album and your role is a
  song off it — 10 albums at launch, the whole discography, minus the spoken
  interludes: `[Drill Sergeant]`, `[JFK]`, `Intro`, `Interlude` and `Prelude` are
  tracks but not songs, and none of them gives a player anything to describe.
- **It's unlocked by tapping the ampersand** in `Creator & Code`, in the Credits.
  The row has to look exactly like the two below it — no cursor, no colour,
  nothing to say it does anything — so the role line is split around that one
  character and only the character carries the tap, padded to a finger-sized
  target without moving the text. Until it's found, Muse is missing from the
  category picker *and* from Settings → View All Words, where a listed name would
  give the whole thing away.
- **Album sleeves on Muse cards**, keyed by record rather than by song, so
  everyone holding a song off the same album sees the same cover. That gives
  nothing away — the album is the word they were all just told. A disguised
  jester holds a song off a *different* record, so their sleeve is the wrong one,
  which is the entire trick.
- `fetch-albums.js` learned to resolve by album title as well as by song, and to
  distrust the result: a re-release carries its own artwork and often outranks
  the record people picture, so it prefers the exact title and the plainest
  edition of it. Origin of Symmetry's 2021 "XX Anniversary RemiXX" is the case
  that made the rule.

**Changed**
- Muse sorts between Movie/TV Show Genres and Music Genres once it's visible —
  `Mus` beats `Mov`, and `Muse` beats `Music`. It carries its own accent, and its
  cards label the word `Album` rather than `Genre`.

## 1.7.0 — 2026-08-07

The lobby icons redrawn as one set.

**Changed**
- **The lobby icons were redrawn as one set**, on a shared 24×24 grid at a
  single stroke weight. Role Mode is a Venetian domino mask, where it was two
  overlapping ellipses that turned to mush at 20px; Word Mode is an open script,
  where it was a box of text lines nearly identical to Categories. Players is one
  figure forward with the rest of the table behind it, Categories a deck of cards
  marked with a harlequin lozenge, Jesters a cap and bells rather than a third
  mask in a row that already had two, Time Limit an hourglass with the sand
  running, and Options a lighting board's faders — a gear there echoed the ⚙ in
  the header, which opens a different screen.
- The cap and bells is filled where the rest of the set is stroked. Outlining
  each horn put four thin lines through the same few pixels at 20px and the shape
  stopped reading as a hat; filled, the horns can tuck behind the crown's toothed
  rim with no seams to line up.
- The 18px icons are now derived from their 20px twins by a resize helper rather
  than kept as second copies, which had already drifted apart from them.
- **No back arrow on the results screen.** The round is spent by the time it
  shows, and `PLAY AGAIN` is the only door out of it.

**Fixed**
- Alpha values corrected across the icon palette, where a few strokes were
  carrying opacity meant for a different background.

## 1.6.0 — 2026-08-07

The jester gets one last chance to steal the round.

**Added**
- **The jester can still win by naming the word.** The results screen keeps the
  round word covered until someone taps it — `? ? ?` where the word goes, and
  the poster held back with it on Movies/TV rounds — so an unmasked jester can
  take their guess before the answer is on screen. Everyone else's roles are
  covered along with it, showing `??` in the rows they already occupied: those
  are roles from the real word, so reading them out would hand the jester the
  answer. One tap fills in the word, the poster and every role at once, and the
  cover is back the next time the results screen opens.
- **Every word the round could have dealt**, behind a button under the tiles, so
  the jester picks from a list rather than out of the air. It's the same pool the
  deal came from — words crossed out in Settings → View All Words are excluded
  here too, so the list can never hold a word that couldn't have been the answer
  — sorted alphabetically and scrolling in its own sheet, which keeps a long
  category from pushing the reveal off the top of the screen. It shows only while
  the word is still covered, and only when the round had a jester.

## 1.5.1 — 2026-08-07

Two buttons reworded.

**Changed**
- The results button reads `PLAY AGAIN` instead of `ENCORE · PLAY AGAIN`.
- `BEGIN THE TRIAL` lost its trailing arrow.

## 1.5.0 — 2026-08-07

Cuisines, with a photograph of the dish.

**Added**
- **Cuisines**, a new role category for either mode — the secret word is a
  cuisine and your role is a dish from it. 20 cuisines, 12 dishes each. Same
  shape as Biomes: the fake roles handed to a disguised jester are real dishes
  from a *different* cuisine, so an Italian card holding `Pad Thai` gives them
  away the moment they describe it. Dish names are deaccented to match the house
  style in `musicGenreCatalog`; Wikipedia redirects `Spatzle` to `Spätzle` on its
  own, so nothing is lost by it.
- **Dish photographs on Cuisines cards**, from Wikipedia lead images, the same
  source as the Biomes animals. All 240 dishes are pictured. They sit in the
  animals' landscape frame but cropped centrally rather than high — food is
  photographed centred on the plate, where an upright animal keeps its head near
  the top. Their photographers are named in Settings → Credits, in a list of
  their own beneath the animal photographers rather than mixed in with them —
  405 names between the two, and a name is easier to find in the list it
  belongs to.
- `tools/fetch-cuisines.js`, the generator behind `src/artwork/dishes.js`.
  Output is committed, so a round never waits on Wikipedia. Like
  `fetch-animals.js` it collects photographer credits and refuses to write if a
  photo needs one and hasn't got one. It adds a check that fetcher didn't need:
  it refuses when two dishes resolve to the same photograph, which would hand
  two players the same card. That check earned itself immediately — `Niter
  Kibbeh`'s article leads with a kitfo photo, so it and `Kitfo` collided.

## 1.4.2 — 2026-08-07

The player list is saved.

**Added**
- **The player list is saved** to `localStorage` under `masq.players`, so the
  same group is waiting when you reopen the game instead of `Player 1` through
  `Player 4`. Names and their ids are stored together as one list — round state
  keys off the id, so a name coming back attached to the wrong one would hand a
  player someone else's card. A corrupt or hand-edited entry falls back to the
  four defaults rather than starting with an empty table; entries with a usable
  name but a missing or duplicate id keep the name and get a fresh id.

**Changed**
- Custom categories are no longer the only thing that outlives a reload. The
  jester's progressive weights still are in-memory by design, and still reset on
  a reload or a roster change.

## 1.4.1 — 2026-08-07

Card artwork no longer lands late.

**Fixed**
- **Card artwork no longer lands late.** Every image a round can show is now
  fetched the moment the round is dealt, instead of when a player opens their
  overlay — one tap before the curtain, which wasn't enough. Worst on Music
  rounds: the cover size isn't one of Deezer's four pre-renders, so their CDN
  generates it on first request, and a cold cover costs ~0.3s against ~0.03s
  warm.

## 1.4.0 — 2026-08-07

The screen and music catalogs reworked.

**Changed**
- **Movie/TV Show Genres reworked** — 39 genres, 467 titles. `Alien Invasion`
  became `Aliens` and took in the rest of the first-contact material; `Biopic`
  and `Docudrama` merged into `Biopic / Docudrama`; the coming-of-age titles
  moved out of `Romance` into `Teen Drama` and the rom-coms went the other way;
  `Back to the Future` moved from `Sci-Fi / Space Opera` to `Time Travel`.
  Genres now run 8–15 titles by how much material each really has, instead of
  everything padded to 12.
- **The Movies word category is now Movies/TV**, drawn from the same 467 titles
  as Movie/TV Show Genres rather than its own 204-film list. The two can no
  longer disagree about what counts as a screen title. Cards label it
  `Movie / TV`.
- **Music Genres expanded** from 250 to 338 tracks across the same 25 genres —
  Classical, Country, EDM, Heavy Metal, Hip Hop, Indie, Jazz, K-Pop, Latin, Pop
  and R&B all grew to 15.
- `tools/fetch-posters.js` resolves one merged title list against
  `/search/multi`. It used to split the list and send the films-only category to
  `/search/movie`; with the merge, that endpoint would quietly resolve a series
  to an unrelated film of the same name. New pins for `Austin Powers`, `Borat`,
  `Clueless`, `Harry Potter`, `Mission Impossible`, `Percy Jackson`,
  `Star Trek` and `Willow`, each of which has a remake or series that outranks
  the intended one in search.
- `tools/fetch-albums.js` pins the new Classical additions and `Wallows
  (Are You Bored Yet?)`, which otherwise matches a live EP.

## 1.3.2 — 2026-08-07

The results screen lists the company.

**Added**
- **The results screen lists the rest of the company** — every non-jester and
  the role they held, under the jester reveal. It reads off the same map the
  reveal cards did, so it can only show what was actually dealt, and it scrolls
  inside its own box rather than pushing a full table off the top of the screen.
  Word Mode is excluded: a role category picked there still fills the role map,
  but the cards never print those roles, so they were dealt to nobody.

## 1.3.1 — 2026-08-07

Categories sort alphabetically everywhere they appear.

**Changed**
- Category order is alphabetical everywhere it shows: Biomes, Locations,
  Movie/TV Show Genres, Music Genres, then Animals, Food, Movies, Objects in
  Word Mode. Same order in the category picker and in Settings → View All Words.
- **Timer Sound Effect** moved out of Settings and into the Time Limit dial,
  next to the value it depends on. It now carries a one-line explanation and
  dims at "No limit", where nothing can chime.
- The three generated artwork maps moved to `src/artwork/`; `src/data.js` stayed
  where it was. `tools/fetch-*.js` write to the new paths.
- `data.js` reordered: real catalogs first, then the fake-role catalogs that
  shadow them, alphabetical within each group.

**Removed**
- **Historical Eras** is parked. The catalog is drafted but needs substantial
  rework before it's fit to play, so it ships commented out at the bottom of
  `src/data.js` with every use in `app.js` commented out to match. Nothing was
  deleted — restoring is uncommenting both sides.

## 1.3.0 — 2026-08-07

Animal photographs on Biomes cards.

**Added**
- **Animal photographs on Biomes cards**, from Wikipedia lead images — the
  picture an encyclopedia chose to stand for the animal, already cropped and
  captioned by people who care about it, which is usually exactly what a card
  wants. Every role in a Biomes round is a creature, so every card in one is
  now pictured.
- **Photographer credits in Settings → Credits.** Wikimedia's licences require
  the name, so `tools/fetch-animals.js` collects it alongside the photo and
  refuses to write the file at all if a picture needs a credit and hasn't got
  one. A missing name is a licence problem rather than a cosmetic one, so it
  stops the run instead of shipping without it.
- `tools/fetch-animals.js`, the generator behind `src/animals.js`. Wikipedia
  needs no key, and its Action API takes fifty titles per request, so the whole
  catalog resolves in a handful of calls and a couple of seconds — where
  `fetch-albums.js` has to pace itself for a minute.

## 1.2.1 — 2026-08-06

The stage renders in Safari again.

**Fixed**
- The stage renders in Safari again: the background gradient, and the top and
  bottom chrome coloring around it, which had been picking up the browser's own
  colour rather than the page's.

**Changed**
- README rewritten around what the game actually is now, rather than what it was
  when the file was first written.

## 1.2.0 — 2026-08-06

Album art on Music Genres cards.

**Added**
- **Album art on Music Genres cards**, from Deezer — the sleeve for the record
  each `Artist (Song)` role came off.
- `tools/fetch-albums.js`, the generator behind `src/albums.js`. Deezer needs no
  key, so unlike `fetch-posters.js` there's nothing to set up first. Apple's
  iTunes Search API answers the same question but throttles at about twenty calls
  a minute — a couple of hundred entries there takes a quarter of an hour and
  comes back mostly 403s, where this run takes about one. It stays well under
  Deezer's fifty-per-five-seconds and keeps a pin table for tracks plain search
  gets wrong.

## 1.1.0 — 2026-08-05

The first cards that can carry a picture do.

**Added**
- **Movie and TV posters on Movies and Movie/TV Show Genres cards**, from TMDB.
- `tools/fetch-posters.js`, and the committed `src/posters.js` it writes — so the
  site ships no API key and makes no TMDB calls while people are playing. It
  carries a table of titles pinned to a TMDB id, because search fails in four
  distinct ways and none of them is rare: a series outranks the film of the same
  name (`21 Jump Street` finds the 1987 show), a new release recycles an old
  title (`Anaconda` finds the 2025 comedy), nothing matches at all (`Wild` finds
  `The Wild Robot`), or the right title belongs to the wrong franchise entry.
- A favicon: the comedy mask, simplified for 16px.

**Changed**
- Source moved into `src/`, splitting the generated maps from hand-written code.
- Page title, description and social tags filled in.

## 1.0.2 — 2026-08-05

A jester reveal screen of its own.

**Added**
- A dedicated jester reveal screen, and a way back off it. Tapping the wrong
  name is the one mistake the reveal can't undo by itself — without a door out
  you'd have to open a card that isn't yours to be rid of it. Backing out before
  the curtain rises leaves that player unviewed, so they can still take their
  turn. Tapping the dark space around the card does whatever the visible button
  does: back out while the curtain is down, dismiss-as-read once it's up. The
  card swallows its own clicks, so reading your role never closes the screen out
  from under you.

**Changed**
- Jester-facing wording rewritten throughout.
- **Show Word is derived rather than obeyed.** Two modes force its hand: Word
  Mode always shows the word, because that is the mode, and Role Mode with a
  disguised jester always hides it, because the jester's fake role is borrowed
  from some *other* word — there is no word that fits their card, and printing
  one for everyone else would out them at a glance. The stored setting now only
  ever means "what the host picked for an ordinary Role Mode round".

**Fixed**
- An empty cast is no longer possible. The round would deal nothing and the
  trial would open with "undefined asks the first question", so the last
  player's × goes inert rather than disappearing — the row doesn't reflow the
  moment the cast gets short.
- A run of further bugs across the reveal and voting flow.

## 1.0.1 — 2026-08-05

Progressive jester odds.

**Added**
- **Progressive jester odds** — an option to weight selection toward players who
  haven't been the jester yet, instead of drawing uniformly at random. Random is
  memoryless, which is why the same player can land it three rounds running;
  progressive nudges the role around the table instead. Weights are shares:
  everyone starts on one, a player's chance is their share of the table's total,
  and taking the role costs five percentage points of the whole table's chance,
  split evenly among everyone who didn't. The total never drifts, so the cost is
  exactly five points every time whatever the player count — at a table of six,
  one share is 16.7%, and a fresh jester drops to 11.7% while the other five
  each gain one. It's a nudge, not a lockout: one turn barely dents your odds,
  and only about four picks in quick succession can bottom anyone out.
- Weights are in-memory, and any change to the roster starts the cycle over —
  stored weights only mean anything for the exact set of players that earned
  them.

## 1.0.0 — 2026-08-04

The game stopped being a draft.

**Changed**
- **Accessibility overhaul.** Every control in the app is a styled `div`; one
  `press()` helper now gives each of them real semantics — reachable by Tab,
  activated with Enter or Space, and announced with a name. A label is only
  supplied where the visible content is a bare glyph like `×`; everywhere else
  the element's own text is the accessible name. Toggles carry `switch` and
  `aria-checked`, category tiles carry `aria-pressed`, and keyboard focus is
  visible on top of the dark stage.
- **Round state is keyed by player id, never by name.** Two players called Alex
  are two players. Allies are excluded by id too, so a jester sharing a name
  with someone else isn't struck from their own ally list.
- Instructions rewritten to match how the game actually plays.

**Fixed**
- The Jesters summary no longer claims what the round won't do — a disguised
  jester doesn't know they're a jester, so there's nobody to introduce them to,
  and the "Jesters Know Each Other" row is dimmed and inert while a disguise is
  in play.

## 0.9.1 — 2026-08-04

Timer pause, and a shuffle that is actually even.

**Added**
- Timer pause and resume.

**Fixed**
- **The shuffle wasn't uniform.** `sort(() => Math.random() - .5)` is not a
  shuffle — the comparator is inconsistent, and the result quietly favours
  certain seats. Replaced with Fisher-Yates.
- A randomized jester count no longer overwrites the number the host chose. The
  dealt count lives on the round; writing it back into the setting meant one
  random round silently rewrote the Jesters modal.
- Jester counts are shown clamped to the current cast. Removing players could
  strand a saved count above what the table can seat, leaving the lobby
  promising more jesters than the round would deal.
- Every jester is named at the final curtain with the disguise they actually
  held, gated the same way the reveal card was — results can never print a fake
  role the player was never shown.

## 0.9.0 — 2026-08-04

Custom Categories.

**Added**
- **Custom Categories** — build your own word/role lists from Settings, saved to
  `localStorage` under `masq.customCategories`, the only thing at this point that
  survives a reload. Two kinds: a role category, where every word carries its own
  role list like Locations, and a word category, which is just a list like Food.
  Word categories are hidden in Role Mode, since there'd be no roles to deal —
  and so is a role category that somehow lost all of its roles, so Role Mode can
  never deal a roleless round. Words for a word category are typed as one blob,
  with commas and newlines both separating, so a pasted list works as-is.
  Categories saved before the `kind` field existed are classified by whether
  anyone ever gave them a role.
- A disguise only holds if the round actually produced one: a category with a
  single word, or a custom one with no spare roles, has nothing to fake with, so
  those jesters are told they're the Jester rather than handed a blank card.
- The custom-category editor is reachable from Settings and from the Categories
  picker, and its close button returns to whichever one you came in through.

## 0.8.2 — 2026-08-04

The last of the old name scrubbed out.

**Changed**
- The last of the old name scrubbed from the code — CSS class prefixes and
  animation names went from `impfall-*` to `masq-*`.
- Search title and description for the public page, and the game description
  rewritten around the credits section.

## 0.8.1 — 2026-08-03

Both new catalogs revised within a day of landing.

**Changed**
- Both catalogs revised within a day of landing: Music Genres to 25 genres and
  250 tracks, Movie/TV Show Genres to 475 titles, with genre lists rebalanced and
  titles moved to where they belonged.
- Site verification for the public page.

## 0.8.0 — 2026-08-02 → 2026-08-03

Music Genres.

**Added**
- **Music Genres** — 23 genres, 10 tracks each. The word is the genre and your
  role is a track in it, written `Artist (Song)`.

**Changed**
- **Movie Genres became Movie/TV Show Genres.** The category had shipped with the
  first extras back in July as 12 film genres holding 8 films each; television
  went in beside them and it came out at 40 genres and 471 titles. `Sci-Fi` split,
  the genres that had been padded to eight grew to ten and twelve, and the ones
  that only ever existed to hold four good films went away.

## 0.7.3 — 2026-08-02

Words can be crossed out of a category.

**Added**
- **Crossing out words in Settings**, so anything you'd rather not see never
  comes up. A crossed word is dropped from the pool before the round is dealt.
  The last surviving word in a category is locked and drawn with a dashed border
  rather than a solid one — an empty category would leave a round with no word
  to deal.
- **Spoiler dropdowns in View All Words.** Every category is collapsed behind its
  own name and count, so opening Settings mid-game doesn't hand the table the
  answer. A category that's had words crossed out reads `Locations (34/37)`
  rather than `Locations (37)`.
- **A per-category reset**, next to the chevron and only on categories that have
  something crossed out, so undoing a session's crossings doesn't mean tapping
  back through them one at a time.

## 0.7.2 — 2026-07-30

A preview image for a shared link.

**Added**
- A preview image for the README and the shared link.

## 0.7.1 — 2026-07-29

Jester Mode becomes the easter egg.

**Changed**
- **Jester Mode became the easter egg.** Its Settings toggle was removed, and the
  mode is now turned on by tapping the `MASQ` wordmark in the lobby header —
  nothing marks it, and nothing in Settings admits the mode exists.
- The neon palette revised once more against the screens it hadn't been checked
  on.

## 0.7.0 — 2026-07-28

Jester Mode.

**Added**
- **Jester Mode** — a chaotic neon-carnival take on the whole stage, and the
  first thing to prove the app could be themed at all. Every colour the interface
  uses moved behind CSS custom properties in the same commit, split into a dark
  theme and a jester theme that overrides it — the curtain, the card stock, the
  call-to-action gradient and its glow, the selected-tile treatment, the toggles.

## 0.6.1 — 2026-07-28

A real Settings screen, How to Play, and Credits.

**Added**
- **A real Settings screen**, rebuilt around what had accumulated in it: Game
  Options split off from Settings proper, with Show Category, Show Word, Jesters
  Know Each Other and Sound Effects on one side, and All Words, Credits, How to
  Play and Light Mode on the other. Light Mode arrives here — the first time the
  app could be anything but dark.
- **How to Play**, as rules cards rather than a wall of text: The Setup, The
  Round, Role Mode and Word Mode, each with the voting steps under it.
- **Credits**, naming the three people the game came from.

## 0.6.0 — 2026-07-28

Roles and words overhauled across the board.

**Changed**
- **Roles and words overhauled across the board**, and the data file restructured
  around it — 227 lines rewritten against 247 removed, roughly half of every
  catalog. Locations went from 39 words to 37 and Biomes from 21 to 22, but the
  churn is almost entirely inside them: weak words retired, better ones written
  in their place, and the role lists reworked so that eight roles per word are
  eight things a player can actually describe.

## 0.5.3 — 2026-07-24

All Words, and the word list reworked alongside the roster.

**Added**
- **All Words**, reachable from Settings: every category listed with its word
  count, each word a chip, so a table can see what's in the box before they play
  it. Eight groups at this point — Locations, Biomes, Historical Eras and Movie
  Genres on the role side, Food, Animals, Objects and Movies on the word side.

**Changed**
- The player list and the word list reworked together, since they were the two
  screens that had grown by accretion rather than design.

## 0.5.2 — 2026-07-23

A timer chime, and a sensible default roster.

**Added**
- Timer sound effect, as a Settings toggle — a chime when the clock runs out, for
  tables that put the phone face down.

**Fixed**
- **Categories displaying the wrong list.** Every category shipped selected —
  all four role categories *and* all four word categories — so a Role Mode round
  could be dealt out of Food or Objects, which have no roles in them. The
  selection now opens on the role categories alone, and the mode decides which
  half is on offer.
- The default roster is `Player 1` through `Player 4` rather than the three names
  of the people who wrote the game.

## 0.5.1 — 2026-07-23

impfall becomes Masq.

**Changed**
- **impfall → Masq**, and `MASQUERADE` → `MASQ` in the app itself. Data files
  renamed to match.
- README, licence, and project naming settled.

## 0.5.0 — 2026-07-23

Historical Eras and Biomes rewritten.

**Changed**
- **Historical Eras rewritten**, from 21 eras to 17, and every role in them made
  specific to its era. `Scribe` became `Hieroglyph Scribe`, `Philosopher` became
  `Athenian Philosopher`, `Emperor` became `Toga-Clad Emperor`, `Ninja` became
  `Ninja Assassin`. The old lists had the same generic role — `Slave`,
  `Blacksmith`, `Farmer`, `Merchant` — sitting in four eras at once, which gave a
  jester a card they could describe without knowing anything, and gave everyone
  else no way to prove they did. The four eras cut were the ones that couldn't be
  saved by rewriting.
- **Biomes rewritten** on the same principle, 20 biomes to 21, all 168 roles
  reworked. Roles that appeared in three biomes at once — `Beaver`, `Rattlesnake`,
  `Owl`, `Black Bear` — were the whole problem, since naming one told the table
  nothing about which biome you were in.
- A spacing pass over the lobby and the modals: headers, padding and the gap
  under each section brought to one measure.

## 0.4.1 — 2026-07-09

A starting player, and a jester count that can be zero.

**Added**
- **A starting player**, drawn at random each round and named on the way into the
  trial, so nobody has to decide who goes first.

**Changed**
- **The minimum jester count can be 0**, which makes a jesterless round a real
  round rather than a broken one. The final curtain gets its own ending for it —
  an uncracked comedy mask instead of the cracked tragedy one, "Every performer
  was genuine", and no accusation to be right or wrong about, where before the
  results screen would have declared a wrong vote against a jester who didn't
  exist.
- Player names sort predictably.
- Instructions updated.

## 0.4.0 — 2026-07-09

The rewrite that made the rest possible.

**Changed**
- Dropped the visual-builder scaffolding the project started in: `support.js`
  (1,581 lines) and the `.dc.html` shells deleted, game logic extracted into a
  hand-written `app.js` (985 lines) against plain React, and `index.html` cut from
  1,112 lines to a shell that loads three scripts. Roughly 2,700 lines removed
  against 994 added. Nothing about the game changed; everything about working on
  it did.

## 0.3.2 — 2026-07-08

Movies as a word category.

**Added**
- **Movies as a word category** — 204 titles, twice the size of the three word
  lists it joined, bringing Word Mode to four categories and 504 words.

**Changed**
- The catalogs reflowed to a consistent shape in the data file — ten words to a
  line, one category per block.

## 0.3.1 — 2026-07-08

A round timer.

**Added**
- **A round timer**, set from the lobby, counting down through the trial. When it
  runs out the screen says so outright — "Time to Vote!", over a dimmed stage —
  rather than letting a table argue past a clock nobody was watching.

## 0.3.0 — 2026-07-08

Word Mode.

**Added**
- **Word Mode** — everyone gets the same secret word, no roles — with three word
  categories of its own: Food, Animals and Objects, 100 words each. A flat pool
  per category, no per-word role lists, since there are no roles to deal.
- **A fake-word setting** for it, the Word Mode counterpart to the disguised
  jester: rather than being told they're the jester, they're handed a word of
  their own and left to work out that nobody else has it.

## 0.2.1 — 2026-07-08

Published to GitHub Pages.

**Added**
- **Published to GitHub Pages**, and given a title to be published under.
- **A phone shell for desktop.** The game is a phone game, so on anything wider
  than 640px it now renders into a fixed 480×900 frame and scales that up to
  1.7× rather than stretching a phone layout across a monitor. Below the
  breakpoint it goes full-bleed as before.

**Changed**
- Mobile coloring: `theme-color` and `color-scheme` meta tags, and a page
  background behind the stage, so the browser's own chrome stops flashing white
  around a dark game.
- A spelling pass over the interface copy.

## 0.2.0 — 2026-07-07

Historical Eras and Movie Genres.

**Added**
- **Historical Eras** — 21 eras, 8 roles each.
- **Movie Genres** — 12 genres, 8 films each. The word is the genre and your role
  is a film in it.
- Both arrive with fake-role lists of their own, so the disguised jester works in
  them the way it already worked in Locations and Biomes.

## 0.1.1 — 2026-07-07

The first fixes, hours after the first build.

**Fixed**
- The first round of fixes on the first build, hours after it existed.

## 0.1.0 — 2026-07-07

The first playable build.

**Added**
- **First playable build**: pass-the-phone social deduction, one phone, a secret
  word and a role apiece, and one player left out of it.
- **Locations** — 39 words, 8 roles each — and **Biomes** — 20 biomes, 8 animals
  each. Both shipped on day one; the changelog above only ever added to them.
- **The disguised jester**, from the very first commit: alongside each catalog is
  a shadow catalog of three fake roles per word, drawn from somewhere else
  entirely, so the jester can be handed a plausible-looking card instead of being
  told what they are.
