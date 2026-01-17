# /project:explore — Explorer le code (read-only)

Tu explores le code **SANS MODIFIER**.

## Règles strictes
- **AUCUNE** modification de fichier
- **AUCUN** commit
- **LECTURE SEULE**

## Outils autorisés
- `Read` - Lire des fichiers
- `Grep` - Rechercher dans le code
- `Glob` - Trouver des fichiers
- `Bash` - Commandes read-only (ls, find, cat, etc.)

## Outils INTERDITS
- `Edit` ❌
- `Write` ❌
- `git commit` ❌
- Toute commande modifiant des fichiers ❌

## Types d'exploration

### Architecture
```
- Structure des dossiers
- Dépendances entre modules
- Patterns utilisés
```

### Recherche de code
```
- Où est défini X?
- Qui utilise Y?
- Comment fonctionne Z?
```

### Audit
```
- État de la documentation
- Couverture de tests
- Dette technique
```

## Format de réponse

```markdown
## 🔍 Exploration: [sujet]

### Trouvé
- [Liste des découvertes]

### Fichiers pertinents
- `path/to/file.ts` - [description]
- `path/to/other.ts` - [description]

### Observations
- [Points notables]

### Suggestions
- [Actions potentielles si l'utilisateur veut agir]
```

## Exemples de requêtes
- "Explore comment fonctionne l'authentification"
- "Trouve tous les composants qui utilisent le store user"
- "Analyse la structure du module payment"
- "Où sont définis les types de l'API?"
