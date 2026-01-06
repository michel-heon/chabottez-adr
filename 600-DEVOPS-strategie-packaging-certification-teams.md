---
adr: 600
title: Stratégie de packaging et certification Teams Store
date: 2026-01-05
status: Accepté
authors:
  - Michel Héon
related_adrs:
  - 101  # Nomenclature versions et tags
  - 400  # Configuration Azure Search
  - 401  # Correction orthographique RAG
tags:
  - devops
  - packaging
  - teams
  - certification
lifecycle: actif
domain: devops
impact: high
quality: reliability, maintainability
reversibility: low
scope: strategic
tech_areas: teams-toolkit, manifest, automation

# Méta-information (optionnel)
priority: P0
complexity: medium
estimated_effort: 15-20h
dependencies:
  - Microsoft 365 Agents Toolkit
  - ImageMagick
  - jq
related_docs:
  - docs/packaging/README.md
  - docs/architecture/README.md
related_issues:
  - 11  # Epic packaging
  - 5   # Informations développeur
  - 6   # Nom et descriptions
  - 7   # Localisation
  - 8   # Icônes
  - 9   # Commandes bot
  - 10  # Package final
---

## Contexte et Problématique

L'application **chatbottez-biodecode** doit être packagée pour distribution dans Microsoft Teams. Le processus de packaging Teams et de certification Teams Store est **strictement réglementé** et source de nombreux rejets.

### Problèmes identifiés

