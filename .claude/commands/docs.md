# /project:docs — Documentation

Tu travailles sur la **DOCUMENTATION**.

## Contexte requis
- Agent: `docs-scribe`

## Types de documentation

### Code documentation
```
- JSDoc / docstrings
- Commentaires inline (pourquoi, pas quoi)
- README de modules
```

### User documentation
```
- Guides d'utilisation
- API documentation
- Tutoriels
```

### Architecture documentation
```
- ADRs (Architecture Decision Records)
- Diagrammes
- Documentation technique
```

## Workflow

### 1. Auditer l'existant
```
- Documentation actuelle
- Écarts avec le code
- Sections manquantes
```

### 2. Planifier
```
- Prioriser les manques critiques
- Identifier le public cible
- Définir le format approprié
```

### 3. Rédiger
```
- Clair et concis
- Exemples concrets
- À jour avec le code
```

### 4. Valider
```
- Relecture
- Vérification des exemples de code
- Liens fonctionnels
```

### 5. Finaliser
```
- /land avec "docs: [description]"
```

## Règles de documentation
- ✅ Expliquer le "pourquoi", pas le "quoi"
- ✅ Garder synchronisé avec le code
- ✅ Exemples fonctionnels
- ❌ Pas de documentation obsolète
- ❌ Pas de duplication avec le code

## Format JSDoc/Docstring
```typescript
/**
 * Calculates the total price including tax.
 *
 * @param items - Array of items with price property
 * @param taxRate - Tax rate as decimal (e.g., 0.2 for 20%)
 * @returns Total price with tax applied
 *
 * @example
 * const total = calculateTotal([{ price: 100 }], 0.2)
 * // Returns: 120
 */
function calculateTotal(items: Item[], taxRate: number): number
```
