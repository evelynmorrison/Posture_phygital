# Website mock-ups: handoff

This note is for building the EMA website from the mock-ups in this folder. Both mock-ups are single, self-contained HTML files: open them in a browser to see them, and read the source for the details.

| File | What it is | Live preview |
| --- | --- | --- |
| `docs/user-flow-mock.html` | The website's screens and flow, from sign-up to the dashboard. A plain wireframe: no branding. | https://claude.ai/artifact/6aj5y6D5ktWqunm6UcNUGL |
| `docs/posture-art-mock-red.html` | Posture art, the chosen version (gold to red). | https://claude.ai/artifact/6sCQ8aTLJnMX2nZjHWFMZ4 |

The preview links only open for people they have been shared with. The files in this folder are the source of truth.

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

Log one row per 10 seconds during a session:
- the smoothed deviations EMA already keeps in `sm`: `trunk`, `tilt`, `head`, `shoulder`;
- the live score;
- whether the person is present.

Also log the movement breaks the companion records.

For a day, build the arrays above from those rows and call `stem()` per sample. A day of real data replaces `genDay()`. Session times will not always be 9am to 5pm, so set `N` and the strip labels from the actual session span.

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
