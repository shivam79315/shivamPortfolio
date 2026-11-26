# Hyperframes Composition Brief: Shivam — Full-Stack Portfolio

## Objective
Create a short, polished personal-brand launch video for Shivam's portfolio site.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080
- Duration: 20 seconds

## Source Material
- Project root: `C:\Projects\Portfolio`
- Primary files read: `index.html`, `src/mock.js`, `src/pages/Portfolio.jsx`, `src/components/Hero/Hero.jsx`, `src/components/Hero/HeroContent.jsx`, `tailwind.config.js`
- Product name: Shivam (personal portfolio)
- Tagline / strongest claim: "I Build Web Products From Idea to Production." / "Full-Stack Web Developer · 3+ Years Experience"
- Key UI or visual moment to recreate: the 3D hero workspace (desk, laptop, floating skill-icon cards) with its soft blue radial ambient glow, from `src/components/Hero/`
- Copy that must appear verbatim:
  - "Shivam"
  - "I Build Web Products From Idea to Production."
  - "Full-Stack Web Developer · 3+ Years Experience"
  - "E-Commerce Platform" — "Full-featured online store with payment integration, inventory management, and admin dashboard."
  - "Photofolio" — "Collaborative project management tool with real-time updates, team chat, and task tracking."
  - "Movieflix" — "Custom WordPress theme with advanced features, SEO optimization, and performance enhancements."
  - "50+ APIs shipped"
  - "github.com/shivam79315"

## Creative Direction
- Tone preset: polished
- Creative direction: quiet, confident personal-brand reel for recruiters/clients — no jokes, no hype language.
- Interpretation: fewer scenes, longer holds, soft crossfades/slides, restrained SFX, calm pacing, no hard cuts or chaotic energy.
- Angle: The site itself is the demo — lead with the one visual nobody else's portfolio has (the 3D workspace hero), then prove the skill behind it with real stack icons, real shipped projects, and one concrete number from real experience.
- Hook: "Shivam" slams onto a blue-50→white gradient, tagline fades up beneath it.
- Outro / punchline: "Shivam — Full-Stack Web Developer" over "github.com/shivam79315".
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign — stay inside the site's real blue/white/gray palette

## Visual Identity
- Background: white `#ffffff`, gradient wash from Tailwind `blue-50` (`#eff6ff`) to white
- Text: `text-gray-900` (`#111827`) headings, `text-slate-500` (`#64748b`) secondary copy
- Accent: Tailwind `blue-600` (`#2563eb`); ambient hero glow `rgba(147,197,253,0.30)` radial
- Display font: system UI sans-serif (project uses Tailwind's default stack, no custom webfont)
- Body font: same system sans-serif stack
- Visual references from the project: the Hero 3D workspace scene and its ambient glow layers (`src/components/Hero/Hero.jsx`), the skills grid grouping in `src/mock.js` (Frontend/Backend/CMS & Tools/Database), the three real project cards in `src/mock.js`

## Storyboard
Use the storyboard in `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Hook — 3s — "Shivam" slams in, tagline fades up beneath
2. Reveal — 4s — 3D hero workspace centerpiece, lower-third tagline
3. Highlight: Stack — 5s — tech icons arrive grouped by category (Frontend/Backend/Database/Tools)
4. Highlight: Real Work — 6s — 3 real project cards, then a "50+ APIs shipped" stat card
5. Outro — 2s — "Shivam" / "Full-Stack Web Developer" / "github.com/shivam79315"

## Audio
- Audio role: sparse professional accents over a steady clean bed
- Audio arc: bed fades in under the hook, holds low (~0.30) through the middle scenes, fades out under the outro card
- Music: `assets/music/happy-beats-business-moves-vol-12-by-ende-dot-app.mp3` (already copied into `composition/assets/music/`)
- Music treatment: fade in 0–0.6s, hold ~0.30 volume, fade under the final second of the outro
- Music cue guidance: bundled preset at `.claude/skills/brag/assets/music/cues/happy-beats-business-moves-vol-12-by-ende-dot-app.music-cues.{md,json}` (relative to the skill directory printed when `hyperframes-cli`/`brag` loaded). Target one strong cue near the Scene 1→2 transition (hero reveal) and one near the outro logo landing; let Scene 3/4 sequential reveals ride the plain beat grid instead of strong cues.
- Audio-reactive treatment: subtle — Scene 2's hero ambient glow may breathe slightly with music RMS. No waveform/equalizer visuals, no strobing.
- Audio-coupled moments:
  - Scene 3, first tech icon — soft drop-in accent
  - Scene 4, first project card — soft card-slide accent
  - Scene 5, logo/outro settle — one gentle bell/bong accent, let it ring under the fade
- SFX selection guidance: minimal but present (2-3 hits total per the polished tone table); nothing aggressive; safe families are `interface/drop_*` for icon/card pop-ins and `interface/bong_001` or `impact/impactBell_heavy_*` for the outro accent — pick exact files/timestamps against the implemented animation.
- SFX analysis guidance: consult `<skill-dir>/assets/sfx/sfx-analysis.md` and prefer low/medium HF-risk files since this is a polished, repeated-moment context.
- Exact SFX choice: Hyperframes should choose exact filenames, timestamps, density, and volume based on the implemented animation.
- Audio files: copy the chosen music (already in `composition/assets/music/`) and any selected SFX into `composition/assets/sfx/...` before referencing them.

## Hyperframes Instructions
Load the composition-building Hyperframes domain skills — `hyperframes-core` (composition contract + `data-*` timing), `hyperframes-animation` (motion), `hyperframes-creative` (design spec, beats, audio-reactive), `hyperframes-keyframes` (seek-safe keyframes), and `hyperframes-cli` (lint/check/render). `/brag` is its own workflow: do not enter the `hyperframes` entry-point intent interview and do not route into its generic promo/launch-video workflow. Prefer native Hyperframes conventions over anything in `/brag`.

Requirements:
- Show at least one real UI, copy, or visual element from the source project (the 3D hero scene, the real skills list, the three real projects, the real "50+ APIs shipped" stat).
- Keep all text readable in the final render — respect the reading-time floors from `step-2-plan.md` (short label ~0.8s settled; sentence ~0.3s/word).
- Keep the video within 15-25 seconds (target 20s).
- Include the planned music/SFX layer — not disabled, not documented as silent.
- Treat the audio notes above as guidance, not a fixed cue sheet; choose exact SFX after the visual animation exists.
- Treat music cue metadata as an optional timing hint; ignore cues that hurt readability, pacing, or the story. Use at most 1-3 strong cue locks in this 20s video.
- Do not fabricate a live URL — the only link shown must be "github.com/shivam79315" exactly as given above.
- Do not modify any file under the project's `src/`, `public/`, or other website source directories — this composition is a separate, self-contained recreation under `brag-output/composition/`, not a capture of the running site.
- Run `hyperframes check` before render — it is brag's single gate.
