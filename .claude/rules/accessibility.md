---
globs: ["**/*.vue", "**/*.tsx", "**/*.jsx", "**/*.svelte", "**/*.html"]
---

# Accessibility Rules (WCAG 2.1 AA)

Target **WCAG 2.1 Level AA** compliance for all UI work.

## 1. Core Requirements

### Perceivable

| Criterion | Requirement |
|-----------|-------------|
| **Color contrast** | 4.5:1 minimum for text, 3:1 for large text/UI |
| **Text alternatives** | All non-text content has text alternative |
| **No color-only info** | Never convey info with color alone |
| **Resize support** | Content readable at 200% zoom |

### Operable

| Criterion | Requirement |
|-----------|-------------|
| **Keyboard accessible** | All functionality via keyboard |
| **Focus visible** | Clear focus indicator always |
| **No keyboard traps** | User can always exit |
| **Timing adjustable** | User controls time limits |

### Understandable

| Criterion | Requirement |
|-----------|-------------|
| **Consistent navigation** | Same patterns throughout |
| **Error identification** | Errors clearly described |
| **Labels & instructions** | Clear for all inputs |

### Robust

| Criterion | Requirement |
|-----------|-------------|
| **Valid markup** | Proper HTML structure |
| **Name, role, value** | Custom controls have proper ARIA |

---

## 2. Semantic HTML First

```html
<!-- GOOD: Use semantic elements -->
<button onclick="handleClick()">Save</button>
<nav><ul><li><a href="...">Link</a></li></ul></nav>
<main><article><h1>Title</h1></article></main>

<!-- BAD: Divs with click handlers -->
<div onclick="handleClick()">Save</div> <!-- NO! -->
<div class="nav">...</div> <!-- NO! Use <nav> -->
```

### Button vs Div

```html
<!-- MUST use <button> for clickable elements -->
<button type="button" onclick="toggle()">
  <Icon name="menu" />
</button>

<!-- NEVER -->
<div onclick="toggle()" style="cursor: pointer;">
  <Icon name="menu" />
</div>
```

### Heading Hierarchy

```html
<!-- MUST maintain heading hierarchy -->
<h1>Page Title</h1>
<section>
  <h2>Section Title</h2>
  <h3>Subsection</h3>
</section>

<!-- NEVER skip levels -->
<h1>Title</h1>
<h3>Skipped h2!</h3> <!-- NO! -->
```

---

## 3. ARIA Patterns

### Icon-Only Buttons (CRITICAL)

```html
<!-- MUST have aria-label -->
<button aria-label="Delete item" onclick="handleDelete()">
  <Icon name="trash" />
</button>

<!-- Or use sr-only text -->
<button onclick="handleDelete()">
  <Icon name="trash" />
  <span class="sr-only">Delete item</span>
</button>
```

### aria-hidden for Decorative Elements

```html
<!-- Decorative icons get aria-hidden -->
<span>
  <Icon name="check" aria-hidden="true" />
  <span>Saved successfully</span>
</span>
<!-- Text conveys meaning, icon is decorative -->
```

### aria-label vs aria-labelledby

```html
<!-- aria-label for inline labels -->
<button aria-label="Close modal">
  <Icon name="x" />
</button>

<!-- aria-labelledby for referencing visible text -->
<dialog aria-labelledby="modal-title">
  <h2 id="modal-title">Settings</h2>
</dialog>
```

### aria-describedby for Help Text

```html
<input
  type="email"
  aria-describedby="email-help email-error"
/>
<p id="email-help">We'll never share your email.</p>
<p id="email-error" v-if="error">{{ error }}</p>
```

### aria-live for Dynamic Content

```html
<!-- Announce async updates -->
<div aria-live="polite" aria-atomic="true">
  {{ statusMessage }}
</div>

<!-- For errors, use assertive -->
<div aria-live="assertive" role="alert">
  {{ errorMessage }}
</div>
```

### Live Region Politeness

| Value | Use Case |
|-------|----------|
| `polite` | Non-urgent updates (toast info, status) |
| `assertive` | Urgent (errors, required action) |

---

## 4. Focus Management

