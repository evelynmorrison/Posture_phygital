# Website mock-ups: handoff

This note is for building the EMA website from the mock-ups in this folder. Both mock-ups are single, self-contained HTML files: open them in a browser to see them, and read the source for the details.

| File | What it is | Live preview |
| --- | --- | --- |
| `docs/user-flow-mock.html` | The website's screens and flow, from sign-up to the dashboard. A plain wireframe: no branding. | https://claude.ai/artifact/6aj5y6D5ktWqunm6UcNUGL |
| `docs/posture-art-mock-red.html` | Posture art, the chosen version (gold to red). | https://claude.ai/artifact/6sCQ8aTLJnMX2nZjHWFMZ4 |

The preview links only open for people they have been shared with. The files in this folder are the source of truth.

## 0. Build on the existing site

The site already exists in this repo: https://posture-buddy.pages.dev. It runs on Cloudflare Pages with no build step: plain HTML and ES modules in `src/`, a D1 database, and the data API in `functions/api/data/`. The mock-ups add to it rather than replace it.

| Mock-up | Already in the repo | What's new |
| --- | --- | --- |
| Setup: camera, calibrate, start session | `index.html` and `chrome.html` (the companion) already do this. | Mostly the look and the sign-up wording. |
| Session in progress, movement breaks | `chrome.html` / `src/companion.js`: floating blob, breaks every N minutes, Start break / Snooze / Skip. | Character choice (jelly blob, metaball, dandelion) and the break settings from the mock's Customize screen. |
| Dashboard | `dashboard.html` / `src/dashboard.js` is the researchers' study dashboard: every participant, behind the study key. | A personal dashboard for one user: posture art, percent in range, breaks taken, insights, streak. It can read the same companion session files. |
| Sign-up, accounts, friends, social feed | Not built. Users today are participant IDs plus a shared study key. | Real accounts and login, profile and goals storage, friends and comments. This is the largest new piece of backend work. |

The mock-ups are written the same way as the site (one HTML file, plain JS), so their code can move into `src/` modules directly.

**Deploying:** `./deploy.sh` publishes the committed files of whatever branch is checked out, `docs/` included. Deploying from this branch puts these mock-ups on the public site at `/docs/...`. That is harmless, but worth knowing.

## 1. User flow (`user-flow-mock.html`)

- **Routing:** hash routes, one `<section class="view" id="v-NAME">` per screen.
- **Screens, in order:**
  - Sign-up: `#home`, `#login`, `#account`, `#posture` (what good posture looks like), `#goals`.
  - Customize: `#breaks` covers movement breaks, character choice and the dashboard score setting.
  - Setup: `#device`, `#camera`, `#calibrate`, `#start`.
  - Use: `#session`, then `#dash`.
- **Flow map:** `#flow` shows every screen on one page.
- **Dashboard (`#dash`):** three tabs.
  - **Home:**
    - "EMA right now" card with camera on/off, calibrate, and start/end session.
    - Streak ring.
    - Day / Week / Month toggle, driving posture art, percent in range, breaks taken and insights.
  - **Social:** add friends, plus a feed of friends' posture art with comments.
  - **Your settings:** the Customize options plus goals.
- **Sample data:** every number on the dashboard is made up. Things the copy relies on:
  - In range means a score of 75 or more (`BAD` in `src/companion.js`). 100% is the user's calibrated best.
  - For week and month, breaks are shown as an average per hour.
