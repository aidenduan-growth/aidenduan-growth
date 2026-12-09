---
name: figurelabs-ui-mg-animation
description: >-
  Use for any FigureLabs MG animation in native macOS Swift (60fps, 24 Mbps
  H.264). Part A: crisp 1920×1080 landscape UI motion-graphics product demos,
  Quick Start walkthroughs, interactive canvas/flowchart/plot demos, cross-app
  PPTX editing flows, seamless infinite showcase galleries. Part B: editorial
  9:16 (1080×1920) text-to-video / scientific animation showcase ads with top
  wordmark, hero video, Reference keyframes and scrolling Prompt copy,
  multilingual (EN, zh-TW, KO, zh-CN, JA), original audio preserved.
---
# FigureLabs MG Animation Skill (UI motion graphics + 9:16 text-to-video showcase)

This skill combines two FigureLabs video workflows. Pick the part that matches the job:

- **Part A — UI Motion Graphics (1920×1080 landscape)**: code-built product UI demos, Quick Start walkthroughs, canvas/flowchart/plot editing demos, PPTX editing flows, seamless showcase walls.
- **Part B — Text-to-Video Showcase (1080×1920 vertical, 9:16)**: turn a scientific animation clip into a vertical editorial showcase ad with top wordmark, hero video, Reference keyframes and scrolling Prompt copy, multilingual.

Both parts render in native macOS Swift at 60fps, 24 Mbps H.264.

## Package location
All files live in this folder (`skills/figurelabs-ui-mg-animation/`):
- Part A files: `README.md`, `references/`, `examples/`, `scripts/`.
- Part B files: `t2v-showcase/templates/render_ad.swift` and `t2v-showcase/assets/logo.png`. The two `logo.png` files are identical.

**Environment note:** both Swift renderers target macOS (CoreGraphics, AVFoundation, WebKit) and require `swiftc`.

---

# Part A — UI Motion Graphics (1920×1080)

## UI Motion-Graphics Animation Skill (Native macOS Swift · v2)

Produces deterministic, Apple/Linear-grade `1920×1080`, `60fps`, `24 Mbps` H.264 UI motion-graphics videos directly in native macOS Swift (`CoreGraphics` + `CoreText` + `AVFoundation`), eliminating blurry screen recordings and external `node`/`ffmpeg` dependencies.

## Core Principles

1. **Code-Built UI, Raster Assets Only**: Draw all UI frames, toolbars, buttons, icons, dropdowns, modals, selection handles, cursors, ripples, and smart guides procedurally in Swift. Load external images only for brand marks, artworks, scientific figures, plots, or style cards.
2. **Match the Communication Goal**:
   - For **product workflow walkthroughs**, build faithful, simplified, proportionally balanced UI with zero peripheral clutter (omit decorative mascots, noisy unused ribbon buttons, or unrequested corner zoom widgets).
   - For **pure catalog / library showcases** (e.g., Style Library, Template Wall), skip fake UI chrome and cursors completely—showcase supersampled artwork cards in a calm, mathematically seamless infinite marquee loop.

## End-to-End Workflow

### 1. Gather Visual References & Assets
- Inspect the user's screenshots, reference videos, and figure/style assets via `read_file`.
- Copy external assets into `<project>/assets/`.
- **SVG Assets**: Never rasterize SVGs with `qlmanage` (it crops wide SVGs into `1:1` squares). Always run the bundled WebKit rasterizer to preserve exact native `viewBox` ratios:
  ```bash
  swift scripts/svg2png.swift <input.svg> <output.png>
  ```

### 2. Choose an Archetype & Lock the Storyboard
Consult [Scene Archetypes](./references/scene-archetypes.md) to select the closest blueprint:
1. **Workbench & Mode Switch** (`5.5–6.5s`)
2. **Prompt / Upload → AI Generation Reveal** (`5.5–8.2s`)
3. **Interactive Canvas / Flowchart / Plot Editing** (`6.8–8.5s`)
4. **Export Dropdown & Zero-Occlusion Completion** (`5.5–6.5s`)
5. **Cross-App Export → Layered Editing (e.g., PPTX → PowerPoint)** (`7.5–8.5s`)
6. **Pure Seamless Infinite Showcase Wall** (`10.0–16.0s` exact periodic loop)

Define explicit timestamp constants (`tClick...`, `tTypeStart`, `tSend`, `tRevealEnd`) at the top of the renderer so timing adjustments take seconds.

