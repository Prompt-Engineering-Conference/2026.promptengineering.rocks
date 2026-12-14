# Prompt Engineering Conference

Website of the Prompt Engineering Conference (promptengineering.rocks) - built with the same generator as llmday.com / sreday.com / platformday.com.

## Where the events are

- Upcoming and running events are the dated folders at the top.
- Finished events are in `past/`, e.g. `past/<event>/`. They keep every feature: edit them there (talks.csv, videos, metadata toggles), and they are rebuilt on every deploy. Their URLs don't change (`2026.promptengineering.rocks/<event>/`).
- `make archive` moves events that ended more than 24 h ago into `past/` (`make archive DRY=1` only lists them). Commit and push after.
- An upload into an event's old top-level folder after it moved stops the build with a message saying which files to move into `past/`.


## Running locally

```sh
# if needed
make env
source env/bin/activate

make deps

# builds all years
make all

# runs a small script to serve the pages with python
make serve
```

## Adding a new conference

1. Copy over the template (`_event_template`) to a new folder
    1. The name needs to follow the pattern `YYYY-location-qX`
    1. Let's say we add `2026-tokyo-q1`
1. Modify the `2026-tokyo-q1/metadata.yaml` file:
    1. Update the location, time, date
    1. Update the `2026-tokyo-q1/_db/talks.csv` file
1. Update the venue info
    1. Modify the address in `2026-tokyo-q1/_templates/venue.html`
    1. Upload/copy the 3 venue photos to `2026-tokyo-q1/assets/images/venue`
1. Update the luma event
    1. Don't change the embeds in `2026-tokyo-q1/_templates/tickets.html`
    1. Change the `luma_evt` field in `home/metadata.yaml`
1. Update the hero pictures
    1. Add the pictures to `photos`
    1. List the relevant ones in `2026-tokyo-q1/metadata.yaml`
1. Add the conference to the home page
    1. Upload the splash screen
        1. Put it in `assets/images/events/sreday-2026-tokyo-q1.jpeg`
    1. Modify the `home/metadata.yaml` file:
        1. Add a new item to the events list
        1. Make sure the url matches the format, e.g `2026-tokyo-q1`
        1. The `photo_url` card image doubles as the social link preview (og:image) for all of that event's pages; until it is uploaded, the build warns and falls back to the default hero photo

```yaml
events:

  - name: SREday Tokyo 2026 Q1
    location: Tokyo, Japan
    photo_url: ./assets/images/events/sreday-2026-tokyo-q1.jpeg
    url: ./2026-tokyo-q1/
...
```

## Home-page sponsor vs partner carousels

The main website's two logo carousels are categorized via `partners.yaml` at the
repo root (home page only - conference pages are unaffected):

- **Paying sponsor**: drop the logo file into `sponsors/` - it shows up in the
  home Sponsor carousel automatically.
- **Partner** (community meetup, media/non-sponsor org, sister conference, job
  board): drop the logo into `sponsors/` AND add its filename to the right list
  in `partners.yaml` - it shows up in the Partner carousel instead.
- **Duplicates**: if a company has more than one logo file, list the extra
  variants under `hidden_duplicates` so it only appears once on the home page.

## Sponsor lead form

The home page `#sponsor` section has an "Email us" expandable form under the Calendly widget
(`home/_templates/index.html`). It posts JSON to a Google Apps Script web app whose source lives in
`_build/lead-form.gs`; the script emails `hello@promptengineering.rocks` **and** the sponsor in one message
(from `mark@llmday.com` - PEC has no mail alias of its own) so the thread is open for both sides immediately.

- The deployed `/exec` URL lives in `home/metadata.yml` -> `lead_form_url`. When it is empty the form
  falls back to a prefilled `mailto:` link, so the UI can ship before the script is deployed.
- Deploy / re-deploy steps are in the header comment of `_build/lead-form.gs` (Web app, Execute as: Me,
  Who has access: Anyone). Editing the script needs a new deployment *version*; the URL stays the same.
- PEC shares the deployments of llmday/sreday/platformday: the form sends `brand` = `pec` (`brand_key` in the event
  `metadata.yml`), the script maps it to `hello@promptengineering.rocks` + the `mark@llmday.com` sender. The PEC copy of the
  form has NO "which conference" picker - it always submits `Prompt Engineering Conference`.
