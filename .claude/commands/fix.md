# /project:fix — Correction de bug

Tu corriges un **BUG EXISTANT**.

## Contexte requis
- Rule: `.claude/rules/code-quality.md`

## Workflow

### 1. Reproduire
```
- Comprendre le bug décrit
- Identifier où il se manifeste
- Trouver la root cause (pas juste le symptôme)
```

### 2. Analyser
```
- Lire le code concerné
- Comprendre pourquoi le bug existe
- Identifier si d'autres endroits sont affectés
```

### 3. Corriger
```
- Fix minimal et ciblé
- Ne pas refactorer en même temps
- Garder le changement atomique
```

### 4. Valider
```
- $TYPECHECK_COMMAND
- $TEST_COMMAND
- Vérifier que le fix ne casse rien d'autre
```

### 5. Finaliser
```
- /land avec message descriptif du fix
```

## Placeholders à configurer
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$TEST_COMMAND` : commande de tests

## Anti-patterns
- ❌ Ne pas refactorer pendant un fix
- ❌ Ne pas ajouter de features
- ❌ Ne pas "améliorer" le code autour
