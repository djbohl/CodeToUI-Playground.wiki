# Roadmap

Status of the build. ✅ done · 🚧 in progress · ⬜ planned

## Done

- ✅ Single-screen editor + live preview + file-watch sync (echo detection,
  non-destructive conflict handling).
- ✅ Multi-screen, Global CSS, device sizes, `data-proto-id` pipeline.
- ✅ Overview board.
- ✅ Preview UX: device framing, zoom/pan, editor hide, pop-out window.
- ✅ Link mode + Play mode: navigate/overlay, Back/Home targets, flash hotspots,
  instant/dissolve/slide transitions.
- ✅ Packaging: Electron desktop app (unsigned) for macOS/Windows.
- ✅ Arcade/pixel theme + light/dark.
- ✅ Projects: multiple projects, switch/create/delete.
- ✅ Pixel pet: up to 2 stacked pets, context-aware tips, rehoming.
- ✅ Color tool: picker + multi-stop linear/radial/conic gradients, clipboard.
- ✅ Add/delete pages; Save button + auto-save toggle.
- ✅ Export: standalone prototype `.html`, code `.zip`, PDF, per-page selection.

## In progress / planned

- 🚧 **Export pipeline (headless)** — PNG per screen, mockup frames
  (light/dark desktop, phone…), GIF and MP4 walkthroughs. Needs Puppeteer
  (headless Chromium); MP4 also needs ffmpeg.
- ⬜ Transitions in the standalone prototype player (currently instant).
- ⬜ Pixel-pet sprites, then enable the "Pixel pet" hatch option (currently
  "coming soon") and swap the emoji placeholders.
- ⬜ `data-goto="Screen"` raw-HTML shortcut as a code-first link equivalent.

## Pet principle

Pets are **rehomed, not discarded** — replacing a pet shows it going to a new
home, never a delete.
