# Agent Instructions

> Standard agent file for AI coding tools (Cursor, Windsurf, OpenCode, Claude Code, etc.)

## Overview

This is a **starter template** for configuring AI agents in your projects. Copy the `.claude/` folder to your project and customize.

## Quick Start

```bash
# Copy to your project
cp -r .claude /path/to/your-project/

# Customize philosophy
vim .claude/rules/philosophy.md
```

---

## Core Principles

Adapt these to your project:

| Principle | Rule |
|-----------|------|
| **Type Safety** | Strict mode, explicit types at boundaries |
| **Simplicity** | KISS, no premature abstractions |
| **Security** | Validate inputs, no hardcoded secrets |
| **Accessibility** | WCAG 2.1 AA compliance |

---

## UI Guidelines (Critical)

### Accessibility (WCAG 2.1 AA)

```
MUST: aria-label on icon-only buttons
MUST: :focus-visible for keyboard navigation
MUST: 4.5:1 color contrast minimum
MUST: Honor prefers-reduced-motion
MUST: Use semantic HTML before ARIA
MUST: aria-live for async updates (toasts)

NEVER: Remove focus outlines
NEVER: Color-only information
NEVER: Auto-playing animations without control
```

### Keyboard & Interactions

```
MUST: Keyboard works everywhere
MUST: Enter submits forms
MUST: Escape closes modals
MUST: Focus trap in modals/dialogs
MUST: Confirm destructive actions

SHOULD: Support Tab navigation
SHOULD: Show loading states on buttons
SHOULD: Announce errors next to trigger
```

### Animations

```
MUST: Only animate transform and opacity (compositor props)
MUST: Respect prefers-reduced-motion
MUST: Max 200ms for interaction feedback

NEVER: Animate layout properties (width, height, margin)
NEVER: Use transition: all
NEVER: Add animation unless explicitly requested
NEVER: Exceed 500ms for any animation
```

### Forms

```
MUST: Labels on all inputs
MUST: Error messages next to the field
MUST: Never block paste

SHOULD: Inline validation with debounce
SHOULD: Clear error on input change
```

---

## Code Quality

### Type Safety

```typescript
// GOOD: Explicit types at boundaries
export function processData(input: InputType): OutputType { }

// BAD: Implicit any
export function processData(input) { }
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Interface/Type | PascalCase | `UserProfile` |
| Function | camelCase | `getUserById` |
| Constant | UPPER_SNAKE | `MAX_RETRIES` |
| File | kebab-case | `user-service.ts` |

### Error Handling

```typescript
// Use Result types or explicit errors
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E }
```

---

## Security

```
MUST: Validate all external inputs
MUST: Sanitize user content before rendering
MUST: Use parameterized queries (no SQL injection)

NEVER: Hardcode secrets
NEVER: Use eval() or innerHTML with user content
NEVER: Trust client-side validation alone
```

---

## Detailed Documentation

| Topic | File |
|-------|------|
| Philosophy | `.claude/rules/philosophy.md` |
| Code Quality | `.claude/rules/code-quality.md` |
| Security | `.claude/rules/security.md` |
| Accessibility | `.claude/rules/accessibility.md` |
| Animations | `.claude/rules/animation.md` |
| UI Interactions | `.claude/rules/ui-interactions.md` |

---

## Agents

### Core Agents (Always Active)

| Agent | Role |
|-------|------|
| `senior-reviewer` | Final review, veto power |
| `architect` | Architecture decisions |
| `test-runner` | Tests and coverage |
| `security-reviewer` | Security audit |
| `docs-scribe` | Documentation |

### Specialist Agents (Enable as Needed)

| Agent | Role | When to Enable |
|-------|------|----------------|
| `design-system-guardian` | UI/UX consistency | Frontend projects |
| `integrator` | External APIs | Complex integrations |
| `platform-specialist` | Desktop/Mobile | Native apps |

---

## Commands

| Command | Usage |
|---------|-------|
| `/project:feature` | New feature |
| `/project:fix` | Bug fix |
| `/project:hotfix` | Urgent minimal fix |
| `/project:refactor` | Architectural refactoring |
| `/project:test` | Add/fix tests |
| `/project:land` | Finalize + commit |
| `/project:review` | Launch senior review |

---

## Definition of Done

Before any PR:

- [ ] Types explicit at boundaries
- [ ] No `any` without justification
- [ ] Tests cover critical paths
- [ ] No security vulnerabilities
- [ ] Keyboard navigation works (if UI)
- [ ] Focus states visible (if UI)
- [ ] prefers-reduced-motion honored (if animations)
- [ ] Lint passes
- [ ] Tests pass
