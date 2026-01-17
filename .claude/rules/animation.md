---
globs: ["**/*.vue", "**/*.tsx", "**/*.jsx", "**/*.svelte", "**/*.css", "**/*.scss"]
---

# Animation Rules

Strict rules for performant, accessible animations.

## 1. Core Principles

### MUST Follow

```
1. Animate only compositor properties (transform, opacity)
2. Respect prefers-reduced-motion
3. Keep interaction feedback under 200ms
4. Never animate on first load without purpose
```

### NEVER Do

```
NEVER add animation unless explicitly requested
NEVER animate layout properties (width, height, margin, padding)
NEVER use transition: all
NEVER exceed 500ms for any animation
NEVER introduce custom easing curves unless requested
NEVER apply will-change outside active animation
NEVER animate large blur() or backdrop-filter
```

---

## 2. Compositor Properties Only

### Allowed Properties

```css
/* SAFE: GPU-accelerated, no layout recalculation */
transform: translate(), scale(), rotate()
opacity: 0 to 1
```

### Forbidden Properties

```css
/* NEVER animate these */
width, height        /* Triggers layout */
margin, padding      /* Triggers layout */
top, left, right, bottom  /* Triggers layout, use transform */
border-width         /* Triggers layout */
font-size           /* Triggers layout */
line-height         /* Triggers layout */
```

### Transform for Position

```css
/* BAD: Animates layout */
.modal {
  top: 50%;
  transition: top 200ms;
}
.modal.open {
  top: 0;
}

/* GOOD: Compositor property */
.modal {
  transform: translateY(50%);
  transition: transform 200ms;
}
.modal.open {
  transform: translateY(0);
}
```

---

## 3. Duration Guidelines

| Type | Duration | Example |
|------|----------|---------|
| Micro-interaction | 100ms | Button press feedback |
| UI feedback | 150-200ms | Hover states, toggles |
| Small transitions | 200-300ms | Dropdowns, tooltips |
| Page transitions | 300-400ms | Modal enter/exit |
| Maximum | 500ms | Never exceed this |

### Forbidden

```css
/* NEVER */
transition: all 1s; /* Too long + "all" forbidden */
animation: pulse 3s infinite; /* Looping without control */
```

---

## 4. Easing Functions

### Default Set (Use These)

```css
/* Entrances: ease-out */
.entering {
  transition: transform 200ms ease-out;
}

/* Exits: ease-in */
.exiting {
  transition: opacity 150ms ease-in;
}

/* Movement: ease-in-out */
.moving {
  transition: transform 300ms ease-in-out;
}
```

### Standard CSS Easings Only

```css
/* ALLOWED */
ease
ease-in
ease-out
ease-in-out
linear

/* NEVER without explicit request */
cubic-bezier(...)  /* Custom curves add complexity */
```

---

## 5. prefers-reduced-motion (MANDATORY)

### CSS Implementation

```css
/* Always provide reduced motion fallback */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### JavaScript Check

```typescript
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches

function animate(element: HTMLElement) {
  if (prefersReducedMotion) {
    // Skip animation, apply final state immediately
    element.style.opacity = '1'
    return
  }

  // Normal animation
  element.animate([
    { opacity: 0 },
    { opacity: 1 }
  ], { duration: 200 })
}
```

---

## 6. Common Patterns

### Fade

```css
.fade-enter {
  opacity: 0;
}
.fade-enter-active {
  transition: opacity 200ms ease-out;
}
.fade-enter-to {
  opacity: 1;
}
```

### Slide Up (Modal)

```css
.modal-enter {
  opacity: 0;
  transform: translateY(16px);
}
.modal-enter-active {
  transition: all 200ms ease-out;
}
.modal-enter-to {
  opacity: 1;
  transform: translateY(0);
}
```

### Scale (Dropdown)

```css
.dropdown-enter {
  opacity: 0;
  transform: scale(0.95);
  transform-origin: top;
}
.dropdown-enter-active {
  transition: all 150ms ease-out;
}
.dropdown-enter-to {
  opacity: 1;
  transform: scale(1);
}
```

---

## 7. Looping Animations

### Rules

```
MUST: Pause when off-screen (Intersection Observer)
MUST: Provide user control to stop
MUST: Limit to essential UI (loading spinners)
NEVER: Decorative infinite animations
```

### Pause Off-Screen

```typescript
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    const animation = entry.target.querySelector('.spinner')
    if (entry.isIntersecting) {
      animation?.classList.remove('paused')
    } else {
      animation?.classList.add('paused')
    }
  })
})

observer.observe(container)
```

```css
.spinner {
  animation: spin 1s linear infinite;
}
.spinner.paused {
  animation-play-state: paused;
}
```

---

## 8. Performance

### will-change Usage

```css
/* NEVER apply permanently */
.element {
  will-change: transform; /* BAD: always on */
}

/* Apply only during animation */
.element:hover {
  will-change: transform;
}
.element.animating {
  will-change: transform;
}
```

### Avoid Large Blur

```css
/* NEVER: Performance killer */
.overlay {
  backdrop-filter: blur(20px);
  transition: backdrop-filter 300ms; /* Very expensive */
}

/* If blur needed, keep small and don't animate */
.overlay {
  backdrop-filter: blur(8px); /* OK, but no transition */
}
```

### Batch DOM Reads/Writes

```typescript
// BAD: Forces layout thrashing
elements.forEach(el => {
  const height = el.offsetHeight // READ
  el.style.transform = `translateY(${height}px)` // WRITE
})

// GOOD: Batch reads, then writes
const heights = elements.map(el => el.offsetHeight) // All READs
elements.forEach((el, i) => {
  el.style.transform = `translateY(${heights[i]}px)` // All WRITEs
})
```

---

## 9. Interruptible Animations

### Cancel on New Interaction

```typescript
let currentAnimation: Animation | null = null

function startAnimation() {
  // Cancel previous animation
  currentAnimation?.cancel()

  // Start new animation
  currentAnimation = element.animate([
    { transform: 'translateX(0)' },
    { transform: 'translateX(100px)' }
  ], { duration: 300 })
}
```

---

## Checklist

Before adding any animation:

- [ ] Is it explicitly requested? (If no, don't add it)
- [ ] Uses only transform/opacity?
- [ ] Duration ≤ 200ms for feedback, ≤ 500ms total?
- [ ] Uses standard easing (ease-out for enter)?
- [ ] prefers-reduced-motion handled?
- [ ] No `transition: all`?
- [ ] No custom easing curves?
- [ ] Looping animations pause off-screen?
- [ ] No permanent will-change?
- [ ] No large blur animations?

---

## Quick Reference

### Allowed

```css
transition: transform 200ms ease-out;
transition: opacity 150ms ease-in;
transform: translateY(0);
animation: spin 1s linear infinite; /* Only for spinners */
```

### Forbidden

```css
transition: all 300ms;           /* "all" forbidden */
transition: width 200ms;         /* Layout property */
transition: height 200ms;        /* Layout property */
animation: bounce 2s infinite;   /* Decorative loop */
will-change: transform;          /* Permanent */
backdrop-filter: blur(20px);     /* Large blur */
cubic-bezier(0.68, -0.55, 0.27, 1.55); /* Custom curve */
```
