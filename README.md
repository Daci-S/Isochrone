# ISOCHRONE — Manufacture Horlogère

A landing page for a fictional independent watch manufacture in the Vallée de Joux.
Built as a portfolio piece for **INTRINSICISM** (Daci Scurtu), to replace JDM2EU in §Work.

**One file.** `index.html` carries all markup, CSS and JS. Photography is local in
`assets/img/`. It runs from `file://` (double-click it) and from any static host.

---

## The idea

*Isochronism* is the property that an oscillator's period does not change with its
amplitude. It is the hardest thing in mechanical timekeeping, and it is the whole site:

> **Nothing is harder than the same.**

Every haute-horlogerie site photographs the movement. **None of them run it.** This one
does — and the mechanism is not a loop of keyframes, it is the real kinematic chain of a
Swiss lever escapement:

- the balance is a harmonic oscillator, `θ = A·sin(2π·4t)` — 4 Hz, 28 800 A/h
- the pallet fork tracks the impulse pin only inside the **52° lift angle** (the real spec)
  and is banked hard against a pin the rest of every beat
- the escape wheel indexes **exactly one tooth per crossing of centre**

Which is why the amplitude slider in §04 changes the swing and **not** the period. The
brand's argument is literally true in the code, which is the point of the piece.

## Sections

| § | | what it does |
|---|---|---|
| — | **Le remontage** | preloader: a power-reserve arc winds 0 → 72 h |
| 01 | **Le départ** | hero. The escapement runs live; its **amplitude answers your scroll velocity** and always settles back to 270° |
| 02 | **Le même** | the thesis, inked in word by word on the scrub |
| 03 | **Le calibre ISO·01** | nine plates in real CSS 3D, exploded → assembled on scroll, **drag to orbit**. Every wheel is generated, not drawn |
| 04 | **Spécification** | a plan-view technical drawing that draws itself, with dimensions |
| 05 | **L'échappement** | the same mechanism, slowed to **1:120**, with the four phases named as they happen — plus **la preuve**: two balances at 205° and 315° that never drift apart |
| 06 | **La collection** | five references, horizontal scroll, B/W → colour as each passes centre |
| 07 | **La loupe** | the cursor becomes a real **×3.4 magnifier**; six named finishing marks to find |
| 08 | **Les métiers** | anglage · perlage · guillochage · réglage |
| 09 | **La maison** | the valley, a sweeping power-reserve gauge, the figures |
| 10 | **Rendez-vous** | appointment form + a drawn contour map of the Lac de Joux |
| — | footer | a live clock whose seconds hand steps in **eighths**, like a 4 Hz movement |

## Design system

- **Ground**: two registers that alternate every section — `void` `#08090B` and a
  technical `paper` `#E4E1D8` with an engineer's grid in it. Nav, rails and marks
  invert with the ground. Every chapter paints its own background in CSS —
  **never** from JS.
- **Colour**: the only accent is **blued steel** `#2B4C9B` / `#6D97DE` (the thermally
  blued screw), with **ruby** `#A3243B` for the jewels and a trace of gilt. No gold —
  that is Forma's register, and this had to be a different one.
- **Type**: **Bodoni Moda** (display — the engraved-dial Didone) + **Instrument Sans**
  (labels, tracked caps, technical). **No monospace anywhere.**

## Verified

Measured, not assumed — at `1346×620` (Daci's window), `1920×1080`, `768×1024`, `390×844`:

- **60 fps flat** on the d3d11 GPU path at every section, both desktop sizes
- **zero console errors** on every path: http, `file://`, reduced motion, all four viewports
- interactions asserted in-page: loupe finds 6/6 marks · caliber drag orbits ·
  both escapement sliders drive the mechanism · the proof counter holds `0,000 s` ·
  the form rejects a bad address and accepts a good one
- reduced motion: curtain skipped, pins static, tracks collapsed, the caliber renders
  fully assembled, everything legible with zero movement
- imagery **11 MB → 2.3 MB**, with nothing under-resolved at 1.5 dpr

⚠ Verified in frames and in measured state. **How it feels in continuous motion is
Daci's call** — open it in a real focused tab.

## Run it

Double-click `index.html`, or:

```bash
node serve.mjs
```

## Photography

Unsplash, downloaded locally. Deliberately **brand-free** — one plate carrying a visible
Longines logo was cut, and the guilloché crop is baked so no maker's name is legible.
`assets/_preopt/` holds the pre-compression originals, `assets/_unused/` the frames that
did not make the cut. Neither ships.

## Known / next

- The `.lp__cap` labels can extend past the loupe stage on very narrow phones. They are
  clipped by the stage's `overflow:hidden`, so it reads correctly — but a right-hand mark
  would read better with its caption flipped to the left.
- The collection's horizontal travel is ~911 px at 1346×620 and ~1422 px at 1920×1080.
  More references would give it a longer journey.
