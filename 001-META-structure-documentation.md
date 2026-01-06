---
adr: 001
title: "Structure de Documentation par Domaine Technique"
status: "accepted"
date: 2026-01-02
superseded_by: null
replaces: null
related_adrs: [000]
related_issues: []

classification:
  lifecycle: "accepted"
  domain: "devops"
  impact: "medium"
  quality:
    - "maintainability"
    - "usability"
  reversibility: "moderate"
  scope: "project"
  tech_areas:
    - "documentation"
    - "knowledge-management"

tags: ["documentation", "structure", "organization", "developer-experience"]
stakeholders: ["@dev-team", "@michel-heon"]
effort: "low"
---

# ADR 001: Structure de Documentation par Domaine Technique

## 📊 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date Décision** | 2026-01-02 |
| **Stakeholders** | @dev-team, @michel-heon |
| **Impact** | 🟡 Moyen (organisation projet) |
| **Effort Implémentation** | 🟢 Faible |
| **Risque Technique** | 🟢 Faible |

## 🎯 Contexte & Problème

Le projet chatbottez-biodecode (agent Teams BioDecode) nécessite une documentation structurée qui permette de :

- **Trouver rapidement** la documentation pertinente pour un composant spécifique
- **Séparer clairement** les différents domaines techniques (Teams, Azure OpenAI, Infrastructure, DevOps)
- **Faciliter l'onboarding** des nouveaux développeurs
- **Maintenir** la documentation à jour avec une structure claire

### Problématique

Actuellement, la documentation est éparpillée :
- ADR dans `docs/adr/` ✅ (bien structuré)
- Guide validation Playground dans `docs/` (racine)
- Pas de structure claire pour la documentation technique par composant
- Difficile de savoir où ajouter de nouveaux documents

### Questions Clés

1. Comment organiser la documentation pour un projet multi-composants (Teams Agent + Azure OpenAI + Infrastructure) ?
2. Où placer les guides techniques spécifiques (debug, déploiement, configuration) ?
3. Comment faciliter la navigation entre ADR et documentation opérationnelle ?

## ✅ Décision

Adopter une **structure de documentation par domaine technique (Structure 4)** :

```
docs/
├── adr/                    # Architecture Decision Records (existant)
│   ├── 000-META-*.md
│   ├── 1XX-DEVOPS-*.md
│   └── README.md
├── teams-agent/            # Composant Bot Teams
│   ├── setup.md
│   ├── manifest.md
│   ├── conversations.md
│   └── testing.md
├── azure-openai/           # Intégration Azure OpenAI
│   ├── configuration.md
│   ├── prompts.md
│   └── best-practices.md
├── infrastructure/         # Infrastructure Azure
│   ├── bicep-templates.md
│   ├── resource-groups.md
│   └── networking.md
├── devops/                 # CI/CD & Automation
│   ├── github-actions.md
│   ├── environments.md
│   ├── playground-debug.md
│   └── scripts/
├── monitoring/             # Observabilité
│   ├── application-insights.md
│   └── logging.md
└── README.md              # Index principal
```

### Principes d'Organisation

1. **Par Composant Technique** : Chaque répertoire correspond à un domaine technique majeur du projet
2. **ADR Séparés** : Les ADR restent dans `docs/adr/` (décisions architecturales historiques)
3. **Documentation Vivante** : Les guides opérationnels dans les répertoires par domaine
4. **Navigation Facile** : README.md dans chaque répertoire avec index des documents

### Mapping des Documents Actuels

| Document Actuel | Nouvel Emplacement | Raison |
|-----------------|-------------------|--------|
| `VALIDATION-PLAYGROUND-DEBUG.md` | `devops/playground-debug.md` | Guide de configuration environnement dev |
| ADR existants | `adr/` (inchangé) | Historique des décisions architecturales |

## 📊 Matrice de Décision

