# HTML Template — qteqpid Slides

Complete reference for generating slide presentations. Read this file during Phase 3 before generating any HTML.

---

## Full HTML Boilerplate

Every presentation follows this structure. All CSS/JS is inline — no external files.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PRESENTATION_TITLE</title>
  <!-- Fonts: Plus Jakarta Sans is the closest available match to qteqpid Cereal -->
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    /* === QTEQPID DESIGN TOKENS === */
    /* PASTE: :root block from skill.md (Light or Dark variant based on user's theme choice) */

    /* === VIEWPORT BASE === */
    /* PASTE: full contents of qteqpid-viewport-base.css */
    /* NOTE: body background uses var(--bg-white) — matches theme automatically */

    /* === ENTRANCE ANIMATIONS === */
    /* PASTE: .reveal and .reveal-scale blocks from animation-patterns.md (if animations requested) */

    /* === SLIDE TYPE CSS === */
    /* PASTE: all slide type CSS blocks from this file */

    /* === NAVIGATION CSS === */
    /* PASTE: counter, prev/next buttons CSS from this file */

    /* === EDIT MODE CSS (only if user opted in) === */
    /* PASTE: edit hotzone/toggle CSS from this file */
  </style>
</head>
<body>
  <!-- Progress bar (top edge, Rausch red) -->
  <div class="progress-bar" id="progress"></div>

  <!-- All slides -->
  <div class="deck" id="deck">
    <!-- SLIDES GO HERE -->
  </div>

  <!-- Prev/Next buttons + slide counter -->
  <div class="nav">
    <button id="prevBtn" onclick="presentation.navigate(-1)" aria-label="Previous slide">&#8592;</button>
    <span class="counter" id="counter" aria-live="polite">01 / 01</span>
    <button id="nextBtn" onclick="presentation.navigate(1)" aria-label="Next slide">&#8594;</button>
  </div>

  <!-- Edit hotzone (only if user opted in) -->
  <!-- PASTE: edit HTML from this file -->

  <script>
    /* PASTE: SlidePresentation JS from this file */
    /* PASTE: Inline Editing JS (only if user opted in) */
  </script>
