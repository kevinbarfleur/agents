# /project:hotfix — Correction urgente minimale

Tu fais un **HOTFIX URGENT**.

## Règles strictes
- **MINIMUM** de changements
- **AUCUN** refactoring
- **AUCUNE** amélioration

## Workflow

### 1. Identifier
```
- Localiser le problème exact
- Une seule cause, une seule correction
```

### 2. Corriger
```
- Changement le plus petit possible
- Pas de "tant qu'on y est"
- Pas de cleanup
```

### 3. Valider
```
- $TYPECHECK_COMMAND
- Test manuel si nécessaire
```

### 4. Finaliser
```
- /land immédiatement
- Message: "hotfix: [description courte]"
```

## Ce qui est INTERDIT
- ❌ Refactoring
- ❌ Renommage
- ❌ Ajout de types
- ❌ Amélioration de code
- ❌ Fix de lint non bloquant

## Placeholder
- `$TYPECHECK_COMMAND` : commande de vérification des types
