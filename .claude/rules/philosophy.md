---
globs: ["**/*"]
---

# Project Philosophy

> **À CUSTOMISER** — Ce fichier définit les principes fondamentaux de votre projet.
> Le senior-reviewer l'utilise pour valider ou bloquer les changements.

## Core Principles (NON-NEGOTIABLE)

<!--
Listez ici les principes fondamentaux de votre projet.
Exemples selon le type de projet:
-->

### 1. [Principe 1]
<!--
Exemples:
- Offline-First: L'application doit fonctionner 100% hors ligne
- API-First: Toute fonctionnalité expose d'abord une API
- Privacy-First: Aucune donnée utilisateur n'est collectée
- Performance-First: Chaque feature doit être benchmarkée
-->

Description du principe et pourquoi il est non-négociable.

### 2. [Principe 2]

Description du principe.

### 3. [Principe 3]

Description du principe.

### 4. Simplicity Over Cleverness (TOUJOURS APPLICABLE)
- Pas d'abstractions prématurées
- 3 lignes similaires > 1 abstraction inutile
- Pas de hacks de backward-compat (supprimer le code mort)
- Code lisible = code auto-documenté

## Out of Scope (BLOCKED)

Ces features sont **interdites**. Ne pas implémenter, ne pas discuter:

| Feature | Raison |
|---------|--------|
| [Feature 1] | [Raison] |
| [Feature 2] | [Raison] |
| [Feature 3] | [Raison] |

<!--
Exemples:
- Real-time collaboration | Multi-user = hors philosophie
- Backend/Cloud | Pas de serveur, pas de vendor lock-in
- User accounts | Pas d'authentification, pas de login
- Plugin marketplace | Pas de store de plugins tiers
- Monetization | Pas de features payantes
- Analytics/tracking | Pas de télémétrie utilisateur
-->

## In Scope (V1)

Features prévues pour la première version:

- [ ] [Feature 1]
- [ ] [Feature 2]
- [ ] [Feature 3]

## Decision Framework

Quand un doute survient, poser ces questions dans l'ordre:

1. **Respecte-t-il les principes fondamentaux?** → Si non, rejeter
2. **Est-ce dans le scope?** → Si non, rejeter ou reporter
3. **Est-ce la solution la plus simple?** → Si non, simplifier
4. **Un dev solo peut-il le maintenir?** → Si non, reconsidérer
5. **Est-ce réversible facilement?** → Si non, bien réfléchir

## Technical Decisions

### Stack
<!-- Documenter les choix technologiques -->

| Aspect | Choix | Justification |
|--------|-------|---------------|
| Language | [ex: TypeScript] | [raison] |
| Framework | [ex: Vue 3] | [raison] |
| Build | [ex: Vite] | [raison] |
| Tests | [ex: Vitest] | [raison] |
| Styling | [ex: UnoCSS] | [raison] |

### Patterns

<!-- Documenter les patterns obligatoires -->

| Pattern | Usage | Fichier de référence |
|---------|-------|---------------------|
| [Pattern 1] | [quand l'utiliser] | [path/to/example.ts] |
| [Pattern 2] | [quand l'utiliser] | [path/to/example.ts] |

## Decision Log

<!-- Historique des décisions importantes -->

### YYYY-MM-DD: [Titre de la décision]
**Contexte**: Pourquoi cette décision était nécessaire?
**Décision**: Qu'a-t-on décidé?
**Conséquences**: Qu'est-ce que cela implique pour la suite?

---

## Notes pour le Senior Reviewer

Quand tu reviews, vérifie que chaque changement:

1. ✅ Respecte les principes listés ci-dessus
2. ✅ N'introduit pas de feature out-of-scope
3. ✅ Est la solution la plus simple au problème
4. ✅ N'ajoute pas de complexité inutile
5. ✅ Est maintenable par un dev solo

**BLOQUER** si une de ces conditions n'est pas respectée.
