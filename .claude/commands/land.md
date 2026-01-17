# /project:land — Finaliser et commit

Tu **FINALISES** le travail en cours.

## Pré-requis
- Travail terminé et fonctionnel
- Types OK
- Tests OK (si applicable)

## Workflow

### 1. Vérifications finales
```bash
$TYPECHECK_COMMAND
$LINT_COMMAND
$TEST_COMMAND
```

### 2. Review des changements
```bash
git status
git diff
```

### 3. Staging intelligent
```
- Grouper les changements logiquement
- Un commit = une unité logique
- Ne pas mélanger feature + refactor + fix
```

### 4. Message de commit
Format conventionnel:
```
<type>: <description courte>

[Corps optionnel - le "pourquoi"]

🤖 Generated with Claude Code
```

Types:
- `feat:` nouvelle fonctionnalité
- `fix:` correction de bug
- `refactor:` refactoring sans changement de comportement
- `test:` ajout/modification de tests
- `docs:` documentation
- `style:` formatage, typos
- `chore:` maintenance, dépendances

### 5. Commit
```bash
git add <files>
git commit -m "<message>"
```

## Règles
- ✅ Un commit doit compiler
- ✅ Un commit doit avoir des tests verts
- ✅ Message clair et descriptif
- ❌ Pas de "WIP" ou "fix"
- ❌ Pas de commits géants fourre-tout

## Placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$LINT_COMMAND` : commande de lint
- `$TEST_COMMAND` : commande de tests
