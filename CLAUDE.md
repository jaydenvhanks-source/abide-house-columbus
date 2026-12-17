# Working on this site

Website for Abide House Columbus, a faith-based hair salon and barbershop in
German Village, Columbus OH. Two businesses under one roof: **The Abide House
Salon** and **Crowned With Glory Barbershop**.

Plain HTML and CSS. No build step, no framework, no dependencies. Each page is
self-contained, with its own inline `<style>` and `<script>` blocks.

**Deploying:** commit to `main` and push. Netlify publishes automatically in
about 30 seconds. There's nothing to build or run. If a change goes wrong, it
can be rolled back instantly from Netlify's Deploys tab, or by reverting the
commit.

**Live at:** https://abidehousecolumbus.com

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Homepage: hero, Our Artists, Our Home galleries, Visit |
| `about.html` | The story, three co-founder cards, two scripture passages |
| `barbershop/index.html` | Crowned With Glory's own page. Written by Aiden, see below |
| `links/index.html` | QR landing page for the barbershop. Written by Aiden |
| `salon.html` | Share lander: Abide House Salon preview, sends you to `/#salon` |
| `Pictures/web/` | Every image the homepage and about page load |
| `netlify.toml` | Publish config, plus the `/barbershop.html` to `/barbershop/` redirect |

## The salon share lander

`salon.html` carries almost no content on purpose. It exists so a link posted
to Instagram, Google Ads or a text message previews with the salon's logo
rather than the homepage photo.

It is needed because **a `#hash` is never sent to the server**. A scraper
fetching `/#salon` receives the homepage HTML and therefore the homepage's
`og:image`. Only a real path can carry its own preview.

It redirects with `window.location.replace` and **no meta refresh**. That is
deliberate: some link scrapers follow a meta refresh, land on the homepage, and
use its preview image instead, which defeats the whole point. The visible logo
and link are the fallback for anyone without JavaScript.

There was a matching `barbershop.html` once. It is gone. The barbershop has a
real page at `/barbershop/` now, which carries its own preview tags and needs
no lander. `netlify.toml` 301s the old path there so links already handed out
keep working. **Do not recreate `barbershop.html`** — a file and a directory of
the same name collide, and the file wins.

The homepage's `openTeamFromHash` opens the salon group once the redirect
lands. It also answers `#barbershop` and `#barbers` by forwarding to
`/barbershop/`, because both were handed out for ads before that page existed.

## The barbershop pages are Aiden's

`barbershop/` and `links/` were written by Aiden and delivered as finished
files. Keep edits there surgical, and expect him to send replacements rather
than patches. What has been changed from what he sent:

- the contact form wired to Netlify Forms (`data-netlify`, a hidden
  `form-name` input, a honeypot). **Netlify parses forms at deploy time**, so
  turning on form detection only takes effect on the *next* deploy.
- the crest linking back to this site, and "Barber" as David's title
- the portfolio videos, below

### The portfolio videos autoplay for everyone

The eight `.reel` videos carry `autoplay muted loop playsinline`. An
IntersectionObserver plays only what is on or near the screen, with a 400px
`rootMargin` so they are already running on arrival. Eight simultaneous decodes
is rough on a phone, which is why they are not simply all left playing.

Two deliberate choices:

- **`prefers-reduced-motion` is not honoured for these.** They are short,
  silent loops and they are the substance of the section, not decoration. The
  owner asked for them to play for everyone. Aiden's own reduced-motion
  handling for CSS animations is separate and should stay.
- **The first tap retries any blocked video.** iOS refuses autoplay outright in
  Low Power Mode and rejects the `play()` promise. A `play()` inside a user
  gesture is permitted even then, so a `touchstart`/`pointerdown`/`keydown`
  listener retries. Without it those visitors get a play button on every tile.

No site can force autoplay past a browser that refuses it, and Low Power Mode
switches itself on at 20% battery. Don't promise anyone that it always plays.

## Images: read this before adding any

**Only `Pictures/web/` is served.** It holds web-sized copies: resized,
compressed, and cropped for where they appear.

The full-resolution camera originals sit in `Pictures/` and are **gitignored on
purpose**. They total ~88MB. The site never loads them, and Git stores every
version of a binary in full, so committing them would bloat the repo
permanently. They live in the owner's OneDrive folder as the source for
re-cropping.

Originally the homepage loaded 77.5MB of images. It's now under 3MB. **Do not
commit a camera original into `Pictures/web/`** — resize it first. Rough
targets: hero ~2000px wide, gallery photos ~1400px, carousel photos ~900px,
portraits 800x1200.

### The logos are matted PNGs, not the files the owner sent

`abide-house-logo.png`, `crowned-with-glory-logo.png`, `favicon.png`, and
`apple-touch-icon.png` all came from artwork with a solid background baked in.
The originals were white and greige rectangles. Each was converted to a
transparent PNG by deriving alpha from luminance, so the ink now sits directly
on the ivory and blush backgrounds with no box around it.

If one of these is ever re-exported, matte it the same way. Dropping the
original JPEG in will put a visible rectangle back on the page.

