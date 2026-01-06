---
# 🤖 Machine-Readable Metadata (Frontmatter YAML)
adr: 0
title: "Processus de Création et Gestion des ADR"
status: "accepted"
date: 2025-11-21
superseded_by: null
replaces: null
related_adrs: []
related_issues: [49]

# 🗂️ Taxonomie ADR
classification:
  lifecycle: "accepted"
  domain: "devops"  # Processus de développement
  impact: "critical"  # Fondamental pour tout le projet
  quality:
    - "maintainability"
    - "compliance"
  reversibility: "hard"  # Changer le processus ADR est coûteux
  scope: "strategic"  # Décision organisationnelle long terme
  tech_areas:
    - "documentation"
    - "git"

tags: ["process", "documentation", "meta-adr", "governance"]
stakeholders: ["@architecture-team", "@dev-team", "@michel-heon"]
effort: "low"  # ADR process setup
---

# ADR 000: Processus de Création et Gestion des ADR

## 📊 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date Décision** | 2025-11-21 |
| **Stakeholders** | @architecture-team, @dev-team |
| **Impact** | 🔴 Critique (fondamental) |
| **Effort Implémentation** | 🟢 Faible |
| **Risque Technique** | 🟢 Faible |

## Statut

✅ Accepté

## Date

2025-11-21

## Contexte

Le projet chatbottez-biodecode (agent Teams BioDecode) nécessite une documentation structurée des décisions architecturales importantes. Les Architecture Decision Records (ADR) sont un moyen éprouvé de capturer le **pourquoi** derrière les décisions techniques, facilitant :

- La compréhension des choix architecturaux par les nouveaux développeurs
- La traçabilité des décisions dans le temps
- L'évaluation des alternatives considérées
- La documentation des conséquences (positives et négatives)
- La justification des changements futurs

Sans processus formalisé, les décisions restent implicites, rendant difficile :

- La cohérence de la documentation
- La recherche de décisions passées
- La compréhension du contexte historique
- L'évaluation de la pertinence actuelle des décisions

## Décision

Adopter un processus formalisé de création et gestion des ADR basé sur le modèle Michael Nygard, adapté pour chatbottez-biodecode.

### Structure des ADR

Chaque ADR suit le template **optimisé IA** `docs/adr/adr-template-ai-optimized.md` avec:

#### **Frontmatter YAML obligatoire** (machine-readable):
```yaml
---
adr: XXX
title: "Titre Descriptif"
status: "proposed"  # lifecycle state
date: YYYY-MM-DD
classification:
  lifecycle: "proposed"
  domain: "architecture"
  impact: "high"
  quality: ["performance", "maintainability"]
  reversibility: "moderate"
  scope: "tactical"
  tech_areas: ["java", "azure"]
tags: ["architecture", "backend"]
stakeholders: ["@team"]
---
```

#### **Sections obligatoires** (human-readable):
```markdown
# ADR XXX: Titre Court et Descriptif

## 📊 Vue d'Ensemble (tableau récapitulatif)

## 🎯 Contexte & Problème
[Description du problème avec questions guidées]

## ✅ Décision
[Solution choisie + principes appliqués]

## 📊 Matrice de Décision Quantifiée
[Tableau comparatif avec scores sur 10]

## ⚖️ Conséquences
### ✅ Positives (avec métriques)
### ⚠️ Négatives & Mitigations (tableau)

## 🔄 Alternatives Considérées
[Options rejetées avec scores matrice]

## 🚀 Plan d'Implémentation (phases tabulaires)

## 🎯 Critères de Succès & Validation (métriques SMART)

## 🔗 Traçabilité & Liens (ADRs/Issues/PRs)
```

### Numérotation et Convention de Nommage

#### Format Hybride (Numéro + Catégorie + Titre)

**Format standard** : `XXX-CATÉGORIE-titre-kebab-case.md`

**Structure**:
- `XXX` : Numéro séquentiel sur 3 chiffres (000-999)
- `CATÉGORIE` : Préfixe optionnel domaine en UPPER-CASE (4-6 lettres)
- `titre-kebab-case` : Titre descriptif en minuscules avec tirets

