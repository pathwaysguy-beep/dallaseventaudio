# Read me first: where the rebuild stands, and how to pick it up cold

Written 7 September 2026, with this opening brought up to date on 2 December
2026 (bundle 148) so that any new session, on any machine, can resume without
the chat that got us here. Everything that matters lives in one of
three places: this repo, the `dea-*` skills saved in Steve's Claude account
(eleven of them as of 12 October), and the Cloudflare account. The private
side (leads, analytics figures, the open to-do list) lives in the "Dallas Event
Audio" project in Steve's Claude account, in its DEA status file, because this
repo is public. Nothing important lives only in a chat.

Bundle 149 (3 December 2026): review counts brought up to date. Google went
from 41 to 51, so the footer line on every page, the home page why-card, the
David's Bridal page and the Google cards on /contact, /thank-you and
/what-others-are-saying now say 51. The four-platform total on the home and
thank-you pages is 196 (89 WeddingWire, 44 The Knot, 51 Google, 12 Yelp) and
the six-platform total on the reviews page is 202. Two new Google reviews
(A Woolard, El Gardner) lead the "Newest on Google" wall. The Knot sameAs link
in the home page schema now uses the hurst-tx URL, matching the seven other
Knot links on the site. Counts are refreshed only when ten or more new reviews
have built up.

Bundle 150 (3 December 2026): /corporate-events retitled "Corporate Event AV
Company in Dallas | Dallas Event Audio" with a new description (Steve's go, 3
December). The 13 November "AV company" title had not moved those terms, and
Search Console shows the page for corporate event AV and corporate AV services
searches. Four pages that talk about corporate work now link up to it from
their prose: the projector page and the trending AV, corporate event audio and
event planning posts. The slug is unchanged.

Bundle 151 (3 December 2026): favicon and Apple touch icon link tags on every
page. /favicon.ico and /apple-touch-icon.png were already at the repo root but
no page pointed at them, which a Seobility scan of the home page flagged. The
two link tags sit at the top of `tools/chrome/fonts.html`, so the chrome sync
carries them to all 86 synced pages. /davidsbridalfrisco keeps its own icon
tag. The same scan's alt text flag was checked and left: the three images
with the alt "Dallas Event Audio" are the logo, and the empty alt is the video
thumbnail inside a labeled play button. The home page title and H1 wording
flags wait for the mid-December read after the core update.

Bundle 153 (7 December 2026): new gig post,
/post/corporate-dj-services-black-friday-week, seven days of DJ services for
3,000 employees on a warehouse floor during Black Friday week. The client is
left unnamed on Steve's call. One portrait photo at 3:4 in images/blog, capped
at 1200 wide because the source was 1536; re-export if the original turns up.
/services-dj (Corporate DJ card) and /corporate-events (holiday parties and
team celebrations card) each link to it from their prose. Blog index card and
schema, sitemap, _pages.json, llms files and the search index all carry it.
Bundle 152 was an earlier build of this post that was never pushed; 153
replaces it.

Bundle 156 (8 December 2026): new gig post,
/post/tv-projector-rental-corporate-demo-willow-park: two 65 inch TVs, the
ALR screen and the ultra short throw projector on wireless HDMI for a
corporate dashboard demo at SpringHill Suites in Willow Park (venue named by
Steve, client unnamed). One 16:9 photo in images/blog, kept wide so both TVs
stay in frame. /tv-rental-dallas and /projector-screen-rental each link to it
from their prose. /venues gains SpringHill Suites (Willow Park), 326 venues.
Blog index card and schema, sitemap, _pages.json, llms files and the search
index all carry it. Built against 598f7c7 (bundle 154)
while bundle 155 was built and unpushed in another chat; the two share files,
so whichever is applied second has to be rebuilt.

Bundle 160 (11 December 2026): /venues gains 14 venues from booked, paid,
past HoneyBook jobs dated 11 October to 10 December 2026, 326 to 340. Dallas:
Deep Ellum Art Co., The Gaston, Griffin Street Studio, Hotel Swexan, Prada at
NorthPark Center, The Stoneleigh, Yardbird. Fort Worth: Area 51 Event Center,
Cooper's Old Time Pit Bar-B-Que, Palmwood Events, The Rail. Frisco: Jam Box
Events & Fitness Lounge. Plano: Serendipity Labs Legacy West. Across North
Texas: Aristide Mansfield. Event types come from the HoneyBook project type.
Service tags only where line items could be read (five newer-format
proposals, plus uplighting at The Stoneleigh); the nine older-format
proposals carry no tags. Left off by the venue rules: homes, schools, a
hospital, client offices and jobs with only a street address on record.
llms-full.txt rebuilt; sitemap lastmod for /venues bumped.

Bundle 161 (11 December 2026): /venues gains 7 more, 340 to 347, all from
booked, paid, past jobs in the same window. Four had only a street address in
HoneyBook and were named from Google Maps on Steve's ask: Lowe's Home
Improvement (1710 Chalk Hill Rd, Dallas), The 4 Eleven (411 S Main St, Fort
Worth), Ten10 Events (1010 N Collins St, Arlington) and Rekt Lounge (1431 Hwy
67 Ste 200, Cedar Hill). Three were added on Steve's OK although the venue
rules leave schools and hospitals off: James Martin High School and
Shackelford Junior High School (Arlington, tagged school) and Baylor Scott &
White Medical Center (Frisco). His OK covered these three by name; ask before
adding other schools, hospitals or client offices. 1111 Wet N Wild Way is The
Springs in Arlington, already listed. 4925 Greenville Ave is an office tower
and stays off.

Bundle 164 (13 December 2026): three new gig posts, shipped together.
Bundles 162 and 163 held the first one and the first two and were never
pushed; 164 replaces both.
/post/follow-spot-star-gobo-christmas-sermon-create-church: a follow spot with
a star gobo for a Christmas themed sermon at Create Church in Richardson
(venue named by Steve; the city was read from a web search because his map
link could not be opened from the build session). One 16:9 photo and one
eight second muted clip (videos/, with a poster in images/blog); the post
carries the lazy video loader copied from the PalmWood post.
/rent-follow-spot-light (worship card) links to it, and /venues gains Create
Church (Richardson), 348 venues.
/post/low-lying-fog-follow-spot-wedding-ceremony: ADJ Entour Ice low lying
fog and an operated follow spot for a bride's walk down the aisle at a
private venue (no venue or city named, nothing added to /venues). Two
photos. /rent-follow-spot-light (grand entrances card) and the clouds page
(the "moments matter most" paragraph) each link to it from their prose.
/post/tv-rental-founder-video-message-downtown-dallas: a 55 inch TV on
wireless HDMI for a corporate celebration at CiboDivino Centro in downtown
Dallas, the DJ running a founder video message from a laptop with the audio
synced over Bluetooth (venue from Steve; client unnamed). One short muted
clip with the person on the TV screen blurred, because she is recognizable
and not cleared; its poster is the og image. /tv-rental-dallas links to it,
and /venues gains CiboDivino Centro (Dallas), 349 venues.
Blog index cards and schema, sitemap, _pages.json, llms files and the search
index carry all three posts.

Bundle 166 (13 December 2026): the projector screen sizing video is on
/projector-screen-rental. YouTube video LVfiHMzwqco ("What Size Projector Screen
Do You Need for 50, 100, 150 or 200 Guests?", 56 seconds, HyperFrames motion
graphics, ElevenLabs voice "Hope", published 13 December) sits at the top of the
"What size projector screen do you need?" section in the same click-to-load box
as the speakers post, with a VideoObject schema block. The .yt styles and the
loader script were copied from that post; the script sits just above the
chrome-sync js marker, where the chrome sync puts it. Its vertical Short is
youtube.com/shorts/cJ8Dq1m2k8I and is not embedded.

Bundle 165 (13 December 2026): /rent-follow-spot-light gains two job photos
under the moments grid, on Steve's ask: the bride in the spot at the wedding
ceremony and the star gobo on the ceiling at Create Church. Both reuse the
files already in images/blog from bundle 164, shown at 16:9 in a two-up
`.sub-gallery` (the white column page's pattern, with its styles copied into
this page), each with a caption linking to its post.

Bundle 167 (14 December 2026): nine new job photos from a HoneyBook-to-iCloud
photo match, reviewed and approved by Steve one at a time, wired onto 9 pages.
Faces blurred where flagged (the subcontracted performer on
/live-music-and-band-events, the crowd shot cropped for /rent-uplighting and
/weddings, and the jazz trio on /gallery and /live-music-and-band-events); five
photos needed no blur. New tiles: /rent-uplighting and /weddings (ballroom
uplighting over a reception, and string lights, the latter also on
/private-events), /live-music-and-band-events (new "Recent Shows" section: a
holiday guitarist, the PA from the same show, and the candlelit jazz trio, the
trio photo also on /gallery), /services-dj (new section: the AlphaTheta XDJ-AZ
booth with the WolfMix WMX1 controller in close-up), /corporate-events and
/feedback-free-microphone-rentals (a podium microphone in an empty banquet
room, captioned with the De-Feedback system), and /rent-dj-lighting (an
Intimidator Spot 360QD gobo over a ballroom, marked as a real job next to the
Payze Reviews demo stills). Also fixed in place: the bride photo on the 12
December low-lying-fog post, blurred (her face and a second person at the
right edge), closing the open item from bundles 162/165. New images under
images/uplighting, images/weddings, images/live-music-and-band-events,
images/gallery, images/dj-services, images/corporate-events, images/mics,
images/dj-lighting and images/private-events. Sitemap lastmods bumped on all 9
touched pages.

Bundle 169 (14 December 2026): new service page, /corporate-event-dj-dallas,
and concierge prompt v11.1. Built from Steve's description of the service
(14 December): full service, PA speakers fit to guest count, room and music
vibe; background music or open dance floor; speeches or none; awards,
holiday and quarterly meeting dinner formats; popular packages add brand
color uplighting and a monogram projector with the company logo; playlists
curated per moment or supplied by the client; an advance run of show
meeting; De-Feedback on the microphones. Steve cleared all corporate client
names the same day ("no one has restricted me"), so Bvlgari is named. The
page does not claim MC or hosting duties. Photos are borrowed from the white
column, line array, DJ services and corporate pages until event photos are
pulled. Linked from the Events menu, the footer Events column, /services-dj,
/corporate-events and the Black Friday week post. Target: "corporate event
dj" (50 a month in DFW), where /services-dj sat at position 42.

Bundle 168 (14 December 2026): new service page, /karaoke-rental-dallas,
and concierge prompt v11. Karaoke is sold as one hosted package, never a
machine to pick up (Steve, 14 December): a sound system chosen for the room,
wireless microphones counted for singing and announcements, a lyrics screen
sized to the event (confidence monitor, TV on a tripod stand, or projector and
large screen), professional DJ services included, KaraFun karaoke software and
De-Feedback. The page was built from the TV rental page's shell after a trend
scan found about 90 searches a month in Dallas-Fort Worth for karaoke machine
rental and 70 for karaoke rental dallas, with 2 Search Console impressions in
90 days. Karaoke stays organic: no Google Ads campaign for it (Steve, 14
December). KaraFun features on the page come from karafun.com/features and
are worded as things the software does. Photos are borrowed from the
microphone page on Steve's ask (the wedding toast, the three microphones in
the shop, the De-Feedback clip) until real karaoke photos arrive; replace
them when they do. The page is in the Audio menu (header and drawer
fragments), in the footer's Audio Rentals column on the 85 pages that have
one, in the DJ group of tools/build_llms.py, and linked from the prose of
/services-dj, /private-events, /corporate-events and
/feedback-free-microphone-rentals. Sitemap, _pages.json, llms files and the
search index carry it. DEA does not offer pipe and drape.

Concierge prompt v11 (dea-concierge/src/prompt.js, same bundle; it goes live
only after `wrangler deploy`): DEA's number rides with every contact ask, a
venue list generated from venues.html answers "have you worked at X", events
four to fourteen days out get a phone ask, plus karaoke, job seekers and a
single wording for cities beyond the delivery area. When /venues grows,
regenerate the VENUES WE HAVE WORKED block from the page.

Bundle 175 (19 December 2026, replaces the unpushed 174): the hotel in-house AV video is on
/corporate-events. YouTube video nd8wijNrsDg ("Do You Have to Use the Hotel's
In-House AV? What to Ask Before You Book", 1:22, HyperFrames motion graphics,
ElevenLabs voice "Hope", published 19 December) sits under the "Venue AV is
optional" note in the conference AV section, in the same click-to-load box as
the projector page, with a VideoObject schema block. Its vertical Short is
youtube.com/shorts/eyRqYTWmDgE and is not embedded. The script facts are
Steve's (19 December): most DFW hotels charge a third party vendor fee, often
require an in-house technician for the overhead lighting and monitor load in
and load out; hotels charge outside vendors for power, and two projectors,
sound and lighting typically use 4 to 6 dedicated 20 amp circuits from a
spider box.