The nav logo and the nav bar height are a pair. The bar is 88px so the
"Abide House / Salon & Barbershop" lines under the arch stay readable at 76px.
Below roughly 72px they turn to mush. Shrink both together or neither.

`favicon.png` is the A/H monogram alone, cropped out of the arch, because the
full lockup is unreadable at 16px. `apple-touch-icon.png` is the whole arch,
which reads fine at home screen sizes.

### Some images are cropped differently per device

These pairings are deliberate. Changing one side without the other will break
the layout.

**Hero.** Desktop uses `Hero.jpg` (wide landscape). Phones at 700px and below
swap to `Hero-mobile.jpg`, a portrait crop that keeps both the sign and the
front door in frame. The mobile rule sets `min-height:min(128vw,760px)` — that
`128vw` is the crop's aspect ratio, which is why almost nothing gets cut. If
the mobile hero image is ever recropped, recalculate that number.

**Shelby's card.** Her background is set in CSS (`.photo.shelby`), *not* inline,
specifically so a media query can override it. Desktop gets
`shelby-card.jpg`, a tight head-to-waist crop, because the desktop card slot is
narrow and tall and a full-body shot renders her face at ~25px. Below 560px it
switches to `shelby-full.jpg` at `center 75%`, which shows the clippers and
tools at her waist that she wants visible. Putting an inline `style` back on
that element would break the swap.

**The profile overlay photo slot is landscape, roughly 500x460.** A 2:3 portrait
gets cropped to a band through the middle there, which magnifies the face and can
upscale it. That's fine when the source photo is framed loosely. A tightly framed
headshot may need a second, wider crop matching the slot's aspect, used only in
the overlay, with the 2:3 portrait kept for the roster card. If a new artist's
photo looks zoomed or soft in the overlay, that's the cause.

**Portraits** use `background-position:center 20%`. At `center top` the mobile
cards clipped chins.

**Gallery mosaic (under 600px).** The first photo in each group spans both
columns. The barbershop's *last* photo also spans, because it has 4 photos and
an even count would otherwise leave one sitting alone. The salon has 5 and
doesn't need it. **If photo counts change, revisit that rule** — it's keyed to
`:first-child` / `:last-child`.

## Copy conventions

- **No em dashes.** The owner has asked for these removed repeatedly. Use a
  period or a comma.
- **"Our Artists"**, never "Our Team" or "Stylists". It has to cover both
  hairstylists and barbers.
- **"Crowned With Glory Barbershop"** — *Crowned*, not *Crown*. This has been
  corrected once already.
- Section names: "Our Artists", "Our Home", "About", "Visit".

## Never fabricate content

This is a real business. An invented "5.0 based on GlossGenius reviews" rating
was live at one point and had to be removed. **Do not add star ratings,
reviews, testimonials, hours, or credentials that weren't supplied.** If
something is unknown, leave it out rather than inventing a placeholder — and
don't ship visible placeholder text like "add here", which real customers see.

Booking links are per-artist and point to their own external systems
(GlossGenius, Square). Phone numbers are real `tel:` links.

## Things that look odd but are intentional

- The **faith band carousel** clones its slides and appends them, so scrolling
  past the last photo runs seamlessly into the copies before snapping back.
  Removing the clone step reintroduces a blank gap at the end.
- The **map iframe** starts at `opacity:0` and fades in via its `onload`
  handler, with `preconnect` hints in `<head>`. This was to fix a slow, jarring
  pop-in on mobile.
- **The salon team card is a `<button>`, the barbershop card is an `<a>`.** Both
  carry an explicit `color` — without it, mobile Safari renders the names in
  default link blue. The salon card expands its roster in place. The barbershop
  card does not expand at all: it links straight to `/barbershop/`, which is
  what Aiden asked for, and shows the gold crest (`barbershop/img/
  logo-cwg-gold.png`) on the dark ground rather than a photo. The ink-on-cream
  crest read as a blank white box beside the salon's photo.
- **There is no barbershop dropdown on the homepage**, and no Aiden or David
  profile overlay. Both barbers are covered in full on their own page. Those
  blocks were removed when the card became a link; don't reinstate them without
  asking, because it means the homepage names the barbers in two places.

## After making changes

Check that every image reference still resolves — a typo in a filename produces
a silently broken image rather than an error:

```bash
for h in index.html about.html; do
  grep -oP "(?<=url\(')[^']+|(?<=src=\")(?!http)[^\"]+" "$h" | sort -u |
  while IFS= read -r r; do
    [ -f "$r" ] || echo "MISSING [$h]: $r"
  done
done
```

Match on `url('` and `src="` rather than on the string `Pictures/`. The
homepage now loads one image from outside that folder (the gold crest), and a
bare path match also picks up `/barbershop/` inside comments and reports it as
missing.

**`barbershop/index.html` has three separate `<script>` blocks.** A
find-and-replace on `</script>` hits all three and silently triples whatever
you are appending. Target the last one, and check afterwards:

```bash
grep -c '</script>' barbershop/index.html   # expect 3
```

The homepage and about page carry Open Graph tags with **absolute** URLs
pointing at `abidehousecolumbus.com`, plus a 1200x630 `social-preview.jpg`. If
the domain ever changes, those need updating or link previews break.