**Exemples**:
```
000-META-processus-creation-adr.md          # Méta-ADR
001-ARCH-java-first-architecture.md         # Architecture
010-INFRA-azure-search-deployment.md        # Infrastructure
015-SEC-zero-secret-repository.md           # Sécurité
020-DATA-ontology-driven-design.md          # Données
025-API-rest-versioning-strategy.md         # API
030-DEVOPS-ci-cd-pipeline-design.md         # DevOps
035-TEST-test-strategy-rag.md               # Tests
```

#### Préfixes Catégories Standards

**Plages de numérotation réservées par préfixe** :

| Préfixe | Plage | Domaine | Usage |
|---------|-------|---------|-------|
| `META` | 000-099 | Méta-processus | ADRs sur le processus ADR lui-même |
| `ARCH` | 100-199 | Architecture | Design patterns, principes architecturaux |
| `INFRA` | 200-299 | Infrastructure | Cloud, IaC, déploiement, Azure resources |
| `SEC` | 300-399 | Sécurité | IAM, encryption, compliance, RBAC |
| `DATA` | 400-499 | Données | Ontologies, bases de données, ETL, RDF |
| `API` | 500-599 | APIs | REST, GraphQL, intégrations, versioning |
| `DEVOPS` | 600-699 | DevOps | CI/CD, monitoring, pipelines, observability |
| `TEST` | 700-799 | Tests & QA | Stratégies de test, qualité, validation |
| `BIZ` | 800-899 | Business | Processus métier, capabilities, règles |

**Règle catégorie optionnelle** : Utiliser préfixe quand l'ADR est **clairement mono-domaine**. Si multi-domaines, omettre préfixe et utiliser classification frontmatter YAML.

#### Séquence Numérotation

- **Séquence** : 000, 001, 002, ..., 999 (chronologique global)
- **ADR 000** : Ce document (méta-ADR sur le processus)
- **Pas de gaps** : Numérotation continue sans sauts
- **Catégories** : N'affectent PAS la numérotation (ordre chronologique prioritaire)

### États Possibles (Lifecycle)