| Critère | Structure 1 (Type) | Structure 2 (Audience) | Structure 3 (Phase) | **Structure 4 (Domaine)** | Structure 5 (Hybrid) |
|---------|-------------------|----------------------|-------------------|--------------------------|-------------------|
| **Facilité navigation** | 7/10 | 6/10 | 5/10 | **9/10** ✅ | 8/10 |
| **Scalabilité** | 7/10 | 7/10 | 6/10 | **9/10** ✅ | 8/10 |
| **Clarté technique** | 6/10 | 5/10 | 6/10 | **10/10** ✅ | 8/10 |
| **Onboarding dev** | 6/10 | 7/10 | 5/10 | **9/10** ✅ | 8/10 |
| **Maintenance** | 7/10 | 6/10 | 5/10 | **8/10** ✅ | 7/10 |
| **Multi-composants** | 5/10 | 6/10 | 6/10 | **10/10** ✅ | 8/10 |
| **TOTAL** | 38/60 | 37/60 | 33/60 | **55/60** ✅ | 47/60 |

## ⚖️ Conséquences

### ✅ Positives

| Avantage | Impact | Métrique |
|----------|--------|----------|
| **Navigation intuitive** | 🟢 Élevé | Temps de recherche doc réduit de ~50% |
| **Séparation claire des domaines** | 🟢 Élevé | Isolation teams-agent / azure-openai / infra |
| **Scalabilité** | 🟢 Moyen | Facile d'ajouter nouveaux composants |
| **Onboarding simplifié** | 🟢 Élevé | Nouveau dev trouve rapidement doc pertinente |
| **Maintenance facilitée** | 🟢 Moyen | Documentation technique groupée par domaine |

### ⚠️ Négatives & Mitigations

| Risque | Impact | Mitigation |
|--------|--------|-----------|
| **Migration documents existants** | 🟡 Faible | Seulement 1 document à déplacer actuellement |
| **Cross-références entre domaines** | 🟡 Moyen | Utiliser liens relatifs + README avec index |
| **Duplication potentielle** | 🟡 Faible | Convention: doc va dans domaine principal, liens vers autres |

## 🔄 Alternatives Considérées

### 1. Structure 1: Par Type de Document

```
docs/
├── adr/
├── architecture/
├── guides/
├── api/
└── troubleshooting/
```

**Avantages** :
- Simple et classique
- Familier pour la plupart des développeurs

**Inconvénients** :
- ❌ Pas adapté pour projet multi-composants
- ❌ Mélange Teams, Azure OpenAI, Infra dans "guides/"
- ❌ Difficile de trouver doc spécifique à un composant

**Verdict** : Rejeté - Trop générique pour notre architecture

---

### 2. Structure 2: Par Audience (Utilisateurs)

```
docs/
├── for-developers/
├── for-operators/
└── for-users/
```

**Avantages** :
- Séparation par rôle
- Bon pour équipes multi-rôles

**Inconvénients** :
- ❌ Développeurs travaillent sur plusieurs composants
- ❌ Duplication entre for-developers/ et for-operators/
- ❌ Complexe pour projet où dev = ops (DevOps)

**Verdict** : Rejeté - Trop de redondance pour équipe technique

---

### 3. Structure 3: Par Phase Projet

```
docs/
├── 01-planning/
├── 02-design/
├── 03-development/
├── 04-deployment/
└── 05-operations/
```

**Avantages** :
- Reflète cycle de vie projet
- Chronologique

**Inconvénients** :
- ❌ Difficile de trouver doc technique spécifique
- ❌ Confusion: "playground-debug" va dans development ou operations?
- ❌ Pas adapté pour documentation vivante (évolution continue)

**Verdict** : Rejeté - Trop rigide, pas orienté maintenance

---

### 4. Structure 5: Hybrid (ADR + Handbook)

```
docs/
├── adr/
├── handbook/
│   ├── onboarding/
│   ├── how-to/
│   ├── reference/
│   └── runbooks/
├── specs/
└── diagrams/
```

**Avantages** :
- Sépare ADR de documentation opérationnelle
- Handbook pratique pour guides quotidiens
- Très structuré

**Inconvénients** :
- 🟡 Plus complexe que Structure 4
- 🟡 Nécessite plus de niveaux de navigation (handbook/how-to/...)
- 🟡 Moins intuitif pour projets techniques (où chercher "Azure OpenAI config"?)