</body>
</html>
```

---

## Slide Type CSS

Include ALL of the following in the `<style>` block.

```css
/* === COVER / CHAPTER (Rausch red, white text) === */
/* Official template: Cover + Chapter layouts */
.cover, .chapter {
  background: var(--rausch);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.cover h1, .chapter h2 {
  font-size: var(--h1-size); font-weight: 700;
  color: #fff; line-height: 1.1; margin-bottom: 16px;
}
.cover .subtitle, .chapter .descriptor {
  font-size: var(--body-size); font-weight: 400;
  color: rgba(255,255,255,0.85); line-height: 1.4;
}

/* === SUB-CHAPTER VARIANTS === */
/* Official template: three sub-chapter shades for visual hierarchy */
.sub-chapter {
  background: var(--salmon);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.sub-chapter-light {
  background: var(--blush-light);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.sub-chapter-whisper {
  background: var(--blush-pale);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.sub-chapter h2, .sub-chapter-light h2, .sub-chapter-whisper h2 {
  font-size: var(--h2-size); font-weight: 700;
  color: var(--text-dark); line-height: 1.15;
}
.sub-chapter .descriptor, .sub-chapter-light .descriptor, .sub-chapter-whisper .descriptor {
  font-size: var(--body-size); font-weight: 400;
  color: var(--text-dark); opacity: 0.75; margin-top: 10px;
}

/* === STATEMENT (white bg, light weight) === */
.statement {
  background: var(--bg-white);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.statement p {
  font-size: clamp(28px, 4vw, 56px); font-weight: 300;
  color: var(--text-dark); line-height: 1.35; max-width: 900px;
}
.statement .subtitle {
  font-size: clamp(16px, 2vw, 26px); font-weight: 300;
  color: var(--text-muted); margin-top: 20px;
}

/* === DARK STATEMENT === */
.dark {
  background: var(--bg-dark);
  justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.dark p {
  font-size: clamp(28px, 4vw, 54px); font-weight: 300;
  color: #fff; line-height: 1.35; max-width: 900px;
}

/* === CONTENT (2-column) === */
.content {
  background: var(--bg-white);
  flex-direction: row; align-items: center; justify-content: flex-start; padding: 0;
}
.content .col-title {
  flex: 0 0 38%; height: 100%;
  display: flex; align-items: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 0.6) var(--slide-padding) var(--slide-padding);
}
.content .col-title h2 {
  font-size: var(--h2-size); font-weight: 700;
  color: var(--text-dark); line-height: 1.1;
}
.content .col-items {
  flex: 1; height: 100%;
  display: flex; flex-direction: column; justify-content: center;
  padding: var(--slide-padding) var(--slide-padding) var(--slide-padding) 0;
}
.content .col-items ul { list-style: none; }
.content .col-items li {
  font-size: var(--body-size); font-weight: 400;
  color: var(--text-gray); line-height: 1.5; padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
}
.content .col-items li:last-child { border-bottom: none; }

/* === LIST SLIDE (centered) === */
.list-slide {
  background: var(--bg-white);
  align-items: center; text-align: center; justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.list-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); margin-bottom: 32px;
}
.list-slide ul { list-style: none; }
.list-slide li {
  font-size: clamp(20px, 2.5vw, 36px); font-weight: 300;
  color: var(--text-dark); line-height: 2;
}

/* === QUOTE SLIDE === */
.quote-slide {
  background: var(--bg-white);
  align-items: center; text-align: center; justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 2);
}
.quote-slide .quote-icon {
  width: 52px; height: 52px; border-radius: 50%;
  background: #F5F5F5; color: var(--text-gray);
  display: flex; align-items: center; justify-content: center;
  font-size: 22px; font-family: Georgia, serif; font-weight: 700;
  margin-bottom: 32px;
}
.quote-slide .quote-body {
  font-size: clamp(20px, 2.5vw, 34px); font-weight: 400;
  color: var(--text-dark); line-height: 1.55; max-width: 760px;
}
.quote-slide .attribution {
  margin-top: 24px; font-size: var(--small-size);
  font-weight: 400; color: var(--text-gray);
}

/* === STAT SLIDE === */
.stat-slide {
  background: var(--bg-white);
  align-items: center; text-align: center; justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.stat-slide .stat-number {
  font-size: clamp(64px, 10vw, 120px); font-weight: 700;
  color: var(--text-dark); line-height: 1;
}
.stat-slide .stat-desc {
  font-size: var(--body-size); font-weight: 400;
  color: var(--text-gray); margin-top: 12px;
}
.stat-slide.stat-2 { flex-direction: row; gap: 0; }
.stat-slide.stat-2 .stat-block,
.stat-slide.stat-3 .stat-block { flex: 1; display: flex; flex-direction: column; align-items: center; text-align: center; }
.stat-slide.stat-2 .stat-divider,
.stat-slide.stat-3 .stat-divider { width: 1px; height: 80px; background: #EBEBEB; flex-shrink: 0; }
.stat-slide.stat-3 .eyebrow { font-size: clamp(11px, 1.1vw, 14px); color: var(--text-muted); margin-bottom: 32px; letter-spacing: 0.08em; text-transform: uppercase; }
.stat-slide.stat-3 .stat-row { display: flex; gap: 0; align-items: center; width: 100%; }
.stat-block .stat-number { font-size: clamp(48px, 7vw, 96px); font-weight: 700; color: var(--text-dark); line-height: 1; }
.stat-block .stat-desc { font-size: clamp(13px, 1.4vw, 20px); font-weight: 400; color: var(--text-gray); margin-top: 8px; }

/* === TABLE SLIDE === */
.table-slide {
  background: var(--bg-white);
  align-items: flex-start;
  justify-content: center;
  padding: clamp(36px, 4vw, 64px) calc(var(--slide-padding) * 1.25);
}
.table-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); margin-bottom: 28px;
}
.table-slide table { width: 100%; border-collapse: collapse; font-size: clamp(12px, 1.3vw, 17px); }
.table-slide thead th {
  text-align: left; font-weight: 600; color: var(--text-dark);
  padding: 10px 14px; border-bottom: 2px solid #EBEBEB;
}
.table-slide tbody td {
  padding: 9px 14px; color: var(--text-gray);
  border-bottom: 1px solid #F5F5F5; font-weight: 400; vertical-align: top;
}
.table-slide tbody tr:last-child td { border-bottom: none; }
.table-slide tbody td:first-child { color: var(--text-dark); font-weight: 500; }

/* === SPLIT SLIDE (50/50) === */
.split-slide {
  background: var(--bg-white);
  flex-direction: row; align-items: stretch; padding: 0;
}
.split-slide .col-left,
.split-slide .col-right {
  flex: 1; display: flex; flex-direction: column; justify-content: center;
  padding: var(--slide-padding);
}
.split-slide .col-left { border-right: 1px solid #ebebeb; }
.split-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); margin-bottom: 20px; line-height: 1.2;
}
.split-slide ul { list-style: none; }
.split-slide li {
  font-size: var(--body-size); font-weight: 400;
  color: var(--text-gray); line-height: 1.6; padding: 6px 0;
}

/* === TIMELINE SLIDE (3-5 milestones) === */
.timeline-slide {
  background: var(--bg-white);
  justify-content: center; align-items: flex-start;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.timeline-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); margin-bottom: clamp(24px, 3vh, 40px);
}
.timeline-track {
  display: flex; align-items: flex-start;
  width: 100%; gap: 0; position: relative;
}
/* Horizontal connecting line */
.timeline-track::before {
  content: ''; position: absolute;
  top: 10px; left: 0; right: 0; height: 2px;
  background: #ebebeb; z-index: 0;
}
.timeline-item {
  flex: 1; display: flex; flex-direction: column;
  align-items: flex-start; position: relative; padding-top: 28px;
}
/* Dot on the timeline */
.timeline-item::before {
  content: ''; position: absolute;
  top: 4px; left: 0;
  width: 14px; height: 14px; border-radius: 50%;
  background: var(--rausch); z-index: 1; flex-shrink: 0;
}
.timeline-item .time-label {
  font-size: var(--small-size); font-weight: 600;
  color: var(--text-dark); margin-bottom: 6px;
}
.timeline-item .time-desc {
  font-size: clamp(12px, 1.3vw, 16px); font-weight: 400;
  color: var(--text-gray); line-height: 1.5;
  padding-right: clamp(8px, 1.5vw, 20px);
}

/* === IMAGE SLIDE === */
.image-slide {
  background: var(--bg-white);
  align-items: center; justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
  gap: clamp(16px, 2vh, 32px);
}
.image-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); line-height: 1.2;
  text-align: center; margin-bottom: 4px;
}
.image-slide .slide-image {
  max-height: min(55vh, 480px);
  max-width: min(90%, 900px);
}
.image-slide .caption {
  font-size: var(--small-size); font-weight: 400;
  color: var(--text-muted); text-align: center; margin-top: 4px;
}

