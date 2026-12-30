# Science Made Visual — YouTube Configuration

## Channel
https://www.youtube.com/@ScienceMadeVisual

## Playlists
- Medications (public): https://youtube.com/playlist?list=PLNrMcS-BlJSAmRJvX6ASfMua8TGc0dV-u
- Pharmacy Leadership (public): https://youtube.com/playlist?list=PLNrMcS-BlJSD9ln4zuPqepJMa-X3svrkp

## How to add a new video
When Danny says "new video" or "add latest video":
1. Fetch the relevant playlist URL above to get the latest video IDs and titles.
2. Compare against the `SERIES.medications` or `SERIES.leadership` array in the `<script>` block near the bottom of `index.html`.
3. Add a new `{ id: 'VIDEO_ID', title: 'Episode Title' }` entry to the appropriate array.
4. If it's a new series entirely, add a new array to `SERIES`, a new `<section>` following the pattern of `#medications`/`#leadership`, a container `<div class="series-grid" id="yourSeriesGrid"></div>`, and a `renderSeries('yourSeriesGrid', SERIES.yourSeries)` call.
5. Commit and push to `main` — GitHub Actions redeploys automatically.

## Videos currently on site

### Medications
- `_06TcN-B6sw` — Episode 1: How Do Calcium Channel Blockers Work
- `EvnCz4aHabw` — Episode 2: How Do Statins Work
- `zIMnScXuXqw` — Episode 3: Allergic to Penicillin? Meet the Macrolide Antibiotics
- `jQhUiEYLv5M` — Episode 4: How Do GLP-1 Weight-Loss Jabs Actually Work
- `1_SOTHTNIhA` — Episode 5: How Co-careldopa Actually Works
- `Qw4OejeOuIk` — Episode 6: SGLT2i's — The Diabetes Pill That Made a Room of Cardiologists Gasp
- `TII6ds7Qd-s` — Episode 7: SSRIs & SNRIs Explained by a Pharmacist
- `78j6NRIsgrM` — Antidepressants: The Myths vs Studies & What the Evidence Actually Says
- `jI_DpCFIp78` — Episode 9: How Oxycodone Works (added 6 Dec 2026)
- `RCem4QFmMmA` — Episode 10: How Morphine Actually Works (added 6 Dec 2026)
- `lE3ypP4lx14` — Episode 11: How Inclisiran Actually Works (added 30 Dec 2026)

### In the Apps section, not the film wall
- `o9mJMkaXnAw` — Pharmacology Is a Road Trip (app promo Short, added 15 Dec 2026): the `film` of Pharmacology Made Visual in `APPS`

### Pharmacy Leadership
- `UFZdjqLfsf4` — Pharmacy & Healthcare Leadership - A new series!
- `_Fe_4-XbOUo` — Clinical leadership: using the expertise around you
- `W9Z2ybj7LxE` — How to retain senior clinicians
