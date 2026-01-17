# /project:feature — Nouvelle fonctionnalité

Tu démarres une **NOUVELLE FEATURE**.

## Contexte requis (MAXIMUM)
- Rule: `.claude/rules/philosophy.md`
- Rule: `.claude/rules/code-quality.md`

## Workflow

### 1. Comprendre
```
- Lire l'input utilisateur
- Identifier le scope exact
- Vérifier que c'est IN SCOPE (philosophy.md)
```

### 2. Planifier
```
- Lister les fichiers à créer/modifier
- Identifier les dépendances
- Proposer un plan d'action (3-5 étapes max)
```

### 3. Implémenter
```
- Suivre le plan étape par étape
- Commiter mentalement chaque étape
- Garder les changements minimaux et focalisés
```

### 4. Valider
```
- $TYPECHECK_COMMAND
- $LINT_COMMAND
- $TEST_COMMAND (si applicable)
```

### 5. Finaliser
```
- Proposer /review pour validation senior
- OU /land si changement mineur
```

## Placeholders à configurer
- `$TYPECHECK_COMMAND` : ex. `pnpm typecheck`, `mypy .`, `go vet ./...`
- `$LINT_COMMAND` : ex. `pnpm lint`, `ruff check`, `golangci-lint run`
- `$TEST_COMMAND` : ex. `pnpm test`, `pytest`, `go test ./...`

## Anti-patterns
- ❌ Ne pas over-engineer
- ❌ Ne pas ajouter de features non demandées
- ❌ Ne pas refactorer du code hors scope
