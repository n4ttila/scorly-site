# scorlyapp.com

The two pages Scorly owes the outside world: a homepage, and the privacy policy that Google's
OAuth consent screen, Play's data-safety declaration, and `SPEC-DIAGNOSTICS-001`'s consent
wording all link to.

Static HTML, no build step, no dependencies, nothing loaded from another host. Served by GitHub
Pages from `main` at the repository root, with `CNAME` pointing it at the apex domain.

| | |
|---|---|
| `index.html` | What Scorly is, and where to write about it. How it is put together is *The homepage's design* below |
| `hu.html`, `de.html`, `es.html`, `ro.html` | The homepage in the app's other four languages, at `scorlyapp.com/hu` and so on. The stores' own text; see *The four language pages* below |
| `robots.txt` | Allows everything and names the sitemap. `sample-scores.html` is deliberately not disallowed here: a crawler that may not fetch it never reads its `noindex` |
| `sitemap.xml` | The five homepages, each with the other four as its alternates, and the privacy, terms and account-deletion pages. No `lastmod`, since a stale one is worse than none. **A new page is a new entry**. Submitted to Google Search Console and Bing Webmaster Tools on 2027-01-01. Google's property is verified by a `google-site-verification` TXT record in the domain's DNS, and Bing's was imported from it: **keep that record** |
| `privacy.html` | What leaves the device, what never does, and the complete diagnostics event list |
| `delete-account.html` | How to delete a sync account, in the app or by email, and what outlasts it. The URL Play's account-deletion field points at |
| `terms.html` | The terms of sharing: what may be shared by link, how a report is handled, how a takedown is contested. Both apps link to it, and the server names its version |
| `home.css` | The five homepages' styles, and only theirs. Its own copy of the colour roles, so a change in `tokens.md` is a change in both files |
| `img/` | The app's pictures on the homepages, WebP; *The pictures* below says how they were made |
| `fonts/` | Hanken Grotesk, the homepages' typeface: the variable font in Latin and Latin Extended, upright and italic, unaltered from `@fontsource-variable/hanken-grotesk` 6.0.2. `OFL.txt` is its licence and stays beside it. The Hungarian and Romanian pages preload Latin Extended too, since their headlines need it |
| `style.css` | The other pages' styles. Colour roles copied from `scorly-spec/design/tokens.md` (greyed-brown seed over cool neutrals, `ADR-012`) |
| `sample-scores.html` | Fifteen public-domain scores for testers to import, and where they came from. `noindex`, and not linked from the homepage — the link is handed out with the test invitation |
| `google-play-badge.png` | Google's own *Get it on Google Play* badge (English, 646×250, the clear space included), saved rather than hotlinked, unaltered, with Google's trademark line in the homepage footer as its brand rules ask. |
| `app-store-badge.svg` | Apple's own *Download on the App Store* badge (black, US-UK), downloaded from developer.apple.com on 2026-11-05 when the iOS app went live, saved rather than hotlinked and unaltered. Set at the height of Google's visible badge, with Apple's trademark lines in the homepage footer |
| `alternativeto-light.svg`, `alternativeto-dark.svg` | AlternativeTo's own *Listed on* badge, saved rather than hotlinked — its badge page says self-hosting is fine as long as the link still goes to the listing. Swapped by `prefers-color-scheme`; no script, no external reference inside either file |
| `review/device-names.png` | A screenshot of the iOS app's restore list, showing backups labelled by device name. Linked from Apple's request for the user-assigned-device-name entitlement (2026-10-22), which wants a public screenshot while it is reviewed; not linked from any page. Remove it once Apple has answered |
| `card-1.png` | The picture a chat or a social site draws beside a link to any of the nine pages (their Open Graph tags), 1200×630. The same picture as a shared link's in the app: drawn by `scorly-server`'s `scripts/share-card.py --png`. A changed picture takes a new name, since a chat keeps one by its address. **Each page's `og:title` and `og:description` repeat its title and description: change them together** |
| `scorly-sample-scores.zip` | The pack itself, 2.4 MB. Twelve Mutopia PDFs and three JPEG renders of a Mutopia page, all **Public Domain**, each page saying so in its own footer |

## The homepage's design — 2027-01-01

Chosen by the user from six directions: a large headline, pictures of the app on the way down, and
**a short page that still has the main features**. The approved boards are the fourth row of the
design canvas, `https://claude.ai/artifact/HuLz13UNhHN8XcmgAbCUUm`. One markup serves the five
languages; a change to the layout is made in all five files. Light and dark follow the visitor's own
preference.

