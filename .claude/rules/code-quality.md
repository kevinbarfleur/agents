---
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx", "**/*.py", "**/*.go", "**/*.rs", "**/*.vue", "**/*.svelte"]
---

# Code Quality Rules

Règles de qualité de code applicables à tous les langages.

## Universal Principles

### 1. Type Safety

#### Strict Mode (TypeScript/Python with mypy/etc.)
- Activer le mode strict
- Pas d'échappatoires sans documentation

#### Types Explicites aux Frontières
```typescript
// ✅ BON - Types explicites
export function processData(input: InputType): OutputType {
  // ...
}

// ❌ MAUVAIS - Types implicites sur export
export function processData(input) {
  // ...
}
```

#### Pas de `any` / `Any` sans justification
```typescript
// ❌ MAUVAIS
function process(data: any): any { ... }

// ✅ BON - Si nécessaire, documenter
// @ts-expect-error: External API returns untyped response
const result = externalApi.call() as ExpectedType
```

### 2. Naming Conventions

| Type | Convention | Exemple |
|------|------------|---------|
| Interface/Type | PascalCase | `UserProfile` |
| Class | PascalCase | `HttpClient` |
| Function | camelCase | `getUserById` |
| Variable | camelCase | `currentUser` |
| Constant | UPPER_SNAKE | `MAX_RETRIES` |
| File | kebab-case | `user-service.ts` |
| Private | _prefix ou # | `_internalState` |

### 3. Function Design

#### Single Responsibility
```typescript
// ❌ MAUVAIS - Fait trop de choses
function processUserAndSendEmail(user: User) {
  validateUser(user)
  saveToDatabase(user)
  sendWelcomeEmail(user)
  logAnalytics(user)
}

// ✅ BON - Responsabilités séparées
function createUser(user: User): User {
  return saveToDatabase(validateUser(user))
}
// Appeler séparément: sendWelcomeEmail, logAnalytics
```

#### Limite de paramètres (max 3-4)
```typescript
// ❌ MAUVAIS
function createUser(name, email, age, address, phone, role) { ... }

// ✅ BON
interface CreateUserInput {
  name: string
  email: string
  age?: number
  address?: Address
}
function createUser(input: CreateUserInput) { ... }
```

#### Early returns
```typescript
// ❌ MAUVAIS
function process(data) {
  if (data) {
    if (data.isValid) {
      // ... beaucoup de code
    }
  }
}

// ✅ BON
function process(data) {
  if (!data) return
  if (!data.isValid) return

  // ... code principal
}
```

### 4. Error Handling

#### Explicit errors
```typescript
// ✅ BON - Erreurs typées
class ValidationError extends Error {
  constructor(message: string, public field: string) {
    super(message)
  }
}

// ✅ BON - Result type
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E }
```

#### Pas de silent failures
```typescript
// ❌ MAUVAIS
try {
  riskyOperation()
} catch (e) {
  // silence
}

// ✅ BON
try {
  riskyOperation()
} catch (e) {
  logger.error('Operation failed', e)
  throw new OperationError('Could not complete operation', e)
}
```

### 5. Immutability by Default

```typescript
// ✅ Préférer readonly
interface State {
  readonly items: ReadonlyArray<Item>
  readonly lastUpdated: Date
}

// ✅ Préférer const
const config = Object.freeze({
  maxItems: 100,
  timeout: 5000
})

// ✅ Éviter les mutations
const newItems = [...items, newItem] // au lieu de items.push(newItem)
```

### 6. Comments

#### Quand commenter
- Expliquer le "pourquoi", pas le "quoi"
- Documenter les workarounds et hacks
- Ajouter des liens vers issues/docs

```typescript
// ❌ MAUVAIS - Dit ce que le code fait déjà
// Incrémente i
i++

// ✅ BON - Explique pourquoi
// Skip first element because it's the header row
for (let i = 1; i < rows.length; i++) { ... }

// ✅ BON - Référence externe
// Workaround for Chrome bug: https://crbug.com/123456
```

### 7. Code Organization

#### Import order
1. Built-in modules
2. External dependencies
3. Internal modules (absolute paths)
4. Relative imports
5. Type imports

```typescript
// Built-in
import { readFile } from 'fs'

// External
import { ref, computed } from 'vue'
import axios from 'axios'

// Internal
import { useStore } from '@/stores/main'
import { formatDate } from '@/utils/date'

// Relative
import { helper } from './helper'

// Types
import type { User } from '@/types'
```

### 8. Tests

#### Naming
```typescript
// Format: should [expected behavior] when [condition]
it('should return empty array when input is null', () => { ... })
it('should throw ValidationError when email is invalid', () => { ... })
```

#### AAA Pattern
```typescript
it('should calculate total correctly', () => {
  // Arrange
  const items = [{ price: 10 }, { price: 20 }]

  // Act
  const result = calculateTotal(items)

  // Assert
  expect(result).toBe(30)
})
```

## Language-Specific

### TypeScript
- `strict: true` obligatoire
- Éviter les assertions de type (`as X`) aux frontières
- Préférer les unions discriminées
- Utiliser `unknown` au lieu de `any` si possible

### Python
- Suivre PEP 8
- Type hints obligatoires sur les fonctions publiques
- Docstrings pour les modules et classes
- `mypy --strict` si possible

### Go
- Suivre Effective Go
- `gofmt` obligatoire
- Gérer toutes les erreurs explicitement
- Éviter `interface{}` sans justification

### Rust
- `clippy` obligatoire
- Gérer tous les `Result` et `Option`
- Documenter les `unsafe` blocks

## Anti-Patterns à Éviter

| Anti-Pattern | Problème | Solution |
|--------------|----------|----------|
| Magic numbers | Incompréhensible | Constantes nommées |
| God objects | Trop de responsabilités | Découper en modules |
| Premature optimization | Complexité inutile | Profile first |
| Copy-paste | Duplication | Abstraction (si > 2 fois) |
| Deep nesting | Illisible | Early returns, extract functions |
| Boolean parameters | Confusing API | Enum ou options object |
