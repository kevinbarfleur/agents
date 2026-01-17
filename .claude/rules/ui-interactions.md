---
globs: ["**/*.vue", "**/*.tsx", "**/*.jsx", "**/*.svelte", "**/*.html"]
---

# UI Interactions

Rules for keyboard navigation, focus management, loading states, forms, and error handling.

## 1. Keyboard Navigation

### MUST Implement

Every interactive element must be keyboard accessible:

- **Tab** for sequential navigation
- **Arrow keys** for lists, grids, menus
- **Enter** for activation
- **Escape** for dismissal
- **Space** for toggle/selection

### Patterns

| Context | Keys | Behavior |
|---------|------|----------|
| Modal/Dialog | `Escape` | Close |
| Form | `Enter` | Submit |
| Menu | `Arrow Up/Down` | Navigate items |
| Menu | `Enter` | Select item |
| Menu | `Escape` | Close |
| Toggle | `Space` | Toggle state |
| Button | `Enter` or `Space` | Activate |
| Tabs | `Arrow Left/Right` | Switch tab |
| Combobox | `Arrow Down` | Open dropdown |

### Implementation Example

```typescript
function handleKeyDown(e: KeyboardEvent) {
  switch (e.key) {
    case 'Escape':
      closeModal()
      break
    case 'Enter':
      if (!e.shiftKey) {
        e.preventDefault()
        submit()
      }
      break
    case 'ArrowDown':
      e.preventDefault()
      focusNextItem()
      break
  }
}
```

---

## 2. Focus Management

### Focus Visible (NON-NEGOTIABLE)

```css
/* MUST be styled - never remove */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* NEVER do this */
:focus { outline: none; } /* FORBIDDEN */
```

### Focus Traps

Modals and dialogs MUST trap focus:
- First focusable element receives focus on open
- Tab cycles within the modal only
- Focus returns to trigger element on close

### Focus Return

```typescript
// Store reference before opening
let triggerElement: HTMLElement | null = null

function openModal(trigger: HTMLElement) {
  triggerElement = trigger
  showModal()
}

function closeModal() {
  hideModal()
  // Return focus to trigger
  triggerElement?.focus()
}
```

### Skip Links

For pages with navigation:

```html
<a href="#main-content" class="sr-only focus:not-sr-only">
  Skip to main content
</a>

<nav><!-- Navigation --></nav>
<main id="main-content"><!-- Main content --></main>
```

---

## 3. Loading States

### Buttons

```html
<!-- Show loading state on async actions -->
<button disabled={isLoading}>
  {isLoading ? 'Saving...' : 'Save'}
</button>
```

### Pattern

```typescript
let isLoading = false

async function handleSubmit() {
  if (isLoading) return // Prevent double-submit

  isLoading = true
  try {
    await saveData()
  } finally {
    isLoading = false
  }
}
```

### Skeleton States

```html
<!-- Use structural skeletons for content loading -->
<div v-if="isLoading">
  <div class="skeleton h-4 w-3/4" />
  <div class="skeleton h-4 w-1/2 mt-2" />
</div>
<div v-else>
  <p>{{ content }}</p>
</div>
```

---

## 4. Form Patterns

### Enter Submits

```html
<form onsubmit="handleSubmit(event)">
  <input type="text" />
  <!-- Enter in input triggers submit -->
  <button type="submit">Submit</button>
</form>
```

### Labels Required

```html
<!-- MUST: Every input has a label -->
<label for="email">Email</label>
<input id="email" type="email" />

<!-- Or use aria-label for icon inputs -->
<input type="search" aria-label="Search" />
```

### Error Placement

```html
<!-- Errors MUST appear next to the field -->
<label for="password">Password</label>
<input id="password" type="password" aria-describedby="password-error" />
<p id="password-error" class="error">Password must be at least 8 characters</p>
```

### Inline Validation

```typescript
// Validate on blur, clear on input
function handleBlur(field: string) {
  errors[field] = validate(field)
}

function handleInput(field: string) {
  // Clear error when user starts typing
  if (errors[field]) {
    errors[field] = ''
  }
}
```

### Unsaved Changes Warning

```typescript
// Warn user before leaving with unsaved changes
window.addEventListener('beforeunload', (e) => {
  if (isDirty) {
    e.preventDefault()
    e.returnValue = ''
  }
})
```

### Never Block Paste

```html
<!-- MUST allow paste in all inputs -->
<!-- DO NOT use onpaste="return false" -->
<input type="text" />
```

---

## 5. Destructive Actions

### MUST Confirm

```typescript
// All destructive actions require confirmation
async function handleDelete() {
  const confirmed = await confirm('Delete item? This cannot be undone.')

  if (confirmed) {
    await deleteItem()
  }
}
```

### Visual Distinction

```html
<!-- Destructive buttons use distinct styling -->
<button class="btn-destructive">Delete</button>
```

---

## 6. Error States

### Show Near Action

```html
<!-- Error appears where user can act -->
<div class="form-row">
  <button onclick="save()">Save</button>
  <p v-if="saveError" class="error">{{ saveError }}</p>
</div>

<!-- NOT at the top of the page, far from action -->
```

### Clear on Retry

```typescript
let error: string | null = null

async function save() {
  error = null // Clear previous error
  try {
    await saveData()
  } catch (e) {
    error = e.message
  }
}
```

### Toast for Non-Blocking Errors

```typescript
// Use toast for errors that don't block flow
try {
  await exportFile()
} catch (e) {
  toast.error('Export failed. Please try again.')
}
```

---

## 7. Empty States

### MUST Have Clear Action

```html
<div v-if="items.length === 0" class="empty-state">
  <Icon name="inbox" size="48" />
  <p>No items yet</p>
  <!-- ONE clear action -->
  <button onclick="addItem()">Add your first item</button>
</div>
```

### Patterns by Context

| Context | Action |
|---------|--------|
| List empty | "Add first item" button |
| Search no results | "Clear filters" or "Try different terms" |
| Error state | "Retry" button |
| Permission denied | "Request access" or explanation |

---

## Checklist

New interactive component:

- [ ] Keyboard accessible (Tab, Enter, Escape)
- [ ] Focus visible styled (`:focus-visible`)
- [ ] Loading states for async actions
- [ ] Error states shown near action
- [ ] Labels on all inputs
- [ ] Destructive actions confirmed
- [ ] Empty states have clear action
