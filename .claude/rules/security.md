---
globs: ["**/import*", "**/export*", "**/auth*", "**/api*", "**/input*", "**/upload*", "**/file*"]
---

# Security Rules

Règles de sécurité applicables à tous les projets.

## Context

Ces règles s'adaptent au type d'application:
- **Web app** → XSS, CSRF, injection
- **API** → Auth, rate limiting, validation
- **Desktop/Mobile** → File handling, IPC, permissions
- **CLI** → Command injection, path traversal

## Input Validation

### Règle fondamentale
> **NEVER trust user input**. Toujours valider côté serveur/backend.

### Patterns

```typescript
// ❌ DANGEREUX
function handleInput(data: any) {
  saveToDatabase(data)
}

// ✅ SÉCURISÉ
import { z } from 'zod'

const InputSchema = z.object({
  name: z.string().max(100),
  email: z.string().email(),
  age: z.number().positive().optional()
})

function handleInput(data: unknown) {
  const validated = InputSchema.parse(data)
  saveToDatabase(validated)
}
```

### Checklist validation
- [ ] Valider le type
- [ ] Valider la longueur/taille
- [ ] Valider le format
- [ ] Sanitizer si nécessaire
- [ ] Valider côté serveur (pas seulement client)

## HTML & XSS Prevention

### Règle fondamentale
> **NEVER insert user content as HTML** sans sanitization.

### Patterns

```typescript
// ❌ DANGEREUX
element.innerHTML = userContent
// Vue
<div v-html="userContent" />
// React
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// ✅ SÉCURISÉ - Texte pur
element.textContent = userContent
// Vue
<div>{{ userContent }}</div>
// React
<div>{userContent}</div>

// ✅ SÉCURISÉ - Si HTML nécessaire
import DOMPurify from 'dompurify'
element.innerHTML = DOMPurify.sanitize(userContent)
```

### Checklist XSS
- [ ] Pas de `innerHTML` avec input utilisateur
- [ ] Pas de `v-html` / `dangerouslySetInnerHTML` sans sanitization
- [ ] Pas de `eval()` avec input utilisateur
- [ ] Pas de `new Function()` avec input utilisateur

## File Operations

### Path Traversal Prevention

```typescript
// ❌ DANGEREUX
const filePath = `/uploads/${userInput}`
fs.readFile(filePath)

// ✅ SÉCURISÉ
import path from 'path'

const UPLOAD_DIR = '/app/uploads'
const safeName = path.basename(userInput) // Retire les ../
const safePath = path.join(UPLOAD_DIR, safeName)

// Vérifier que le chemin reste dans le répertoire autorisé
if (!safePath.startsWith(UPLOAD_DIR)) {
  throw new Error('Invalid path')
}

fs.readFile(safePath)
```

### File Upload Validation

```typescript
// Checklist upload
const validateUpload = (file: File) => {
  // Taille max
  if (file.size > MAX_FILE_SIZE) throw new Error('File too large')

  // Extension autorisée
  const ext = path.extname(file.name).toLowerCase()
  if (!ALLOWED_EXTENSIONS.includes(ext)) throw new Error('Invalid extension')

  // MIME type (ne pas faire confiance, mais vérifier)
  if (!ALLOWED_MIMES.includes(file.type)) throw new Error('Invalid type')

  // Nom de fichier sanitisé
  const safeName = sanitizeFilename(file.name)
}
```

## Command Injection

### Règle fondamentale
> **NEVER construct shell commands with user input**.

### Patterns

```typescript
// ❌ DANGEREUX
exec(`git clone ${userUrl}`)
exec(`convert ${inputFile} ${outputFile}`)

// ✅ SÉCURISÉ - Utiliser execFile ou spawn avec arguments séparés
import { execFile } from 'child_process'

execFile('git', ['clone', userUrl])
execFile('convert', [inputFile, outputFile])

// ✅ SÉCURISÉ - Si shell nécessaire, utiliser une allowlist
const ALLOWED_COMMANDS = ['ls', 'cat', 'head']
if (!ALLOWED_COMMANDS.includes(command)) {
  throw new Error('Command not allowed')
}
```

## SQL Injection

### Règle fondamentale
> **ALWAYS use parameterized queries**.

### Patterns

```typescript
// ❌ DANGEREUX
db.query(`SELECT * FROM users WHERE id = ${userId}`)
db.query(`SELECT * FROM users WHERE name = '${userName}'`)

// ✅ SÉCURISÉ - Paramètres
db.query('SELECT * FROM users WHERE id = ?', [userId])
db.query('SELECT * FROM users WHERE id = $1', [userId])

// ✅ SÉCURISÉ - ORM
User.findOne({ where: { id: userId } })
```

## Authentication & Authorization

### Passwords
- [ ] Jamais en clair dans la DB
- [ ] Hash avec bcrypt, argon2, ou scrypt
- [ ] Salt unique par utilisateur

```typescript
import bcrypt from 'bcrypt'

// Hash
const hash = await bcrypt.hash(password, 12)

// Verify
const valid = await bcrypt.compare(password, hash)
```

### Tokens
- [ ] JWT avec signature forte (RS256 ou HS256 avec secret long)
- [ ] Expiration courte pour access tokens
- [ ] Refresh tokens avec rotation
- [ ] Stockage sécurisé (httpOnly cookies, pas localStorage pour tokens sensibles)

### Sessions
- [ ] IDs de session aléatoires et longs
- [ ] Régénérer l'ID après login
- [ ] Invalider côté serveur au logout

## Secrets Management

### Règles
- [ ] Jamais de secrets dans le code source
- [ ] Jamais de secrets dans les logs
- [ ] Utiliser les variables d'environnement
- [ ] Rotation régulière

```typescript
// ❌ DANGEREUX
const API_KEY = 'sk-1234567890abcdef'

// ✅ SÉCURISÉ
const API_KEY = process.env.API_KEY
if (!API_KEY) throw new Error('API_KEY not configured')
```

### .gitignore obligatoire
```
.env
.env.local
*.pem
*.key
credentials.json
secrets/
```

## Dependencies

### Audit régulier
```bash
# Node.js
npm audit
pnpm audit

# Python
pip-audit
safety check

# Go
govulncheck ./...

# Rust
cargo audit
```

### High-risk dependencies
Certaines dépendances nécessitent une attention particulière:
- Parsers (XML, YAML, JSON)
- Compression/décompression
- Image processing
- Crypto libraries

## HTTP Security Headers

```typescript
// Headers recommandés
{
  'Content-Security-Policy': "default-src 'self'",
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
  'Referrer-Policy': 'strict-origin-when-cross-origin'
}
```

## Security Review Checklist

### Inputs
- [ ] Tous les inputs validés
- [ ] Validation côté serveur
- [ ] Limites de taille

### Outputs
- [ ] Pas d'injection HTML
- [ ] Pas de secrets dans les réponses
- [ ] Messages d'erreur génériques (pas de stack traces en prod)

### Auth
- [ ] Passwords hashés
- [ ] Sessions sécurisées
- [ ] Rate limiting

### Data
- [ ] Chiffrement en transit (HTTPS)
- [ ] Chiffrement au repos si sensible
- [ ] Accès contrôlé (authorization)

### Code
- [ ] Pas de secrets hardcodés
- [ ] Dépendances auditées
- [ ] Logs sans données sensibles