- **Styling:** none yet. Apply the EMA brand: Avenir Next (Nunito Sans on the web if Avenir isn't licensed), pastel palette, Halo logo. Evelyn has the brand kit.

## 2. Posture art (`posture-art-mock-red.html`)

### What it is

A long exposure of the EMA dandelion over one working day, in the style of Gilbreth's chronocyclegraphs:
- Every 30 seconds the stem is drawn as a streak of light from one fixed base.
- Upright time builds a gold column.
- Leans fan to the sides.
- Trunk slumps hook over and droop.
- Every 5 minutes the seed head is drawn: open when the shoulders are relaxed, folded into a bud when they are raised.
- Colour follows the posture score: gold at 90 and above, amber around 75, red at 40 and below.

The page's "For the engineer" section has more detail.

### Code layout (all in the one `<script>`)

- **`stem(trunk, tilt, head, sway, stretch, shoulder, rot)`** is a port of `plant()` in `src/ema.js`. It returns:
  - the stem polyline,
  - the head centre,
  - the 16 seed tips.

  Keep its constants in sync with `src/ema.js`: `DROOP_DIR`, `RIGHT0`, `TOWARD0`, `NOD_DIR`, `MAX_TILT` 50°, the 190° droop, the 85° nod, and `fold = 0.62 * shoulder`.
- **`genDay(seed, q)`** generates sample data only. Replace it with real data (section 3).
- **`draw(canvas, day, opt)`** is the renderer. Lift it as it is. It draws:
  - the grid studio,
  - the additive light layer,
  - bloom,
  - labels,
  - the timeline strip,
  - grain.

### The `day` object `draw()` expects

`N = 2880` samples, one every 10 s from 9am to 5pm. Every array is indexed by sample.

| Field | Meaning |
| --- | --- |
| `s[i]` | Posture score, 0 to 1 (0.75 = in range). |
| `away[i]` | True when the person is out of view. Nothing is drawn. |
| `brk` | Sample indices where a movement break started. |
| `st[i]` | The result of `stem()` for that sample. |
| `tr[i]`, `so[i]` | Smoothed trunk and shoulder deviations, 0 to 1. Used for the labels. |
| `pct`, `desc` | Percent in range, and the caption words. `desc` is for sample days only. |

## 3. Making posture art real

Most of the data is already saved. Each companion session writes `companion_<date-time>_<mode>.jsonl` to the study storage (D1 via `functions/api/data/`). It holds one row a second with:
- the pipeline's study fields (`src/pipeline.js` `FIELDS`): `trunk`, `lateral`, `head`, `protraction`, `elevL`, `elevR` and more;
- `present`;
- `live_score`;
- `break` (1 while EMA is asking, 2 while on a break);
- break events.

To turn those rows into the art's inputs, reuse the app's own mapping:
1. `toEma()` in `src/ema.js` converts the study fields to EMA scores.
2. The deviation `dev()` in `src/ema.js` (ideal 90, worst 30) turns those scores into 0 to 1 deviations.
3. Assemble the stem inputs from them:
   - trunk deviation → `trunk`;
   - side deviation × `MAX_TILT` × the sign of `lean` → `tilt`;
   - head deviation → `head`;
   - shoulder deviation → `shoulder`.
4. Smooth them the way EMA does (`MOTION` in `src/ema.js`), so the art matches what the person saw.

Then build the arrays above and call `stem()` per sample. One row every 10 seconds is enough. A day of real data replaces `genDay()`.

Two smaller points:
- **Several sessions in a day:** a day can contain more than one session. Join them, with the gaps as `away`.
- **Session times:** these won't always be 9am to 5pm, so set `N` and the strip labels from the actual time span.

**Privacy:** the art is drawn from these numbers only. No video or images of the person are stored or used.

## 4. Where it goes on the website

- **Dashboard › Home › "Today's posture art"** (`#art` in the flow mock):
  - **Day:** one large image.
  - **Week:** 7 small ones.
  - **Month:** about 30 small ones.

  For thumbnails, draw with `{every: 6}` and no labels or strip. Better still, render each finished day once and cache the image.
- **Social › Friends' posture art:** the same image per friend per day.
- `draw()` is heavy for a large grid: about 3,000 stems plus bloom per image. Render small images once, not on every resize.

## 5. Open items

- **Images:** Evelyn has flagged that the website will need around 10 different images. The list is still to be decided.
  - Already made, in Evelyn's brand kit: a brain illustration and a hands illustration (transparent PNGs), and the Halo logo files.
  - Posture art for any sample day can be exported from the mock-up.
- **Brand exception:** the EMA brand palette avoids red. Red in the posture art is a deliberate exception.
- **Which version:** an earlier white-light version of the posture art exists. Red is the chosen design.