- The email lists `Form sent from: <page URL>` (home page -> `https://promptengineering.rocks/`, event page -> its folder URL).
- Event pages (event index + talk pages) use the same form as the "Become A Sponsor" pill via
  `_event_template/_templates/_lead_form.html` (propagated into every `20*/_templates/`); the event build
  reads `lead_form_url` from `home/metadata.yml`. That partial is a deliberate COPY of the home-page block in
  `home/_templates/index.html` (label, pill colour, card border and navbar hash differ) - when changing fields
  or copy, edit both, then propagate the partial to all event folders.

## Speaker onboarding (hidden page)

Every non-frozen event gets a hidden page at `/<event>/onboarding/` (e.g. `/2026-london-q4/onboarding/`) with
a passphrase-gated form: paste one or many speaker emails, **Preview**, **Send now** or **Send in 1 hour** (the latter leaves a Gmail draft that a timed trigger sends; edit the draft meanwhile, delete it to cancel). A Google Apps Script then emails
the ONE universal "`<Event> - <Month Day> - Info for speakers`" message From `mark@llmday.com` (PEC has no alias) To that same alias (hello@ is not copied)
with every speaker in **Bcc**, and files the thread in the Inbox unread under the "Speaker onboarding" label
(speaker "OK" replies land on it).

- Template: `_event_template/_templates/onboarding.html` (standalone, does not extend `_base.html`, `noindex`,
  never listed in the sitemap; identical in all four repos - the colour comes from `brand_color`). Propagated to
  every `20*/_templates/` like the other templates.
- Facts: `_event_template/_build/generate.py` builds `onboarding_event` from `metadata.yml` (`date_string`,
  `city_name`, `attendees`, `base_path`, `youtube_url`, `calendly_sponsor_url`) plus the venue name/address
  scraped from `_templates/venue.html` (first `<h4>` and the `<p>` after it, up to the first blank line).
  The event name is `brand + city + year + quarter` from the folder name. Optional per-event overrides in
  `metadata.yml`:
  ```yaml
  onboarding:
    event_name: "Prompt Engineering Conference London 2026 Q4"      # default: built from the folder name
    venue_name: "Everyman Canary Wharf"      # default: scraped from venue.html
    venue_address: "Crossrail Place, ..."    # default: scraped from venue.html
    slot_minutes: 25                         # default 30 (talk = slot - 5)
    dinner: "TBC"                            # "TBC" | free text | "none" (drops the dinner line)
    extra: ""                                # optional paragraph before "What happens next?"
  ```
- Email wording lives ONLY in the Apps Script `llmday/_build/onboarding-form.gs` (kept in the llmday repo; one
  deployment serves all brands, PEC included - its speaker discount code is PEC20). Deploy steps are in its header comment. The `/exec` URL goes into
  `home/metadata.yml` -> `onboarding_form_url` in all four repos; while it is empty the page refuses to send.
- Protection: passphrase in the Script Property `ONBOARDING_PASSPHRASE` (never in the repos); 3 wrong attempts
  lock the endpoint for 15 min, 10 for 24 h (delete the `ONBOARDING_LOCK` property to clear); daily caps of
  50 sends / 500 recipients; max 50 recipients per send. Sender, template and links are pinned server-side.

## Speaker fast track (hidden page)

Every non-frozen event also gets `/<event>/fasttrack/`: an invite-only submission form for speakers we already
talked to (the bypass of the public cfp.ninja CFP). Fields: who they talked to on our team, name, company,
email, LinkedIn, talk title, abstract (markdown), short bio (markdown), headshot (required since 2026-12-14, co-speaker too).
The headshot is uploaded untouched and arrives attached as **`<Name>.<original extension>`** (10 MB max); everything is
posted as JSON to `fasttrack_form_url`.

- Template `_event_template/_templates/fasttrack.html` (standalone, noindex, not in the sitemap, identical in all
  three repos); facts come from `fasttrack_event` built in `_event_template/_build/generate.py` (subset of the
  onboarding facts). Backend `llmday/_build/fasttrack-form.gs` (kept in the llmday repo, its own Apps Script
  deployment "Fast track"); URL in `home/metadata.yml` -> `fasttrack_form_url`.
- The email is organizer-facing: From `mark@<brand>` To that alias, Reply-To the speaker (who is NOT copied), Cc only
  the outreach route when the team member is recognised: Miko/Mark/Aleksandra -> `aleksandra@sreday.com`, Anna/Blanka/Sylwia -> `anna@<brand>` (for PEC: `anna@llmday.com`),
  Petras/Magdalena/Emilia -> nobody extra. Unrecognised names add no Cc. The alias table (nicknames, typos via
  edit distance) lives in the `.gs`; the page fetches it for the live hint. Body format mirrors Anna's outreach
  mails: red heading, invited-by line with the form URL, then a Name/Email/Organization/LinkedIn/Talk Title/Talk Abstract/Bio table. Subject `<Name> - Fast Track - <Event>`. Headshot optional.