**The `h1` is the tagline**, and the wordmark is a line in the bar; the line above the headline is the
page's title without the name. **Nothing at the top says *free* or *no account***: both end with the
subscription, so they stand only in the two paragraphs further down that already said them.

**The words are the old page's, all of them.** What is added to the English page comes from the store
screenshots' captions (*Two pages side by side.*, *Only the music you own.*, *A piece from a book.*) and,
as the closing headline, from *Where it is*. The captions exist in English only, so the translations use
their own sentences instead: *Two pages side by side*, an item of its own there, is the caption of the
first picture; *It is not a catalogue* stands under the library's; *Built for a musician who is standing
up* closes the page. Only the pictures' `alt` texts on the English page are new.

**The translations' headline is set smaller** (`h1.long`), being two sentences.

### The pictures

**From both apps** (the user, 2027-01-01): the iPad for the spread, the annotations and the sticky note,
Android for the setlist and the library pair. The page does not say which is which.

Taken 2027-01-01, the same scenes as the stores' screenshots. Every score in them is public domain, as
`scorly-android/docs/play/screenshots/README.md` records. Both are debug builds made up to a day after
1.21.0, in which none of these screens had changed since the release:

- **iPad**: Scorly Dev in the iPad Pro 13-inch (M5) simulator, iOS 26.5, light, 2064×2752;
  `scorly-ios/docs/app-store/screenshots/README.md` has the library and the launch arguments;
- **Android**: the `Scorly_Tablet_API36` emulator, 1600×2560, from `scorly-android`'s
  `docs/demo/demo-library.tar`, plus *Recital Anthology* and its four pieces.

Each is cut from the whole capture, width × height at left, top, so that no status bar shows:

| File | From | Scene | Cut |
|---|---|---|---|
| `two-pages-1200.webp`, `two-pages-2200.webp` | iPad | The Beethoven sonata's first spread, landscape | whole |
| `two-pages-fullscreen.webp` | iPad | The same spread, full screen | the top tenth: 2752×206 at 0, 0 |
| `annotations.webp` | iPad | The Étude, annotating | 1300×1430 at 450, 1300 |
| `sticky-note.webp` | iPad | The Étude, its note open | 1200×1320 at 750, 1400 |
| `setlist.webp` | Android | *Spring recital*, locked, dark | 1330×1463 at 198, 40 |
| `library.webp` | Android | The library, light, the book closed | 1320×1160 at 200, 185 |
| `book.webp` | Android | The library, dark, the book open | 1320×1160 at 200, 185 |

They show the apps in English on every page. **They go stale with the apps**: a release that changes one
of these screens owes a new picture. Keep the file's name and size, or change `width` and `height` in
the five pages with it.

### The ink on the first picture — 2027-01-01

As the page is scrolled, three marks appear on the hero's score, one after the other with a pause
between: a red circle round *Allegro.*, a highlighter stroke over bars 9 and 10, and a sticky note
on the right-hand page. The user chose it from four moving trials, and set the order and the pauses.

**The marks are drawn by the page, not captured from the app.** They are an `<svg class="ink">`
laid over the picture in each of the five pages, and `home.css` draws them. Their colours are the
app's, from `scorly-spec/design/tokens.md`: `annotation-red`, `annotation-orange` at
`annotation-highlighter-alpha` (the app has no yellow ink), and the yellow note's ground and its own
ink. The note's words are the ones in `sticky-note.webp`. The picture under them is still the
capture, unaltered.

**Still no script.** The motion is CSS scroll-driven animation. A browser without it (Safari before
26, Firefox before 159) and a visitor who asked for reduced motion never see the ink: they get the
picture alone, which is the page as it was. Checked 2027-01-01 in Chromium at 1440×900, 768×1024
and 375×812, and in Safari on the iPad Pro 13-inch simulator, iOS 26.5, scrolled by touch.
The timing below is later the same day's: full screen was added, and the three marks start a little
earlier to leave it room.

**It is tied to the scroll, not to a clock**: a fast flick draws all three in quick succession, and
the pauses show only in a slow scroll.

**Then the reader goes full screen**: after the note the bar leaves the top of the picture. The user
chose it from two moving trials, this order and the bar first (2027-01-01). **Ink first is the app's
own order**: *Annotate* is on the bar, so nothing can be drawn full screen, while what was drawn stays
on the page.

