# /project:style — Ajustements UI/Style

Tu fais des **AJUSTEMENTS VISUELS**.

## Scope
- CSS/styles
- Spacing, margins, padding
- Couleurs, typographie
- Animations légères
- Responsive adjustments

## Ce qui est INTERDIT
- ❌ Logique JavaScript/TypeScript
- ❌ Changements de structure HTML majeurs
- ❌ Nouvelles fonctionnalités
- ❌ Refactoring de composants

## Contexte recommandé
- Agent: `design-system-guardian` (si disponible)
- Skill: design-system (si disponible)

## Workflow

### 1. Comprendre
```
- Quel est l'ajustement demandé?
- Impact sur le reste de l'UI?
- Tokens de design existants?
```

### 2. Implémenter
```
- Utiliser les tokens existants si possible
- Éviter les valeurs hardcodées
- Garder la cohérence avec le design system
```

### 3. Valider
```
- Vérifier visuellement
- Tester responsive (si applicable)
- $TYPECHECK_COMMAND
```

### 4. Finaliser
```
- /land avec "style: [description]"
```

## Bonnes pratiques
```css
/* ✅ BON - Utiliser des tokens */
.component {
  padding: var(--spacing-md);
  color: var(--color-text-primary);
}

/* ❌ MAUVAIS - Valeurs hardcodées */
.component {
  padding: 16px;
  color: #333333;
}
```

## Placeholder
- `$TYPECHECK_COMMAND` : commande de vérification des types