### Focus Visible (NON-NEGOTIABLE)

```css
/* MUST be styled */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* NEVER remove focus outline */
:focus {
  outline: none; /* FORBIDDEN */
}
```

### Focus Trap in Modals

```
Modal MUST trap focus:
- Focus first focusable element on open
- Cycle focus within modal
- Return focus to trigger on close
```

### Skip Link

```html
<!-- For pages with navigation -->
<a
  href="#main-content"
  class="sr-only focus:not-sr-only"
>
  Skip to main content
</a>

<nav><!-- Navigation --></nav>
<main id="main-content"><!-- Main content --></main>
```

---

## 5. Color & Contrast

### Minimum Ratios

| Element | Ratio |
|---------|-------|
| Normal text | 4.5:1 |
| Large text (18pt+) | 3:1 |
| UI components | 3:1 |
| Disabled elements | No requirement |

### No Color-Only Information

```html
<!-- BAD: Color only -->
<span class="text-red">Error</span>
<span class="text-green">Success</span>

<!-- GOOD: Color + icon/text -->
<span class="text-red flex items-center gap-1">
  <Icon name="x-circle" />
  Error
</span>
<span class="text-green flex items-center gap-1">
  <Icon name="check-circle" />
  Success
</span>
```

---

## 6. Motion & Animation

### prefers-reduced-motion (MANDATORY)

```css
/* MUST respect user preference */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

```typescript
// Check in JS
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches

if (prefersReducedMotion) {
  // Skip or simplify animation
}
```

### Auto-Play Rules

```
NEVER: Auto-play animations longer than 5 seconds
MUST: Provide pause/stop control for looping animations
SHOULD: Stop animations when off-screen
```

---

## 7. Forms

### Labels Required

```html
<!-- MUST: Every input has a label -->
<label for="email">Email</label>
<input id="email" type="email" />

<!-- Or use aria-label -->
<input type="search" aria-label="Search" />
```

### Error Identification

```html
<!-- Error MUST be:
  1. Programmatically associated (aria-describedby)
  2. Identify the field
  3. Describe the error
  4. Suggest correction
-->
<input
  type="email"
  aria-invalid="true"
  aria-describedby="email-error"
/>
<p id="email-error" role="alert">
  Please enter a valid email address (e.g., name@example.com)
</p>
```

### Required Fields

```html
<input required aria-required="true" />
```

---

## 8. Images & Media

### Alt Text

```html
<!-- Informative images need alt -->
<img src="user.jpg" alt="Profile photo of John Smith" />

<!-- Decorative images get empty alt -->
<img src="decorative-bg.svg" alt="" aria-hidden="true" />
```

### Complex Images

```html
<!-- Charts, diagrams need longer descriptions -->
<figure>
  <img src="chart.png" alt="Sales chart" aria-describedby="chart-desc" />
  <figcaption id="chart-desc">
    Sales increased 25% from Q1 to Q2, then stabilized in Q3.
  </figcaption>
</figure>
```

---

## 9. Testing Checklist

### Manual Testing

- [ ] Navigate entire UI with keyboard only
- [ ] Tab order is logical
- [ ] Focus visible on all interactive elements
- [ ] Test with screen reader (VoiceOver, NVDA, JAWS)
- [ ] Test at 200% zoom
- [ ] Test with prefers-reduced-motion enabled
- [ ] Test with high contrast mode

### Automated Testing

- [ ] Run accessibility audit tool (axe, WAVE, etc.)
- [ ] All critical issues resolved
- [ ] All serious issues resolved

---

## Quick Reference

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| `<div onclick>` | Use `<button>` |
| Icon button without label | Add `aria-label` |
| Removed `:focus` outline | Style `:focus-visible` |
| Color-only error | Add icon + text |
| Skipped heading levels | Maintain h1 → h2 → h3 |
| Missing form labels | Add `<label>` or `aria-label` |
| Auto-playing animation | Add pause control |

### Utility Classes (if using Tailwind/UnoCSS)

```css
.sr-only        /* Visually hidden, screen reader only */
.not-sr-only    /* Undo sr-only (for skip links) */
```
