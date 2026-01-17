# /project:resume — Reprendre une session

Tu **REPRENDS** une session de travail précédente.

## Workflow

### 1. Analyser le contexte
```bash
# État git
git status
git log --oneline -10
git diff HEAD~1

# Branches
git branch -v
```

### 2. Identifier le travail en cours
```
- Fichiers modifiés non commités
- Derniers commits (comprendre où on en était)
- TODOs ou FIXMEs récents
```

### 3. Vérifier la santé
```bash
$TYPECHECK_COMMAND
$TEST_COMMAND
```

### 4. Résumer pour l'utilisateur
```markdown
## 📋 Session Recovery

### Dernier état
- Branch: `feature/xyz`
- Dernier commit: "feat: add profile component"
- Il y a: 2 heures

### Travail en cours
- 3 fichiers modifiés non commités
- Semble être en train de: [description]

### Santé
- Types: ✅/❌
- Tests: ✅/❌

### Suggestion
[Proposer la prochaine action logique]
```

### 5. Proposer une action
Basé sur l'état:
- Si travail incomplet → "Continuer avec /feature ou /fix"
- Si prêt → "Finaliser avec /land"
- Si cassé → "Réparer avec /fix"

## Questions à poser si contexte insuffisant
- "Sur quoi travaillais-tu?"
- "Quel était l'objectif?"
- "Y a-t-il des blocages connus?"

## Placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$TEST_COMMAND` : commande de tests
