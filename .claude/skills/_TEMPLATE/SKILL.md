# Skill: [skill-name]

> **Template de skill** — Copiez ce dossier et personnalisez-le pour votre domaine.
>
> Les skills fournissent du contexte condensé pour des domaines spécifiques.
> Ils sont invoqués automatiquement ou via `/skill:[name]`.

## Metadata

```yaml
name: skill-name
description: |
  Brief description of what this skill provides.
  When should it be used? What context does it give?
triggers:
  - keyword1
  - keyword2
  - pattern/*
```

## Quick Reference

<!-- Résumé ultra-condensé pour injection rapide dans le contexte -->

### Core Concepts
| Concept | Description |
|---------|-------------|
| Concept1 | Brief explanation |
| Concept2 | Brief explanation |
| Concept3 | Brief explanation |

### Key Files
| Path | Purpose |
|------|---------|
| `src/module/` | Main implementation |
| `src/types/` | Type definitions |

### Patterns
```typescript
// Pattern 1: [Name]
// When to use: [description]
const example = doSomething()

// Pattern 2: [Name]
// When to use: [description]
const another = doAnother()
```

## Architecture

<!-- Vue d'ensemble de l'architecture du domaine -->

```
┌─────────────────┐
│   Component A   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Component B   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Component C   │
└─────────────────┘
```

## Rules

<!-- Règles spécifiques à ce domaine -->

### DO
- ✅ Rule 1
- ✅ Rule 2
- ✅ Rule 3

### DON'T
- ❌ Anti-pattern 1
- ❌ Anti-pattern 2
- ❌ Anti-pattern 3

## Common Tasks

### Task 1: [Name]
```typescript
// Step 1
// Step 2
// Step 3
```

### Task 2: [Name]
```typescript
// Step 1
// Step 2
// Step 3
```

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Issue 1 | Why it happens | How to fix |
| Issue 2 | Why it happens | How to fix |

## Related

- Agent: `agent-name` - When to use
- Rule: `rule-name` - What it enforces
- Command: `/command` - When to invoke

## References

<!-- Liens vers documentation détaillée si nécessaire -->

- `./reference.md` - Documentation complète
- External: [link](url) - Resource name