/* === CODE SLIDE === */
.code-slide {
  background: var(--bg-white);
  align-items: flex-start; justify-content: center;
  padding: var(--slide-padding) calc(var(--slide-padding) * 1.25);
}
.code-slide h2 {
  font-size: var(--h3-size); font-weight: 700;
  color: var(--text-dark); margin-bottom: 24px; line-height: 1.2;
}
.code-slide pre {
  background: #1e1e1e; /* VS Code dark bg */
  border-radius: 10px;
  padding: clamp(16px, 2vw, 28px);
  overflow: hidden;
  max-height: min(65vh, 520px);
  width: 100%;
}
.code-slide code {
  font-family: "JetBrains Mono", "Fira Code", "SF Mono", "Cascadia Code", monospace;
  font-size: clamp(11px, 1.2vw, 15px);
  line-height: 1.65;
  color: #d4d4d4; /* VS Code default text */
  white-space: pre;
  display: block;
}
/* Minimal syntax highlighting — use these spans inside <code> */
.code-slide .kw { color: #569cd6; }  /* keywords: function, const, return */
.code-slide .str { color: #ce9178; } /* strings */
.code-slide .cmt { color: #6a9955; } /* comments */
.code-slide .fn { color: #dcdcaa; }  /* function names */
.code-slide .num { color: #b5cea8; } /* numbers */
.code-slide .type { color: #4ec9b0; } /* types/classes */
.code-slide .lang-label {
  font-size: clamp(10px, 1vw, 12px); font-weight: 500;
  color: #888; text-transform: uppercase; letter-spacing: 0.06em;
  margin-bottom: 8px; font-family: var(--font);
}
```

---

## Navigation CSS

```css
/* === PROGRESS BAR (top edge) === */
.progress-bar {
  position: fixed; top: 0; left: 0; height: 3px;
  background: var(--rausch); transition: width 0.3s ease;
  z-index: 200; width: 0%;
}

/* === PREV/NEXT BUTTONS + COUNTER (bottom right) === */
.nav {
  position: fixed; bottom: 24px; right: 32px;
  display: flex; align-items: center; gap: 10px; z-index: 200;
}
.nav button {
  background: rgba(255,255,255,0.92); border: 1px solid #ddd;
  border-radius: 50%; width: 32px; height: 32px; cursor: pointer;
  font-size: 13px; color: #666;
  transition: border-color 0.2s, color 0.2s;
  display: flex; align-items: center; justify-content: center;
}
.nav button:hover { border-color: var(--rausch); color: var(--rausch); }

/* === SLIDE COUNTER (bottom left) === */
.counter {
  font-size: 12px; font-weight: 500; color: #999;
  font-family: var(--font);
  background: rgba(255,255,255,0.92);
  padding: 3px 8px; border-radius: 10px;
}
```

---

## Navigation JavaScript

Replace the inline `navigate()` function with this class-based controller. It handles keyboard, touch, mouse wheel, progress bar, counter, and the `.visible` class for animations.

```javascript
class SlidePresentation {
  constructor() {
    this.slides = document.querySelectorAll('.slide');
    this.current = 0;
    this.wheelCooldown = false;

    this.goTo(0, false);
    this.bindKeys();
    this.bindTouch();
    this.bindWheel();
  }

  goTo(index, animate = true) {
    if (index < 0 || index >= this.slides.length) return;
    this.slides[this.current].classList.remove('active');
    this.current = index;
    this.slides[this.current].classList.add('active');
    this.updateUI();
  }

  navigate(dir) { this.goTo(this.current + dir); }

  updateUI() {
    // Progress bar
    const pct = this.slides.length > 1 ? (this.current / (this.slides.length - 1)) * 100 : 100;
    document.getElementById('progress').style.width = pct + '%';

    // Counter: 01 / 14 format
    const pad = n => String(n).padStart(2, '0');
    document.getElementById('counter').textContent =
      pad(this.current + 1) + ' / ' + pad(this.slides.length);

  }

  bindKeys() {
    document.addEventListener('keydown', e => {
      if (e.target.getAttribute('contenteditable')) return;
      if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') {
        e.preventDefault(); this.navigate(1);
      }
      if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
        e.preventDefault(); this.navigate(-1);
      }
      if (e.key === 'Home') { e.preventDefault(); this.goTo(0); }
      if (e.key === 'End') { e.preventDefault(); this.goTo(this.slides.length - 1); }
    });
  }

  bindTouch() {
    let startY = 0, startX = 0;
    document.addEventListener('touchstart', e => {
      startY = e.changedTouches[0].clientY;
      startX = e.changedTouches[0].clientX;
    }, { passive: true });
    document.addEventListener('touchend', e => {
      const dy = e.changedTouches[0].clientY - startY;
      const dx = e.changedTouches[0].clientX - startX;
      // Use whichever axis has the larger delta
      if (Math.abs(dy) > Math.abs(dx) && Math.abs(dy) > 50) {
        this.navigate(dy < 0 ? 1 : -1);
      } else if (Math.abs(dx) > 50) {
        this.navigate(dx < 0 ? 1 : -1);
      }
    });
  }

  bindWheel() {
    document.addEventListener('wheel', e => {
      e.preventDefault();
      if (this.wheelCooldown) return;
      this.wheelCooldown = true;
      this.navigate(e.deltaY > 0 ? 1 : -1);
      setTimeout(() => { this.wheelCooldown = false; }, 800);
    }, { passive: false });
  }
}

const presentation = new SlidePresentation();
```

---

## Inline Editing (only if user opted in)

**If the user said No to in-browser editing, omit this entire section.**

**Critical:** Do NOT use CSS `~` sibling selector. The `pointer-events: none` on the toggle breaks the hover chain. Must use JS with a 400ms delay.

HTML (add after `.nav`):
```html
<div class="edit-hotzone" aria-hidden="true"></div>
<button class="edit-toggle" id="editToggle" title="Toggle edit mode (E)">&#9998;</button>
```

CSS:
```css
.edit-hotzone {
  position: fixed; top: 0; left: 0; width: 80px; height: 80px;
  z-index: 10000; cursor: pointer;
}
.edit-toggle {
  position: fixed; top: 16px; left: 16px;
  opacity: 0; pointer-events: none;
  transition: opacity 0.3s ease; z-index: 10001;
  background: rgba(255,255,255,0.92); border: 1px solid #ddd;
  border-radius: 50%; width: 34px; height: 34px;
  font-size: 16px; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
}
.edit-toggle.show, .edit-toggle.active { opacity: 1; pointer-events: auto; }
[contenteditable]:focus { outline: 2px solid var(--rausch); border-radius: 2px; }
```

JS (add to `<script>` block after SlidePresentation):
```javascript
// Inline Editing
(function() {
  const editToggle = document.getElementById('editToggle');
  const hotzone = document.querySelector('.edit-hotzone');
  const editables = document.querySelectorAll('h1, h2, p, li, td, th');
  let editActive = false, hideTimeout = null;

  function toggleEdit() {
    editActive = !editActive;
    editToggle.classList.toggle('active', editActive);
    editables.forEach(el => el.setAttribute('contenteditable', editActive ? 'true' : 'false'));
    if (!editActive) {
      localStorage.setItem('qteqpid-slides-content', document.querySelector('.deck').innerHTML);
    }
  }

  hotzone.addEventListener('mouseenter', () => {
    clearTimeout(hideTimeout);
    editToggle.classList.add('show');
  });
  hotzone.addEventListener('mouseleave', () => {
    hideTimeout = setTimeout(() => { if (!editActive) editToggle.classList.remove('show'); }, 400);
  });
  editToggle.addEventListener('mouseenter', () => clearTimeout(hideTimeout));
  editToggle.addEventListener('mouseleave', () => {
    hideTimeout = setTimeout(() => { if (!editActive) editToggle.classList.remove('show'); }, 400);
  });
  hotzone.addEventListener('click', toggleEdit);
  editToggle.addEventListener('click', toggleEdit);
  document.addEventListener('keydown', e => {
    if ((e.key === 'e' || e.key === 'E') && !e.target.getAttribute('contenteditable')) toggleEdit();
    if (e.ctrlKey && e.key === 's') {
      e.preventDefault();
      const blob = new Blob([document.documentElement.outerHTML], { type: 'text/html' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'presentation.html';
      a.click();
    }
  });

  // Restore saved content on load
  const saved = localStorage.getItem('qteqpid-slides-content');
  if (saved) document.querySelector('.deck').innerHTML = saved;
})();
```

---

## Slide HTML Patterns

### Cover
```html
<section class="slide cover active" aria-label="Title slide">
  <h1 class="reveal">Presentation Title</h1>
  <p class="subtitle reveal">Subtitle or author — Date</p>
</section>
```

### Chapter (major section break)
```html
<section class="slide chapter" aria-label="Section: Chapter Title">
  <h2 class="reveal">Chapter Title</h2>
  <p class="descriptor reveal">Optional follow-up line</p>
</section>
```

### Sub-chapter — pick shade by depth
```html
<!-- Primary sub-section: medium salmon -->
<section class="slide sub-chapter">
  <h2 class="reveal">Sub-section Title</h2>
  <p class="descriptor reveal">Optional</p>
</section>

<!-- Secondary sub-section: light blush -->
<section class="slide sub-chapter-light">
  <h2 class="reveal">Sub-section Title</h2>
</section>

<!-- Tertiary / lightest: pale blush -->
<section class="slide sub-chapter-whisper">
  <h2 class="reveal">Sub-section Title</h2>
</section>
```

### Statement
```html
<section class="slide statement">
  <p class="reveal">One bold sentence that makes people stop.</p>
  <p class="subtitle reveal">Optional clarifying caption.</p>
</section>
```

### Dark Statement
```html
<section class="slide dark">
  <p class="reveal">A stark, powerful statement.</p>
</section>
```

### Content (2-column)
```html
<section class="slide content">
  <div class="col-title"><h2 class="reveal">Section Title</h2></div>
  <div class="col-items">
    <ul>
      <li class="reveal">First key point</li>
      <li class="reveal">Second key point</li>
      <li class="reveal">Third key point</li>
    </ul>
  </div>
</section>
```

### List Slide
```html
<section class="slide list-slide">
  <h2 class="reveal">Things to Know</h2>
  <ul>
    <li class="reveal">Item one</li>
    <li class="reveal">Item two</li>
    <li class="reveal">Item three</li>
  </ul>
</section>
```

### Quote
```html
<section class="slide quote-slide">
  <div class="quote-icon reveal">"</div>
  <p class="quote-body reveal">The quote goes here, kept to three lines max.</p>
  <p class="attribution reveal">— Name, Title or Context</p>
</section>
```

### Stat (1)
```html
<section class="slide stat-slide">
  <div class="stat-number reveal-scale">97%</div>
  <div class="stat-desc reveal">of teams adopted the workflow</div>
</section>
```

### Stat (2)
```html
<section class="slide stat-slide stat-2">
  <div class="stat-block">
    <div class="stat-number reveal-scale">2x</div>
    <div class="stat-desc reveal">faster iteration</div>
  </div>
  <div class="stat-divider"></div>
  <div class="stat-block">
    <div class="stat-number reveal-scale">40%</div>
    <div class="stat-desc reveal">reduction in review time</div>
  </div>
</section>
```

### Stat (3)
```html
<section class="slide stat-slide stat-3">
  <p class="eyebrow reveal">KEY METRICS</p>
  <div class="stat-row">
    <div class="stat-block">
      <div class="stat-number reveal-scale">3x</div>
      <div class="stat-desc reveal">velocity</div>
    </div>
    <div class="stat-divider"></div>
    <div class="stat-block">
      <div class="stat-number reveal-scale">50%</div>
      <div class="stat-desc reveal">fewer bugs</div>
    </div>
    <div class="stat-divider"></div>
    <div class="stat-block">
      <div class="stat-number reveal-scale">12</div>
      <div class="stat-desc reveal">teams onboarded</div>
    </div>
  </div>
</section>
```

### Table
```html
<section class="slide table-slide">
  <h2 class="reveal">Comparison</h2>
  <table class="reveal">
    <thead><tr><th>Approach</th><th>Benefit</th><th>Trade-off</th></tr></thead>
    <tbody>
      <tr><td>Option A</td><td>Fast</td><td>Less flexible</td></tr>
      <tr><td>Option B</td><td>Flexible</td><td>More complex</td></tr>
    </tbody>
  </table>
</section>
```

### Split (50/50)
```html
<section class="slide split-slide">
  <div class="col-left">
    <h2 class="reveal">Left Title</h2>
    <ul>
      <li class="reveal">Point one</li>
      <li class="reveal">Point two</li>
    </ul>
  </div>
  <div class="col-right">
    <h2 class="reveal">Right Title</h2>
    <ul>
      <li class="reveal">Point one</li>
      <li class="reveal">Point two</li>
    </ul>
  </div>
</section>
```

### Timeline (3 items — add .timeline-item divs for 4 or 5)
```html
<section class="slide timeline-slide">
  <h2 class="reveal">Three Phases</h2>
  <div class="timeline-track">
    <div class="timeline-item reveal">
      <div class="time-label">Q1 2025</div>
      <div class="time-desc">Phase description<br>goes here</div>
    </div>
    <div class="timeline-item reveal">
      <div class="time-label">Q2 2025</div>
      <div class="time-desc">Phase description<br>goes here</div>
    </div>
    <div class="timeline-item reveal">
      <div class="time-label">Q3 2025</div>
      <div class="time-desc">Phase description<br>goes here</div>
    </div>
  </div>
</section>
```

### Image Slide
```html
<section class="slide image-slide">
  <h2 class="reveal">Slide Title</h2>
  <img src="path/to/image.png" alt="Description" class="slide-image reveal">
  <!-- For screenshots: class="slide-image screenshot reveal" -->
  <!-- For logos:       class="slide-image logo reveal" -->
  <p class="caption reveal">Optional caption text</p>
</section>
```

**Image path guidelines:**
- Use direct file paths (not base64) — presentations are viewed locally
- Relative paths work: `src="assets/screenshot.png"`
- Absolute paths also work: `src="/Users/name/Desktop/diagram.png"`
- For screenshots: add `.screenshot` class for subtle border + shadow
- For logos: add `.logo` class for constrained height (`min(30vh, 200px)`)

### Code Slide
```html
<section class="slide code-slide">
  <h2 class="reveal">Function Title</h2>
  <div class="reveal">
    <p class="lang-label">Python</p>
    <pre><code><span class="kw">def</span> <span class="fn">authenticate</span>(token: <span class="type">str</span>) -> <span class="type">bool</span>:
    <span class="cmt"># Validate against the internal auth service</span>
    result = auth_client.verify(token)
    <span class="kw">return</span> result.valid</code></pre>
  </div>
</section>
```

---

## Accessibility

Every generated presentation must include:

- `<section>` elements for slides (semantic)
- `aria-label` on each slide describing its content (e.g., `aria-label="Title slide"`)
- `aria-label` on navigation buttons
- `aria-live="polite"` on the slide counter
- `aria-hidden="true"` on decorative elements
- `alt` text on all images
- Full keyboard nav: arrows, space, home, end (included in SlidePresentation class)
- `prefers-reduced-motion` (included in qteqpid-viewport-base.css)
