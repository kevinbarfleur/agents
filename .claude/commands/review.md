# /project:review — Lancer une review senior

Tu demandes une **REVIEW SENIOR** du travail effectué.

## Quand utiliser
- Après une feature significative
- Après un refactor majeur
- Avant de merger une branche importante
- En cas de doute sur une décision

## Workflow

### 1. Préparer le contexte
```
- Résumer ce qui a été fait
- Lister les fichiers modifiés
- Expliquer les décisions prises
```

### 2. Invoquer le Senior Reviewer
```
Agent: senior-reviewer (model: opus)
Contexte:
- Changements effectués
- Objectif initial
- Décisions architecturales
```

### 3. Points de review
Le senior-reviewer vérifie:
- [ ] Respect de la philosophie projet
- [ ] Pas d'over-engineering
- [ ] Code maintenable
- [ ] Sécurité
- [ ] Performance (si critique)

### 4. Réponse aux feedbacks
```
- BLOQUANT → Corriger avant de continuer
- SUGGESTION → Évaluer et décider
- APPROVED → Procéder au /land
```

## Format de demande de review
```markdown
## Résumé
[1-2 phrases sur ce qui a été fait]

## Fichiers modifiés
- path/to/file1.ts (nouveau)
- path/to/file2.ts (modifié)

## Décisions prises
- Choix A parce que...
- Choix B parce que...

## Questions spécifiques
- Est-ce que X est acceptable?
- Y a-t-il une meilleure approche pour Y?
```

## Après la review
- Si APPROVED → `/land`
- Si CHANGES REQUESTED → corriger puis re-review
- Si BLOQUÉ → discuter avec l'utilisateur
