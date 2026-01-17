# /project:refactor — Refactoring architectural

Tu fais un **REFACTORING STRUCTUREL**.

## Contexte requis (MAXIMUM)
- Rule: `.claude/rules/philosophy.md`
- Rule: `.claude/rules/code-quality.md`
- Agent: `architect` (OBLIGATOIRE pour décisions)

## Workflow

### 1. Analyser
```
- Comprendre l'état actuel
- Identifier les problèmes structurels
- Documenter le "pourquoi" du refactor
```

### 2. Planifier avec Architect
```
- Invoquer l'agent architect
- Définir l'état cible
- Lister les étapes de migration
- Identifier les risques
```

### 3. Exécuter par étapes
```
- Une étape = un commit logique
- Chaque étape doit compiler
- Tests verts à chaque étape
```

### 4. Valider
```
- $TYPECHECK_COMMAND
- $TEST_COMMAND (couverture complète)
- Pas de régression
```

### 5. Finaliser
```
- /review OBLIGATOIRE pour refactors majeurs
- Documentation si API publique change
```

## Règles
- ✅ Behavior identique après refactor
- ✅ Tests existants doivent passer
- ❌ Pas de nouvelles features pendant un refactor
- ❌ Pas de fix de bugs pendant un refactor

## Placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$TEST_COMMAND` : commande de tests