- **It is a real capture**, `two-pages-fullscreen.webp`, from the recipe under *The pictures* with the launch
  argument `-reader.fullscreen YES`. In the app the page neither moves nor changes size, the page
  count stays, and the trailing buttons close into one that brings the bar back. So only the top tenth of the
  picture differs, and only that tenth is laid over it: 2200×165, 3 KB, scaled from the whole capture
  first and cut after, so that it lies on the picture to the pixel.
- **It is in `home.css` alone**, a `::after` on `.bezel`, with nothing in the five pages. A browser that never
  shows it does not fetch it either.
- **The bar is at the top, which leaves the window first**, and that set the timing: full screen has to be done
  while the bar is still in view. So the marks begin 8vh earlier than they first did, and on an upright tablet
  the whole sequence takes 28% less scrolling. Measured in Chromium at thirteen window sizes from 375×667 to
  1920×1080, the bar is always in the window when it goes. A change to a pause is measured again.

**The marks' places are the picture's**, in a frame of 1600×1200 over `two-pages-*.webp`. A new hero
capture whose music sits elsewhere owes new coordinates in all five pages, or the circle lands on
nothing, and a new `two-pages-fullscreen.webp`. How each mark is timed, and why by two measures, is in `home.css` above the rules.

## The title carries the words people type — revised 2026-09-22

`index.html`'s title was *Scorly — sheet music on a tablet*, which describes the app accurately
and contains neither word a stranger searches for. It is now **Scorly — PDF sheet music reader
for Android tablets**.

The title is the headline of the search result and one of the two fields weighted most heavily, so
every word in it is either working or wasted. `Android` and `PDF` are the two that were missing;
`on a tablet` said the same thing as *for Android tablets* while spending the position on a
preposition. **`reader` rather than `library`** matches the app's own name on Google Play, and for
the reason recorded there: *library* is what someone types when looking for music **to get**, and
Scorly ships no content at all.

The `<meta name="description">` already carried both words and is unchanged. The tagline is
unchanged too — it is read by someone who has already arrived.

## The four language pages — added 2027-01-01

`hu.html`, `de.html`, `es.html` and `ro.html` exist so that someone asking in their own language,
a search engine or an AI assistant that searches for them, finds a page that says *kottaolvasó*,
*Notenblatt-Reader*, *lector de partituras* or *cititor de partituri*. Before them every word on
the site was English. The languages are the app's (`scorly-spec` `ADR-021`).

**The text is the Play listing's, word for word**: `scorly-android` `docs/play-listing.md`, *The
four languages*, which is iOS's. The tagline is its short description, the body its full
description, with the headings out of capitals. **Two places differ**: the first sentence says *for
Android, iPad and iPhone* where the listing says *for tablets*, and the listing's line *Scorly is
free, in full* is left out, since *Where it is* says the price beside each store. So the pages carry two sections the English
homepage does not, *Built for a musician who is standing up* and *What it deliberately does not
do*. **A fix to the listing is a fix to the page, and the other way round.** Only the Hungarian has
been read by a native speaker.

**Written for the site, and in no listing**: the title and description; the platforms in the first
sentence; the sentence pointing at the privacy policy; the two
paragraphs under *Where it is*, which are `index.html`'s; the headings *Where it is* and
*Support*; the trademark lines. *Support* is *Kapcsolat* in Hungarian, never *Támogatás*, which reads as
a request for money (the user, 2027-01-01). The privacy policy and the other pages stay English, and each
language page says so beside its link.

**Each page has one address, written four times**: its canonical link, its `og:url`, its `url` in
the JSON-LD block and its entry in `sitemap.xml`. The five homepages name each other in their
`hreflang` links and in the row of languages in the footer; a sixth language is a line in all
five, and in the sitemap.

**The JSON-LD block** in the five homepages tells a crawler what Scorly is in the terms it indexes
by: a `SoftwareApplication`, its platforms, both store links. Its `description` repeats the page's.
It carries no rating, because there is none to carry, and it is data, not a script: the site still
runs nothing.

**The price is said on five pages and has an end.** *Free*, *no purchase* and the JSON-LD's price of
0 stand on all five homepages. They change together on the day sync is sold.

The store badges on the language pages are the English ones. Google and Apple both publish
translated badges and prefer them on a translated page; nobody has fetched them.

## The policy is generated by hand from the spec, and must not drift from it

Every factual claim in `privacy.html` is owed to a document in `scorly-spec`:

- the event table is `features/diagnostics-help-improve-scorly.md` under *What is sent*, in plain
  words rather than property names — **it is complete, and adding an event to the app means
  changing this page in the same sitting**;
