# Brag Plan: Shivam — Full-Stack Portfolio

## What is this app?
A personal portfolio site for Shivam, a full-stack developer, built around an animated 3D desk/workspace hero scene (React Three Fiber + GSAP), a skills grid, a real work-experience timeline, and three shipped projects.

## The angle
Not a gimmick product — a personal brand reel. The angle is "the site itself is the demo": lead with the one visual nobody else's portfolio has (the 3D workspace hero), then prove the skill behind it with real stack icons, real shipped projects, and one concrete number pulled from actual experience (50+ APIs built at the current role).

## Hook (first 2-3 seconds)
Name "Shivam" slams onto screen over the site's blue-on-white gradient, tagline underneath: "I Build Web Products From Idea to Production."

## Key moments (the middle)
- The 3D hero workspace (desk, laptop, floating skill-icon cards) settling into frame with its native parallax/entrance motion — the strongest visual asset in the codebase.
- Tech stack icons arriving in a tight grid, grouped the way the site groups them (Frontend / Backend / CMS & Tools / Database) — React, Next.js, Node.js, Laravel, PostgreSQL, Docker, etc.
- Real project cards for E-Commerce Platform, Photofolio, and Movieflix, each with its real one-line description and tech badges.
- One real stat card: "50+ APIs shipped" (from the Suntech Infra role achievements) as a confidence beat before the outro.

## Outro / punchline
"Shivam — Full-Stack Web Developer" over github.com/shivam79315, clean hold, no URL fabricated beyond what's in the source (per user decision: use the GitHub profile as the link since no live deploy URL exists in the repo).

## User flow worth showing
none — landing-page only. This is a static portfolio with no app flow to demo; the strongest material is the 3D hero visual (see Key moments) plus real project/skill content.

## Tone
- Preset: polished
- Creative direction: quiet, confident personal-brand reel aimed at recruiters/clients — no jokes, no hype language, let the real work speak.
- Interpretation: fewer scenes, longer holds, soft crossfades/slides, restrained SFX, calm confident pacing. No hard cuts or chaotic energy.

## Format: landscape — 1920x1080
## Duration: 20s

## Visual identity (from the project)
- Background: white (#ffffff) with a blue-50 → white gradient wash (Tailwind `blue-50` ≈ #eff6ff)
- Accent: Tailwind `blue-600` (#2563eb), ambient glow `rgba(147,197,253,0.30)`
- Text: `text-gray-900` (#111827) headings, `text-slate-500` (#64748b) secondary
- Display font: system UI sans-serif (Tailwind default stack — no custom webfont in the project)
- Body font: same system sans-serif stack
- Strongest visual element: the 3D hero workspace scene (desk/laptop/floating skill cards) with its soft blue radial ambient glow

## Share copy (draft)
Rebuilt my portfolio around a 3D workspace hero — built with React Three Fiber, GSAP, and a stack that ships production ERPs. Take a look: github.com/shivam79315

## Audio direction
- Role: sparse professional accents over a steady clean bed
- Music: `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3` (steady/clean, best-for polished/cinematic per skill's audio guide)
- Music treatment: fade in 0–0.6s, hold at 0.30 volume, gentle fade under the outro card's final 1s
- Music cue guidance: bundled preset available at `.claude/skills/brag/assets/music/cues/happy-beats-business-moves-vol-12-by-ende-dot-app.music-cues.*`. Target 1 strong cue for the hero-reveal transition (Scene 1→2) and 1 for the outro logo landing; let sequential icon/card reveals in Scenes 3-4 snap to the regular beat grid rather than strong cues.
- Audio-reactive treatment: subtle — let the hero's ambient blue glow (already present in the source CSS as a radial gradient) breathe slightly with music RMS during Scene 2 only. No waveform/equalizer visuals.
- SFX posture: minimal but present — 2-3 subtle cues total, nothing aggressive
- Audio-coupled moments: tech-icon grid arrivals (Scene 3) get one soft drop-in accent on the first icon only; project cards (Scene 4) get one soft card-slide sound on the first card only; outro logo gets one gentle bell/bong accent
- Restraint rule: no music above 0.35 volume, no more than 3 SFX hits total, nothing that reads as playful/chaotic

## Storyboard

### Scene 1 — Hook — 3s
Blue-50→white gradient background (matches site). "Shivam" slams in large, centered, `text-gray-900`. Tagline "I Build Web Products From Idea to Production." fades up beneath it in `blue-600`.
Sequential/interaction: none
Audio intent: calm, confident opening swell
Audio-coupled idea: none
Music: steady bed starting under the name landing
Transition mood: soft crossfade → Scene 2

### Scene 2 — Reveal — 4s
The 3D hero workspace (desk, laptop, floating skill-icon cards) fills the frame, recreated from the site's own Hero scene composition and ambient glow treatment. Small tagline "Full-Stack Web Developer · 3+ Years Experience" sits lower-third.
Sequential/interaction: none
Audio intent: let the visual breathe — subtle audio-reactive glow only
Audio-coupled idea: none
Transition mood: soft crossfade → Scene 3 (beat-locked near hero settle)

### Scene 3 — Highlight: Stack — 5s
Tech icons arrive in a tight grid, grouped as the site groups them: Frontend (React, Next.js, Tailwind), Backend (Node.js, Laravel), Database (PostgreSQL, MongoDB), Tools (Docker, Git). Icons arrive one by one, quick group-by-group.
Sequential/interaction: yes — icons arrive one by one, grouped by category, matching the site's real skill categories
Audio intent: light propulsion, still restrained
Audio-coupled idea: one soft drop-in accent on the first icon of the sequence only
Transition mood: soft slide → Scene 4

### Scene 4 — Highlight: Real Work — 6s
Three real project cards (E-Commerce Platform / Photofolio / Movieflix) slide in with their real one-line descriptions and tech badges, followed by one stat card: "50+ APIs shipped" (from the current Suntech Infra role).
Sequential/interaction: yes — 3 project cards arrive in sequence, then the stat card
Audio intent: confidence, a light card-arrival sound then a settled hold
Audio-coupled idea: soft card-slide sound on the first project card only; no sound on the stat card (let it hold in silence for readability)
Transition mood: soft crossfade → Scene 5

### Scene 5 — Outro — 2s
Clean card: "Shivam" / "Full-Stack Web Developer" / "github.com/shivam79315". Music fades under this card's final beat.
Sequential/interaction: none
Audio intent: quiet landing, one gentle accent on the logo settle
Audio-coupled idea: one soft bell/bong accent as the card settles, then let it ring under the fade
Music: fades to silence by end
Transition mood: soft crossfade → end

**Music mood for this video:** polished / steady and clean
**Audio summary:** One continuous, low-volume clean bed under the whole video, fading in with the hook and out under the outro, with three restrained SFX accents (stack-grid first icon, first project card, outro logo) and one subtle audio-reactive glow on the Scene 2 hero — nothing louder or busier than that.
