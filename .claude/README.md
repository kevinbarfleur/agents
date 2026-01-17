# Claude Code Agentic Template

Template de configuration agentique pour Claude Code. Fournit une structure complète d'agents, règles, commandes et skills réutilisable sur n'importe quel projet.

## Quick Start

### 1. Copier le template

```bash
cp -r .claude /path/to/your-project/.claude
```

### 2. Personnaliser la philosophie

Éditer `.claude/rules/philosophy.md` avec :
- Les principes non-négociables du projet
- Les features out of scope
- Les décisions techniques clés

### 3. Configurer les placeholders

Rechercher et remplacer dans tous les fichiers :

| Placeholder | Description | Exemple |
|-------------|-------------|---------|
| `$PROJECT_NAME` | Nom du projet | `my-app` |
| `$PACKAGE_MANAGER` | Gestionnaire de packages | `pnpm`, `npm`, `yarn`, `pip`, `cargo` |
| `$TEST_COMMAND` | Commande de test | `pnpm test:run` |
| `$LINT_COMMAND` | Commande de lint | `pnpm lint` |
| `$TYPECHECK_COMMAND` | Commande de typecheck | `pnpm typecheck` |

### 4. Activer les agents spécialisés

Par défaut, seuls les agents CORE sont actifs. Pour activer un agent SPECIALIST :
1. Ouvrir le fichier dans `.claude/agents/`
2. Adapter à votre stack
3. Référencer dans `config.yaml` si nécessaire

---

## Structure

```
.claude/
├── config.yaml         # Stratégie de sélection de modèles
├── WORKFLOW.md         # Guide d'utilisation quotidienne
├── README.md           # Ce fichier
│
├── agents/             # Définitions des agents
│   ├── _TEMPLATE.md    # Template pour créer de nouveaux agents
│   ├── senior-reviewer.md     # [CORE] Review avec droit de veto
│   ├── architect.md           # [CORE] Décisions architecturales
│   ├── test-runner.md         # [CORE] Tests et couverture
│   ├── security-reviewer.md   # [CORE] Audit sécurité
│   ├── docs-scribe.md         # [CORE] Documentation
│   ├── design-system-guardian.md  # [SPECIALIST] UI/UX
│   ├── integrator.md              # [SPECIALIST] APIs/Libs
│   └── platform-specialist.md     # [SPECIALIST] Desktop/Mobile
│
├── rules/              # Règles globales
│   ├── philosophy.md   # Philosophie projet (À CUSTOMISER)
│   ├── code-quality.md # Règles qualité code
│   ├── security.md     # Règles sécurité
│   ├── accessibility.md # WCAG 2.1 AA guidelines
│   ├── animation.md    # Animation best practices
│   └── ui-interactions.md # Keyboard, focus, forms
│
├── commands/           # Commandes slash
│   ├── feature.md      # /project:feature
│   ├── fix.md          # /project:fix
│   ├── hotfix.md       # /project:hotfix
│   ├── refactor.md     # /project:refactor
│   ├── enhance.md      # /project:enhance
│   ├── test.md         # /project:test
│   ├── land.md         # /project:land
│   ├── review.md       # /project:review
│   ├── status.md       # /project:status
│   ├── resume.md       # /project:resume
│   ├── explore.md      # /project:explore
│   ├── plan.md         # /project:plan
│   ├── typo.md         # /project:typo
│   ├── docs.md         # /project:docs
│   ├── style.md        # /project:style
│   └── module.md       # /project:module (exemple)
│
├── skills/             # Contexte condensé par domaine
│   └── _TEMPLATE/      # Template pour créer des skills
│
└── plans/              # Plans générés (auto)
```

---

## Agents

### CORE (toujours actifs)

| Agent | Rôle | Modèle |
|-------|------|--------|
| `senior-reviewer` | Review finale, droit de veto, blocage des violations | Opus |
| `architect` | Décisions architecturales, refactoring, package boundaries | Opus |
| `test-runner` | Exécution tests, couverture, validation CI | Sonnet |
| `security-reviewer` | Audit sécurité, dépendances, vulnérabilités | Sonnet |
| `docs-scribe` | Documentation, cohérence, mise à jour | Sonnet |

### SPECIALIST (à activer selon projet)

| Agent | Rôle | Quand l'activer |
|-------|------|-----------------|
| `design-system-guardian` | UI/UX, tokens, composants | Projets frontend |
| `integrator` | APIs externes, libs, modules | Intégrations complexes |
| `platform-specialist` | Desktop/Mobile spécifique | Apps natives |

---

## Commandes

### Workflow principal

| Commande | Usage | Contexte |
|----------|-------|----------|
| `/project:feature` | Nouvelle fonctionnalité | MAXIMUM |
| `/project:fix` | Correction de bug | MOYEN |
| `/project:hotfix` | Fix urgent minimal | LÉGER |
| `/project:refactor` | Refactoring architectural | MAXIMUM |
| `/project:enhance` | Amélioration existante | MOYEN |
| `/project:test` | Ajouter/fixer tests | LÉGER |

### Opérations

| Commande | Usage |
|----------|-------|
| `/project:land` | Finaliser + commit |
| `/project:review` | Lancer review senior |
| `/project:status` | État du repository |
| `/project:resume` | Reprendre session |

### Exploration

| Commande | Usage |
|----------|-------|
| `/project:explore` | Explorer le code (read-only) |
| `/project:plan` | Planifier sans coder |

### Maintenance

| Commande | Usage |
|----------|-------|
| `/project:typo` | Corrections typo/naming |
| `/project:docs` | Documentation |
| `/project:style` | Ajustements UI |

---

## Stratégie de modèles

Le fichier `config.yaml` définit quels modèles utiliser :

- **Opus** : Agents critiques (décisions architecturales, reviews)
- **Sonnet** : Agents opérationnels (tests, docs, exécution)

Cela permet d'optimiser coûts vs qualité.

---

## Créer un nouvel agent

1. Copier `.claude/agents/_TEMPLATE.md`
2. Renommer avec le nom de l'agent
3. Remplir les sections :
   - Frontmatter (name, description, tools, model)
   - Mission
   - Checklist
   - Livrables

---

## Créer un nouveau skill

1. Copier `.claude/skills/_TEMPLATE/`
2. Renommer le dossier
3. Éditer `SKILL.md` avec le contexte condensé
4. Optionnel : ajouter `reference.md` pour la doc détaillée

---

## Permissions

Créer `settings.local.json` pour auto-approuver certaines commandes :

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Bash(pnpm lint:*)",
      "WebSearch"
    ]
  }
}
```

---

## Philosophie

Ce template est basé sur les principes suivants :

1. **Agents spécialisés** : Chaque agent a une responsabilité claire
2. **Modèles adaptés** : Opus pour les décisions, Sonnet pour l'exécution
3. **Workflow structuré** : Commandes couvrant tout le cycle de développement
4. **Customisation facile** : Placeholders et templates pour adapter rapidement
5. **Veto power** : Le senior-reviewer peut bloquer les violations

---

## Licence

MIT - Utilisation libre pour tous vos projets.
