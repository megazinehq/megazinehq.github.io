# Matt: how to get your stuff into megaZINE

## Once

1. Make sure you have access to `megazinehq/megazinehq.github.io` on GitHub.
2. Make sure your Claude can reach your GitHub (in the Claude app, GitHub under Settings → Connectors, or use Claude Code on your Mac).
3. Ask Sam to add you to the stats dashboard at megazine.goatcounter.com (or he'll make it public).

## Every time

Sam's Claude works in the same repo, so yours keeps the two in step:

- It pulls before changing anything and reads `HANDOFF.md` for anything Sam's side left in progress.
- Once you approve a change, it pushes straight away (pulling again just before), so nothing finished sits only on your laptop.
- If both sides changed the same thing, it merges `works.json` by hand and regenerates the site and PDFs rather than merging them. It asks you if it can't tell which side is right.
- After pushing, it adds a short note to `HANDOFF.md`.
- `QUEUE.md` is the one list of what's coming, for both of you: each upcoming issue plus Unassigned, one line per piece. Tell Claude what you have lined up and it goes there until the piece is ready for an issue.

Paste this to Claude, then tell it what you want to do:

> I'm Matt Crump, co-editor of megaZINE with Sam Ling. The repo is github.com/megazinehq/megazinehq.github.io. Please add it to this session, read CLAUDE.md in it, and follow it.

Then just talk normally, e.g.:

- "Add my painting *Name*. Here's the photo. Made by hand."
- "Add my iOS app *Name*, TestFlight link is …, made with Claude."
- "Start Issue 02 with these pieces …"
- "Put my two newest pieces in Issue 02."

Claude will ask if you don't say: how it was made (by hand, by Claude, or both) and where it lives (a link, or a photo for paintings).

Descriptions stay oblique about influences: no names of other people's games, films, brands or characters, and no borrowed artwork. Claude will reword if you mention them.

## How the site works

- **The address** is megazine.org (the old megazinehq.github.io address redirects there).
- **The eyeball QR** left of the title is a working code for megazine.org, drawn as eyes that follow the pointer and blink. It's generated in the page from the QR grid (the `eyeqr` script at the end of `tools/page.html`); if the address ever changes, regenerate the grid there.
- **The issue** is the current lineup. Its cards appear in a new random order on every visit, so nobody's piece is always first. The Street Team Pack is the exception: it always comes last.
- **Monthly issues:** the site shows the issue for the current month; earlier ones stay up under **Back issues** (`megazine.org/?issue=01`). Next month's issue can be built ahead as a draft and goes live on the 1st once it has pieces and isn't marked draft. To look at it early, open `megazine.org/?preview=02` (not counted in the stats).
- **Videos:** a video file in `media/` can play in a popup on its card (The Briefing does): ask Claude to make its button a video link. A film that comes in more than one shape (wide, tall), with Download and Share, is a `film` on the card; MEGAbirth in January has one.
- **The logo plays a film:** click (or tap) the big MEGAzine title at the top and *The Birth of megaZINE* plays in the same video popup: a one-minute short about how the zine started (`media/birth-of-megazine.mp4`). An issue can have its own logo film instead (January 2027 does: a mock gameday broadcast for Jamuary); ask Claude to give the issue a `film`.
- **Picture books:** a piece made of images (comics, say) can be a `book` on its card: a popup you page through, with a PDF to download. Ask Sam's Claude or see CLAUDE.md.
- **Pulled for now:** a finished piece can be hidden from the site without deleting it ("pull X for now").
- **Seals:** every piece gets a gold megaZINE seal: "MADE BY MATT" plus how it was made. It's the one rule.
- **Paintings** show their photo on the card.
- **Split cards:** a card can hold two pieces side by side, each with its own text and buttons (December 25 does): ask Claude for `parts`.
- **App icons:** once an app is out, its App Store icon can sit on its card, tapping through to the store: ask Claude to add the icon (it saves the store's icon in `media/`).
- **Links can wait.** A link marked "soon" shows as a dashed button; fill it in later and every printed code for that piece starts working, no reprint.

## Other people's work

Outsiders submit through MEGAzine BBS (formerly The Septic Tankz): they dial in, make an account (open enrollment is on for now, so no wait; Sam can switch validation back on), and they post in the **megaZINE Submissions** message base (its first post has the template). To accept one, tell Claude "add <title> from <handle>'s BBS submission" and paste or summarize the post; it goes in with their name on the seal. Below the **Put something in** section, a tutorial card links Sam's beginner guide, vibin’ for dummies, for people who have never made anything.

## The paper

- One letter-size sheet folds into an 8-page mini-zine. The booklet fits **12** pieces from the current issue; with more, the back of the sheet becomes a poster you see when you unfold it, with room for **12 more** (24 in all). Past 24, pieces appear only on the site. An issue with more than 12 prints double-sided.
- Every code on the paper goes through the site first, so links can change after printing.
- If you change the current issue, Claude regenerates `print/issue-NN.pdf` (one master) and `print/issue-NN-numbered.pdf` (numbered copies, each with its own cover code: the same code sits small beside the MEGA masthead on the front and big on the back).

## Stats

**megazine.org/stats/** is our own readers dashboard, refreshed hourly: visitors per day, paper scans and clicks by piece, which numbered copies have been picked up, and where people came from, with fliers and stickers split out by piece (every printed code carries its own `?ref=` name). GoatCounter's dashboard (megazine.goatcounter.com) has the raw counts: visits (`/`), back issues (`/issue/NN`), paper scans per piece (`/scan/<id>`), back-cover scans per copy (`/scan/copy-<n>`), and clicks out (`/click/<id>`). It has a world map, and its lists open up to detail (a country's regions, a browser's versions, each page's referrers). No cities: GoatCounter doesn't keep them.

**December lights.** Every December issue gets string lights on the site, with blue Hanukkah bulbs on the right nights (any year). Preview with `?preview=NN&hanukkah=4`; `"decor": "none"` turns them off. From December 13 it snows too, lightly: it settles below the footer and on top of the cards, never over anything, a little deeper each day to Christmas (`?snow=off` to see the page without it).

**December is an advent calendar.** The site shows 25 wrapped gifts, one card-sized panel per day; one opens each day, December 1–25. Nobody clicks: any gift whose day has come unwraps by itself into the piece's usual card as it scrolls into view, so someone first visiting on the 10th sees 1 to 10 open together (missed days quickly, today's in full). Coming back replays nothing. The 25th is one giant present across the whole row, and its card keeps the row once it opens, with glitter and twinkling stars around it. The order of the issue's list in `works.json` is the day order, so to move a piece to another day, move it in the list. The paper for December is a calendar too: 25 gifts with scrambled names and one code each, no spoilers; once it's printed, don't reorder December. Preview a day with `megazine.org/?preview=03&day=10` (add `&fresh` to wrap them all again).

**YouTube.** Our channel is youtube.com/@megazine-org, linked from the site footer. Films on the site still play from the repo.

**Contact form.** `/contact/` is the way to write to us without a BBS account: shoot the right squares with a finger gun, or aim with your head and open your mouth to fire (camera only, no mouse), then write. Notes arrive on the BBS as board e-mail from `megaZINE.org` to the SysOps, with the usual Slack ping; the inbox Worker (`tools/inbox-worker/`) runs the test, hands them over, and keeps a copy readable on `/stats/` (Inbox). The Worker deploys itself from GitHub (workflow `Deploy inbox Worker`, using Sam's Cloudflare secrets on this repo; please leave that workflow alone). Not live until those secrets are in and `API` / `INBOX_URL` are set; the footer has a quiet "Send comment" link, and from the December issue on a big comment card above the footer points there too. The drawings live in `contact/squares.js`. The page may only talk to the addresses in its `API` and `SRC`, which keeps the hand and face tracker from sending Google its once-a-minute usage report. Its work entry `fingergun-captcha` is hidden for now.
**Invisible Hands badge.** A work with `"hands": true` in `works.json` gets the Invisible Hands mark ("Hands") at the lower right of its card and under its code on the paper. Set it only on pieces that have Invisible Hands built in (MEGA·CV does).

- `"opens": "YYYY-MM-DD"` holds a piece until that date (viewer's local time) inside an issue that is already live: before it, the card shows with a "Kicks off · <day>" button in place of its links (and the optional `"opensNote"` sentence before the blurb), and `?go=<id>` lands on the card instead of redirecting; the paper's button reads "PLAY FROM SUN FEB 14 →". `?today=YYYY-MM-DD` pretends a date for checking it (MEGAsportz opens on February 14, 2027, Super Bowl Sunday).
- Optional `lead` (a work id) pins that piece first on the site, ahead of the shuffle; put it first in `works` too so the paper matches (January 2027 leads with MEGAjam).
- A part can also have `"ink": ["#deep", "#mid", "#light"]`, colours taken from its icon: its title is then drawn in those colours with a slow shine and a few glints (still under reduced motion). Day 25 uses gold for Gold Infinity and wine-magenta-purple for Hot Tastes.
- `"bonus": {"title": "...", "length": "one minute", "video": "media/x.mp4", "blurb": "...", "frames": ["media/x-frame-1.webp", ...]}` puts a bonus film on a card as its own dark strip under everything else: stills on a reel of film, a title and a line, and the whole strip plays the film in the popup (December 25 has *The Birth of megaZINE*). Pull 3–4 stills with ffmpeg at 320 px wide. The paper ignores it.
- `"film": {"title": "...", "length": "one minute", "cuts": [{"name": "Wide", "note": "for big screens", "shape": [16, 9], "still": "media/x-wide.webp", "video": "https://.../film.mp4", "save": "https://.../full-size.mp4", "share": "https://.../film/"}, ...]}` puts a film on a card in each shape it comes in: one dark reel with a still of every cut (tap it, or the cut's name, to play it in the popup, which fits itself to a tall film), then Download and Share for each, which the popup has too. `video` is the small 720p file that plays, `save` the full-size one, `share` the page a shared link opens. The files can live on the piece's own site, which keeps this repo light, as long as that site lets others fetch them (GitHub Pages does). On iPhone, Download goes through the share sheet, so the film can be saved to Photos. A film that comes in one shape needs no `name` on its cut (it says Watch). A card can carry several films as a list, `"film": [{...}, {...}]`: they share one reel, a frame each, with title, length and cuts under it, and Download and Share only in the popup, so the card stays short. MEGAbirth (January 2027) has two. The paper ignores it.
- Optional `finale` (a work id) pins a piece last on the site as a giant card across the whole row, with the glitter, like December 25; put it last in `works` too (January 2027 ends with Gold Infinity & Hot Tastes, carried over from December).
- Optional `changes` rewords a work for one issue only, over its usual entry: `"changes": {"work-id": {"blurb": "...", "bonus": null}}` (January 2027 uses it to drop the bonus film and the Christmas intro from the Gold Infinity & Hot Tastes card, which keeps both in December).
- A link with `"issues": ["04"]` shows only while one of those issues is on screen (the Verascope bonus on the Gold Infinity panel: January only, not December 25). The paper doesn't check it, so keep it off a work's first link.
