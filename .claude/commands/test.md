# /project:test — Ajouter ou fixer des tests

Tu travailles sur les **TESTS**.

## Contexte requis
- Rule: `.claude/rules/code-quality.md`
- Agent: `test-runner`

## Modes

### Mode: Ajouter des tests
```
- Identifier le code non couvert
- Écrire des tests unitaires/intégration
- Suivre les patterns existants
```

### Mode: Fixer des tests cassés
```
- Comprendre pourquoi le test échoue
- Déterminer si c'est le test ou le code qui est faux
- Corriger l'élément fautif
```

### Mode: Améliorer la couverture
```
- Analyser la couverture actuelle
- Prioriser les chemins critiques
- Ajouter des tests de manière incrémentale
```

## Workflow

### 1. Analyser
```
- $TEST_COMMAND pour voir l'état actuel
- Identifier les gaps ou échecs
```

### 2. Implémenter
```
- Un test = un comportement
- Nommer clairement: "should [behavior] when [condition]"
- Pattern AAA: Arrange, Act, Assert
```

### 3. Valider
```
- $TEST_COMMAND --coverage (si disponible)
- Tous les tests passent
- Pas de tests flaky
```

### 4. Finaliser
```
- /land avec "test: [description]"
```

## Patterns de test
```typescript
// Format de nommage
describe('ComponentName', () => {
  it('should return empty array when input is null', () => {
    // Arrange
    const input = null

    // Act
    const result = process(input)

    // Assert
    expect(result).toEqual([])
  })
})
```

## Anti-patterns
- ❌ Tests qui testent l'implémentation, pas le comportement
- ❌ Tests avec des dépendances externes non mockées
- ❌ Tests qui dépendent de l'ordre d'exécution

## Placeholder
- `$TEST_COMMAND` : ex. `pnpm test`, `pytest`, `go test ./...`
