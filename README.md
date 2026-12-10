# Human-Centered AI LAB

Bilingual website for Human-Centered AI LAB at the Global Institute of Future Technology, Shanghai Jiao Tong University.

Website: https://sivan666666.github.io/hcai-lab/

## Editing

- `app.js`: bilingual text, member directory, navigation and page templates.
- `publications.js`: publication information and resource links.
- `style.css`: layout and visual styles.
- `assets/`: website images and videos.

GitHub Pages publishes the root of the `main` branch. Push changes to `main` to update the website. `.nojekyll` keeps this a plain static site.

Preview locally with `python3 -m http.server 4173`.

Research figures and videos belong to their respective authors. Institutional branding belongs to Shanghai Jiao Tong University and its Global Institute of Future Technology.

Research papers use the four categories in `publications.js`; homepage selections are configured in `app.js`. News photos open in a dismissible in-page dialog.

The StairMaster highlight is an 11-second excerpt (00:00–00:11) of the official project video at https://sivan666666.github.io/StairMaster/static/videos/submit_video3.mp4, encoded at 1280×720 without audio for muted looping playback.

The I2O2I-Nav highlight is a 30-second excerpt (01:32–02:02) of https://i2o2i-nav.github.io/assets/videos/navigation-demo.mp4. It shows the project’s trajectory-following demonstration, not a MODULAR-Agent evaluation rollout; original playback-speed labels are retained. `researchVisible: false` hides a paper only from Research while allowing homepage highlights.

The header logo retains the red/black, two-line composition selected at https://chatgpt.com/s/m_6b17f8d6c90c8191a04eaa37ac09b103. Its typography was subsequently rounded with Nunito (800/500), rendered as vector outlines in `assets/hcai-logo.svg`; the font and OFL license are in `assets/fonts/`. Institutional and lab marks share a responsive visual height.

The homepage 3DGS section uses the complete user-provided `AAAI 2027-TRACE-GS.mp4` (240 seconds) and `ECCV2026-GeoV2V.mp4` (89 seconds) from `/home/sivan/Documents/lab_pr/归档`. Both are remuxed with faststart, retain their original 1920×1080 video, and play muted on a loop. Titles and resource links reuse the existing publication records; filenames alone do not change publication metadata.

Video2DoorTraversal uses `video2door-overview-cropped.mp4`: its constant 54-pixel top and bottom letterbox bars are removed (1728×1080 → 1728×972, 16:9). Full duration, content width and original audio are retained; the same cropped asset is used by the carousel and Manipulation highlight.

The contact page NeoWa photo is sourced from https://neowa.ai/assets/hero-robot.webp?v=20261202 and resized without cropping to 960×540. Its original NeoWa branding is retained, and the image links to https://neowa.ai/.

The active I2O2I-Nav clip is `i2o2i-navigation-trimmed.mp4`: the first 7 seconds of the previous 30-second excerpt (all of its x8 segment) are removed. The remaining 23 seconds retain the original x2 and real-time speed labels.

The active Video2DoorTraversal clip is `video2door-demo.mp4`: title frames 3–53 (00:00.100–00:01.800) and four-panel demonstration frames 183–640 (00:06.100–00:21.367) from `video2door-overview-cropped.mp4`. It omits the “No Human Demonstration” slide, Related Works, and Our Pipeline sections; the 16:9 border-free image and demonstration's final result overlay are retained. Both the carousel and project row use this edit. Original longer assets remain as editing sources.
