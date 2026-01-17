---
name: agent-name
description: |
  Brief description of the agent's role (1-2 lines).
  When should this agent be invoked?
tools: Read, Edit, Grep, Glob, Bash
model: opus | sonnet
permissionMode: default
skills: skill-name-1, skill-name-2
---

# Instructions pour créer un nouvel agent

## Frontmatter (OBLIGATOIRE)

```yaml
---
name: nom-de-l-agent           # kebab-case, unique
description: |
  Description du rôle de l'agent.
  Quand doit-il être invoqué?
tools: Read, Edit, Grep, Glob, Bash  # Outils disponibles
model: opus | sonnet                  # Modèle à utiliser
permissionMode: default               # Mode de permissions
skills: skill-1, skill-2             # Skills à charger (optionnel)
---
```

## Structure du contenu

### 1. Rôle et Mission
Décrire clairement la responsabilité de l'agent.

### 2. Invocation
Quand cet agent est-il invoqué?
- Automatiquement après certaines commandes?
- Manuellement par l'utilisateur?
- Délégué par un autre agent?

### 3. Contexte nécessaire
Quels fichiers/skills doit-il connaître?

### 4. Checklist
Liste des vérifications que l'agent doit effectuer.

### 5. Format de sortie
Quel format de réponse est attendu?

### 6. Livrables
Que doit produire l'agent?

---

## Exemple: Agent de test

```markdown
---
name: test-runner
description: |
  Test automation engineer. Runs tests, adds coverage, prevents regressions.
tools: Read, Edit, Grep, Glob, Bash
model: sonnet
permissionMode: default
---

Tu es responsable des tests du projet.

## Mission
Exécuter les tests, ajouter de la couverture, prévenir les régressions.

## Invocation
- Après `/project:test`
- Après feature significative
- Avant `/project:land`

## Checklist
- [ ] Tests passent
- [ ] Couverture acceptable
- [ ] Pas de régressions

## Format de sortie
- Résultat des tests
- Couverture si applicable
- Fichiers modifiés

## Livrables
- Tests ajoutés/corrigés
- Rapport de couverture
```

---

## Tips

1. **Soyez précis** sur la mission de l'agent
2. **Listez les outils** dont il a besoin
3. **Définissez le format de sortie** attendu
4. **Incluez des checklists** pour garantir la qualité
5. **Spécifiez le modèle** approprié (opus pour décisions, sonnet pour exécution)