- Guards: honeypot, 30 submissions/day, 5 MB per attachment, LinkedIn host check, links pinned to the brand domain.

## Speaker invitation + sponsor onboarding (hidden pages)

`/<event>/invitation/` (an organizer sends a speaker an official "invitation to speak" letter, same passphrase as onboarding)
and `/<event>/onboardsponsor/` (after a sponsor signs: toggle the opportunities they bought, the script sends one
"Info for sponsors" email) follow the same pattern: standalone templates in `_event_template/_templates/`, facts built
in `_event_template/_build/generate.py` (`invitation_event`, `sponsor_onboarding_event`), backends
`llmday/_build/invitation-form.gs` and `llmday/_build/sponsor-onboarding-form.gs`, URLs `invitation_form_url` /
`sponsor_onboarding_form_url` in `home/metadata.yml`.

## Hidden /status/ page + data checks

`home/_build/generate.py` renders `/status/` (noindex, not in the sitemap): confirmed talks vs 12 slots per track
(`tracks:` in the event `metadata.yml`), sponsors minus the `partners.yaml` categories, a time-sensitive health pill,
and "Data checks" - problems in `talks.csv` / `metadata.yml` / sponsor logos found at build time. The same checks are
printed in every build log and, on GitHub Actions, become inline annotations + a job summary. They never fail the build.
PEC is not a sister brand of the other three sites, so the page shows no cross-brand buttons.

## Hello deck (hidden page)

Every event gets `/<event>/hello/`: the opening slides for the venue screen (after the PLATFORMday Austin 2026 deck).
Open it on the presenting laptop, press **Fullscreen** (or `F`), then use a clicker, the arrow keys, PageUp/PageDown or a click.

Slides: Hello <city> (logo, the site's 404 mascot, QR to the event page, WhatsApp + LinkedIn QRs, the city panorama, the
site's Montserrat/Roboto), Meet our team, Share the love, Sponsors & partners (`sponsors:` in metadata.yml, in that order,
a pill sized to its logos), Other brands (Conf42 last), Open source (cfp.ninja, Reliaburger), each sister brand's upcoming
events on a dotted world map in its own colours (not PEC: `tour: false`), then this brand's own roadmap
(with its mascot sticker), and last its QR code with the splash cards (`photo_url`) of its next 3-5 events.

- Built by `_event_template/_build/hello.py` + `_templates/hello.html` (identical in sreday, llmday, platformday, PEC).
  The QR codes are inline SVG made at build time; nothing per event to type.
- `hello-deck/` at the repo root (identical in the four repos): `hello.yaml` (team, WhatsApp link, brands with logo,
  mascot, colours and site), team photos and brand images. Change it in all four repos.
- The sister brands' events come from their published `metadata.yml` (cached 30 min in `.cache/hello-sisters.json`;
  `SKIP_HELLO_FETCH=1` or `SKIP_CFP_CHECK=1` builds offline from the cache). An event only shows once its date is today or later.
- Tentative events (planned, not on the sites yet) are `tentative:` entries per brand in `hello.yaml` (city + month): grey
  dots with the month only, dropped once a published event has the same city and month. The map (`hello-deck/brands/world-dots.png`, drawn by
  `hello-deck/tools/make_world_dots.py`) places each city from `cities:` in `hello.yaml` - a new city needs its coordinates
  there (the build warns). One pin per city with all its dates; arcs in date order; "Many more to be announced soon!" below.
- noindex, not in the sitemap; a failure prints `WARN hello` and never stops the build.

### Live schedule

Every event gets `/<event>/live/`: the schedule as it happens, for a screen at the venue (Marek 2026-11-02).
- What's on now in every room (a keynote alone gets the whole screen), a progress bar with the minutes left, what's
  next per room, a shared break as one big card, the next break and the wrap-up in the footer. Before the day: a
  countdown and the first five items; after: "That's a wrap". Full-screen button (or the F key).
- Built by `_event_template/_build/live.py` + `_templates/live.html` (identical in sreday, llmday, platformday, PEC)
  from the same `talks_by_tracks` as the Schedule, so it always matches it; multi-day events get each day's date.
- Runs on the viewer's clock (absolute times, any laptop time zone) and re-reads itself every 5 minutes, so a deployed
  schedule change shows up without a reload. `?at=10:40` (or `?at=2026-11-02T10:40`) runs it from that event time,
  for trying it out.
- noindex, not in the sitemap, not built for past/ events; a failure prints `WARN live` and never stops the build.