**Verdict** : Bon choix pour projets matures, mais **trop complexe pour début de projet**. Structure 4 peut évoluer vers Structure 5 si nécessaire.

## 🚀 Plan d'Implémentation

### Phase 1 : Création Structure (Immédiat)

- [x] Créer ADR 001
- [ ] Créer répertoires principaux :
  ```bash
  mkdir -p docs/{teams-agent,azure-openai,infrastructure,devops,monitoring}
  ```
- [ ] Créer README.md dans chaque répertoire
- [ ] Déplacer `VALIDATION-PLAYGROUND-DEBUG.md` → `devops/playground-debug.md`

### Phase 2 : Migration Documents Existants (Semaine 1)

- [ ] Créer `teams-agent/setup.md` (setup initial bot)
- [ ] Créer `azure-openai/configuration.md` (migration depuis env/.env.playground.user)
- [ ] Créer `devops/environments.md` (local, playground, sandbox, production)

### Phase 3 : Documentation Nouvelle (Continu)

- [ ] Compléter `teams-agent/manifest.md` (structure appPackage)
- [ ] Compléter `teams-agent/conversations.md` (logique agent.js)
- [ ] Compléter `infrastructure/bicep-templates.md` (Azure resources)
- [ ] Compléter `monitoring/application-insights.md` (observabilité)

### Phase 4 : Index & Navigation (Semaine 2)

- [ ] Mettre à jour `docs/README.md` avec structure complète
- [ ] Ajouter liens croisés entre documents
- [ ] Créer table des matières dans chaque README.md

## 🎯 Critères de Succès & Validation

| Critère | Métrique | Cible | Validation |
|---------|----------|-------|-----------|
| **Temps de recherche doc** | Minutes pour trouver un guide | < 2 min | ✅ Sondage équipe |
| **Documents par domaine** | Nombre de .md par répertoire | > 3 par domaine | ✅ Count files |
| **Liens croisés** | Pourcentage de docs avec liens | > 80% | ✅ Audit manuel |
| **Feedback positif** | Note satisfaction équipe | > 4/5 | ✅ Sondage post-migration |

## 🔗 Traçabilité & Liens

### ADRs Liés
- [ADR 000](000-META-processus-creation-adr.md) - Processus de création ADR

### Documents Créés/Modifiés
- `docs/adr/001-META-structure-documentation.md` (ce document)
- `docs/README.md` (à créer)
- `docs/devops/playground-debug.md` (migration depuis VALIDATION-PLAYGROUND-DEBUG.md)

### Issues/PRs
- Issue #TBD: Migration structure documentation
- PR #TBD: ADR 001 + Création structure répertoires

## 📚 Références

- [Divio Documentation System](https://documentation.divio.com/) - Structure par audience
- [Write the Docs Best Practices](https://www.writethedocs.org/guide/writing/docs-principles/)
- [Documentation for Software Architects](https://www.arc42.org/) - Templates documentation technique

## 📝 Notes d'Implémentation

### Convention de Nommage Fichiers

- **Fichiers techniques** : `kebab-case.md` (ex: `playground-debug.md`)
- **Fichiers concepts** : `kebab-case.md` (ex: `best-practices.md`)
- **README** : `README.md` (uppercase, index de navigation)

### Structure Type d'un Document Technique

```markdown
# Titre du Document

**Dernière mise à jour**: YYYY-MM-DD  
**Mainteneur**: @username

## Contexte
[Pourquoi ce document existe]

## Prérequis
[Ce qu'il faut savoir/avoir avant]

## Guide
[Contenu principal]

## Troubleshooting
[Problèmes courants]

## Références
[Liens ADRs, docs externes]
```

### Maintenance

- **Revue mensuelle** : Vérifier obsolescence documents
- **Mise à jour systématique** : Lors de changements techniques importants
- **Versioning** : Ajouter date "Dernière mise à jour" en haut de chaque document

---

**Auteur**: GitHub Copilot  
**Reviewers**: @michel-heon  
**Date d'approbation**: 2026-01-02