| Emoji | État | Description | YAML Value |
|-------|------|-------------|------------|
| 🔄 | Brouillon | En cours de rédaction | `draft` |
| 🔄 | Proposé | Prêt pour revue/validation | `proposed` |
| ✅ | Accepté | Décision approuvée et appliquée | `accepted` |
| ❌ | Rejeté | Proposition refusée (archivée) | `rejected` |
| ⚠️ | Déprécié | Remplacé par un ADR plus récent | `deprecated` |
| ➡️ | Supersédé | Remplacé (référencer l'ADR qui remplace) | `superseded` |

### 🗂️ Taxonomie de Classification

Chaque ADR doit inclure une classification complète dans le frontmatter YAML:

#### 1. **Lifecycle** (Cycle de vie)
- `draft` → `proposed` → `accepted` / `rejected`
- `deprecated` / `superseded` (pour ADRs obsolètes)

#### 2. **Domain** (Domaine architectural)
- `architecture`: Décisions architecturales générales
- `infrastructure`: Cloud, IaC, déploiement
- `security`: IAM, encryption, compliance
- `data`: Ontologies, bases de données, ETL
- `api`: Interfaces REST, GraphQL, intégrations
- `devops`: CI/CD, monitoring, processes
- `test`: Stratégies de test, qualité, validation
- `business`: Processus métier, capabilities

#### 3. **Impact** (Niveau d'impact)
- `low`: Local, facilement réversible
- `medium`: Plusieurs composants, effort modéré
- `high`: Système-wide, breaking change possible
- `critical`: Fondamental, irréversible

#### 4. **Quality Attributes** (ASR - ISO 25010)
- `performance`: Latency, throughput, scalability
- `security`: Authentication, authorization, encryption
- `reliability`: Availability, fault tolerance, disaster recovery
- `maintainability`: Modularity, testability, upgradeability
- `cost`: Infrastructure, licensing, operational
- `usability`: Developer experience, API design
- `compliance`: Legal, regulatory requirements
- `portability`: Multi-cloud, vendor independence

#### 5. **Reversibility** (Facilité de changement)
- `easy`: < 1 jour, aucune dépendance
- `moderate`: 1-5 jours, dépendances locales
- `hard`: > 1 semaine, dépendances multiples
- `irreversible`: Migration impossible ou prohibitive

#### 6. **Scope** (Portée)
- `strategic`: Vision long terme, organisation-wide
- `tactical`: Implémentation spécifique, projet-wide
- `operational`: Choix techniques locaux, component-level

#### 7. **Tech Areas** (Domaines technologiques)
- Exemples: `java`, `azure`, `search`, `ontology`, `docker`, `kubernetes`, etc.

### Processus de Création

#### 1. Identifier le Besoin

Un ADR est requis quand :

- ✅ Décision architecturale significative (framework, pattern, service cloud)
- ✅ Choix ayant des conséquences à long terme
- ✅ Alternatives multiples existantes nécessitant justification
- ✅ Décision affectant plusieurs composants/équipes
- ✅ Choix non évident nécessitant explication

Un ADR n'est **pas** requis pour :

- ❌ Décisions triviales ou de routine
- ❌ Choix sans alternative viable
- ❌ Décisions temporaires ou expérimentales
- ❌ Préférences de style de code (utiliser linter)

#### 2. Créer le Fichier

**Numérotation par Blocs de 100 (Catégories)**

Depuis v1.0.0, la numérotation utilise des **blocs de 100** par catégorie pour une organisation scalable:

| Bloc | Catégorie | Description | Exemples |
|------|-----------|-------------|----------|
| **000-099** | META | Processus, documentation, guidelines | 000-processus, 016-emojis |
| **100-199** | DEVOPS | Automation, CI/CD, scripts, tooling | 100-no-fallback, 103-scripts |
| **200-299** | ARCH | Architecture technique, patterns, design | 200-java-first, 203-dry |
| **300-399** | DATA | Modélisation données, ontologie, schémas | 300-ontology |
| **400-499** | INFRA | Infrastructure, cloud, configuration | 400-iac, 403-resource-groups |
| **500-599** | SEC | Sécurité, auth, compliance, secrets | 500-zero-secret, 501-auth |
| **600-699** | API | Intégrations API, LLM, webhooks | 600-markdown-format |

**Avantages**:
- ✅ **Scalabilité**: 99 ADRs max par catégorie (suffisant pour décennies)
- ✅ **Organisation claire**: Regroupement visuel par domaine
- ✅ **Recherche facilitée**: Filtrage numérique direct (ex: `ls 2*.md` = ARCH)
- ✅ **Évite collisions**: Numéros réservés par bloc

**Procédure création**:

```bash
cd docs/adr

# 1. Déterminer la catégorie dominante de la décision
# Exemple: Décision sur choix framework → ARCH (bloc 200)

# 2. Trouver le prochain numéro disponible dans le bloc
ls -1 2*.md | tail -1  # Dernier ARCH (ex: 203)

# 3. Créer avec numéro suivant + préfixe catégorie
cp adr-template-ai-optimized.md 204-ARCH-nouvelle-decision.md
```

**Cas multi-domaines**:
- Si ADR impacte plusieurs catégories équitablement
- Utiliser catégorie **dominante** (plus grand impact)
- Documenter autres domaines dans `classification.domain` du YAML

#### 3. Rédiger l'ADR

**Ordre de rédaction recommandé** (template optimisé IA):

1. **Frontmatter YAML** : Remplir métadonnées + classification complète
2. **Contexte** : Décrire le problème avec questions guidées
3. **Alternatives** : Lister options avec matrice décision quantifiée (scores/10)
4. **Décision** : Solution choisie + principes architecturaux
5. **Conséquences** : Impacts avec métriques quantifiées
6. **Plan implémentation** : Phases tabulaires avec dépendances
7. **Critères succès** : Métriques SMART + triggers review
8. **Traçabilité** : Liens bidirectionnels ADRs/Issues/PRs

**Conseils de rédaction** :

- ✍️ Écrire au **présent** : "Nous décidons" (pas "Nous avons décidé")
- 🎯 Être **spécifique** : Noms de technologies, versions, configurations
- 📊 **Quantifier** : Scores matrice décision, métriques succès (latency < 2s)
- 📈 **Tableaux structurés** : Facilite parsing automatique par agents IA
- 🔗 **Référencer** : Liens vers docs externes, autres ADRs, code annoté `@ADR`
- ⚖️ Rester **objectif** : Présenter les faits, pas les opinions
- 🗂️ **Classifier** : Remplir taxonomie complète (domain, impact, quality, etc.)

#### 4. Revue et Validation

**Lifecycle ADR** :
- **Brouillon** (`draft`) : Rédaction initiale, peut contenir TODOs
- **Proposé** (`proposed`) : Prêt pour discussion avec l'équipe
- **Accepté** (`accepted`) : Décision finale, implémentation peut commencer

**Critères de validation** :
- ✅ Frontmatter YAML complet et valide
- ✅ Classification taxonomie remplie (7 dimensions)
- ✅ Matrice décision quantifiée (si alternatives)
- ✅ Métriques succès SMART définies
- ✅ Aucun placeholder `[...]` restant
- ✅ Review par au moins 1 stakeholder (pour impact `high`/`critical`)

**Commandes validation IA** :
```bash
# Valider structure YAML
yq eval '.classification' docs/adr/XXX-*.md

# Vérifier placeholders restants
grep -n "\[.*\]" docs/adr/XXX-*.md

# Extraire matrice décision
grep "Score Total" docs/adr/XXX-*.md
```

#### 5. Référencement

**⚠️ IMPORTANT** : Mettre à jour **DEUX** fichiers README lors de la création d'un ADR

##### 5.1. Mettre à jour `docs/adr/README.md`

Ajouter l'entrée dans la table principale des ADRs :

```markdown
| 000 | META | [Processus Création ADR](000-META-processus-creation-adr.md) | ✅ Accepté | 2025-11-21 |
| 043 | ARCH | [Nouvelle Décision](043-ARCH-nouvelle-decision.md) | 🔄 Proposé | 2025-12-17 |
```

**Format index** :
- Colonne 1 : Numéro ADR (sans zeros padding dans index)
- Colonne 2 : Catégorie (si présente dans nom fichier)
- Colonne 3 : Lien avec titre
- Colonne 4 : Statut (emoji + texte)
- Colonne 5 : Date décision

**Autres mises à jour dans `docs/adr/README.md`** :
- ✅ Ajouter le numéro dans le **filtrage par catégorie** (bloc 100)
- ✅ Mettre à jour les **statistiques** (Total ADRs, Impact High/Medium/Low)
- ✅ Ajouter dans **Principes Architecturaux** si l'ADR définit un nouveau principe

##### 5.2. Mettre à jour `README.md` (racine projet)

**Si l'ADR est important** (impact `high` ou `critical`), ajouter dans la section **Architecture Decision Records** :

```markdown
📖 **Nouveaux ADRs v1.0.X** :
- [ADR-008](docs/adr/ADR-008-POLY_INDEX_NAMING.md) - Nomenclature poly-index
- [ADR-043](docs/adr/043-ARCH-nouvelle-decision.md) - Nouvelle Décision Majeure
```

**Ou** mettre à jour une section pertinente du README si l'ADR documente une fonctionnalité existante (configuration, architecture, etc.)

**Exemples de sections à mettre à jour** :
- `### Configuration` → ADRs sur variables d'environnement, fichiers .env
- `### Architecture technique` → ADRs sur patterns, principes design
- `### Sécurité` → ADRs sur RBAC, secrets, authentification

##### 5.3. Checklist Référencement

Avant de commiter, vérifier :

- [ ] ✅ Entrée ajoutée dans `docs/adr/README.md` (table principale)
- [ ] ✅ Numéro ajouté dans le **bloc catégorie** approprié
- [ ] ✅ **Statistiques** mises à jour (total, impacts)
- [ ] ✅ **Principe architectural** ajouté si nouveau principe fondamental
- [ ] ✅ `README.md` (racine) mis à jour si impact `high`/`critical`
- [ ] ✅ Section pertinente du README enrichie si applicable

#### 6. Commit Git

```bash
git add docs/adr/043-ARCH-*.md docs/adr/README.md
git commit -m "docs(adr): ADR-043 [ARCH] Titre court

[Description optionnelle du contexte]

Classification:
- Domain: architecture
- Impact: high
- Scope: tactical

Référence: #issue (si applicable)"
```

**Format message commit** :
- Sujet : `docs(adr): ADR-XXX [CATÉGORIE] Titre court`
- Corps : Description + métadonnées classification (optionnel)
- Footer : Références issues/PRs

### Modification des ADR Existants

#### Corrections Mineures (Typos, Clarifications)

- ✅ Modifier directement l'ADR
- ✅ Commit : `docs(adr): correction ADR XXX - [description]`
- ✅ **Ne pas changer** la date originale

#### Changement de Décision

**Ne JAMAIS modifier** un ADR accepté pour changer la décision :

1. Créer un **nouvel ADR** avec la nouvelle décision
2. Marquer l'ancien ADR comme **Supersédé** (🔄)
3. Ajouter référence croisée :

```markdown
## Statut

🔄 Supersédé par [ADR XXX](XXX-nouveau-titre.md)
```

### Avantages Format Hybride

#### ✅ Bénéfices

1. **Tri chronologique préservé** : Numéro séquentiel = ordre création
2. **Filtrage par domaine** : `ls -1 *-ARCH-*.md` liste ADRs architecture
3. **Lisibilité maximale** : Catégorie visible sans ouvrir fichier
4. **Scalabilité** : 999 ADRs possibles (largement suffisant)
5. **Flexibilité** : Préfixe optionnel selon contexte
6. **Compatibilité recherche** : `grep -l "domain: architecture"` fonctionne aussi

#### 🔍 Commandes Recherche

```bash
# Tous les ADRs infrastructure
ls -1 docs/adr/*-INFRA-*.md

# ADRs sécurité acceptés
grep -l "status: \"accepted\"" docs/adr/*-SEC-*.md

# Comptage par catégorie
ls -1 docs/adr/*.md | grep -oE "[A-Z]+" | sort | uniq -c

# ADRs sans catégorie (multi-domaines)
ls -1 docs/adr/[0-9][0-9][0-9]-[a-z]*.md
```

### Migration Fichiers Existants

**Phase migration** (Issue #49) :

| Fichier Actuel | Nouveau Format | Catégorie |
|----------------|----------------|-----------|
| `000-processus-creation-adr.md` | `000-META-processus-creation-adr.md` | META |
| `001-java-first-architecture.md` | `001-ARCH-java-first-architecture.md` | ARCH |
| `002-ontology-driven-design.md` | `002-DATA-ontology-driven-design.md` | DATA |
| `003-zero-secret-repository.md` | `003-SEC-zero-secret-repository.md` | SEC |
| `004-infrastructure-as-code.md` | `004-INFRA-infrastructure-as-code.md` | INFRA |
| `ADR-008-poly-index-naming.md` | `008-ARCH-poly-index-naming.md` | ARCH |
| `ADR-010-reusability-dry.md` | `010-ARCH-reusability-dry-principle.md` | ARCH |

**Script migration** :
```bash
#!/bin/bash
# scripts/migrate-adr-naming.sh

# Migration format legacy → hybride
mv 001-java-first-architecture.md 001-ARCH-java-first-architecture.md
mv ADR-008-poly-index-naming.md 008-ARCH-poly-index-naming.md

# Mise à jour liens dans README.md
sed -i 's/001-java/001-ARCH-java/g' docs/adr/README.md
```

### Gestion Multi-Projets

Structure avec catégories :

```
docs/adr/
  000-META-processus-creation-adr.md    # Méta-ADR (processus)
  001-ARCH-java-first-architecture.md   # Architecture générale
  010-INFRA-azure-search-deployment.md  # Infrastructure KB Factory
  015-DATA-ontology-driven-design.md    # Données/ontologies
  020-SEC-zero-secret-repository.md     # Sécurité
  ...
```

Pour de futurs projets distincts, envisager :

```
docs/adr/
  global/
    000-processus-creation-adr.md
    ...
  teams-agent/
    001-git-workflow.md
    ...
  autre-projet/
    001-architecture.md
    ...
```

## Conséquences

### Positives ✅

- **Traçabilité** : Historique complet des décisions architecturales
- **Onboarding** : Nouveaux développeurs comprennent rapidement les choix
- **Cohérence** : Format standard facilite la recherche et compréhension
- **Débats constructifs** : Alternatives documentées préviennent les débats répétitifs
- **Évolution** : Facilite la révision de décisions devenues obsolètes
- **Documentation vivante** : ADRs évoluent avec le code dans le même repo

### Négatives ⚠️

- **Overhead initial** : Temps requis pour rédiger un ADR (~30-60 minutes)
- **Discipline requise** : Nécessite rigueur pour maintenir la pratique
- **Risque de sur-documentation** : Tentation de créer des ADRs pour des décisions triviales

### Mitigations 🔧

- **Template pré-rempli** : `adr-template-ai-optimized.md` (v2.0) accélère la rédaction
- **Critères clairs** : Section "Identifier le Besoin" guide quand créer un ADR
- **Revue légère** : Pas de processus lourd, validation rapide en équipe
- **Exemples** : ADRs 001-011 servent de référence pour nouveaux contributeurs

## Alternatives Considérées

### 1. Documentation Wiki Externe

**Avantages** :

- Interface web conviviale
- Recherche full-text intégrée
- Édition collaborative WYSIWYG

**Inconvénients** :

- ❌ **Séparation code/docs** : Risque de désynchronisation
- ❌ **Pas de versioning** : Historique limité
- ❌ **Dépendance externe** : Plateforme additionnelle à maintenir

**Rejeté** : Préférons garder ADRs avec le code pour cohérence

### 2. Issues GitHub/Tickets Jira

**Avantages** :

- Outil déjà utilisé par l'équipe
- Discussions intégrées
- Liens avec commits

**Inconvénients** :

- ❌ **Format libre** : Pas de structure imposée
- ❌ **Recherche difficile** : Mélangé avec bugs/features
- ❌ **Archivage** : Issues fermées deviennent invisibles

**Rejeté** : Issues pour tracking, ADRs pour décisions architecturales

### 3. Documentation Google Docs/Confluence

**Avantages** :

- Collaboration temps réel
- Commentaires en ligne
- Rich formatting

**Inconvénients** :

- ❌ **Hors du repo** : Pas de lien code-décisions
- ❌ **Accès** : Authentification séparée
- ❌ **Export** : Difficile d'extraire pour CI/CD

**Rejeté** : Préférons Markdown versionné avec Git

### 4. Pas de Processus Formalisé

**Avantages** :

- Zéro overhead
- Flexibilité totale

**Inconvénients** :

- ❌ **Perte de connaissance** : Décisions oubliées avec le temps
- ❌ **Débats répétitifs** : Mêmes discussions refaites périodiquement
- ❌ **Onboarding difficile** : Nouveaux dev doivent tout redécouvrir

**Rejeté** : Coût de l'absence de documentation > coût de maintenance

## 🚀 Plan d'Implémentation

### Phases & Deliverables

| Phase | Durée | Deliverables | Status | Date |
|-------|-------|--------------|--------|------|
| **Phase 1: Fondation** | 2 jours | Template legacy créé, ADR 000-011 | ✅ Complété | 2025-11-21 |
| **Phase 2: Optimisation IA** | 1 jour | Template v2.0 + taxonomie | ✅ Complété | 2025-12-17 |
| **Phase 3: Migration** | 4-5 jours | Migration ADRs vers v2.0 (Issue #49) | 🔄 Planifié | Q1 2025 |
| **Phase 4: Automation** | 3 jours | Scripts validation + dashboard | 📋 Backlog | Q2 2025 |

### Checklist Phase 2 (Template Optimisé IA) ✅

- [x] Créer `adr-template-ai-optimized.md`
- [x] Ajouter frontmatter YAML machine-readable
- [x] Définir taxonomie 7 dimensions (lifecycle, domain, impact, etc.)
- [x] Ajouter matrices décision quantifiées
- [x] Intégrer métriques SMART pour critères succès
- [x] Définir triggers automatiques review
- [x] Mettre à jour ADR 000 avec nouvelle taxonomie
- [x] Créer Issue #49 pour migration ADRs existants

### Phase 3: Migration ADRs (Issue #49) 🔄

**Priorités** :
- **P0 - Critiques** : ADR-010 (Réutilisabilité), ADR-008 (Poly-Index)
- **P1 - Récents** : ADR-011 (< 6 mois)
- **P2 - Legacy** : ADR 001-006 (nécessite recherche historique)

### Phase 4: Automation (Backlog) 📋

**Scripts prévus** :
```bash
# Validation automatique
scripts/validate-adr.sh XXX-titre.md

# Génération dashboard
scripts/generate-adr-dashboard.sh > docs/adr/DASHBOARD.md

# Détection orphelins code
scripts/scan-adr-annotations.sh
```

- [ ] Communiquer le processus à l'équipe
- [ ] Créer ADR pour prochaines décisions architecturales
- [ ] Réviser après 3 mois d'utilisation

### Phase 3 : Automatisation (Futur)

- [ ] Script `new-adr.sh` pour créer ADR avec numéro auto
- [ ] Pre-commit hook validant format ADR
- [ ] CI check vérifiant référencement dans README.md

## 🎯 Critères de Succès

### Métriques Quantitatives (Post-Implémentation Phase 2)

| Métrique | Valeur Cible | Statut Actuel | Date Mesure |
|----------|--------------|---------------|-------------|
| **ADRs avec frontmatter YAML** | 100% | ✅ 100% (ADR-000) | 2025-12-17 |
| **Conformité taxonomie** | ≥ 90% | ⏳ Migration en cours | Q1 2025 |
| **Temps création ADR** | < 60 min | ✅ ~45 min (avec template) | 2025-12-17 |
| **Parsing automatique IA** | 100% ADRs | ⏳ Test post-migration | Q1 2025 |

### Critères Re-évaluation

**Déclencher review si**:
- ⚠️ > 50% ADRs non conformes taxonomie après 6 mois
- ⚠️ Temps création ADR > 90 minutes régulièrement
- ⚠️ Plaintes équipe sur complexité processus
- ⚠️ Nouvelle version standard ADR industrie disponible

**Responsable Review**: @architecture-team  
**Fréquence**: Q2 2025 (6 mois après Phase 2)

---

## 📚 Références

### Documentation Industrie
- [Architecture Decision Records](https://adr.github.io/) - Site communautaire ADR
- [Michael Nygard - Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) - Article original (2011)
- [Joel Parker Henderson - ADR GitHub](https://github.com/joelparkerhenderson/architecture-decision-record) - Repo 14.6k ⭐
- [AWS Prescriptive Guidance - ADR Process](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/welcome.html)
- [Azure Well-Architected Framework - ADRs](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)

### Outils & Templates
- [ADR Tools (CLI)](https://github.com/npryce/adr-tools) - Outils ligne de commande
- [MADR - Markdown ADR](https://adr.github.io/madr/) - Template alternatif
- [docs/adr/adr-template-ai-optimized.md](./adr-template-ai-optimized.md) - ✅ Template v2.0 (ACTIF)
- [docs/adr/adr-template-legacy.md](./adr-template-legacy.md) - ⚠️ Template legacy (OBSOLÈTE)

### Projet KB Factory
- [docs/adr/README.md](./README.md) - Index des ADRs
- [Issue #49](https://github.com/michel-heon/knowledge-base-factory/issues/49) - Migration ADRs vers v2.0

---

## 📝 Notes & Historique

### Changelog

| Date | Auteur | Changement | Raison |
|------|--------|------------|--------|
| 2025-11-21 | @michel-heon | Création ADR-000 avec template legacy | Formaliser processus ADR |
| 2025-12-17 | @copilot | Mise à jour template v2.0 + taxonomie | Optimisation IA (Issue #49) |

### Notes Additionnelles

**Méta-ADR**: Ce document est lui-même un ADR et suit le processus qu'il définit. Il peut être modifié pour améliorer le processus basé sur l'expérience de l'équipe.

**Évolution Taxonomie**: La classification à 7 dimensions (lifecycle, domain, impact, quality, reversibility, scope, tech_areas) est basée sur:
- Bonnes pratiques AWS/Azure/GitHub
- Standards ISO 25010 (qualités logicielles)
- Retours d'expérience Joel Parker Henderson (14.6k ⭐)
- Optimisation pour parsing automatique par agents IA

**Révisions Majeures**: Si le processus change significativement, créer un nouvel ADR et marquer ADR-000 comme `superseded`.