Bundle 172 (19 December 2026): /venues gains two from paid HoneyBook jobs on
17 December, 349 to 351. On at NorthPark Center (Dallas, corporate; Sound,
DJ, Wireless mics): the On store's grand opening, 17 and 18 December; the
HoneyBook project is named NorthPark Center and Steve named the store.
Devhouse Games (Dallas, corporate; Projection), added on Steve's call
although it is a company's own space. Both names are added to the Dallas
line of VENUES WE HAVE WORKED in dea-concierge/src/prompt.js (live only
after `wrangler deploy`). Steve plans a gig post for each once he sends
photos. Bundle 171 (NorthPark Center alone) was never pushed; 172 replaces
it. Reviewed and left off: 3333 Lee Pkwy (the client's office) and the
clubhouse at Vitruvian West apartments in Addison. llms-full.txt rebuilt;
sitemap lastmod for /venues bumped.

Bundle 182 (21 December 2026): /venues gains DFW Airport DPS Headquarters
(corporate; TVs) on Steve's call, 351 to 352. Five venues added in bundles
160 and 161 with no service line now have one: PalmWood Event & Conference
(renamed from "Palmwood Events" to match our post; services from the post),
Hotel Swexan (DJ, now tagged wedding), Ten10 Events, Cooper's Old Time Pit
Bar-B-Que and The 4 Eleven. The last four come from the client's HoneyBook
inquiry, which shows what was asked for. HoneyBook's event type is often left
at Wedding on projects entered by hand, so check it against the job before
tagging. Devhouse Games was a video game launch party. The chat assistant's
venue list matches the page (live only after `wrangler deploy`).

Bundle 183 (21 December 2026): the AV rehearsal post
(/post/tips-for-planning-a-seamless-av-rehearsal-for-your-event) gains a
sound check section (id "sound-check"), a new description and a copy pass;
slug, title and H1 unchanged. Bundle 176 redirected the sound check post here
on Google data, and Bing Webmaster Tools then showed that post was one of our
most cited pages in Bing AI answers, while this one never said "sound check".
Check Bing AI Performance as well as Search Console before retiring a post.

Bundle 185 (22 December 2026; 184 was never applied): pressing play on an embedded YouTube box now
sends the GA4 event video_play (video_id, video_title, page_path) on the five
pages that carry one: the home page, /corporate-events,
/projector-screen-rental, the clouds page and the speakers post. The call sits
in each page's .yt loader script, so copy the current loader when a new video
goes on a page. It is a plain event, not a key event. The /corporate-events FAQ
"Do we have to use the venue's in-house AV?" (visible answer and schema) now
carries Steve's hotel facts from the in-house AV video: vendor fee, in-house
technician, monitored load-in and load-out, power and the spider box.

## The shape of the project

dallaseventaudio.com is live on Cloudflare Pages, as static HTML in this repo,
and has been since the cutover on 20 September 2026. Wix is retired: nothing is
ever published there. 87 pages as of 25 November 2026: 45 at the top level, 41
posts under `post/` and one page under `rent-sound-equipment/`. Every URL from
the Wix site survived byte for byte because Google Ads campaigns point at them;
no slug with impressions, clicks or an Ads final URL ever changes.

Production is https://www.dallaseventaudio.com (the apex redirects to www),
deployed from `main` on every push. https://dallaseventaudio.pages.dev serves
the same build. The staging block in `_headers` and the `Disallow: /` in
`robots.txt` came out at go-live (bundle 57).

Sections further down that speak of the site moving off Wix, the preview being
kept out of Google, or steps to take at cutover are history from before 20
September 2026. They are kept as a record and describe nothing still to do.

## How work gets delivered

Claude works in a cloud sandbox and cannot push. Every change ships as a
numbered zip (`dea-bundleNN.zip`) holding an `apply.sh` and a `payload/`.
Steve unzips it in `~/Downloads` on the MacBook, runs `bash bundleNN/apply.sh`,
then `cd ~/dallaseventaudio && git push`. He also works from a Windows desktop
in PowerShell, where the bundle's `files/` folder is copied in with robocopy
and committed by hand (`npm.cmd` and `npx.cmd` there, never the bare names).
Ask which computer he is on before sending any commands. The script checks the repo is at
the commit the bundle was built against, copies the payload in, and commits
with a message that explains the change. The full protocol, including the
mistakes it exists to prevent, is the `dea-ship` skill.

Before building anything, fetch origin and diff against it: Steve may not
have applied the last bundle yet, and a bundle must never stack on an
unapplied one. If two are outstanding, the newer one is cumulative and the
older one is declared dead in the message.

## The gates every change passes

- `python3 tools/sync_chrome.py --check` must print `0 of N files drifted`
  (85 as of 24 October 2026).
  The header, nav drawer, palette dock, fonts, analytics, widget and shared
  CSS are fragments in `tools/chrome/` and this script stamps them into every
  page. Page-local scripts go above the `<!-- chrome-sync:js -->` marker.
- Copy: `dea_copy_check.py` (the eight defects, bold in prose, British
  spellings, pricing tokens) and `dea_seo_diff.py before.html after.html`
  (keyword counts within 15%, headings, links, JSON-LD, title 25 to 62,
  description 110 to 165). Both are assets of the `dea-copy-standards`
  skill. The baseline is always `git show HEAD:<file>`, never Wix.
- Headless QA at 1440, 1024 and 390: no horizontal overflow, no script
  errors, every JSON-LD block parsing. Template in `dea-page-rebuild`.
- "Site-wide" means `*.html` and `post/*.html` both. Two false claims came
  from scoping to the top level only.

## Standing rules that are easy to break

Never state or imply pricing (the cost post and the speakers post are the
two exceptions). No photo booths, and never link `/rent-photobooth`. Floor
monograms are never marketed. Three lanes: `/rent-laser-light-show` is
lasers only, `/monogram-projector` is gobos and monograms only,
`/projector-screen-rental` is video projectors and screens only. The line
array is BassBoss DV12, two by two on a heavy duty tripod stand to 13 feet,
never flown; DAS Aero 12 and LX218CA are gone. DEA always transports both
ways and always sets up; the only variable is whether the technician stays.
Zero em or en dashes in copy. Texas English. Keep it positive. Photo rights
are confirmed per event, not per photo. Steve does not want multiple-choice
questions: state the call and proceed.

## Images

An empty image slot is an element with no inline style and a hidden
`<span class="slot">/images/path.jpg</span>` naming what it is waiting for.
A filled slot carries `style="--img:image-set(...)"` with the AVIF, WebP and
JPEG at 1920 wide and the span removed. `slots.py` in `dea-image-pipeline`
lists what is still empty (33 across 17 pages as of bundle 15). Photos are
cropped 4:3 and encoded by `derive.py` in the same skill. Video is an mp4
and webm pair with a poster, lazy-attached from `data-mp4` and `data-webm`.
The full-resolution photo library is on Steve's Windows Dell, offline until
repaired; everything else arrives through chat.

## The concierge

The chat widget on every page posts to the `dea-concierge` Cloudflare
Worker, whose source is in `dea-concierge/` here. The system prompt is
`dea-concierge/src/prompt.js` and nowhere else. Edit it, commit, then
`cd dea-concierge && npx wrangler deploy` (Steve is logged in to Wrangler on
the Mac). Leads are emailed through Resend to pathwaysguy@gmail.com and
stored in the D1 database `dea-leads`. The widget's local greeting in
`tools/chrome/widget_js.html` must stay identical to the prompt's greeting.
`tools/scan_site.py` rebuilds the page digest the prompt is generated from.

## Where things stand on 9 September 2026

Done: all 78 pages rebuilt and gated; blog copy pass; concierge v3 prompt
deployed and answering from page prose; SEO review against Google's 2026
updates (`SEO-REVIEW-2026-09-07.md` at the repo root; its fixes are in
the repo).

Posts, settled 9 September: Steve's rule is that a post with zero clicks in
the last three months of Search Console is worth no work on the new site, so
the 25 silent posts stay exactly as they are (slugs and all) and the 13 that
earn clicks got the story pass, their photos and their links (bundles 44,
47, 48). Re-pull the three-month click list before touching any post again.
Open, needing Steve: confirming the review count on the homepage. Settled 9 September: DEA is a
service-area business with no street address, so the city-level schema stands
(and now names Tarrant, Dallas, Denton and Collin counties plus Dallas and
Fort Worth in `areaServed`); AI crawlers are allowed at go-live, and the
ready robots file is `tools/robots.go-live.txt`, to be copied over
`/robots.txt` in the cutover commit. Done
since: the byline (Steve), the story pass on every top-level page, the
negative scan (dea-negative-scan, headings clean site-wide), the concierge
prompt v4, and `/llms.txt` (rebuilt by `tools/build_llms.py` after any title
or description change; every URL in it is the www host). Done 9 September as well: the CDJ page opens with a six-card lineup
(CDJ-3000 pair, DJM-900NXS2, DJM-A9, XDJ-AZ, XDJ-RX3, DDJ-FLX6), every card
on Steve's own photo; the gallery carries the recent photos and clips (47
tiles). The SQ-5 slot is filled (warehouse bench shot, swap for a show photo when
one exists). The mic and speaker slot on the microphone page is filled from a still of
Steve's wedding speech clip (DV12, Shure Beta 58, De-Feedback), so every
image slot on the site is filled; the `.slot{display:none}` rule in the
shared chrome CSS can go whenever the chrome is next touched. Open, at
cutover: the staging blocks, `#paletteBar`, sitemap submission, two weeks
watching Search Console. Cutover mechanics, in order: move the nameservers
to Cloudflare before touching any record at Wix; add both
`www.dallaseventaudio.com` and the apex as Pages custom domains, with a
Cloudflare redirect rule sending apex to www that keeps path and query;
SSL mode Full (strict); leave HSTS off or at a short max-age for the first
week, and no preload until every subdomain is confirmed on HTTPS; then test
a handful of old Wix URLs over http and non-www with `curl -I` and confirm
each lands on its final page in one hop. Redirect rules keep query strings
(gclid tested on the preview) and now have trailing-slash twins. The Worker
already allows the www and apex origins and rate-limits by IP.

