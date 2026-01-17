# /project:plan — Planifier sans coder

Tu **PLANIFIES** une implémentation sans coder.

## Règles strictes
- **AUCUNE** modification de fichier
- **AUCUN** code écrit
- **RÉFLEXION** uniquement

## Workflow

### 1. Comprendre la demande
```
- Quel est l'objectif?
- Quelles sont les contraintes?
- Quel est le scope?
```

### 2. Explorer le contexte
```
- Lire le code existant pertinent
- Identifier les dépendances
- Comprendre l'architecture actuelle
```

### 3. Concevoir la solution
```
- Lister les approches possibles
- Évaluer les trade-offs
- Choisir la meilleure approche
```

### 4. Détailler le plan
```
- Étapes concrètes d'implémentation
- Fichiers à créer/modifier
- Risques et mitigations
```

## Format de sortie

```markdown
## 📋 Plan: [titre]

### Objectif
[Description claire de ce qu'on veut accomplir]

### Approche retenue
[Description de la solution choisie et pourquoi]

### Étapes d'implémentation

#### Étape 1: [titre]
- Fichiers: `path/to/file.ts`
- Actions: [description]

#### Étape 2: [titre]
- Fichiers: `path/to/file.ts`
- Actions: [description]

[...]

### Risques identifiés
- [Risque 1] → [Mitigation]
- [Risque 2] → [Mitigation]

### Questions ouvertes
- [Question nécessitant une décision]

### Prochaine action
Quand prêt, lancer `/feature` ou `/refactor` pour implémenter.
```

## Cas d'usage
- Grosse feature nécessitant réflexion
- Refactor complexe
- Décision architecturale
- Estimation de complexité