### 3. Build the Native Swift Renderer
Follow [Swift Renderer Patterns](./references/swift-renderer-patterns.md) and inspect the closest working example in `./examples/`.
Always support two CLI modes in `<project>/render_<scene>.swift`:
- `--preview`: renders 6–10 keyframe PNGs + a tiled `contact_sheet_<scene>.png` into `<project>/preview/`.
- Default (no flag): encodes the full `1920×1080`, `60fps`, `24 Mbps` H.264 MP4 into `<project>/output/`.

Compile and preview:
```bash
swiftc -O render_<scene>.swift -o render_<scene> && ./render_<scene> --preview
```

### 4. Mandatory Visual Quality Gates
Never deliver a video without passing **both** gates:
1. **Gate 1 — Preview Keyframes & Contact Sheet**: Inspect `contact_sheet_<scene>.png` and critical transition/edge frames via `read_file`. Verify:
   - Optical vertical alignment of all icons and text (`CTFontGetCapHeight`).
   - Zero lingering hover pills after exiting a control or sub-mode.
   - Zero internal alpha bleed on animated popovers/modals (use offscreen unified sheet compositing).
   - Zero occlusion of chart axes, labels, or primary figures by toast cards or tooltips.
   - Clean `00:00` poster frame (no mid-drag chips crossing headers).
2. **Gate 2 — Final MP4 Playback Inspection**: Run `./render_<scene>`, copy the finished MP4 to `~/Desktop/` (when delivering directly to the user), and inspect the encoded `.mp4` end-to-end with `read_file` to verify pacing, smooth transitions, and clean resting/loop frames.

### 5. Deliver
Provide clickable `file://` links to the final `.mp4` (Desktop + `output/`), `contact_sheet_*.png`, and `.swift` source file, plus a concise summary of the animated beats.

## Non-Negotiable Visual & Motion Standards

1. **Optical Vertical Centering**: Always center text using `CTFontGetCapHeight`, never typographic bounding-box height.
2. **Offscreen Unified Sheet Compositing ("套娃")**: Render any animated popover, dropdown, modal, sidebar, or app window into its own offscreen `CGContext` at `100%` opacity, then composite that single `CGImage` with unified `alpha`, `scale`, `translate`, and outer shadow.
3. **Pre-Baked Static Shells & Sprites**: Bake static backdrops and moving card sprites (including shadow bleed padding) once at startup so 500–960 frames of 1080p60 encode in `3–6s`.
4. **Zero Width-Jump Morphing**: When tabs, badges, or submit pills change width (`↑` ↔ `✦ 202 ↑`), interpolate both `x` and `width` smoothly via `lerp`.
5. **Curved Bézier Cursor & Tactile Clicks**: Move pointers on quadratic Bézier arcs with `easeInOutCubic`; pair clicks with cursor dip (`0.86`), button dip (`0.95`), double-ring expanding ripples, and strictly bounded hover windows (`tEnter <= t < tClick + 0.15`).
6. **C²-Smooth Reveals (Zero Line Crawl)**: Reveal high-contrast scientific diagrams with ONE monotonic `easeOutQuart` curve settling cleanly to `0` velocity—never chain a tiny secondary zoom drift.
7. **Broadcast Bitrate**: Encode H.264 High Profile at `24_000_000` bps (`24 Mbps`) with `AVVideoMaxKeyFrameIntervalKey: 120`.

## Bundled Scripts, References & Examples

- **Scripts**:
  - [scripts/svg2png.swift](./scripts/svg2png.swift) — Native `WKWebView` SVG → PNG rasterizer preserving exact `viewBox` aspect ratios.
- **References**:
  - [references/swift-renderer-patterns.md](./references/swift-renderer-patterns.md) — CoreGraphics/CoreText/AVFoundation primitives, offscreen compositing, pre-baking, loop math, layered cutouts, tokens, and pitfalls.
  - [references/scene-archetypes.md](./references/scene-archetypes.md) — 6 reusable storyboard blueprints.
