# Animation Patterns — qteqpid Slides

Curated animation reference for professional qteqpid internal presentations. These patterns work with the `.visible` class added by the Intersection Observer in the navigation JS.

## Effect-to-Purpose Guide

| Presentation Purpose | Animation Approach | Notes |
|---|---|---|
| Pitch / strategy | `.reveal` + stagger | Sequential bullet reveals feel confident and deliberate |
| Conference talk | `.reveal` + `.reveal-scale` on stats | Scale draws the eye to key numbers |
| Teaching / tutorial | `.reveal` on headings only | Keep learner focus on content, not motion |
| Team update / all-hands | Minimal — reveal only if slide has 3+ items | Don't distract from the message |
| RFC / design review | None or reveal on headings | Engineers want to read, not watch |

**Default:** Use `.reveal` for most slides. Add stagger when a slide has 3+ sequential items that benefit from being read in order. Omit on cover/chapter/stat slides where the design does the work.

## Entrance Animations

Add to your `<style>` block. These are triggered by `.slide.active .reveal` (the JS adds `.visible` to the active slide, which you can alias to `.active` — see Navigation JS in html-template.md).

```css
/* === REVEAL: Fade + Slide Up (default — use for most content) === */
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.5s var(--ease-out-expo),
              transform 0.5s var(--ease-out-expo);
}
.slide.active .reveal {
  opacity: 1;
  transform: translateY(0);
}

/* === REVEAL-SCALE: Scale In (use for stat numbers, logos, key callouts) === */
.reveal-scale {
  opacity: 0;
  transform: scale(0.92);
  transition: opacity 0.5s var(--ease-out-expo),
              transform 0.5s var(--ease-out-expo);
}
.slide.active .reveal-scale {
  opacity: 1;
  transform: scale(1);
}

/* === STAGGER: Sequential reveal for list items === */
/* Apply .reveal to each <li> or card, then these delays fire in order */
.slide.active .reveal:nth-child(1) { transition-delay: 0.05s; }
.slide.active .reveal:nth-child(2) { transition-delay: 0.15s; }
.slide.active .reveal:nth-child(3) { transition-delay: 0.25s; }
.slide.active .reveal:nth-child(4) { transition-delay: 0.35s; }
.slide.active .reveal:nth-child(5) { transition-delay: 0.45s; }
.slide.active .reveal:nth-child(6) { transition-delay: 0.55s; }
```

## Usage Patterns

**Slide title only:**
```html
<section class="slide content">
  <div class="col-title"><h2 class="reveal">Title</h2></div>
  <div class="col-items">...</div>
</section>
```

**List with staggered reveal:**
```html
<section class="slide list-slide">
  <h2 class="reveal">Three Key Ideas</h2>
  <ul>
    <li class="reveal">First item</li>
    <li class="reveal">Second item</li>
    <li class="reveal">Third item</li>
  </ul>
</section>
```

**Stat with scale-in:**
```html
<section class="slide stat-slide">
  <div class="stat-number reveal-scale">97%</div>
  <div class="stat-desc reveal">of teams adopted the workflow</div>
</section>
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Animations not triggering | Verify the JS sets `.active` class on `.slide` elements; check Intersection Observer is running |
| Items all reveal at once | Make sure nth-child stagger CSS is included and `.reveal` is on each list item directly |
| Animations play on wrong slide | Ensure selector is `.slide.active .reveal` not just `.reveal` |
| Jank/flicker on slide change | Add `will-change: opacity, transform` to `.reveal` elements sparingly |
| Animations too slow | Reduce `transition` duration to `0.35s`; for fast-paced talks use `0.25s` |

## Anti-Patterns (Do NOT Use)

- `.reveal-blur` (filter: blur) — distracting in professional contexts
- `.reveal-left` / `.reveal-right` (horizontal slides) — jarring with vertical nav
- 3D card tilt on hover — gimmicky for business presentations
- Particle canvas backgrounds — performance-heavy, off-brand
- Neon glow / box-shadow pulse — wrong aesthetic for qteqpid
- Bounce/spring easing — playful, not professional
- Gradient mesh backgrounds — use qteqpid's solid color palette instead