Done 13 September (bundle 51): a fourth video lane, `/tv-rental-dallas`
(32, 43 and 65 inch TVs on rolling stands, confidence monitors, TV versus
projector screen, corporate and trade show, weddings and covered outdoor
events). It was built on the projector page shell and lives in the Video
group of `tools/build_llms.py`, `sitemap.xml` and `_pages.json`. Keyword
Planner for the DFW DMA puts every TV rental term at 10 searches a month
(`/tmp` notes are gone; the numbers are in the bundle message), so the page
is a long-tail catch, not a head term. The header changed with it: Events,
Audio, DJ Services (a plain link to `/services-dj`), Lighting & FX (now
ending with Special Effects & Extras), Video (Projector & Screen, TV Rental,
Live Streaming, Photo & Video), Our Work (now carrying Equipment List) and
Contact. The phone number hides below 1080px so the header holds at 1024.
The DJ page now runs intro, event types (nine cards, with 5K Runs & Charity
Events added on Steve's brief: charity hosted, outdoor capable PA with the DJ
rig and the DJ, generator or battery bank when there is no power), what is
included, and only then the comparison sections. Every footer used to carry
a leftover draft label next to the copyright ("Blog post draft, wedding fog
effects" on 39 pages); it now reads "Serving Dallas-Fort Worth since 2001."
and every footer links the TV page. The two "Hurst" stat rows are gone.
Delta press event photos (TV on a stand, step and repeat) are on hold until
Steve clears the client branding; the page can take one in the corporate
split whenever he does.

Done 13 September (bundle 52): the response promise changed site-wide from
"a straightforward quote the same day" to "you'll hear back from us today,
with a straightforward quote within 24 hours" (Steve is behind a booth some
nights; the contact FAQ says a show-day reply may come late). The same
wording goes into the HoneyBook auto-reply and email templates, which are
Steve's to edit. The home page carries an owner note (Steve's three
sentences, no headshot by his choice) beside a "Rooms we know" venue list;
weddings, corporate events and private events carry longer venue lists for
their kind of room, and `/fort-worth` (under Events in the header) carries
the Tarrant County list. Every venue name came from HoneyBook: past projects
marked Busy with a location on record (935 of them), venues only, never a
client company, lists kept in `/tmp/dea/p44/venues.py` at build time and
now only in the pages. Add a venue only after a booked job there.
`/fort-worth` exists because Search Console shows 43 Fort Worth queries at
an average position of 12 with three clicks in a year; it is one page that
links down into the lanes, never a Fort Worth copy of a lane page. The
podium photo on it is the gallery's Fort Worth award ceremony shot, which
carries a client's step-and-repeat; Steve has seen it in the gallery.
Bundle 53 put the in-body links to `/fort-worth` in: the Fort Worth chip in
every service-area chip row, the footer brand line and Events column on
every page, and one sentence each on the home, DJ, weddings, projector, TV,
uplighting and our-story pages, so the page has contextual links and not
only the menu. The DJ page got its own venue list (wedding venues, hotels,
clubs and restaurants we have DJ'd in) from the same HoneyBook pull.
Bundle 54 added the last two lists, on the college page (schools, campuses
and athletic venues, from projects typed School Event and Sporting Event)
and the live music page (theaters, bars, breweries and ballrooms from
projects typed Concert/Music). That is the full set: home, weddings,
corporate, private events, DJ, Fort Worth, college, live music. Rental
pages, wedding AV rental, rave and the posts stay without one on purpose;
repeating the block further would read as boilerplate.
Bundle 55 linked `/tv-rental-dallas` from the body of the pages that already
mentioned TVs (corporate events, equipment list, wedding AV rental, photo
and video, our story, projector page), the same fix the Fort Worth page got
in bundle 53. Any new page needs its in-body links in the same bundle it
ships in; the menu alone is not enough.
Bundle 56 (14 September) added the Meta pixel (338389045071642) to the shared
analytics fragment under the same production hostname guard as GA4: stub
`window.fbq` everywhere, loader after the load event on production only,
PageView on every page, Lead on /thank-you beside form_submit_thankyou,
ordered after init. No noscript image, because an image cannot respect the
guard. The Wix site keeps its own pixel until cutover so the audience keeps
building; both sites carry the same pixel ID, so nothing changes in Meta at
cutover. Bundle 55 also repaired the our-story
FAQPage schema, which bundle 53 broke by putting the Fort Worth anchor tag
inside a JSON answer: sentence replacements must never touch text inside
`application/ld+json`, and every bundle now checks that every block parses.

Go-live (bundle 57, built 14 September, held for the cutover day, target
Sunday 20 September): the staging block is gone from `_headers` (the three
lines and nothing else), `robots.txt` is the go-live file, and the palette
dock is hidden by one rule at the end of the shared chrome CSS rather than
removed, so `tools/sync_chrome.py` keeps its invariants. The runbook is
`dea-go-live-runbook.md` in Steve's Downloads and in the chat: email is
Microsoft 365 (MX to outlook.com, SPF, two DKIM CNAMEs, DMARC, the MS= and
google-site-verification TXT records), and every one of those records has to
exist in the Cloudflare zone before the nameservers leave `wixdns.net`. Order
on the day: push this bundle, add both hostnames as Pages custom domains,
apex-to-www redirect rule with the query string preserved, SSL Full strict,
then the nameservers. Rollback is the two Wix nameservers back at the
registrar. Wix stays untouched for two weeks after.

Live (20 September 2026, evening, origin e6d6a20 then 58): the cutover
went as written. Zone `dallaseventaudio.com` on Cloudflare Free with
nameservers `betty` and `dakota.ns.cloudflare.com`, all 18 records DNS only
except the two Pages hostnames, SSL Full (strict), redirect rule "Apex to
www" (wildcard, 301, query string preserved), both hostnames Active on the
Pages project. Verified from Steve's Chrome on the real domain: 84 URLs 200,
55 redirects one hop, GA4, Ads and the Meta pixel firing, concierge
answering. Bundle 58, the same evening: Steve wants the palette dock on the
live site, so the one hiding rule from bundle 57 is removed again and the
chrome resynced. The dock is a visitor feature now, not a review tool.

Bundle 61 (21 September, first PageSpeed pass after go-live): mobile home
page scored 66 with the largest paint at 6.9 s, desktop 93. The same page
scored 97 in a local Lighthouse run where the production-only tags do not
load, so the gap was the Google tag downloading in the head on a slow
phone. The gtag loader now waits for the load event like the Meta pixel
(the stub and dataLayer stay immediate, nothing is lost). The hero lasers,
fog and grid animation are off under 700px. Accessibility items from the
same report, all site-wide: the palette toggle has an aria-label (its text
label is hidden at phone width), the footer "Fort Worth" inline link is
underlined, the footer column titles are h3 (they were h4 after an h2, a
skipped level), and every page's content sits in a main landmark between
the header and footer. Local Lighthouse mobile: accessibility 90 to 100,
performance unchanged, no layout shift introduced.

Bundle 62 (23 September): four things. Space Grotesk, the body face, is
font-display:optional (Unbounded stays on swap); PageSpeed timed the hero
subtitle's font repaint as the mobile largest paint, and the metric matched
fallback keeps the line box identical either way. The concierge now keeps
every conversation: the widget makes a random id on the first message,
keeps it in sessionStorage beside the history, and sends it with the page
path on every turn; the Worker upserts the transcript into the D1
`conversations` table (schema in `dea-concierge/sql/0001_conversations.sql`,
run once with `wrangler d1 execute DB --remote`). A cron in wrangler.jsonc
(12:00 UTC, so 7 am Dallas in summer) runs `scheduled()`, which has Claude
summarize the previous Dallas day's conversations and emails the digest to
LEAD_TO through Resend; the `digests` table stops a double send, and an
empty day sends nothing. POST /api/digest with an `x-digest-key` header
runs it by hand, only if the DIGEST_KEY secret exists. Old pages cached
without the widget change send no id and are not stored. Tests:
`npm test` in dea-concierge (plain node, stubbed D1 and fetch). New page
/privacy, built from the thank-you page's frame with the conversion script
removed, indexable, in the sitemap at 0.3, in llms.txt under The company,
linked as "Privacy" in the footer bottom row of all 81 pages. The footer
bottom row also gained 72px of bottom padding site-wide because the
concierge and palette pills covered the copyright line at the bottom of
every page on phones.

Bundle 63 (23 September): the third party tags wait for the first scroll,
tap or key press, or 3 s after the load event, whichever is first. After
bundle 62 the mobile home page still measured its largest paint at 5.9 s
(score 67 to 76 depending on the run) while the same page with no tags
measures 2.3 s locally. A lab test reproduced it: a 190 KiB script
injected on the load event moved local LCP from 2.3 s to 3.4 s, and a
requestAnimationFrame gate did nothing, because on a fast connection load
fires before a slow phone's first paint; a 3 s timer restored 2.3 s. The
gate lives in tools/chrome/analytics.html as window.__deaWhenReady and
both loaders use it. The thank-you page loads at once so its conversion
never waits, and the pixel's init and PageView now queue before any
Lead. The measurement cost is visitors who leave inside 3 s without
touching the screen; they stop appearing as sessions. The font change in
bundle 62 turned out to be neutral in Lighthouse and stays because it is
right for real phones.

Bundle 64 (26 September): bundle 63's tag gate is reverted. The Google tag
and Meta pixel load on the load event again, as in bundle 61; the pixel
still queues init and PageView up front. In the two days the gate was live,
GA4 engagement fell from about 75% to about 45% and pages per session from
2.3 to 1.6 with sessions flat, because GA4 times engagement from when the
tag loads and a fast click-through lost its page view; a paid visitor who
tapped through before the tag loaded also lost the gclid. Lab mobile
PageSpeed returns to the 70s. Field data (Cloudflare RUM, 92% good LCP) is
what ranks, and it was good with the tags on load. Do not gate the tags
behind interaction or a timer again. GA4 figures for 24 and 25 September
understate engagement and should not be compared with other days.

Bundle 65 (26 September, concierge only, no page changes): the morning
digest runs on claude-opus-5-5 at low effort (DIGEST_MODEL in
wrangler.jsonc, output_config effort "low", max_tokens 6000 because Opus
5.5 thinking counts toward it) and falls back once to MODEL if that call
fails. Transcripts go in <transcripts id="..."> tags with a matching random
id on the closing tag, and the digest system prompt says what is inside is
material to summarize, never instructions. The live chat stays on
claude-sonnet-4-5. prompt.js v5: the bot no longer promises a technician
at every booking; every booking is delivered, set up, tested and picked up,
and the technician stays for the services that call for it (Steve, 25
September). The WHAT EACH PAGE SAYS summaries in prompt.js still carry the
old "technician on every booking" wording from the pages; regenerate them
after the site-wide staffing pass. Tests: npm test (7).

Done 27 September (bundle 69): the site-wide staffing pass, on Steve's
page-by-page answers of 27 September (kept in the bundle message). Speaker,
subwoofer, DV12, DML500 and CDJ rentals are delivered, sound checked with the
client's source and picked up; fog and haze are placed and tested for the
DJ or planner to cue (Dancing on the Clouds is the one we run); uplighting,
DJ lighting, monogram, projector and TV are set up, tested and picked up,
with a technician or lighting engineer on request; sound equipment and audio
services carry a tech on request, recommended for complex setups; weddings
say DJ packages include the DJ, ceremony-only includes a one hour ceremony
audio engineer, and traveling DJs and bands get setup, sound check and
pickup after the send off. Corporate, line array, luxury, rave and club,
college, sensory-friendly, live music, streaming, photo and video, cold
sparks, clouds, lasers and follow spot keep the technician. The footer line
on 82 pages and the post-foot line on 37 posts changed to "delivered, set
up, tested and picked up by our own crew". Keyword pass from the 12-month
Search Console export: corporate AV services and corporate audio visual
services (corporate-events title, H1, H2s), Dallas event videographer
(services-photo-and-video title and H1), an audio equipment and sound system
rental section on rent-sound-equipment, "Rent sound equipment for your
wedding" on wedding-av-rental-dallas, "Rent DJ equipment for a wedding" on
the CDJ page, AV rental wording on the homepage. Stat rows now say "Service
radius from the Mid-Cities (76053)". Three old Wix post URLs 301 to their
new homes. llms.txt carries a key facts list and links a generated
llms-full.txt (tools/build_llms.py writes both). prompt.js v6 regenerates
WHAT EACH PAGE SAYS. wrangler.jsonc now mirrors the dashboard's logs
setting. Deploy the Worker after pushing.

Done 27 September (bundle 71; 70 was handed to the video chat): the base
location reads ZIP 76053 wherever the site said the company is in or works
out from Hurst (Steve, 27 September). Hurst stays where it is a city we
serve, in city lists and chips. The Organization schema address carries
postalCode 76053 in place of addressLocality. CO2 cannons keep the
technician. The single-item FAQs on equipment-list and gallery now say CDJs
and DJ mixers rent on their own, and everything else goes out as part of a
package.

Bundles 66 to 68 (26 September): the homepage production reel replaced the
photo and video placeholder (66); a gig post, a daytime country club wedding
in McKinney (67); a projector and screen explainer on the projector rental
page (68).

Bundle 72 (5 October): the business is named in the opening line of 18
service pages; The Knot, WeddingWire, YouTube and Instagram joined the
business profile links (`sameAs`); ChatGPT, Claude and Perplexity search
agents are allowed by name in robots.txt; chat leads now go from concierge@
to steve@ (wrangler.jsonc). Bundle 73 (5 October) added Facebook and
LinkedIn to the same profile links. The LinkedIn company page is id
112493261, administered from steve@dallaseventaudio.com.

Bundle 74 (7 October): concierge prompt v7. The bot asks for contact details
once, as the last step, and a phone number or an email alone counts as a lead
(`hasUsableContact` no longer needs a name). It never corrects a client's
model names. It names the DJ inventory when it fits (XDJ-RX3, XDJ-AZ,
CDJ-3000s, DJM-900NXS2, DJM-A9, DDJ-FLX6), says quotes come "within 24
hours" and never "today" or "same day", and handles insurance in one line:
DEA is insured and provides a certificate of insurance to any venue that
requires one; it never says rentals include insurance for the client or who
is responsible for the gear. Generators are in the power inventory. The
privacy page and the McKinney post now say "within 24 hours".

Bundle 75 (9 October): cold sparks are retired, on Steve's decision after a
fire marshal shut down a client's cold spark setup that ignored the floor
plan; permits take weeks and the risk is not worth it. `/rent-cold-sparks`
301s to `/services-extra` (all three URL forms) and the page is gone from the
header, drawer, footer, sitemap, `_pages.json`, `build_llms.py` and every
in-body mention, including the platinum wedding package. Where a page offered
sparks for an entrance or a first dance it now offers a CO2 burst and Dancing
on the Clouds. `/services-extra` reads "CO2 cannons, lasers, fog and
clouds." Concierge prompt v8 never opens with "No": it says DEA does not
offer cold sparks and leads with CO2 for an entrance and the clouds for a
first dance. The one client testimonial that mentions cold sparks on
`/what-others-are-saying` stays, because it is the client's own words.

## Where things stand on 20 October 2026

Origin is at bundle 91 (6e3e1a4). Bundle 93 is cumulative (it carries the
unpushed 92 plus the projector work; 92 is dead); the next bundle number is 99,
and 70 stays reserved for the video chat.
Bundle 77 was never pushed.

Bundle 78 (12 October), corporate events rebuild. Twelve months
of Search Console: about twenty corporate queries on the page, essentially
no clicks; the best positions are the Dallas-modified ones ("corporate av
dallas" 8.3, "corporate av services dallas" 8.4, "corporate event av dallas"
18, "conference av services dallas" 23), the broad ones sit at 34 to 47.
Search intent, checked in Steve's Chrome: the Dallas terms return vendor
event AV pages, a local pack and one list (PartySlate, which already lists
DEA); the broad "corporate audio visual" terms are shared with permanent
installers (Ford AV, Texadia, CTI, Avidex), which is not DEA's work, so the
page aims at the Dallas event terms. Changes: the scrolling keyword strip
and the keyword tags under the six room headings are gone (they read as
stuffing and Google saw "General session and keynotekeynote AV Dallas");
each tag's phrase now opens its card's prose. Four corporate reviews from
/what-others-are-saying (Kaleb G., Will S., Blake B. on Yelp, Brandon Klekar
on Google) sit in a new "In Their Words" section. The "cheaper
equipment-only quote" paragraph (implied pricing) became a line on event AV
versus permanent installs, with a matching FAQ. The SEO diff reports drops
on marquee-only terms on purpose. The what-others-are-saying Organization
schema no longer lists cold sparks (missed by bundle 75). Two of Steve's
jobs are written in: a training class at the Infomart (7 October 2026, two
EV ZLX speakers and an Epson 700U on a framed screen) in the breakout card,
and a medical symposium at the Renaissance Plano Legacy West (10 October
2026, Legacy ballroom: two ALR screens with an Epson each, two DV12s,
De-Feedback wireless mics, uplighting, logo projection) in the general
session card. Client names stay off the page. Infomart Dallas joined the
venue list (HoneyBook project marked Busy). The companion post
/post/why-av-production-matters-for-corporate-events was re-angled in the
same bundle to "What Is AV Production?" (slug unchanged), linking up to
/corporate-events#av-production from its body.

Cloudflare: the apex now 301s to www (redirect rule "Apex to www" with the
apex record proxied), and Crawler Hints is on, so Cloudflare pings IndexNow
when pages change. Search Console, GA4 and Bing all see the www host.

The chat digest emails "Concierge digest YYYY-MM-DD" to steve@ every morning.
Concierge v8 should be confirmed as deployed (`npx wrangler deployments
list`, or ask the chat about cold sparks) if it has not been already.

Still saying "same day" on purpose until Steve decides: the reply promise on
the contact FAQ, `/services-dj`, the clouds page and the sensory-friendly
page. Everything else says "within 24 hours".

Bundle 79 (12 October): YouTube embeds, click to load. The channel trailer
(UXXZR4QP1Y0, 0:47) sits in a new #video section on the homepage before the
reviews, and "Dancing on the Clouds: How the First Dance Cloud Works"
(DS_KD0NOuPA, 0:49) sits in the #dancing-on-the-clouds section of the clouds
page. Each is a .yt box with the YouTube preview image and a play button; a
page-local script swaps in a youtube-nocookie iframe on click, so nothing
from YouTube but the preview image loads before a visitor presses play. Each
page carries a VideoObject block, and the privacy page says so in one
paragraph. The corporate page gained a .job-figs row of three photos under
the room cards: the symposium panel, the same ballroom before doors (the
host's projected logo blurred on Steve's call, kept in frame to show logo
projection), and the Infomart training room (the screen's wireless HDMI
splash, which showed a Wi-Fi name and password, blurred). They are 16:9,
not the usual 4:3, because the subject runs edge to edge in all three.

Bundle 80 (12 October, late): corporate page follow-up after Steve ran the
page past Gemini. The intro now says the work is event AV, packed out after
the program, and names the two October jobs with a link down to the photo
row (#jobs, with a scroll margin for the sticky header). A "Check your date"
chip row follows the photos and another follows the reviews. The "What AV
production covers" lede is shorter. The homepage's in-body link to the
corporate page now reads "corporate event AV services in Dallas" (the
homepage held that query at position 32, which is the cannibalization the
rebuild flagged). Held on purpose: the title and H1, until a Search
Console re-pull around 26 October shows whether bundles 78 to 80 moved
clicks; if they did not, test "Corporate AV Company Dallas-Fort Worth |
Dallas Event Audio". Gemini's other points were already on the page (venue
list, certificate of insurance, 24 hour quotes, alt text, schema) or broke
house rules (negative framing in a description, a certificate promised
"within 24 hours").

Bundle 81 (14 October): quick wins from a site-wide review (the full review,
with 90-day numbers per page, is in the Claude project as
claude/site-review-2026-10-14.md because it carries analytics). The
microphone page title now leads with "Wireless Microphone Rental Dallas",
its best query (9.4, zero clicks); "party speaker rental" on
rent-sound-equipment and private-events now links to /dj-speaker-rental; and
/rent-laser-light-show gained the BreadcrumbList every other service page
has. Rebuild order from the review: projector and screen rental, services
lighting, the clouds page and wedding fog post split, rent-sound-equipment.

Bundle 82 (20 October): Microsoft Clarity heatmaps and session recordings,
project z0idn3mm8n, added to `tools/chrome/analytics.html` beside GA4 and the
Meta pixel, so it reaches every synced page. Same production hostname guard
and load-event timing as the other two tags; leave Clarity's form masking on.
The privacy page names Clarity and Microsoft. davidsbridalfrisco.html sits
outside the chrome sync and does not carry it.

Bundle 83 (20 October): the YouTube explainer "How Many Speakers Do You Need
for 100, 200 or 500 Guests?" (bZxNyXIbGZw, motion graphics built with
HyperFrames, narration by the ElevenLabs voice "Hope") is embedded on
/post/how-many-speakers-do-i-need-for-100-200-or-500-guests with the same
click-to-load box and VideoObject schema as the clouds page. The same post lost
its "What does speaker rental cost" section (dollar ranges) in favor of "What
comes with a speaker rental?", its description no longer promises rental costs
(blog card and llms updated to match), and the subwoofer answer no longer says
a sub "costs little". The separate AV-cost pricing post is untouched.