- **Working Examples** (`./examples/`):
  - [examples/render_workspace_switch.swift](./examples/render_workspace_switch.swift) — Smooth gliding & width-morphing tab pills + submit pill morphing.
  - [examples/render_pptx_edit.swift](./examples/render_pptx_edit.swift) — Adaptive toolbar + offscreen dropdown + cross-app PowerPoint layered cutouts + smart alignment guides + live coordinate HUD.
  - [examples/render_style_library.swift](./examples/render_style_library.swift) — Pre-baked retina cards + dual-row opposing mathematically seamless infinite marquee wall.
  - [examples/render_flowchart_step2.swift](./examples/render_flowchart_step2.swift) — 60fps parametric diagram editing (palettes, node drag with live auto-routed connectors, synced X/Y & font sliders).
  - [examples/render.swift](./examples/render.swift) — Workbench prompt flow, popovers, and C² figure reveal.
  - [examples/render_step2.swift](./examples/render_step2.swift) — Canvas Region Redraw brush + Text Edit modal.

---

# Part B — Text-to-Video Showcase (1080×1920, 9:16)

## FigureLabs Text-to-Video Showcase Skill (9:16 Editorial · Native macOS Swift)

Transforms any scientific animation clip (`.mov` / `.mp4`) into a crisp `1080×1920`, `60fps`, `24 Mbps` H.264 vertical showcase video with **original audio preserved**, built directly in native macOS Swift (`CoreGraphics` + `CoreText` + `AVFoundation`) with zero external `ffmpeg` / `node` dependencies.

## Core Aesthetic Principles (Anti-AI-Slop Rules)

1. **Zero Small-Text Clutter**: Never add decorative SaaS pills, subtitle badges under the logo, video caption bars, tiny captions under reference thumbnails, `Fig. 1` / `Fig. 2` side labels, or bottom use-case tag pills (`Video Abstract` / `Conference Talk`). Keep strictly **4 visual elements**:
   - Top `FigureLabs` wordmark
   - Hero 16:9 scientific video frame
   - Lower-left `Reference` column (2 clean keyframe thumbnails)
   - Lower-right `Prompt` column (left-aligned scrolling storyboard prompt)
   - Plus a subtle `6px` progress bar along the very bottom edge.
