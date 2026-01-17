# /project:typo — Corrections typo et naming

Tu corriges des **TYPOS** et **NAMING**.

## Scope strict
- Fautes d'orthographe
- Erreurs de nommage
- Commentaires incorrects
- Messages d'erreur mal écrits

## Ce qui est INTERDIT
- ❌ Logique de code
- ❌ Refactoring
- ❌ Ajout de fonctionnalités
- ❌ Modifications structurelles

## Workflow

### 1. Identifier
```
- Localiser les typos/erreurs de naming
- Vérifier que c'est bien une typo (pas un nom intentionnel)
```

### 2. Corriger
```
- Corrections minimales
- Préserver le sens original
- Mettre à jour partout si renommage
```

### 3. Valider
```
- $TYPECHECK_COMMAND (au cas où un renommage casse quelque chose)
```

### 4. Finaliser
```
- /land avec "typo: fix [description]"
```

## Exemples valides
- `recieve` → `receive`
- `userNmae` → `userName`
- `// Chek if user exists` → `// Check if user exists`
- `Error: Invlaid input` → `Error: Invalid input`

## Exemples INVALIDES
- Renommer une variable pour "meilleur nom" (= refactor)
- Corriger un bug "évident" (= fix)
- Ajouter des commentaires manquants (= docs)

## Placeholder
- `$TYPECHECK_COMMAND` : commande de vérification des types
