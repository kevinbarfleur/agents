# /project:module — Nouveau module

> **EXEMPLE DE COMMANDE DOMAINE-SPÉCIFIQUE**
>
> Cette commande est un exemple de commande spécialisée pour un domaine.
> Adaptez-la selon votre architecture (plugin, package, service, etc.)

Tu crées un **NOUVEAU MODULE**.

## Contexte requis
- Rule: `.claude/rules/philosophy.md`
- Agent: `architect` (pour validation architecture)
- Agent: `integrator` (pour intégration)

## Workflow

### 1. Valider le besoin
```
- Le module est-il justifié?
- N'existe-t-il pas déjà?
- Est-ce dans le scope du projet?
```

### 2. Définir la structure
```
$MODULE_STRUCTURE
```

### 3. Créer le squelette
```
- Fichiers de base
- Types/interfaces
- Exports publics
```

### 4. Implémenter
```
- Logique métier
- Tests unitaires
- Documentation
```

### 5. Intégrer
```
- Enregistrement dans le système
- Configuration
- Tests d'intégration
```

### 6. Valider
```
- $TYPECHECK_COMMAND
- $TEST_COMMAND
- Review architecture
```

### 7. Finaliser
```
- /review (obligatoire pour nouveau module)
- /land après approbation
```

## Placeholders à configurer

### $MODULE_STRUCTURE
Exemple pour un monorepo TypeScript:
```
packages/
└── module-name/
    ├── package.json
    ├── tsconfig.json
    ├── src/
    │   ├── index.ts
    │   ├── types.ts
    │   └── core/
    └── tests/
        └── module.test.ts
```

Exemple pour un projet Python:
```
src/
└── module_name/
    ├── __init__.py
    ├── core.py
    ├── types.py
    └── tests/
        └── test_module.py
```

### Autres placeholders
- `$TYPECHECK_COMMAND` : commande de vérification des types
- `$TEST_COMMAND` : commande de tests

## Notes
- Adaptez cette commande à votre architecture spécifique
- Créez des commandes similaires pour vos patterns récurrents
- Ex: `/api-endpoint`, `/component`, `/service`, etc.