- *what is never sent* is that spec's own list, including the refusal of IP-derived location;
- *what every event also carries* is that spec's *What the platform attaches* — the nine device
  and build facts the analytics library adds to every event, **and the fact that everything else
  it offers is dropped**. Added 2026-08-28, when a real payload showed nineteen such properties
  arriving where this page implied there were none outside the crash row. Nothing to check it: the
  vocabulary script compares event names, and a property list has no equivalent;
- the consent rules — off by default, revocable, deletion on withdrawal, never a condition of
  using anything — are `adr/ADR-006-diagnostics-leave-by-consent.md`;
- the Drive claims are `features/backup-automatic.md`: the `drive.file` scope, the visible folder
  and its name, the device and installation identifiers, and what signing out does.
- the sync claims are `features/sync-sign-in.md` and `api/account.md` — what an account holds,
  sign-out, deletion and what outlasts it — and `adr/ADR-014-sync-runs-on-cloudflare.md` for the
  processor and the EU jurisdiction. **Some are only in code**: that the device's name is the one
  set in Android (`scorly-android`'s `AppContainer.deviceName`), the timestamps the server keeps
  (`scorly-server`'s schema), the daily removal of a deleted account's hashes and of a session 90 days unused (its cron), and the
  by-hand deletion `delete-account.html` promises (its `scripts/delete-account.sh`). Cloudflare's
  30-day recovery window is Cloudflare's, read 2026-10-05.
  **How much a synced library takes up** is `api/library.md`, *What an account may hold*, and
  `scorly-server`'s `library_counters`: `held_rows`, `held_bytes`, `written_day`, `written_rows`,
  `counted_day` (migrations `0006`–`0010`). That the monitoring shows them only as aggregates is the
  monitor's rule (`scorly-server` `monitor/src/sql.ts`, `monitor/SNAPSHOT.md`). Added 2026-11-28,
  when the usage-metering decision found the counters had shipped from 2026-11-17 without a line here.
  **A column added to `library_counters` is a line on this page.**
  **What sync carries** (*What sync carries*, the library exceptions under *Where it is held*) is
  `api/library.md`'s kinds — checked field by field against `scorly-android`'s
  `sync/LibraryRecords.kt`, since a field added there is a field this page must name — and
  `domain/sync.md`'s *What syncs* and *Entitlement*. Retention is `scorly-server`'s code:
  `collectLibrary` and `collectFiles` (90 days, 7 for an unfinished upload), the destroy that drops a
  record's fields at once, and `DELETE /v1/account` with `scripts/delete-account.sh` taking the
  files. **The six-month deletion after a lapse is the spec's and not yet built**, so this page says
  the library is kept until the account is deleted; it changes when the collection is built,
  which is before sync can be paid for. Written 2026-10-08, before any account but the developer's
  was granted.
  **The server's error log** (the paragraph on requests reaching the server) is `scorly-server`'s
  `README.md`, *The error log*, and the lines it lists in *What a call may send, and an account
  hold*; `features/diagnostics-help-improve-scorly.md` defers to it. Every kind of line there must
  fall under the sentence's cases — a failed request, a failed part of one that succeeded, a
  session ended for a limit, a failed nightly step, and the nightly count of accounts near their
  limit — and say what, never who. Widened 2026-12-03 from *when a request fails* alone, when the
  server's backlog found seven kinds of line outside it.
  **Marks, sticky notes and stage paper** are `features/sync-annotations-and-notes.md`
  (`SPEC-SYNC-003`), and the connection kept while the app is open is `features/sync-live.md`
  (`SPEC-SYNC-004`): it carries no records. **Sign in with Apple** is `scorly-ios`'s
  `docs/features/sync.md` and code: `AppleProvider.scopes` asks for the email only, so an Apple
  account has no name, and the iPhone's device name is `DriveIdentity.deviceName`, the same as
  backup's. Brought in 2026-11-05, before the iOS app's first build with sync went to review.
- **the shared-links claims** (*Shared links, and reporting one*) are `api/sharing.md`, *Report* and
  *The share host*, and `scorly-server`'s code: `src/reports.ts` (what a notice keeps, and
  `forgetReports`, a year after it is decided), `src/sharehost.ts` and `src/noticeform.ts` (the
  page looks up no link, and what the form asks), `src/index.ts` (`limiterOf`, `logFailure`). **Some
  are kept by hand**: who reads a notice, that its sender is not named to the link's maker, and that
  the emails go with it, which are `scorly-server`'s `docs/runbook/sharing.md`. Written 2026-12-25,
  before `share.scorlyapp.com` answered for the first time. **What the page still owes when links
  can be made** is listed in `scorly-server`'s `docs/features/sharing-by-link.md`, *The launch*.

A claim here that the app does not keep is worse than no page at all: this is the document the
user reads at the moment they are deciding whether to believe the consent screen.

**One of those obligations is enforced rather than trusted.** The Android repository's
`scripts/check-published-vocabulary.py` compares the event names on this page against the ones the
app can actually send, and its CI runs it against the **live** page on every push to `main` — so
publishing an event without editing this page turns that build red, and so does naming an event
here that the app does not send. Edit `privacy.html` before the app's change lands, not after: the
check is on their side, and the failure it reports is about this page.

Everything else in the list above is still prose against prose, and is only as good as the person
changing it.

## The terms of sharing are owed to the spec and to the server

`terms.html` is what a sharer accepts before their first link and a recipient by *Add*
(`SPEC-SHARE-001`, *Terms first* and *Decided*, 43). **It is legal text: no word of it changes without
the user's yes.** Each claim is owed to:

- **what a link does, carries, and that a copy is not recalled**: `scorly-spec`
  `features/sharing-by-link.md`, *What a link carries*, *Making a link*, *The sharer's links*, and
  `adr/ADR-028`. The first bullet repeats the sheet the apps show before the first link
  (`scorly-android` `link_terms_what`): change them together;
- **a report**: the same spec's *Moderation*; `scorly-server` `src/noticeform.ts` for what the form
  asks; `docs/runbook/sharing.md` for what is done by hand, that its sender is not named among it;
- **a takedown, the contest and the three**: *Moderation* again, `api/sharing.md`, *Takedown*, and
  `scorly-server` `scripts/takedown.sql` (the 90 days), `src/takedowns.ts` (`STRIKES`, and what the
  server does by itself), `src/links.ts` (the refusal of remembered files, the terms' check) and
  migration `0024` (the files remembered). **The runbook's emails say the same in their own words**:
  *final* there and here is the spec's *stands*. A change to one is a change to the other. **Kept by
  hand**: that a contest sent in time stops the 90 days, which holds only once the operator has marked
  it contested, as the runbook says;
- **what a change of the terms does**: *Terms first*, and `api/sharing.md`, `PUT /links/terms`;
- **four things are the user's answers of 2026-12-28 and stand in no spec yet**: the last three lines
  of section 3 (Play's policy on user-generated content asks that the terms define what is
  objectionable); *What you share stays yours* in section 2; that a contest comes from the account's
  own address, and one from another still counts from the day it was sent; that switching sharing on
  again is decided case by case. **Section 2's examples and its two reminders** are the page's own words.

**The version at the top is what `scorly-server`'s `SHARING_TERMS` must say, letter for letter, from
the day links can be made**; until then the live server has none. A change of substance takes a new date in both, and every
sharer is asked again; a correction of wording moves *last updated* alone. The sections are numbered
because email 3 of the runbook names the one a link broke: a new rule is added inside its section, and
no number is given to another.

**`scorlyapp.com/terms` is this same page** (*decided by the user, 2026-12-28*), since GitHub Pages serves
a page without its `.html` too. The subscription's offer in both apps links there, so
the terms of use sync owes come to this page as a part of their own, before the subscription is sold.
They leave the sharing part's version alone.

**On the day links can be made**, the sentence at the top that says nobody can make one goes. The
version stays.

## The sample scores are public domain, and that was checked rather than assumed

`scorly-sample-scores.zip` is redistribution, so the licence is the whole question. Mutopia's
catalogue is **mixed** — a piece there can be Public Domain, CC BY, or CC BY-SA, and the search
page states which per piece. Every file in the pack was taken from the Public Domain rows only,
and each rendered page carries the words *Public Domain* in its own footer, which is the check a
stranger can do without trusting this file.

**The engraving is what needed checking, not the music.** A modern edition of a piece whose
composer died centuries ago can carry fresh rights in the typesetting, so a page photographed out
of somebody's own shelf is the risky one to hand around. Mutopia's public-domain engravings are
released outright, which is why they were chosen over anything closer to hand.

If the pack is ever refreshed, re-check the licence column of every piece added — it is per piece,
not per composer, and two engravings of the same work can differ.

This repository is public because GitHub Pages serves from public repositories on the free plan.
It holds nothing that is not already on the internet by intent.