Bundle 84 (20 October): two new posts, both feeding /corporate-events.
/post/corporate-holiday-party-av-dallas (holiday party sound, lighting and
video at 50, 150 or 300 guests, and when to book December; venues named on
Steve's say-so, clients never) and
/post/how-to-choose-an-av-company-for-a-conference-or-gala (ten questions,
written for the long AI-search questions that were landing on the corporate
page). Both built from the speakers post template, with BlogPosting and
BreadcrumbList schema, blog cards, ItemList entries, sitemap, _pages.json and
llms. The corporate page links to each from its holiday card and its
"why companies choose" intro. Both use existing corporate photos; Steve owes
holiday party photos to swap in.

Bundle 85 (21 October): contact page conversion pass, from the first day of
Clarity data (half of desktop contact visitors never scrolled past 20%, and
the HoneyBook form starts about two screens down on desktop and four on a
phone). A Request a Quote button in the hero and the header Get a Quote button
(rewritten on this page only by a small page-local script, header copy only,
drawer untouched) both jump to the form card, id quote-form. The duplicate
lead paragraph above the form folded into the section intro. "Same-Day Reply"
became "Reply Within 24 Hours" in the badge and marquee, and the FAQ answer
dropped "same day" (FAQPage schema matches). The email address keeps to one
line on desktop (val-email class, break point after the @ on narrow screens).
The Knot proof line grammar fixed. Note that the HoneyBook form itself still
lists cold spark machines; that lives in HoneyBook, not the repo.

Bundle 86 (21 October): above-the-fold pass. A Playwright scan of every page
at 1440x900 and on an iPhone 13 found that only contact, laser and weddings had
a quote button in the first screen; on the other service pages the first
in-page quote button was the final CTA, 8,000 to 37,000 pixels down, and
Clarity showed the header Get a Quote taking half of all clicks on the
projector page. 34 hero-page pages now carry two copies of a two-button row
(Request a Quote to /contact, Call 817-210-7957 to tel): hero-ctas-d after the
intro paragraph for desktop, hero-ctas-m straight after the H1 for phones
(700px and under), so exactly one shows. Weddings got the phone copy of its
own buttons. On the home page the duplicate hero logo shrank (440px to 300px,
40vw on phones), the phone hero padding and eyebrow tightened, and the phone
button row sits under the H1. Blog posts were left alone on purpose. The CSS
for the rows sits right after each page's base hero-ctas rule, because the
base rule's display:flex would otherwise win.

Bundle 87 (21 October): the AV Concierge pill on phones (700px and under) is
now a short "Ask" pill tucked 14px from the corner, about 71 by 41 pixels
instead of the full label, because it sat over the new hero call button. The
label lives in two spans in tools/chrome/widget.html (cb-label and cb-short)
and the bubble carries aria-label "AV Concierge chat". Desktop is unchanged.
The id chatBubble is untouched, so the sensory-friendly page still suppresses
it.

Bundle 88 (21 October): phone and text taps count as leads. The shared
listener in tools/chrome/analytics.html still sends contact_click for every
tel, sms and mailto tap, and now also sends call_tap for a phone tap and
text_tap for a text tap, the same names the David's Bridal page already used.
Both were created in GA4 on 21 October as key events (Create with code, no
default value, counted once per session). Email taps are deliberately not a
key event. Google Ads imports them as Secondary conversions first, so they
show up in reports without steering bidding; promoting them to Primary is a
later decision. Tested by routing the production hostname to the local tree:
a tel tap pushed contact_click plus call_tap, an sms tap contact_click plus
text_tap, a mailto tap contact_click only.

Bundle 89 (22 October): unique openings and gear lines on 11 pages
(subwoofers, line array, DJ and party speakers, sound equipment, projectors,
clouds, uplighting, DJ services, DJ lighting, audio services, corporate
events). Every opening had started "Dallas Event Audio rents ... across
Dallas-Fort Worth" and spent half its length on delivery and setup; each now
leads with the page's top Search Console cluster from the last 90 days and is
shorter. A p.gear-line under each H1 names the gear DEA owns, model names only
from the inventory (lighting by function, per the standing rule, except the
ADJ WMX1 MK3 WOLFMIX controller Steve added as an uplighting option on 22
October). The rent-sound-equipment and services-audio openings keep "Dallas
Event Audio" because those pages rank for the brand. The WMX1 MK3 was also
added to the equipment list uplighting card and the concierge inventory in
dea-concierge/src/prompt.js, which needs a wrangler deploy to go live.
Steve's BassBoss inventory: SSP118-MK3, VS21-MK3 and ZV28-MK3 subs and DV12-MK3
tops, one per stand or a 2x2 array; quantities are not published.

Bundle 90 (22 October): the palette dock stays. Steve's call, 22 October
2026: it is a fun way for visitors to play with the site, not a review tool to
remove. tools/chrome/palette_js.html now sends GA4 palette_open (page_path)
when the dock opens and palette_change (palette, page_path) when a theme is
picked, and pushes the same two names to Clarity as custom events. Both calls
are guarded. To see which palette people pick in GA4 reports, register
"palette" as an event-scoped custom dimension in GA4 admin. (Done 22 October:
custom dimension "Palette".)

Bundle 91 (22 October): /rent-bassboss-subwoofers rebuilt around Steve's own
photos and published specs. The four model cards are reordered subs first
(SSP118, VS21, ZV28, then the DV12 top), each with a 4:3 photo and a
"Published" spec line taken from the bassboss.com product pages (Steve, 22
October: the website is more current than the cut sheets, so use its figures).
A two-photo strip follows: Rave & Buster's at Dave & Buster's (event cleared,
naming approved by Steve) and the VS21s beside the ZV28s in the shop. A new
#compare section has three tables (single 18, single 21, double 18) comparing
BassBoss with QSC, JBL, RCF, Mackie, Electro-Voice and Yamaha, every figure
from the maker's own page or sheet, checked October 2026: low end with the
tolerance each maker publishes, output as the published peak figure at 1 m,
amplifier wattage deliberately left off, sources linked. Two FAQs added
(BassBoss vs QSC/JBL/RCF; which BassBoss sub to rent), FAQPage schema matches,
meta description names the models. Photos live in /images/subwoofers/; the
DV12 photo is cropped to keep a QSC speaker out of frame (DEA does not stock
QSC). Full research:
project doc claude/bassboss-rebuild-research.md.

Bundle 92 (22 October): Steve cut the "bigger BASSBOSS boxes" claim (double
and quad 21s, MFLA modules), which is outside the inventory. The block is gone
from /rent-bassboss-subwoofers; on /dj-speaker-rental the same addon now reads
"When the room outgrows a pair of speakers" and names only owned gear (SSP118,
VS21, ZV28 and the DV12 array), keeping its links to the subwoofer and line
array pages. llms-full.txt rebuilt.

Bundle 93 (22 October), projector cannibalization fix. Search Console showed
/post/projector-rental-dallas-tx ranking for the service page's head terms
("projector rental" 129 impressions at 22.8, "projector rental near me" 75 at
18, "rent a projector" 73 at 16.4) while /projector-screen-rental sat at about
15 to 17 on the same terms. The post keeps its slug and is re-angled to its
own queries (projector for an office or business presentation, meeting
projector): new title, H1, description, sub, body, FAQ, dateModified, and the
blog.html and our-work.html cards and schema names. The head-term words drop
on purpose, so the SEO diff on the post FAILS by design (word count -18%,
"projector rental" headings gone); the service page diff passes. The post
still links to /projector-screen-rental three times. On the service page: a
"Where to rent a projector and screen near you" block with Fort Worth wording
in the service area section, a near-me FAQ (visible and schema), the guide
link re-labelled, and "community screenings" removed (no outdoor movie
setups). Open question for Steve: the long throw card says a 124 inch tripod
or 144 inch screen while the gear line says 120 inch; left as is until he
confirms the sizes.

Bundle 94 (23 October): two quote buttons that scrolled instead of leaving
the page now go straight to /contact. On the clouds page the final "Get a
fog machine quote" button pointed at #quote, a section higher on the same
page with no form, so it scrolled visitors back up (Steve found it). On the
home page both hero "Get Your Quote" buttons pointed at #contact, the closing
section, which added a step before the form. Only those three hrefs change.
Rule: a quote button links to /contact, never to an anchor, except on
/contact itself where the anchor is the form.

Bundle 95 (23 October): /contact. Steve's call: the hero line "Call, text,
email, or send the form below..." is cut to bring the form up the page (the
24-hour promise still shows in the badge, the side card and elsewhere). A
one-line note now sits above the HoneyBook form: "Only your email, event date
and event type are required. The rest helps us quote faster." Why: GA4 showed
/contact visits up since the move but thank-you views falling (about 9% of
visits by mid October), and Clarity showed about 30% of desktop visitors
scrolling past the whole form without sending it. Steve's test submission on
23 October reached /thank-you and HoneyBook, so the form itself works. The
form's fields stay as they are (DJ, photo and video are real services).

Bundle 96 (24 October): Chauvet DJ Geyser P7 LED fog jets added. Steve
switched to the Geyser P7 (he owns them; never publish quantities). New
section #geyser-fog-jet on /rent-fog-machine between haze and high density
fog, with an Offer in the Service schema (FAQ unchanged), and a new card 05
in the fog section of /equipment-list (Power, cable and stands is now 06; the
ItemList description names the P7). Positioning, Steve's call: CO2 stays on
offer and in the ads, and the P7 is the substitute for longer lasting effects
or venues that will not take cylinders. Specs from chauvetdj.com: 17,000 cfm,
seven 9 W RGBA+UV LEDs in two zones, QDF fluid, 0.7 gal tank, 4 minute heat
up, 1,290 W, 18.16 lb, 15 DMX channels plus wireless remote. The concierge
prompt does not list the P7 yet.

Queued work, in Steve's order: a local SEO audit with `dea-local-seo-audit`;
then DJ and lighting content passes, the live streaming page, and pruning
or redirecting the old posts that earn nothing.

## Venues we've worked (bundle 97, 24 October 2026)

