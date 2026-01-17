# /project:status — État du repository

Tu affiches l'**ÉTAT ACTUEL** du projet.

## Informations à collecter

### 1. État Git
```bash
git status
git branch -v
git log --oneline -5
```

### 2. Santé du projet
```bash
$TYPECHECK_COMMAND
$LINT_COMMAND
$TEST_COMMAND
```

### 3. Travail en cours
- Fichiers modifiés non commités
- Branches actives
- TODOs dans le code (optionnel)

## Format de sortie

```markdown
## 📊 Status Report

### Git
- **Branch**: `feature/xyz`
- **Ahead/Behind**: 3 ahead, 0 behind origin
- **Uncommitted**: 2 files modified

### Health
- **Types**: ✅ OK
- **Lint**: ✅ OK
- **Tests**: ✅ 42/42 passing

### Recent commits
1. abc1234 - feat: add user profile
2. def5678 - fix: login validation
3. ghi9012 - refactor: auth module

### Modified files
- src/components/Profile.vue (modified)
- src/stores/user.ts (modified)
```

## Actions suggérées
Selon l'état, suggérer:
- Si dirty → "Considérer /land pour commit"
- Si tests fail → "Corriger les tests avec /fix"
- Si lint errors → "Corriger avec /typo ou /style"

## Placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$LINT_COMMAND` : commande de lint
- `$TEST_COMMAND` : commande de tests