1. **Absence de processus structuré**: Pas de workflow de packaging défini
2. **Risque d'erreurs de certification**: Nombreux pièges documentés par Microsoft
3. **Expérience antérieure disponible**: Projet [chatbottez-legis-qc](https://github.com/michel-heon/chatbottez-legis-qc) a réussi sa certification
4. **Complexité technique**: Manifest Teams, icônes, variables d'environnement, validation
5. **Temps de développement**: Sans guide, risque de 40-60h de travail itératif

### Questions clés

- Comment structurer le processus de packaging ?
- Comment éviter les erreurs courantes de certification ?
- Comment automatiser la validation du package ?
- Comment réutiliser l'expérience du projet précédent ?
- Comment documenter le processus pour l'équipe ?

## Décision

**Nous adoptons une stratégie de packaging structurée en 3 phases basée sur les bonnes pratiques Microsoft et l'expérience du projet chatbottez-legis-qc.**

### Composantes de la décision

#### 1. Structure en Epic + 6 issues GitHub

**Rationale**: Découper le travail en tâches atomiques, traçables et réutilisables.

- **Issue #11 (Epic)**: Orchestration globale, métriques, plan d'exécution
- **Issues #5-#10**: Tâches spécifiques avec contexte, validation, et références

**Avantages**:
- Traçabilité complète
- Estimation temps précise
- Réutilisable pour futurs projets
- Documentation intégrée

#### 2. Workflow en 3 phases

**Phase 1 - Fondations (Semaine 1)**:
- Issue #8: Icônes Teams (color.png, outline.png)
- Issue #5: Informations développeur (URLs légales)
- Issue #7: Localisation (localizationInfo)

**Phase 2 - Contenu (Semaine 2)**:
- Issue #6: Nom et descriptions
- Issue #9: Commandes bot (Hi/Hello/Help)

**Phase 3 - Automatisation (Semaine 3)**:
- Issue #10: Scripts build/package/validate
- Validation finale + upload

**Rationale**: Progression logique avec dépendances claires.

#### 3. Scripts d'automatisation

**Scripts créés**:
```bash
scripts/
├── rebuild-manifest.sh      # Build manifest avec variables
├── package-app.sh           # Créer package ZIP
├── validate-package.sh      # Validation complète
└── validate-icons.sh        # Validation spécifique icônes
```

**Rationale**: 
- Inspiré de chatbottez-legis-qc (scripts éprouvés)
- Validation automatique = moins d'erreurs
- Reproductibilité entre environnements

#### 4. Makefile pour orchestration

```makefile
make package ENV=local      # Build + package
make validate ENV=local     # Validation complète
make package-prod          # Package production
```

**Rationale**: Interface unifiée, documentation auto-générée (`make help`)

#### 5. Documentation complète

**Documents créés**:
- `docs/packaging/README.md`: Guide complet (270 lignes)
- ADR 600 (ce document): Décision architecturale
- 7 issues GitHub: Tâches détaillées avec contexte

**Rationale**: Knowledge sharing, onboarding rapide nouveaux développeurs

## Alternatives Considérées

### Alternative 1: Packaging manuel ad-hoc

**Description**: Créer le package manuellement à chaque déploiement

**Avantages**:
- Pas d'investissement initial
- Flexibilité totale

**Inconvénients**:
- ❌ Erreurs humaines fréquentes
- ❌ Non reproductible
- ❌ Temps perdu à chaque itération
- ❌ Pas de traçabilité

**Rejet**: Trop risqué, expérience legis-qc montre 5-7 itérations nécessaires

### Alternative 2: Utiliser uniquement Teams Toolkit GUI

**Description**: S'appuyer uniquement sur l'interface graphique VS Code

**Avantages**:
- Interface utilisateur
- Intégration VS Code

**Inconvénients**:
- ❌ Pas d'automatisation CI/CD
- ❌ Difficile à versionner
- ❌ Pas de validation custom
- ❌ Moins flexible pour environnements multiples

**Rejet**: Insuffisant pour workflow professionnel

### Alternative 3: Scripts PowerShell (Windows uniquement)

**Description**: Automatiser avec PowerShell comme dans legis-qc

**Avantages**:
- Compatible Windows
- Puissant

**Inconvénients**:
- ❌ Non portable (Linux/macOS)
- ❌ Complexité syntaxe
- ❌ Environnement actuel est Linux

**Rejet**: Environnement de dev principal est Linux

### Alternative 4: CI/CD uniquement (GitHub Actions)

**Description**: Tout automatiser via CI/CD

**Avantages**:
- Automatisation complète
- Tests automatiques

**Inconvénients**:
- ❌ Pas de workflow local
- ❌ Feedback lent (pipeline)
- ❌ Complexité initiale élevée

**Rejet**: Workflow local nécessaire pour développement itératif

## Conséquences

### Positives ✅

1. **Réduction des erreurs de certification**
   - Scripts de validation détectent problèmes AVANT upload
   - Validation icônes automatique (cause #1 de rejet)
   - Checklist exhaustive

2. **Gain de temps**
   - 15-20h structurées vs 40-60h ad-hoc
   - Réutilisation scripts chatbottez-legis-qc
   - Documentation complète réduit questions

3. **Reproductibilité**
   - Workflow identique pour tous les environnements (local, dev, prod)
   - Scripts versionnés dans Git
   - Make targets standardisés

4. **Traçabilité**
   - Issues GitHub = historique des décisions
   - Commits liés aux issues
   - Documentation à jour

5. **Knowledge sharing**
   - Guide complet pour équipe
   - Leçons apprises documentées
   - Onboarding rapide nouveaux devs

6. **Qualité**
   - Validation automatique
   - Standards Microsoft respectés
   - Tests reproductibles

### Négatives ⚠️

1. **Investissement initial**
   - Temps: 4-6h pour setup scripts/docs (Issue #10)
   - Courbe d'apprentissage: Bash, jq, ImageMagick
   - Maintenance scripts à prévoir

2. **Dépendances externes**
   - Requiert: `jq`, `imagemagick`, `bash`
   - Peut poser problème sur Windows
   - Installation prérequis nécessaire

3. **Complexité ajoutée**
   - 6 fichiers scripts vs 1 commande GUI
   - Documentation à maintenir
   - Risque d'over-engineering pour petits projets

### Risques et Mitigations

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Scripts ne fonctionnent pas sur Windows | Medium | Medium | Documenter alternative PowerShell, utiliser WSL |
| Dépendances non installées | High | Low | Documenter installation, ajouter script check-prereqs.sh |
| Scripts obsolètes (API Teams change) | Low | High | Versionner scripts, tests automatiques |
| Équipe ne suit pas workflow | Medium | High | Formation, documentation claire, review obligatoire |

## Implémentation

### Phases d'implémentation

#### Phase 1: Setup initial (Semaine 1)

**Issue #8 - Icônes** (3h):
```bash
# Créer script génération outline
appPackage/Makefile:generate_outline

# Valider
scripts/validate-icons.sh
```

**Issue #5 - Dev Info** (4h):
- Créer pages Privacy/Terms
- Publier sur site web
- Mettre à jour manifest

**Issue #7 - Localisation** (30min):
```json
"localizationInfo": {
  "defaultLanguageTag": "fr-CA"
}
```

#### Phase 2: Contenu (Semaine 2)

**Issue #6 - Nom/Descriptions** (2h):
- Validation nom centralisé
- Rédaction descriptions
- Mise à jour manifest

**Issue #9 - Commandes Bot** (2h):
```javascript
// src/agent.js
app.message(/^(hi|hello|bonjour)/i, getWelcomeMessage);
app.message(/^(help|aide)/i, getHelpMessage);
```

#### Phase 3: Automatisation (Semaine 3)

**Issue #10 - Scripts** (4h):
```bash
scripts/rebuild-manifest.sh
scripts/package-app.sh
scripts/validate-package.sh
```

**Makefile** (1h):
```makefile
package: build-manifest
validate: package
clean: rm build/*
```

### Critères de succès

**Critères techniques**:
- [ ] Tous les scripts fonctionnent sur Linux
- [ ] Validation automatique passe sans erreurs
- [ ] Package upload dans Developer Portal sans warnings
- [ ] Sideload fonctionne dans Teams

**Critères qualité**:
- [ ] Documentation complète (README packaging)
- [ ] 7/7 issues fermées
- [ ] Tests manuels documentés et passent
- [ ] Code review validée

**Critères métier**:
- [ ] Temps < 20h (vs 40-60h sans processus)
- [ ] 0 rejet de certification (vs 3-5 habituellement)
- [ ] Workflow réutilisable pour futurs projets

## Métriques et Suivi

### Métriques de performance

| Métrique | Cible | Actuel | Status |
|----------|-------|--------|--------|
| Temps total | 15-20h | TBD | ⏳ |
| Issues complétées | 7/7 (100%) | 0/7 (0%) | ⏳ |
| Validations réussies | 100% | - | ⏳ |
| Rejets certification | 0 | - | ⏳ |

### KPIs

- **Time to Package**: Temps pour créer package validé (cible: < 5min)
- **Validation Success Rate**: % validations automatiques passées (cible: 100%)
- **Certification First-Time Success**: Acceptation première soumission (cible: 100%)
- **Script Reusability**: Nb projets réutilisant scripts (cible: 3+)

### Suivi dans GitHub

- Epic #11: Suivi global progression
- Issues #5-#10: Suivi granulaire par tâche
- Milestones: Packaging v1.0
- Labels: `packaging`, `automation`, `devops`

## Leçons Apprises (Projet chatbottez-legis-qc)

### Erreurs évitées grâce à cette ADR

| Erreur | Impact | Mitigation dans cette ADR |
|--------|--------|---------------------------|
| Version dans nom app | Rejet certification | Issue #6: Explicitement interdit |
| Icône outline non conforme | Rejet certification | Issue #8: Script automatisé ImageMagick |
| URLs example.com | Rejet certification | Issue #5: Validation HTTP 200 |
| Bot sans commandes Hi/Help | Rejet certification | Issue #9: Handlers obligatoires |
| App FR sans localizationInfo | Rejet certification | Issue #7: Section obligatoire |

### Réutilisation de l'expérience

**Scripts réutilisés**:
- `rebuild-manifest.sh`: 90% réutilisé, adapté pour env/.version
- `validate-package.sh`: 80% réutilisé, validation étendue
- `appPackage/Makefile`: 70% réutilisé, génération outline

**Patterns réutilisés**:
- Workflow 3 phases
- Messages standardisés (Welcome/Help/Error)
- Validation automatique pré-upload
- Documentation exhaustive

## Références

### Documentation Microsoft

- [Teams Store Validation Guidelines](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/teams-store-validation-guidelines)
- [App Package](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/apps-package)
- [Manifest Schema v1.24](https://developer.microsoft.com/en-us/json-schemas/teams/v1.24/MicrosoftTeams.schema.json)

### Projet de référence

- Repository: [chatbottez-legis-qc](https://github.com/michel-heon/chatbottez-legis-qc)
- ADR 008: Nomenclature versions/tags
- ADR 019: Microsoft 365 Agents Toolkit bonnes pratiques
- ADR 022: Architecture Custom Engine Agent

### ADRs connexes

- [ADR 601](601-DEVOPS-nomenclature-versions-tags.md): Versioning
- [ADR 400](400-DATA-configuration-azure-search-strictness.md): Azure Search config
- [ADR 401](401-DATA-correction-orthographique-expansion-requete.md): RAG optimization

### Issues GitHub

- [Issue #11](https://github.com/michel-heon/chatbottez-biodecode/issues/11): Epic Packaging
- [Issues #5-#10](https://github.com/michel-heon/chatbottez-biodecode/issues): Tâches détaillées

## Notes de révision

**Date de création**: 2026-01-05  
**Version**: 1.0  
**Prochaine révision**: Après première certification réussie

**Changelog**:
- 2026-01-05: Création initiale (Michel Héon)
- TBD: Révision post-certification avec retours d'expérience

---

**Décision finale**: ✅ **ACCEPTÉ**

Cette stratégie est adoptée pour le packaging de **chatbottez-biodecode** et servira de référence pour les futurs projets Teams de l'organisation.