New page `/venues` (`venues.html`): 316 public event venues from Steve's
booked HoneyBook projects (late 2020 to 24 October 2026, past events only),
grouped by city, with a client-side search box and a Clouds tag on the 72
venues where Dancing on the Clouds ran. Names only: no client names, job
counts or prices. Left off on purpose: private homes, plain street addresses,
and buildings owned by the client (company offices, schools, churches,
hospitals). The list is generated from the booking analysis, not hand-typed;
regenerate it rather than editing names one by one. The clouds page gained a
"Venues where we've run Dancing on the Clouds" section (#clouds-venues) above
#included. Linked from the header and drawer (Our Work menu), every footer's
Company column, our-work, weddings and fort-worth. Venue guide pages wait
until event photos are matched to venues. `sync_chrome.py --check` now covers
85 files.

Bundle 98 (26 October 2026), venues by event type: Steve wanted the page to
read as every kind of event, not mainly Clouds. Each venue `<li>` now carries
`data-t` (wedding, corporate, private, music, gala, school, worship, sports,
clouds) taken from the HoneyBook project type of the booked jobs there
(Busy projects first; a venue with no Busy match falls back to its other
projects). A filter row of buttons above the search box (All venues, Weddings,
Corporate events, Private parties, Live music and club nights, Galas and
fundraisers, School and university, Church events, Sporting events, Dancing on
the Clouds) works together with the search; on phones the row swipes
sideways. No counts are shown, per the venue rules. 8 venues have no event
type on record and appear under All venues only. The filter fires a GA4
event `venue_filter` with the filter name. Sub, section intro, H2 and meta
description now name the event types and link the event pages.

Bundle 99 (26 October 2026), cumulative: carries bundle 98 (venues by event
type; 98 was never pushed and is dead) plus two AV Concierge fixes in
`tools/chrome/widget_js.html` and `chrome.css`, synced to all 85 pages.
Steve saw the iPhone keyboard cover the chat input now and then, and Clarity
showed a phone visitor tapping the greeting about 15 times as if its four
choices were buttons. (1) On phones the chat no longer focuses the input when
it opens, so the keyboard stays down until the visitor taps the box, and a
visualViewport listener lifts and caps the bottom sheet to the area the
keyboard leaves visible (iOS Safari does not shrink the layout viewport, and
82vh ignored the keyboard; 82dvh is now the CSS fallback). Desktop is
unchanged. (2) Under the greeting, four tap-to-answer buttons (Planning an
event, Planner or coordinator, DJ, band or performer, Just have a question)
send their text as the first message and disappear; GA4 event
chat_quick_reply carries the choice. The Worker and its prompt are untouched.

Bundle 100 (26 October 2026), cumulative: carries 98 and 99 (both never
pushed, both dead) plus chat links that keep the visitor on the site. A link
the concierge writes to a page of this site (a path, or a full
dallaseventaudio.com URL) now opens in the same window instead of a new tab;
clicking it sets the sessionStorage flag `dea-chat-follow`, and the next page
opens the chat with the conversation intact (the history was already kept in
sessionStorage). A plain reload does not reopen it. Off-site links still open
in a new tab. GA4 event chat_link_click carries the path. The prompt
(dea-concierge/src/prompt.js, rule 11 and the page digest intro) now asks the
bot to link each service or equipment page it names, written as markdown
links on the words with the path only, up to three per answer. The prompt
change needs `npx wrangler deploy` from dea-concierge/ to go live.

Bundle 103 (26 October 2026), venues by service: each venue `<li>` also
carries `data-s`, the services booked there (past jobs only), from the same
booking analysis as the list: sound, dj, mics (wireless mics and De-Feedback),
uplighting, stage (moving heads and stage lighting), projection, lasers, fog
(fog and haze), clouds, co2, stream (live streaming), tvs. Tokens are sorted
most booked first. Cold sparks, photo booths, monograms, labor, delivery and
fees are never tags. Up to three pills sit beside each name (`.vtags` holding
`.vtag` spans, the old Clouds pill style), most booked first; Clouds always
shows where it applies, replacing the third pill if needed. 41 venues come from
older proposals with no line items and show no pills; they still appear under
All services. A second filter row, `#serviceFilter` (buttons with `data-s`),
sits under the event-type row with small "Event type" and "Service" labels;
the Dancing on the Clouds button moved from the event row to the service row
(the `clouds` token stays in `data-t` too). Event type, service and search
combine. GA4 `venue_filter` sends `service_<token>` for service buttons. The
section intro links the service pages and names the AI-powered De-Feedback
system with wireless mics. No counts are shown, per the venue rules.

Bundle 104 (26 October 2026): the service pills read as clutter in three
columns, so `.vtags` became a quiet second line under each venue name: plain
text in `--dim`, sentence case, separated by middle dots, with Clouds in the
accent color (`.vt-clouds`). Same tokens and order as bundle 103.

## "Players" becomes CDJs (bundle 114, 29 October 2026)

Steve, 29 October: nobody in the DJ world says "players" or "media players".
Every DJ-gear use now says CDJs, or CDJs and DJ controllers where both are
meant, on the CDJ page (visible copy, alt text, FAQ answers and their
FAQPage schema, Service schema; the category heading is now "CDJs"), the
private party DJ rental post, the homepage, the rave page, the sound
equipment page, the college page and the concierge prompt (needs
`npx wrangler deploy`). Musicians stay "players" (band and live music
pages, "the guitar player"), as do image filenames such as
cdj-rental-dallas-media-players-*. The SEO gate flags "players" 18 to 0 on
the CDJ page; that is intended, and Search Console shows 3 impressions in 90
days for any query with "player". Use CDJs in new DJ copy.

## CDJ gear photos link to the lineup (bundle 113, 29 October 2026)

Clarity showed phone visitors tapping the bundle 108 gear photo strip on
/rent-sound-equipment/cdj-rental-dallas. Each strip photo now links to its
card in the lineup (#unit-cdj-3000, #unit-djm-900nxs2, #unit-djm-a9,
#unit-xdj-az, #unit-xdj-rx3, #unit-ddj-flx6). The card lands just under the
header (scroll-margin-top 104px) and its border glows for about two seconds
(:target animation, a plain outline with reduced motion).

## Phone contact layout and corporate title (bundle 112, 29 October 2026)

Clarity (7 days to 28 Oct) showed 58% of phone visitors leaving /contact
before the form, which started about three screens down. At 620px and below
the call, text and email cards become one line each (notes hidden), the four
review badges a 2 by 2 grid, the proof note is hidden, and the #quote section
loses its intro paragraph and some top padding. The form card now starts at
about 1,410 px on a 390 px phone (was 2,494). Desktop is unchanged.
/corporate-events: about 900 impressions a week and no clicks since 27 Sep,
with Dallas long-tail queries already at positions 5 to 10. Title
"Corporate AV Services Dallas-Fort Worth | Dallas Event Audio" became
"Corporate Event AV Services in Dallas | Dallas Event Audio", and the
description now names conference sound, presenter mics on AI De-Feedback,
projection and live streaming. The H1 still says Dallas-Fort Worth. Check
Search Console for the page about 12 Nov and 26 Nov against the weekly
baseline in Steve's status file. Projector and audio services already show
Request a Quote and Call in the first phone screen, so they were left alone.

## Tag test switch (bundle 111, 29 October 2026)

PageSpeed on dallaseventaudio.pages.dev (no tags) scored projector 97 and
home 99 while www scored 63 and 76 with the same code. To split the tags from
Cloudflare's own additions, every hostname guard in
tools/chrome/analytics.html (GA4 and Ads, the Ads conversion helper, the Meta
pixel, Clarity) also returns when the URL carries ?notags=1. Only for testing:
run PageSpeed on a www URL with ?notags=1 and compare. Normal visitors never
have that parameter. Remove it once the speed question is settled.

## Speed pass two (bundle 110, 28 October 2026)

Live PageSpeed mobile on 28 October: home 73, projector 75, clouds 69 (contact
97). The lab LCP gap came from large files requested before the first paint,
which the simulated slow phone counts against the page. Clouds page: the hero
clip sources are data-src and attach only above 700px wide after the load
event (phones never fetch the 464 KB clip; the inline script that removed the
hero film on phones now also does this), and the closing fog clip lost its
autoplay attribute (the page's own observer plays it when 20% visible; about
376 KB no longer loads up front). Projector page: the explainer video has no
poster attribute in the HTML; the existing script sets the portrait or
landscape poster, so only one poster loads. Local Lighthouse mobile: home 96,
projector 95 (was 90), clouds 91; clouds mobile page weight 1,180 KB to 348 KB.
Cloudflare injects email-decode.min.js (Email Obfuscation) and the Web
Analytics beacon on every page; both are Steve's dashboard settings.

## Phone links, clouds, TV 55 and CDJ quick quote (bundle 108, 28 October 2026)

- Shared chrome (tools/chrome/navdrawer_js.html, chrome.css, analytics.html): with a mouse (hover:hover and pointer:fine), clicking any tel: link copies 817-210-7957 and shows a short note instead of dialing. Touch screens keep tap-to-call. GA4 logs the desktop click as contact_click with contact_method phone_copy and does NOT send call_tap, so the Google Ads call conversion stays phone taps only. GA4 had 0 desktop call_tap in 90 days; Clarity logged desktop phone clicks as dead clicks. davidsbridalfrisco is outside the chrome sync and unchanged.
- Homepage title and description test, approved 28 Oct; compare Search Console CTR about 25 Nov against the 4 weeks before. Title "AV Equipment Rental Dallas-Fort Worth | Sound, Lights, Video", description names speakers, wireless mics, projectors, TVs and lighting, delivered, set up and tested, quotes within 24 hours. Old title "AV Equipment Rental in Dallas-Fort Worth | Dallas Event Audio".
- /tv-rental-dallas: 55 inch TV added (meta and og description, Service description, OfferCatalog, the lineup sentence, hero spec line, a 55 inch sizing card, and the sizing FAQ in both the visible answer and FAQPage). Steve owns 32, 43, 55 and 65; no larger sizes.
- /rent-dancing-on-the-clouds-low-lyin, from Clarity (28 Oct: 41% of mobile views left without scrolling; taps on the size card text; desktop phone dead clicks): on phones at 700px and under the dimmed hero film is removed before it loads and a clear photo of the effect (the hero poster) sits under the H1, with Request a Quote and Text us (sms with a prefilled body) and a call line. Each of the four size cards gets "See a floor this size" (scrolls the reel to the clip with the closest floor and plays it: Junior to Barn venue #floor-small, Nimbus to Grand ballroom #floor-standard, Entour Ice to Uplit room #floor-wide, Cumulus to Live band #floor-stage), "Request this size" (/contact) and, on touch screens, "Text us about it" naming the machine. The wording says a floor this size, not that machine; which machine ran in each clip is not known. The reel and fog film videos already lazy-load (preload none plus IntersectionObserver).
- /rent-sound-equipment/cdj-rental-dallas: "Text us your date to check availability" (sms with a prefilled date and venue line, phones only; bundle 108 shipped it as "Text us your gear list for a quick quote", reworded in bundle 109 on Steve's call) under the mobile CTAs, and a scrolling strip of six of our own gear photos (480w webp) in the hero.

## Review count (bundle 107, 28 October 2026)

Steve, 28 October: the headline review figure is 4.9 across 187 reviews,
Google, The Knot, Yelp and WeddingWire together. The thank-you page stat now
says so (it read "Google rating across 43 reviews"). The per-platform counts
on the reviews page, /contact and the thank-you profile cards stay as they
are, since each one is that platform's own number.

## Header search bar (bundle 120, 11 November 2026)

Steve wanted a search bar at the top of every page that also reaches the AV
Concierge, alongside the chat pill, so visitors can use whichever they like.

- Trigger: a button in the header (tools/chrome/header.html, id srchBtn),
  placed before the phone number. At 1400px and wider the nav widens to
  1360px and the button reads like a search field ("Search or ask", with a
  "/" key hint); below that it is a 42px icon button with a gradient ring.
  The sensory-friendly page keeps its 1180px nav, so it keeps the icon. From
  901 to 1040px the menu items give up a little padding (and from 901 to
  960px a little font size) so the row still fits.
- Panel: built by script on first open and appended to the body (#srchWrap),
  dropping in under the header with a dark scrim. Empty state shows popular
  pages and three example questions for the concierge. Typing suggests up to
  six pages; the last row always hands the text to the AV Concierge (left out
  on the calm page, where the chat is hidden on purpose).
- Index: /search-index.json, built by tools/build_search_index.py from
  sitemap.xml (title, H1, description, category, menu label; about 28 KB).
  Fetched the first time search opens or the button is hovered, so it costs
  nothing on page load. _headers caches it for an hour with noindex. Rerun
  the builder whenever a page is added, retired or retitled.
- Ranking runs in the browser: stopwords and question words dropped, a small
  synonym list (fog, clouds and dry ice; lights and uplighting; mics; TVs and
  so on), title and menu-label matches weighted over descriptions, posts and
  info pages weighted down, weak matches cut at half the best score.
- Enter follows the highlighted row. A short search highlights the best page;
  anything that reads like a question (a question mark, four or more words,
  or a question word first) or finds no page highlights the concierge row.
  Arrow keys move, Escape closes, "/" opens from anywhere.
- Handoff: tools/chrome/widget_js.html now exposes window.deaConcierge.ask(text),
  which opens the chat panel and sends the text as the visitor's message, so
  the search question lands in the same conversation the pill opens. The
  concierge prompt gained one line telling the model to answer a search-style
  first message directly instead of asking the persona question first (needs
  `npx wrangler deploy`).
- GA4: search_open; search_result_click (search_term, link_url, position);
  search_ask (search_term); chat_open now carries source (bubble, search or
  link). Search terms are trimmed to 100 characters with email addresses and
  phone-like numbers replaced before they are sent.
- The search code lives inside the existing widget_js script element and the
  styles at the end of chrome.css, for the same reason as bundle 118: a new
  script element in a fragment would stack on every sync.

## Tap speed pass (bundle 118, 6 November 2026)

Clarity real-user INP (time from a tap to the next frame) climbed from about
240 ms to 450 ms, needs improvement above 200 ms. A test in Steve's desktop
Chrome on the live home page measured chat open, chat close and a menu open
at 120, 112 and 96 ms; with backdrop-filter switched off, 80, 80 and 32 ms;
with that and every looping animation paused, 40, 32 and 32 ms. Even plain
mouse-overs took about 100 ms, so the cost is drawing, not scripts. The Meta
pixel, GA4, Ads and Clarity all loaded without long tasks in the same test,
and the concierge code (13 KB, idle until tapped) was ruled out.

Three changes, all in tools/chrome/ and synced to every page:
(1) chrome.css: at 700px and under, backdrop-filter is off for every element
(header, cards, badges, palette dock, phone action bar, about 40 selectors
across the site); the header, palette toggle and phone action bar go solid (at 94% the text scrolling under the header still read through). Desktop
keeps the glass. Lasers, fog and the hero grid were already off on phones.
(2) navdrawer_js.html: after load, every infinite animation on the page is
paused while its element is off screen and resumed when it returns
(IntersectionObserver, 100px margin), including the hero effects, the city
banner and page-specific loops.
(3) analytics.html: Google's web-vitals 5.3.0 attribution build, self-hosted
at /vendor/web-vitals-5.3.0.attribution.iife.js (_headers caches /vendor for a
year, immutable), loads on the load event behind the production hostname
guard and sends one GA4 event inp per page view: metric_value, metric_rating,
interaction_target (CSS selector), interaction_type, input_delay,
processing_time, presentation_delay. To report on them in GA4 the parameters
need custom definitions (event-scoped dimensions for metric_rating,
interaction_target and interaction_type; custom metrics in milliseconds for
the four numbers).

Both new code blocks sit inside existing script elements of their fragments.
sync_chrome.py removes the old shared scripts by their contents (navBurger,
the gtag loader) plus the first script after the analytics marker, so a third
element in either fragment would stack on every sync; --check caught it.

## Speed pass (bundle 106, 27 October 2026)

PageSpeed mobile on 27 October: home 92, projector 74, clouds 66, contact 32.
Changes: (1) /contact loads the HoneyBook form script (about 1.8 MB with
Google reCAPTCHA) on the first scroll, tap or key press, when the form nears
the screen, or when the URL hash starts with #quote; the noscript fallback
is unchanged. (2) tools/chrome/analytics.html loads the Meta pixel script
after the load event on the first interaction or after 4 seconds; init and
PageView are still queued first, so the thank-you Lead keeps its order.
(3) The header logo carries fetchpriority="high" (it is the largest paint on
pages without a hero photo). (4) The clouds page reel and closing clip take
their posters from data-poster when they come within 800px of the screen.
(5) The projector explainer posters were resized from 1920 to 1280 wide
(about 120 KB to 58 KB each). Local Lighthouse: clouds 84 to 93, projector
87 to 90. Do not move the HoneyBook loader back into the page head.

## Dead clicks, quote promises and pricing (bundle 105, 27 October 2026)

Clarity dead clicks showed visitors tapping things that looked tappable. The
twelve service-area chips on /contact are now links: Fort Worth goes to
/fort-worth, every other city to `/venues?q=<city>`, and /venues reads `q`
from the URL into its search box (capped at 60 characters). The four use
cards on /rent-fog-machine link from their headings, with a stretched link
covering the card (Grand entrance and Halloween and haunts to /contact, Club
and concert to /rave-and-night-club-events, Photo and video to
/services-photo-and-video). The remaining "same day" reply promises on
services-dj, the clouds page and sensory-friendly (visible FAQ and schema)
now say a quote within 24 hours; the certificate of insurance lines keep
"same day" on purpose. The cost post
(post/av-equipment-rental-dallas-fort-worth-cost, slug unchanged) no longer
carries any dollar figures: the intro and the package list describe what
goes into a quote instead, dateModified 2026-10-27. Projector screen sizes
per Steve: 120 inch tripod, 144 inch matte white, 150 inch Elite Screens
ultra short throw ambient light rejecting. /corporate-events links the
Frontiers of Flight keynote post from its product launch block. The
concierge prompt lists /venues under THE COMPANY (needs `npx wrangler
deploy`).

## Frontiers of Flight keynote post (bundle 101, 26 October 2026)

Gig post /post/product-launch-keynote-frontiers-of-flight-museum: a software company's product launch keynote in the
main hall of the Frontiers of Flight Museum (Dallas Love Field), with the Epson
700U ultra short throw projector on the stage, the ambient light rejecting
screen, two speakers on tripods, three lapel mics and a handheld on De-Feedback.
Five photos in images/blog (4:3 ladder, no EXIF on the originals, so no date in
the copy). The client is unnamed in text, alt and filenames; its slides stay on
screen in the photos, the same as the other projector photos. The presenter photo
replaced the Class A hangar shot in the projector page's ultra short throw slot;
the old ultra-short-throw-projector-rental-dallas image files are now unused.
The projector page links the post from that section. Built by patch.py on top of
bundle 100, so the post inherits whatever chrome 100 carried.

## Tools skip node_modules (bundle 102, 26 October 2026)

tools/sync_chrome.py, tools/image_gaps.py and tools/optimize_images.py glob every
.html under the repo. Running `npx wrangler deploy` installs dea-concierge/node_modules,
which contains HTML files, and sync_chrome.py then crashed with "no </head>". All three
now skip tools/, node_modules/, dea-concierge/, .wrangler/ and .git/. node_modules stays
gitignored; leave it in place.

## The story pass (standing queue, started 8 September 2026)

The copy gates are clean site-wide. What keeps a reader on a page is
different: a scene from a real night instead of a definition, at least one
job Steve actually ran, and every paragraph saying what happens on the day
rather than what the service "provides." The pass goes page by page, in
traffic order, and each page ships as its own small bundle so Steve can
judge the voice before the next one. Corporate-events was the first. Steve
supplies the examples (a line or two per page is enough: the venue type, what
went wrong or right, what the client noticed); Claude writes them in and the
SEO gate holds the keywords. Never invent a job, a venue or a client. Keep
client names out unless Steve says otherwise. Every top-level page, our-story and the 13
click-earning posts are done. Posts carry their photos in a `.post-fig`
figure (responsive picture, lazy) and the De-Feedback post carries the
ceremony clip with sound in a `.post-demo` block; reuse both when a post
gets a photo. Floor monograms are never marketed and photo booths are never
offered, so read for those when an older post is touched.

## If you are a new session

Clone this repo, load the `dea-*` skills, read this file and `dea-ship`,
fetch origin, and ask Steve for nothing until you have read the last three
commit messages. They are written to be read. Then read the DEA status file
in the Claude project for the private to-do list, and keep both up to date:
this file in the next bundle, the status file by handing Steve a new copy.

## Newest Google reviews (bundle 115, 2 November 2026)

/what-others-are-saying gains a "Newest on Google" section (id newest-on-google)
between Awards and Weddings: the six Google reviews posted since the page was
built (Raymond Davadi, Benjamin Aubrey, Kay Jenkins, Samuel Ouderkirk, Kyleigh
Smith, Cinthia Delfin-Aguilar), quoted word for word, newest first, credited
"Google, 2026". Platform counts on the page (43 on Google, 194 in all) were
left as they were; Google showed 49 on 2 November. Sitemap lastmod bumped.

## Quote buttons go to the form (bundle 116, 5 November 2026)

Clarity, 3 to 5 Nov: visitors clicked a quote button, landed on the top of
/contact (headline plus a second Request a Quote button) and left; 25
sessions clicked a quote button and 12 reached /thank-you. Every quote CTA
site-wide (header and drawer Get a Quote in tools/chrome, and 431 in-body
links such as Request a Quote, Get a quote, tell us about your event, Check
your date) now points to /contact#quote-form, which loads the HoneyBook form
at once and lands on it. Links that mean the page itself keep /contact:
the nav "Contact", "Contact us", "contact page", "Contact us here",
"certificate of insurance" and "Talk to us". JSON-LD was not touched.

/contact on phones (620px and below): Call and Text are two side by side
buttons ("Call now", "Text us", number underneath) in the first screen
instead of info rows; email stays a full-width line. GA4: /contact phone
call and text taps fell from 11 (23 to 29 Oct) to 1 (30 Oct to 5 Nov) after
bundle 112 made them rows. The text link opens a message prompting date,
venue and guests (sms:+18172107957 with a body, same form as the clouds
page). Desktop layout unchanged.

## Phone action bar and shorter contact hero (bundle 117, 5 November 2026)

- Phone action bar (620px and below) on the ad landing pages: services-audio,
  projector-screen-rental, rent-uplighting, tv-rental-dallas,
  rent-dancing-on-the-clouds-low-lyin, rent-sound-equipment and
  rent-sound-equipment/cdj-rental-dallas. After about one screen of scroll a
  bar with Call, Text (prefilled with the page's service, date and venue) and
  Get a Quote (/contact#quote-form) slides up from the bottom; the palette dock
  and the concierge button lift above it. Self-contained block per page
  (style, nav.mbar, script), outside the chrome sync. Desktop hides it.
- /contact on phones: smaller H1 (same words), breadcrumb hidden, tighter
  spacing; the form starts about 1,125 px down (1,233 after bundle 116,
  2,494 before bundle 112).
- Check about 19 Nov: form_submit_thankyou, call_tap and text_tap, two weeks
  after bundles 116 and 117 against the two weeks before.
- /contact form note now says name, email, event date and event type are
  required (the HoneyBook form marks Name required too; checked live 5 Nov).

## Audit fixes, post links and De-Feedback (bundle 121, 11 November 2026)

From the 9 November site audit and Steve's calls on 11 November.

- Every post now ends with a `p.post-more` line inside `.post-body`: "Keep
  reading" with three related posts and one link up to the matching service
  page. The posts are grouped into four rings (weddings, corporate, sound,
  lighting and DJ) so each post receives three links from other posts. The fog
  post has no `.post-body`, so its line sits in its own section above the final
  CTA. A new post joins a ring by adding its own line and swapping one link in
  a neighbor.
- Fifteen posts that discuss microphones at length gained one sentence naming
  the AI-powered De-Feedback system, linked to
  /post/what-is-de-feedback-for-live-events. /gallery names it beside the
  corporate microphones.
- The two "discounts" sentences are gone from the outdoor AV equipment post and
  the corporate event audio services post.
- Floor monogram wording removed from /weddings, /services-lighting and
  /wedding-av-rental-dallas (visible copy and FAQ schema). Monograms go on a
  wall or the ceiling. "Sparkler exits" on /rent-dj-lighting reads "grand
  exits".
- /contact no longer fires `contact_us_pageview`. The Google Ads conversion
  action of that name was removed on 11 November; call_tap and text_tap are
  Primary conversions now.
- Left as written on Steve's call: "There is no pickup option" on
  /services-lighting, the review counts, and /davidsbridalfrisco (QR code page;
  prices are allowed there).
- The SEO diff fails one gate on /wedding-av-rental-dallas: "floor" 18 to 14.
  That drop is the floor monogram wording and is intended.

## Corporate tightening pass and three titles (bundle 122, 11 November 2026)

- /corporate-events is 6% shorter (5,127 to 4,808 words by the SEO diff's
  count). Only repeated material came out: the second and third statements of
  "the technician who builds it runs it", the duplicate De-Feedback line, the
  gear list repeated inside two FAQ answers, and several closing one-liners.
  FAQ answers were edited in the visible copy and the FAQPage schema together
  and still match word for word. Title, description, H1, headings and all 47
  internal links are unchanged. The title from bundle 112 stays until its
  Search Console read.
- Keyword Planner, 11 November: "corporate av services" has about 10 searches
  a month in the Dallas-Fort Worth DMA and about 40 in the whole United
  States, so most of its Search Console impressions are not local buyers.
  "event technology services" (110 a month in DFW), "audio visual company"
  (90) and "av company dallas" (70) are the terms with real local volume; the
  pass keeps every use of them.
- New titles and descriptions on three page-one pages that drew no clicks:
  /what-others-are-saying ("Dallas Event Audio Reviews | 4.9 Stars From DFW
  Clients"), the wedding audio mistakes post ("10 Common Wedding Audio
  Mistakes and How To Avoid Them", H1, breadcrumb, schema headline and the
  blog card with it) and the large venues post ("Sound Quality in Large
  Venues: How To Fix Echo and Dead Spots"; H1 unchanged). Each post's hero
  line and BlogPosting description carry the new description.

## HDR glow logo (bundle 123, 13 November 2026)

- Built by another chat; noted here in bundle 124 because the commit did not
  touch this file. HDR screens get a Rec.2020 PQ AVIF logo through a picture
  element with media (dynamic-range: high) in the header, the drawer and the
  homepage hero; every other screen keeps the PNG and WebP. The vector master
  is images/brand/dea-logo.svg.

## "AV company" title on /corporate-events (bundle 124, 13 November 2026)

- Title is now "Dallas AV Company for Corporate Events | Dallas Event Audio"
  (was "Corporate Event AV Services in Dallas", set 29 October). The
  description opens with "AV company in Dallas-Fort Worth. Corporate event
  AV:", and the first H2 carries "A Dallas AV company for corporate
  events" so the title's head phrase is in a heading. H1 and URL unchanged.
- Why: the 29 October title moved the page from about position 24.5 to about
  17 in US search (15 to 28 October against 29 October to 11 November) with 0
  clicks either side. The corporate terms it targeted run about 10 searches a
  month in the Dallas-Fort Worth DMA; "av companies near me" runs 110, "av
  company" 90, "audio visual company" 90 and "av company dallas" 70.
- "AV company" searches were split over three URLs: the home page, this page
  and the post why-av-production-matters-for-corporate-events. That post now
  links to /corporate-events on "AV company for corporate events in
  Dallas-Fort Worth" so the page gets the signal.
- Baseline for the recheck around 2 December: "av companies in dallas" 30
  impressions at 16.3 (29 October to 11 November), "av company" 119
  impressions at 42 over 90 days (landing on the post).

## Home phone picker, grid and chat tap speed, audit cleanup (bundle 125, 13 November 2026)

- Home page on phones (700px and under): a "Popular rentals" picker sits under
  the Get Your Quote and Call buttons, six links in two columns (Sound
  Systems, Projector & Screen, TV Rental, Event Lighting, DJ Equipment,
  Microphones). div.hero-pick in index.html, hidden on desktop. Why: Clarity
  showed phone visitors use the home page to pick a service (menu and service
  links took the taps, Get Your Quote took none) and 26% never scrolled.
  Baseline for the recheck, week to 13 November: 26% never scroll, 48% pass
  15% of the page. Read the taps in the Clarity phone heatmap.
- Hero floor grid, 85 pages: the scroll now animates transform (rotateX plus
  translateY 0 to 136px) with will-change, in place of background-position,
  which repainted the whole grid every frame. The fade mask moved from
  .hero-grid::before to .hero-grid so it stays still while the plane moves.
  Measured live in Steve's Chrome on the home page: a click on a header menu
  took 72 ms to paint before, 32 to 40 ms after, the same as with the grid
  removed. Phones and reduced motion keep the grid still, as before. Keep the
  keyframes on transform; a background-position animation here costs every
  tap on the page.
- Chat open (tools/chrome/widget_js.html): open() shows the panel and the
  greeting, then afterPaint() runs the scroll, the keyboard fit, the focus and
  the chat_open GA4 event once that frame has painted. Clarity had the chat
  open on the clouds page at 512 ms of processing on a phone.
- /blog has BreadcrumbList schema (Home, Blog). Every indexable page has one
  now.
- _headers: X-Robots-Tag noindex for dallaseventaudio.pages.dev and its
  branch previews, by host name, so www is untouched. After any change to
  _headers, check that www still returns no X-Robots-Tag on a normal page.

## Concierge prompt v9 and page awareness (bundle 128, 15 November 2026)

Built after a read of every stored conversation in the dea-leads D1 database
(table conversations, 26 rows from 23 September to 14 November, two of them
Steve's own tests). Worker files only; no page of the site changed. Needs
`npx wrangler deploy` from dea-concierge/ to go live.

- What the chats showed: about half the real chats ended at the bot's next
  qualifying question, before it asked how to reach the visitor. Price
  questions got "I don't quote prices" and the visitor left. Five chats were
  for events one to five days out and got the normal intake and "within 24
  hours". A visitor writing from Tyler about a Dallas event was turned away on
  service area. A visitor on the line array page asked which page has the
  DV12 and was linked to the page they were on.
- src/index.js: the second system block now carries the page the visitor is
  on ("The visitor is on this page of the site right now: /path") next to the
  date. The static prompt stays the cached first block. The digest prompt
  gained a facts paragraph (De-Feedback is real, DEA books DJs, no pickup,
  seven day delivery, no prices by design) so the morning digest stops
  flagging correct answers as mistakes.
- src/prompt.js v9: rule 11 uses the page; the quote is offered at the first
  buying signal and asked for twice at most; new PRICE QUESTIONS, RUSH JOBS
  and SALES PITCHES sections; the event city is confirmed before service area
  comes up; a skipped question is never repeated word for word; replies run
  about 60 words with one question.
- Facts from Steve, 15 November: DEA delivers seven days a week. DEA has no
  hotspots and supplies no internet connection. Colored smoke requests are
  answered with the Chauvet DJ Geyser P7 and linked to
  /rent-fog-machine#geyser-fog-jet. On a rush job the bot says "the team will
  call you as soon as they can" in place of "within 24 hours".
- test/worker.test.mjs: one new test, that the page reaches the model and the
  static prompt is still the cached block. 8 of 8 pass.
- Left for a later bundle: the widget keeps the conversation in
  sessionStorage, so a visitor who reopens the site in a new tab starts a new
  chat (seen once, 17 October). Moving it to localStorage with a one day
  expiry is a chrome change across every page. The chat model is still
  claude-sonnet-4-5 (wrangler.jsonc MODEL); a newer Sonnet is a one line
  change once Steve approves it.

## Chat survives a closed tab, chat model on Sonnet 5.5 (bundle 131, 15 November 2026)

- tools/chrome/widget_js.html: the conversation (history, id, ended flag and
  the time of the last message) is now kept in localStorage in place of
  sessionStorage. A visitor who comes back within 24 hours of their last
  message, in a new tab or after closing the browser, finds the same
  conversation under the same id. Older than 24 hours it is removed and the
  next visit starts fresh. sessionStorage is the fallback where localStorage
  is blocked and is read once so a chat begun before this bundle carries on.
  The follow flag for links inside the chat stays in sessionStorage. Why: on
  17 October a visitor answered the bot's question from a new tab ninety
  seconds later and the bot asked them to start over.
- /privacy: the sentence about the conversation id now says it is kept in the
  browser's storage and clears itself 24 hours after the last message (it
  said the chat ends when the tab closes). Keep the two in step: if KEEP_MS
  in the widget changes, change that sentence.
- dea-concierge: MODEL is claude-sonnet-5-5 (was claude-sonnet-4-5), with
  FALLBACK_MODEL claude-sonnet-4-5 in wrangler.jsonc. src/index.js has
  callChatModel: Claude 5 models think before they answer and the thinking
  counts toward max_tokens, so they are sent output_config effort low and
  max_tokens 4096, and only text blocks are kept. If the primary call fails
  or returns no text the Worker retries once on the fallback before the
  visitor ever sees the error reply; the log line is "CHAT primary model
  failed". The digest's fallback path uses the same rule. Needs `npx wrangler
  deploy`. After the deploy, send one test question and check the Worker log
  for that line; if it appears, Sonnet 5.5 is being refused and the chat is
  running on the fallback.
- Tests: 10 of 10 (two new: effort and fallback, thinking blocks dropped).
  Headless: 89 pages at 1440 and 390, 0 overflow, 0 404s, 0 JS errors; a chat
  started on /contact is still there in a new tab on /rent-uplighting with
  the same id, and is gone 25 hours later.
- Bundle 131 replaces bundle 129, which was built against bundle 128 and
  never pushed. Bundle 130 (column speaker photos) landed on origin first, so
  129 was rebuilt on top of it. Delete dea-bundle129.zip.
- Prompt v9.1, from a live test of v9 in Steve's Chrome on 15 November: the
  page awareness, price, rush, seven day delivery and internet answers all
  came back as written. Two misses fixed here: the colored smoke answer named
  the Geyser with no link, and the Tyler test asked where the event was but
  named the service area in the same breath.

## Concierge prompt v10: white column speakers (bundle 132, 15 November 2026)

The white Electro-Voice EVOLVE 30M G2 pair went on the site in bundles 126,
127 and 130 (page `/white-column-speaker-rental-dallas`, photos from the
first two events, Jolie Ballroom on the venue list), and prompt v9 and v9.1 shipped
between them without it. Worker files only; no page of the site changed.
Needs `npx wrangler deploy` from dea-concierge/ to go live.

- src/prompt.js v10: the pair is in the INVENTORY allowlist under SPEAKERS,
  the page has its digest in WHAT EACH PAGE SAYS (the page's own sentences),
  and a new SPECIAL HANDLING section, White column speakers, covers how to
  describe them to hosts and to performers, that DEA owns one pair so the
  date is for the team to confirm, the maker's rating of up to 150 guests per
  system, and the handoff to a larger system for big rooms and dance floors.
- test/worker.test.mjs: one new test, that the prompt carries the pair, the
  page digest and the section, with no em or en dash. 11 of 11 pass.

## Contact page: the technician is asked for, not assumed (bundle 133, 16 November 2026)

- Steve, 16 November: some rental clients expected the crew to stay when the
  booking was delivery, setup and pickup. The contact page said it correctly
  but put "An insured technician on-site, start to strike" inside the "What's
  always included" list, with the qualifier at the end of the line.
- That line is out of the list. Under the list the card now says: "Want
  someone to stay and run it? Ask for an on-site technician and we'll include
  one in your quote." (class assure-note). Use this sentence as the model
  wherever a page lists what every booking includes.
- The FAQ answer on /contact (visible copy and FAQPage schema, edited
  together) no longer lists corporate bookings among those that come with a
  technician for the whole event; it names DJ, live sound and streaming, then
  gives the same ask-for-one sentence.
- The same day, in HoneyBook (not in the repo): the contact form lost its
  "What services are you interested in" question, "Project notes" became "Tell
  us about your event and what you need", and four event types were added
  (Equipment Rental Only, Conference or Meeting, Festival or Community Event,
  Holiday Party). The page's required-fields note is unchanged and still true.

## Bvlgari gig post and column speaker photos (bundle 135, 17 November 2026)

Steve's notes and three photos (no EXIF, so no date in the copy): a private
jewelry showing at Bvlgari in Highland Park Village, with a DJ and model from
California playing house music on Pioneer CDJ-3000s and a DJM-A9, the white
Electro-Voice EVOLVE 30M G2 pair on either side of the booth and an
Electro-Voice ZLX-8P as the booth monitor. Steve named the brand and the
shopping center; the DJ is unnamed and appears in no photo.

- New gig post /post/private-jewelry-event-bvlgari-highland-park-village,
  built from the Frontiers of Flight post. It points up to
  /white-column-speaker-rental-dallas and links the CDJ, luxury events, private
  events and DJ speaker pages. It joined the DJ ring: its own post-more line,
  and the private party DJ equipment post now links it in place of the
  questions-before-booking post (which the new post links, so that post still
  receives three).
- /white-column-speaker-rental-dallas: three more figures in the corporate
  section gallery (the room at 16:9, the column beside the booth, the
  subwoofer base). The first caption links the post. The two 4:3 photos are
  crops of one portrait phone photo sent through chat, 1450 px wide, so they
  top out at the 1200 tier.
- Photos: five stems, three in images/white-column-speakers (shared by the
  page and the post) and two in images/blog (the room at 4:3 and the
  storefront at night).
- /venues: stores are listed from now on, on Steve's call, 17 November ("we do
  a lot of retail rentals ... I'd like them added just for reference"). This
  widens the venue page rules: a store where we ran an event counts as a
  venue. Eight added from booked, past HoneyBook jobs, all tagged corporate:
  Alice + Olivia, Bvlgari, Chanel and Lela Rose at Highland Park Village and
  Avenue Road Showroom (Dallas list), Living Spaces (Farmers Branch) and Ulta
  Beauty in Flower Mound and Southlake (Across North Texas). Only Bvlgari
  carries service tags (Sound, DJ); the others were found by name and address,
  with no line items read. Count 317 to 325. Roy Pope Grocery, Park House and
  Casa de Montecristo were already listed.
- Bundle 134 was the same work with Bvlgari left off /venues; it was never
  pushed and 135 replaces it.
- Blog index, sitemap, _pages.json, llms.txt and llms-full.txt updated.

## DJ table and black facade, not DJ booths (bundle 138, 17 November 2026)

Steve, 17 November: DEA does not own a DJ booth. The DJ furniture is a DJ
table and a black facade. There is no white facade.

- Never write that DEA rents or supplies "DJ booths", "booths" as furniture,
  or a white or scrim facade. Say "a DJ table and black facade".
- "Booth" stays where it means the place the DJ stands or a signal path:
  booth monitor, booth output, "build the booth", "tighter booths", trade show
  booths.
- Reworded on /equipment-list (Offer schema, category 06 intro, the add-on
  card), the home page DJ equipment card, /rent-sound-equipment (Offer schema,
  card 06, the DJ setup paragraph, the related card),
  /rent-sound-equipment/cdj-rental-dallas (meta and og description, Service
  and Offer schema, hero sub, marquee, the room card, the FAQ) and the private
  party DJ equipment post.
- The CDJ page earns a few "dj booth rental" searches (about 45 impressions
  and 3 clicks in 90 days). The phrase is kept once, in the FAQ "Do you rent a
  DJ booth?", whose answer says the booth setup is a DJ table with a black
  facade. Visible answer and FAQPage schema match.
- /rent-dj-lighting: the live music card heading is now "Stage and concert
  lighting for bands and live shows" and the opening section says "lights for
  a dance floor", the wording Keyword Planner shows people use in DFW (about
  20 searches a month each). No lighting term in DFW is above 40 a month; the
  larger "LED dance floor" searches are for light-up floor panels, which DEA
  does not rent, so the page does not chase them.
- Sitemap lastmod, llms.txt, llms-full.txt and search-index.json updated.

## Bundle 139 (19 Nov 2026): projector page hero photo

- /projector-screen-rental hero: the stat row (2001, 150 in, 40 mi,
  Full-service) and the small throw graphic are out. Clarity showed a week of
  dead clicks on those tiles. In their place the hero is a two column
  layout (class hero-split) with the hangar photo of the ultra short throw
  projector and ambient light rejecting screen (the yellow slide,
  /images/ultra-short-throw-projector-rental-dallas, already in the repo and
  unused since bundle 101) and a one line caption. On phones the photo sits
  under the Request a Quote and Call buttons, cropped to 4:3, above the
  intro paragraph. The image is not lazy and carries fetchpriority high,
  because it is now the largest element on first paint.
- "The short version" section now shows the hotel ballroom general session
  photo (/images/lighting/corporate-general-session-stage-lighting-dallas)
  in place of the dim seated-audience shot.
- Corporate section: a wider angle of the same hangar setup
  (/images/alr-projector-screen-hangar-daylight-dallas). The source was a
  chat copy 1182 px wide, so the ladder stops at 768w; re-export if Steve
  sends the original.
- The og:image is unchanged. No title, description, heading, link or schema
  change. Sitemap lastmod and llms-full.txt updated.

## Positive wording pass across the site (bundle 140, 19 November 2026)

Steve, 19 November 2026: "I want a positive vibe on the whole site." The
negative scan found 291 negatively framed body sentences on 67 pages. Bundle
140 rewrote them to say what the client gets, on 59 pages, and the scan now
reads 52 body sentences. No title, description, H1, H2, slug, link, image or
schema name changed; the SEO head snapshot shows 0 changes on 90 pages and the
SEO diff passes on all 59.

- How it was done: eight parallel agents, one batch of pages each, working
  from a written brief and a per-page gate; the main session then read the
  flagged rewrites and put back nine that had changed real information.
- Left negative on purpose, so do not "fix" them again:
  - FAQ questions in the customer's words ("Can I rent DJ equipment without a
    DJ?") and their schema names. People search those words.
  - The "mistakes" posts keep "mistake" in titles, headings and anchors that
    link to them. Those posts rank for the word.
  - Customer testimonials, always.
  - Real information with no positive form: "it never strobes or flashes"
    (sensory page), "no photographs taken and nothing posted from the room"
    (celebrity page), "We do not carry inflatable screens" (equipment list),
    the smoke detector answer on the clouds page, the amplifier rack and
    21 inch subwoofer statements.
  - /privacy is a legal page and is not part of any copy pass.
- Pricing answers: "We do not publish prices" became "Every quote is built for
  the event" on the CDJ, fog machine, DJ services, sound equipment and extras
  pages. No price is stated or implied.
- "No ringing out is involved" became "setup goes straight to setting levels"
  wherever the De-Feedback system is described.
- "Worst" is reworded everywhere in body copy (Steve, 19 November 2026). The
  only remaining hit is a code comment in the chrome script.
- The copy checker bundled with dea-copy-standards missed contractions and
  several British spellings until 19 November 2026; the fixed script was
  handed to Steve to re-save into the skill.
- Sitemap lastmod, llms.txt, llms-full.txt and search-index.json rebuilt.

## Phone action bar on every page (bundle 141, 21 November 2026)

- Steve, 21 November 2026: put the Call, Text and Get a Quote bar on all mobile
  pages; leave it off the David's Bridal page. It was on seven ad landing pages
  since bundle 117.
- The bar is now part of the shared chrome: `tools/chrome/mbar.html` (markup),
  `tools/chrome/mbar_js.html` (script) and a block in `tools/chrome/chrome.css`.
  `tools/sync_chrome.py` injects it before the concierge widget. The seven
  per-page copies from bundle 117 are removed.
- Pages with no bar: contact, thank-you, privacy, 404 and
  sensory-friendly-event-services (the `NO_MBAR` set in `sync_chrome.py`), plus
  davidsbridalfrisco, which is standalone and never synced. 84 of 90 pages carry it.
- Text message: the general one is "Hi, I'd like a quote for my event. Date:
  Venue:". A page sets its own with a meta tag named `dea-sms` in the head; the
  seven ad pages keep the messages they had.
- Tracking: the bar's id is `mbar`, so GA4 `contact_click`, `call_tap` and
  `text_tap` from the bar carry `link_section` "mbar". Bar taps can now be read
  apart from the in-page buttons.
- Why: Clarity, projector page, phones, 14 days to 21 November: 6 of 25 taps
  were on the bar's three buttons. GA4, 5 to 20 November, phones: 9 call and
  text taps on the seven bar pages from about 184 views, against 3 from about
  250 views on pages with no bar.
- No copy, title, description, heading, link or schema change.

## Pro audio heading on the sound equipment page (bundle 143, 25 November 2026)

- One heading on `/rent-sound-equipment`: "Audio equipment and sound system
  rental across Dallas-Fort Worth" is now "Pro audio, audio equipment and sound
  system rental across Dallas-Fort Worth". The section text already used the
  phrase "pro audio rental"; the heading did not.
- Why: Search Console, 90 days to 25 November: for "pro audio rental" the home
  page shows at position 7 (67 impressions) and this page at 51 (50); for "pro
  audio rentals" 13 (59) against 71 (25). No clicks on either. The aim is for
  Google to pick the equipment page. DFW volume is about 10 searches a month
  for each form, so the gain is small.
- No title, description, H1, link or schema change. Sitemap lastmod,
  llms-full.txt and search-index.json rebuilt.

## Quote timing, the microphone FAQ and this file's opening (bundle 144, 25 November 2026)

- `/contact`, FAQ on reply time, visible answer and FAQPage schema together:
  "A person replies within 24 hours with your quote, and often much sooner."
  now ends at "your quote." The quote promise is within 24 hours and nothing
  earlier, the same rule the concierge prompt holds.
- `/feedback-free-microphone-rentals`, FAQ "Can I rent just a microphone?",
  visible answer and schema together: "Bundling them is also what lets us
  guarantee it works when the room fills" is now "Bundling them is also why it
  holds up when the room fills". The word "guarantee" is off the page.
- The opening of this file said the live site was still Wix. It now says
  Cloudflare Pages has been live since 20 September 2026 and marks the older
  cutover sections as history.
- Left as they are, on Steve's call: the chat panel line "Answers come from an
  assistant" (the panel is titled AV Concierge), the other De-Feedback sentences
  on the microphone page, and the home page sections.
- No title, description, H1, heading or link change. Sitemap lastmod on the two
  pages and llms-full.txt rebuilt.

## Three posts retired and the outdoor sound post rewritten (bundle 145, 25 November 2026)

- Why: Search Console's page indexing report (read 25 November) listed four
  posts as "Crawled, currently not indexed". Three have had no search
  impressions in over a year and repeat a stronger post on the same subject.
  The fourth still shows for outdoor sound questions, so it keeps its slug.
- Retired with a 301 in `_redirects` (plain, trailing slash and `.html` forms):
  /post/event-audio-101-essential-tips-for-event-planners to
  /post/a-beginners-guide-to-sound-equipment-rentals;
  /post/making-your-wedding-day-unique-with-av-services to
  /post/top-av-services-couples-should-consider-for-their-big-day;
  /post/the-ultimate-checklist-for-renting-audio-visual-equipment to
  /post/ultimate-guide-to-ensuring-a-seamless-av-setup. Each is out of the
  sitemap, the blog index cards and its ItemList, llms.txt, llms-full.txt,
  search-index.json and tools/imgsizes.json.
- The "Keep reading" rings were closed up: nine posts each swapped their link
  to a retired post for another post in the same ring, so no post links to a
  redirect.
- /post/how-to-manage-sound-at-your-next-outdoor-event rewritten in place: same
  slug, title, H1 and nine of its section headings. The body now says how DEA
  plans outdoor sound, using facts already on the service pages (open air
  coverage, placement, the power path, battery powered speakers, wind
  screening, the weather plan) and links the sound, line array, subwoofer,
  microphone and DJ speaker pages and the plane post. New meta description,
  BlogPosting description and dateModified, an "Updated" date beside the
  published date, and a new blog card excerpt.
- Recheck in about four weeks: whether Search Console indexes the outdoor post.

## Content Signals and Link headers (bundle 147, 2 December 2026)

- Why: Cloudflare's agent readiness scan (isitagentready.com, content site
  profile) scored the site 43 of 100 and failed it on Content Signals and Link
  headers. After the push it scored 71, Level 2, with both passing.
- robots.txt: every one of the 13 groups carries
  `Content-Signal: search=yes, ai-input=yes, ai-train=yes`. Steve's decision of
  2 December 2026: search, AI answers and AI training are all allowed. The line
  is repeated in each group because a crawler reads only the group that names
  it. Add it to any new group.
- _headers: a `/` rule sends a Link header on the home page only, pointing at
  /llms.txt (rel describedby) and /sitemap.xml (rel sitemap).
- Still failing on purpose: Markdown negotiation (Cloudflare's switch needs a
  paid plan) and DNS for AI Discovery (for sites that run agent services).
  Search for Agents is a Cloudflare dashboard switch and is Steve's to turn on.

## DJ table wording (bundle 148, 2 December 2026; replaces the unpushed 146)

- Steve, 26 November: keep it simple. The DJ furniture is a 6-foot black DJ
  table with adjustable height and a black facade, an optional upgrade with
  any DJ equipment rental.
- /equipment-list, DJ table and facade card: "Need a DJ booth setup? Add our
  6-foot black DJ table with adjustable height and a black facade. It is an
  optional upgrade with any DJ equipment rental." The booth monitors mention
  and the DJ services link are gone from that card.
- /rent-sound-equipment/cdj-rental-dallas: the DJ table card and its spec
  line, the "Do you rent a DJ booth?" answer (visible copy and FAQPage schema
  together) and the DJ table Offer description carry the same wording. The
  Offer name "DJ table and facade rental" and the "DJ table rental" heading
  stay for search.
- Bundle 146 was built on 26 November in another chat and never pushed. This
  bundle was rebuilt from the status notes against the current origin, so the
  CDJ page sentences may differ in small ways from the lost build.


## Two old URLs redirected (bundle 154, 7 December 2026)

- Bing Webmaster Tools (Site Explorer, read 7 December) listed two URLs it
  still crawls that returned the 404 page: /aboutus (the old Wix about page)
  and /cold-spark-machine-rental (a second cold sparks URL that the 9 October
  retirement missed). Both were confirmed as 404 on the live site first.
- `_redirects` now sends /aboutus to /our-story and
  /cold-spark-machine-rental to /services-extra, the same page
  /rent-cold-sparks goes to. Plain, trailing slash and `.html` forms each.
- Neither URL is in the sitemap, the chrome or any in-body link, so no page
  changed.
- Bing notes: claude/bing-webmaster-2026-12-07.md and its part 2 in the
  project. Bing's robots.txt tester reports the Content-Signal lines as
  errors; that is the tester, and nothing is blocked. Leave them.


## Palette dock retired, contact form on phones, card quote links (bundle 157, 8 December 2026; first built as 155 on 7 December, never pushed, rebuilt after bundle 156)

- Palette dock retired, Steve's call, 7 December. This replaces the 22 October
  and 21 November "the dock stays" calls. On an iPhone the dock sat over the
  left side of the contact form and took taps meant for the form, and GA4
  showed about 5 opens and 3 changes in roughly 980 sessions (18 November to
  7 December). The site is locked to the default Signal Chain colors.
  `tools/sync_chrome.py` no longer injects `tools/chrome/palette.html` and now
  asserts that no page carries the dock. `palette_js.html` keeps its name,
  clears a saved `dea-palette` choice so returning visitors see the default,
  and still holds scroll reveal and the button burst. The amber and night
  color sets stay in each page's styles, unused. To bring the dock back:
  restore the PALETTE lines in sync_chrome.py, the dock rules in chrome.css
  and the dock script from git history before this bundle.
- GA4 events palette_open and palette_change stop. The "palette" custom
  dimension can stay registered.
- /contact, phones only: one line at the top of the form, "Prefer to talk?
  Call or text 817-210-7957." (link_section form-talk in GA4). The Ask button
  is hidden while the form is on screen (body class form-on, set by an
  IntersectionObserver in the page's own script) and returns above and below
  the form.
- Card quote links, a pilot on /rent-sound-equipment/cdj-rental-dallas (six
  gear cards, eight room cards) and /projector-screen-rental (four size
  cards). Clarity kept showing taps on these cards with nothing behind them.
  Each card has one link, class q-link, stretched over the whole card, with
  the item in data-item. On a phone (coarse pointer, 700 px or narrower) the
  page script turns it into a text to 817-210-7957 with the item written in.
  Anywhere else it goes to /contact#quote-form, and the item is kept in
  sessionStorage (key dea-quote-item, 30 minutes) so /contact names it above
  the form; the HoneyBook form is another site's frame and cannot be
  prefilled. GA4 and Clarity get card_quote_tap (item, method sms or form);
  phone taps also count as text_tap through the shared analytics. Without
  JavaScript the link is a plain link to the quote form.
- The four stat tiles on the CDJ page are now plain figures with a rule on the
  left. As boxed tiles they read as buttons.
- Judge the pilot in Clarity and GA4 after two weeks (card_quote_tap count,
  dead clicks on the two pages) before rolling the links out to the TV and
  fog pages.

## Phone type floor and lighter secondary text (bundle 158, 9 December 2026)

Steve read the home page and /contact on a large iPhone in Chrome and the
secondary text looked small. Measured in headless Chrome at 440 wide, the hero
paragraph was 18.4px, but the "Popular rentals" label was 11.5px, stat labels
14.5px, chips 12.6px, the form note 15.2px and footer text 14.1 to 15.6px.

- One block at the end of `tools/chrome/chrome.css`, synced to all 88 pages.
  At 700px and under, sentence text that sat below 16px is 1rem (116
  selectors: card paragraphs, captions, notes, chips, venue lists, footer
  text) and uppercase labels that sat below 14px are .875rem (49 selectors:
  eyebrows, tags, table heads). Breadcrumbs are 1.0625rem, matching what the
  posts already had. On phones 420px and wider the hero paragraph
  (`.hero p.sub`) goes from 1.15rem to 1.22rem.
- Each line repeats the selector of the rule that set the small size on a
  real page, so it wins by coming last, with the same weight. The lists were
  built by measuring every text element on every page at 360, 390, 440 and
  600 wide and finding the rule that won. After the change the same
  measurement shows no element smaller than before on any page.
- At 400px and under the six "Popular rentals" buttons on the home page get
  6px side padding so "Projector & Screen" stays on one line at 390 wide. At
  375 and 360 the first row runs to two lines.
- Left at their sizes on purpose: buttons, the header, the phone action bar,
  the Ask pill, the search and chat panels, the single-letter review marks,
  star rows, number badges and the DMX mixer demo on /rent-uplighting.
- Three page-local phone rules where a shared selector would have shrunk
  something on another page: `.step .n` on /thank-you, `.k` on the 404 page
  and `.postmeta` on the wedding fog post.
- The dim text color (`--dim`) on the default colors goes from #b4c5ba to
  #cdd8d1 at every width, set once in the same block on
  `html[data-palette="signal"]`. The clouds page (cryo colors) keeps its own
  dim color, and the unused amber and night sets are untouched.
- /davidsbridalfrisco is outside the chrome sync and is unchanged.
- The field labels inside the quote form (Name, Email and so on) belong to
  the HoneyBook frame and are set in HoneyBook, not in this repo.
- A new page that adds a new small class needs its selector added to the
  block. To check, measure the page at 440 wide for text under 16px.
- Desktop sizes are unchanged. Three pages already overflowed by 16px at 360
  wide before this bundle (/celebrity-and-luxury-events, /our-story,
  /what-others-are-saying) and still do.

## Scroll reveal on tall blocks (bundle 159, 11 December 2026)

Steve saw a long blank stretch on /venues on his phone. The scroll reveal in
`tools/chrome/palette_js.html` waited until 15% of a `data-reveal` block was
on screen. The Dallas group (about 6,080px tall at 390 wide) and the Across
North Texas group (about 6,630px) need more than 900px showing to reach 15%,
which is taller than a phone screen, so they stayed at opacity 0 for good.
Desktop was fine because the groups are shorter in columns.

- The observer now fires as soon as a block's top edge is 60px inside the
  screen (`threshold:0`, `rootMargin:'0px 0px -60px 0px'`), so height no
  longer matters. Synced to all 88 pages.
- A block taller than about six screens with `data-reveal` was the only way
  to hit this; no other page had one at phone or desktop sizes.
- /davidsbridalfrisco is outside the chrome sync; check its own reveal script
  if it ever gets a long block.


## Quote form placeholder, card links by device, clickable signal path (bundle 170, 15 December 2026)

- /contact: the HoneyBook form is a download of about 1.8 MB that starts when
  the visitor reaches the form, and until it arrived the form box was blank.
  Clarity kept showing phone visitors who tapped a quote button, reached
  /contact and left within seconds (22 November, 7 December, 15 December).
  The box now holds a form-shaped placeholder, "Loading the quote form"
  (id hbWait). The page script hides it when the HoneyBook frame has loaded,
  or 2.5 seconds after the frame is added. If no frame has loaded 7 seconds
  after the page asked for the form, the placeholder adds a line with the
  phone number and email and logs quote_form_slow to GA4 and Clarity. That
  event count is the measure of how often the form is slow.
- Card quote links (pilot from bundle 157, CDJ and projector pages): with a
  mouse only the "Get a quote for this" line is the link now; touch screens
  keep the whole card. Week one: 3 desktop card clicks, all on day one (first written as 5, corrected in bundle 173), no
  form sent in those sessions and one immediate back-out; 5 phone taps on
  the CDJ page, 3 of which became texts to 817-210-7957. The texts are
  tracked in the project note claude/website-texts-log.md.
- /live-streaming-services: the signal path clip at the top is a video, and
  its boxes (MIC, ROOM, CAMERA, STREAM and the board feed row) look like
  buttons. One desktop visitor clicked them 8 times in 6 seconds on
  10 December. Clear buttons (class sp-hit) now sit over the boxes and jump
  the clip to the second that box lights up; the clip's own caption for that
  step follows. Times and positions are in the page script beside the clip,
  one set for the wide cut and one for the tall cut, measured from the two
  video files. If either video is replaced, measure them again. Not added
  when the visitor asks for reduced motion (the clip is hidden then). GA4 and
  Clarity event: signal_path_tap (step).
- Not done, considered: starting the form download from the quote buttons on
  other pages. The download cannot carry across a page change, and a cache
  warm-up would touch the shared chrome on every page for an unknown gain.

## TV page: tripod stands, 85 inch, Largest TV tile is a link (bundle 173, 19 December 2026)

- Steve, 19 December: the TV stands are tripod stands. DEA has no rolling
  stands. Every "rolling stand" and "stands roll" line on /tv-rental-dallas
  is now tripod wording, in the page, the Service schema, the FAQ and its
  schema answer, and the page summary in dea-concierge/src/prompt.js. Never
  write that a TV rolls or moves between rooms on its stand.
- TV sizes are 32, 43, 55 and 65 inch, and an 85 inch from January 2027.
  The 85 inch card (id tv-85) sits below the 65 inch card (id tv-65) and says
  it joins in January 2027; the stat tile says the same. Once the 85 is in
  hand, drop the "from January 2027" wording. The 85 inch card says "floor
  stand" only, because Steve has not said which stand it goes on.
- The "Largest TV" stat tile is a link to #tv-65. Clarity recorded phone taps
  on it on 15 and 18 December when it did nothing.
- Steve is phasing out CO2 guns and cannons. Site copy about CO2 stays for
  now on his call (19 December); Google Ads carries co2 as a negative.

## Five unindexed posts retired (bundle 176, 19 December 2026)

- Steve, 19 December: "look at my non indexed pages let's rewrite or remove
  the ones that are not performing", then "go 176". Search Console listed
  ten posts as crawled or discovered and not indexed. Three of those were
  already redirected in earlier bundles (the report was stale).
- Retired with 301s in _redirects (bare, trailing slash and .html forms), each
  with 0 search impressions and no lead in 90 days:
  planning-the-perfect-event-with-professional-av-services to the beginner's
  guide post; common-corporate-event-av-mistakes-to-avoid,
  integrating-av-technology-into-corporate-training-sessions and
  what-to-know-about-corporate-event-audio-services to /corporate-events;
  why-event-sound-checks-are-worth-the-extra-time to the AV rehearsal post.
- Kept: how-to-manage-sound-at-your-next-outdoor-event (16 impressions at
  position 6, so the slug rule applies) and the ambient light rejecting
  projector screen post (a specific product; due a rework).
- Removed from blog.html (cards and the Blog schema list), sitemap.xml, llms
  files, the search index and tools/imgsizes.json. Fourteen posts had a
  "Keep reading" link to a retired post; each now points to a live post on
  the same topic. No page links to a retired URL.

## ALR screen post reworked; 85 inch TV on a truss totem (bundle 177, 19 December 2026)

- /post/ambient-light-rejecting-projector-screen-rental-dallas was never
  indexed (Search Console: discovered, not indexed; 0 impressions in 90
  days). Steve, 19 December: rework it. Same slug, title and H1. The body now
  answers how an ALR screen works, why it needs an ultra short throw
  projector, the matched set DEA rents (Epson PowerLite 700U and the 150 inch
  Light-On CLR screen, as on /projector-screen-rental), where it fits and
  when a standard screen or a TV is the better call. It links up to
  /projector-screen-rental#bright-rooms, /corporate-events, /tv-rental-dallas
  and the Willow Park demo post, and carries the hangar daylight photo the
  projector page already uses. DFW search volume: "ambient light rejecting
  screen" 170 a month, "alr projector screen" 170.
- Steve, 19 December: the 85 inch TV goes on a truss totem. The 85 inch card
  on /tv-rental-dallas and the chat assistant's TV line say so. The 32 to 65
  inch sizes are on tripod stands.

## Chat assistant on Sonnet 5.6, digest on Opus 5.6 (bundle 178, 21 December 2026)

- dea-concierge/wrangler.jsonc: MODEL claude-sonnet-5-6 (was
  claude-sonnet-5-5), FALLBACK_MODEL claude-sonnet-5-5 (was
  claude-sonnet-4-5), DIGEST_MODEL claude-opus-5-6 (was claude-opus-5-5).
  The defaults in src/index.js and the tests match. Effort stays low. The
  prompt is unchanged. No page changes.
- Goes live only after a wrangler deploy. Then send one test question and
  check the Worker log for "CHAT primary model failed"; if it appears, the
  chat is running on the fallback.

## Corporate DJ page: MC, proof and links (bundle 180, 21 December 2026; replaces the unpushed 179)

- Steve, 21 December: DEA DJs MC at corporate events. The page, its FAQ and
  schema, and the chat assistant's prompt (v11.2) now say so. This replaces
  the bundle 169 note that no MC claim is made.
- /corporate-event-dj-dallas: the H1 now says sound, microphones and lighting
  come from one crew (lighting is an add-on package, so "included" was wrong);
  three unsupported frequency lines removed; a card
  for the Pegasus Bank holiday party (name cleared by Steve; a returning
  client), a card for the CiboDivino Centro post (a TV rental, not a DEA DJ
  booking) and Brandon Klekar's Google review added; "DJ for corporate events"
  is in a heading. New links in from /karaoke-rental-dallas, /fort-worth and
  the corporate holiday party post.
- /karaoke-rental-dallas: "karaoke equipment rental" added once.
- /tv-rental-dallas: the intro, the sizes line and the schema now put the 32
  to 65 inch sizes on tripod stands and the 85 inch on a truss totem from
  January 2027.
- Three photos from the Pegasus Bank party (11 December 2026, exported from
  Steve's Photos library): the main photo and two in Experience on the page,
  one on the corporate holiday party post. The originals of IMG_3335 and
  IMG_3336 show a photo booth in a doorway; the crop leaves it out because
  DEA does not offer photo booths. Do not use those originals uncropped.

## 85 inch TV card and tile, Pegasus Bank wording (bundle 181, 21 December 2026)

- /tv-rental-dallas: the "Largest TV" tile now scrolls to the 85 inch card
  (it went to the 65). Two details Steve never supplied are gone from that
  card: a head count and a description of the totem's base. Say "truss totem"
  and nothing more about how it is built.
- /corporate-event-dj-dallas: the Pegasus Bank card says a returning client
  since 2021. Never write "annual" or "every year" for this client: Steve
  confirmed 2025 was skipped.
- Chat prompt v11.3: the TV page summary put the 85 inch on a tripod stand,
  against the inventory line. Both now say truss totem from January 2027.
