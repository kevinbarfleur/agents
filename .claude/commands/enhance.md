# /project:enhance — Amélioration existante

Tu améliores une **FEATURE EXISTANTE**.

## Contexte requis
- Rule: `.claude/rules/code-quality.md`

## Workflow

### 1. Comprendre l'existant
```
- Lire le code actuel
- Comprendre le comportement actuel
- Identifier ce qui doit changer
```

### 2. Planifier
```
- Changements minimaux pour l'amélioration
- Pas de refactoring majeur
- Garder la rétrocompatibilité si possible
```

### 3. Implémenter
```
- Modifications ciblées
- Préserver les tests existants
- Ajouter tests si nouveau comportement
```

### 4. Valider
```
- $TYPECHECK_COMMAND
- $TEST_COMMAND
```

### 5. Finaliser
```
- /land ou /review selon l'ampleur
```

## Anti-patterns
- ❌ Ne pas transformer en refactor
- ❌ Ne pas ajouter de features non demandées
- ❌ Ne pas casser l'API existante sans discussion

## Placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$TEST_COMMAND` : commande de tests