2. **Warm Editorial Gallery Paper Palette (Default Light Theme)**:
   - Avoid harsh pure `#000000` black backgrounds unless explicitly requested.
   - Canvas: warm alabaster-to-stone vertical gradient (`#F7F6F2` → `#EFECE6`) with a whisper-soft warm radial studio highlight behind the hero video.
   - Brand wordmark (`FigureLabs`): deep editorial ink `#181A1F` (tinted via `ctx.clip(to:mask:)` from bundled `t2v-showcase/assets/logo.png`).
   - Accent color (section headings, timestamps, active reference border, bottom progress bar): burnished bronze `#9A6A2E` → warm gold `#C69553` (or harmonize the accent hue with the dominant warm/cool accent of the user's video while keeping high contrast on warm paper).
   - Body ink: slate `#474C57`; primary section headers (`STYLE`, `MECHANISM`): `#181A1F`.
3. **Symmetric Vertical Centering**:
   - Center the entire composition vertically on `1080×1920` (top margin `~228px` above logo, bottom visual margin `~220px` below the lower two-column grid) so the frame feels balanced and avoids mobile bottom-UI occlusion.
4. **Strict Two-Column Editorial Grid**:
   - Margins: `40px` left and `40px` right (`1000px` content width).
   - Left column (`x = 40`, width `468px`): `Reference` heading, subtle `1px` hairline (`width: 468`), and 2 flush-width 16:9 reference thumbnails (`468×263`, `cornerRadius: 12`, soft paper drop shadow). Active bronze rim smoothly transitions from card 1 to card 2 around the midpoint/key beat (`smoothstep`).
   - Gutter: `48px` (`x = 508..556`).
   - Right column (`x = 556`, width `484px`): `Prompt` heading, subtle `1px` hairline (`width: 484`), and **left-aligned** teleprompter-scrolling text with top/bottom fade masks matching the local background gradient.

## End-to-End Workflow

### 1. Inspect Source Video & Stage Project
- Inspect the user's uploaded video via `read_file` to understand its biological/scientific subject, visual phases, duration, and best 2 keyframe timestamps (`ref1` for initial state, `ref2` for peak interaction/mechanism).
- Create a self-contained project folder (e.g., `/Users/f/.gemini/antigravity/scratch/<project-name>/`):
  - Copy the source video to `assets/source.mov` (or `.mp4`).
  - Copy the bundled wordmark from this skill's `t2v-showcase/assets/logo.png` to `assets/logo.png`.
  - Copy this skill's `t2v-showcase/templates/render_ad.swift` to `render_ad.swift`.

### 2. Author Scientific Prompt Copy & Localizations
Write concise, publication-grade storyboard copy structured into:
- `STYLE` (visual rendering style)
- `MECHANISM` (core scientific phenomenon)
- 3 timestamped phases (`00:00 – 00:03`, `00:03 – 00:06`, `00:06 – 00:09` — adjust timestamps to match the actual clip duration).

**Line-Width Rule**: Every line must fit comfortably inside `484px` width with zero right-edge clipping:
- **English (`en`)**: `HelveticaNeue` `22pt` (`lineSpacing: 35`), max ~38–40 characters/line.
- **Traditional Chinese — Taiwan (`zh-TW`)**: `PingFangTC-Medium` / `PingFangTC-Semibold` / `PingFangTC-Regular` `22pt` (`lineSpacing: 38`), max ~19–21 CJK characters/line. Use authentic Taiwan terminology (`參考圖像`, `提示詞`, `毒殺型 T 細胞`, `辨識`, `介面`, etc.).
- **Korean (`ko`)**: `AppleSDGothicNeo-SemiBold` / `AppleSDGothicNeo-Regular` `22pt` (`lineSpacing: 37`), max ~20–23 characters/line (`참고 이미지`, `프롬프트`, natural Korean academic terminology).
- **Simplified Chinese (`zh-CN`) / Japanese (`ja`)**: If requested, add a `Lang` case using `PingFangSC-*` (`参考图像` / `提示词`) or `HiraginoSans-W5` / `W3` (`参考画像` / `プロンプト`).

### 3. Compile & Preview (Quality Gate 1)
Always compile and run `--preview` first:
```bash
swiftc -O -suppress-warnings render_ad.swift -o render_ad
./render_ad --lang en --preview
# Optional localizations:
./render_ad --lang zh-TW --preview
./render_ad --lang ko --preview
```
Inspect every generated `preview/contact_sheet*.png` with `read_file`. Verify:
- Symmetric vertical centering (top vs. bottom margin).
- Zero text clipping on the right edge of the `Prompt` column.
- Smooth top/bottom fade masks with zero visible color seam against the warm paper gradient.
- Crisp `Reference` thumbnails with smooth bronze active-border transition.
- Final keyframe (`~duration - 0.15s`) shows the last phase cleanly without cutting off.

### 4. Full 60fps Render & Playback Verification (Quality Gate 2)
Render full `1080×1920 @ 60fps` MP4s (automatically preserves original audio via `AVMutableComposition` + `AVAssetExportPresetPassthrough`):
```bash
./render_ad --lang en
./render_ad --lang zh-TW
./render_ad --lang ko
```
Inspect each rendered `output/figurelabs_t2v_ad_9x16*.mp4` with `read_file` to confirm smooth scrolling, audio preservation, and clean resting frames.

### 5. Deliver to Desktop
Copy verified MP4s to `~/Desktop/` when requested and return clickable `file://` links to the Desktop MP4(s), `contact_sheet*.png`, and `render_ad.swift`.

## Technical Gotchas (macOS Swift)

- **CoreText without AppKit**: Always use `NSAttributedString.Key(rawValue: kCTFontAttributeName as String)` and `kCTForegroundColorAttributeName as String` (and `kCTKernAttributeName as String` for tracking).
- **Optical Vertical Centering**: Compute text baseline from `CTFontGetCapHeight(font)`, never bounding-box height.
- **No `%s` with Swift `String`**: Use Swift string interpolation (`"frame\(suffix)_..."`), never `String(format: "%s", swiftString)` (which segfaults).
- **Flipped Shadow Offset**: Inside a top-down flipped `CGContext` (`scaleBy(x: 1, y: -1)`), downward shadows require a **negative** Y offset (`CGSize(width: 0, height: -14)`).
- **VideoToolbox Sandbox Note**: If `AVAssetReader` / `AVAssetWriter` fails with `kVTVideoDecoderMalfunctionErr (-12911)` in a restricted sandbox, run `swiftc` normally and execute `./render_ad` outside the restricted sandbox.

## Bundled Files

- **Logo Mask**: [t2v-showcase/assets/logo.png](./t2v-showcase/assets/logo.png) (official FigureLabs wordmark, black-on-transparent, tinted to `#181A1F` at render time)
- **Renderer Template**: [t2v-showcase/templates/render_ad.swift](./t2v-showcase/templates/render_ad.swift) (complete multi-language 60fps Swift renderer supporting `--lang en | zh-TW | ko` and `--preview`)
