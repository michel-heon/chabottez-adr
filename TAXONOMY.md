# 🗂️ Taxonomie ADR - Guide de Classification

**Version**: 2.0  
**Date**: 2025-12-17  
**Basée sur**: Bonnes pratiques industrie (AWS, Azure, GitHub ADR Organization)

---

## 📋 Vue d'Ensemble

Cette taxonomie permet de **classifier chaque ADR selon 7 dimensions** pour:
- ✅ Faciliter la recherche et le filtrage
- ✅ Permettre le parsing automatique par agents IA
- ✅ Construire des graphes de dépendances
- ✅ Générer des dashboards automatiques

**Format**: Frontmatter YAML dans chaque ADR

---

## 🔍 Les 7 Dimensions de Classification

### 1️⃣ Lifecycle (Cycle de Vie)

**État actuel de l'ADR dans son cycle de vie**

| Valeur | Description | Emoji | Usage |
|--------|-------------|-------|-------|
| `draft` | Rédaction en cours, peut contenir TODOs | 🔄 | ADR incomplet |
| `proposed` | Prêt pour review équipe | 🔄 | En attente validation |
| `accepted` | Décision approuvée et en vigueur | ✅ | Implémenté |
| `rejected` | Proposition refusée (archivée) | ❌ | Non retenu |
| `deprecated` | Obsolète mais pas remplacé | ⚠️ | À retirer |
| `superseded` | Remplacé par nouvel ADR | ➡️ | Référencer nouveau |

**Exemple**:
```yaml
classification:
  lifecycle: "accepted"
```

---

### 2️⃣ Domain (Domaine Architectural)

**Domaine architectural principal concerné**

**Plages de numérotation réservées par domaine** :

| Préfixe | Plage | Domaine |
|---------|-------|---------|
| `META` | 000-099 | Méta-processus |
| `ARCH` | 100-199 | Architecture |
| `INFRA` | 200-299 | Infrastructure |
| `SEC` | 300-399 | Sécurité |
| `DATA` | 400-499 | Données |
| `API` | 500-599 | API/Intégrations |
| `DEVOPS` | 600-699 | DevOps |
| `TEST` | 700-799 | Tests & QA |
| `BIZ` | 800-899 | Business |

**Descriptions par domaine** :

| Valeur | Description | Exemples ADR |
|--------|-------------|--------------|
| `architecture` | Décisions architecturales générales | Patterns, design principles |
| `infrastructure` | Cloud, IaC, déploiement | Bicep, Azure resources |
| `security` | IAM, encryption, compliance | RBAC, secrets management |
| `data` | Ontologies, bases de données, ETL | RDF, Azure Search schema |
| `api` | Interfaces REST, GraphQL, intégrations | API design, versioning |
| `devops` | CI/CD, monitoring, processes | Pipeline, observability || `test` | Tests, qualité, validation | Test strategy, QA processes || `business` | Processus métier, capabilities | Business rules |

**Exemple**:
```yaml
classification:
  domain: "infrastructure"
```

**Règle**: Choisir **UN seul domaine principal** (le plus impacté).

---

### 3️⃣ Impact (Niveau d'Impact)

**Ampleur de l'impact sur le système**

| Valeur | Description | Critères | Réversibilité Typique |
|--------|-------------|----------|----------------------|
| `low` | Impact local, facilement réversible | Single component, < 1 jour | Easy |
| `medium` | Plusieurs composants, effort modéré | Multi-component, 1-5 jours | Moderate |
| `high` | Système-wide, breaking change possible | Cross-system, > 1 semaine | Hard |
| `critical` | Fondamental, irréversible | Core architecture, migration coûteuse | Irreversible |

**Exemple**:
```yaml
classification:
  impact: "high"
```

**Aide décision**:
- **Low**: Changement CSS framework, logging format
- **Medium**: Choix ORM, message queue
- **High**: Architecture multi-index, cloud provider
- **Critical**: Choix base de données, langage principal

---

### 4️⃣ Quality Attributes (Attributs Qualité - ASR)

**Qualités système affectées (basé sur ISO 25010)**

Liste des qualités impactées (plusieurs possibles):

| Valeur | Description | Métriques Typiques |
|--------|-------------|-------------------|
| `performance` | Latence, débit, scalabilité | p95 latency, RPS, throughput |
| `security` | Authentification, autorisation, encryption | CVE count, RBAC coverage |
| `reliability` | Disponibilité, tolérance aux pannes | Uptime %, MTBF, MTTR |
| `maintainability` | Modularité, testabilité, upgradeability | Test coverage, cyclomatic complexity |
| `cost` | Infrastructure, licensing, opérationnel | $/month, TCO |
| `usability` | Developer experience, API design | Time to first API call, NPS |
| `compliance` | Légal, réglementaire | GDPR, SOC2, HIPAA |
| `portability` | Multi-cloud, vendor independence | Migration effort (days) |

**Exemple**:
```yaml
classification:
  quality:
    - "performance"
    - "cost"
    - "maintainability"
```

**Règle**: Lister **toutes** les qualités significativement impactées (positif ou négatif).

---

### 5️⃣ Reversibility (Facilité de Changement)

**Effort requis pour changer cette décision**

| Valeur | Effort | Durée Typique | Dépendances |
|--------|--------|---------------|-------------|
| `easy` | Très faible | < 1 jour | Aucune ou locale |
| `moderate` | Moyen | 1-5 jours | Quelques composants |
| `hard` | Élevé | > 1 semaine | Multiples systèmes |
| `irreversible` | Impossible/Prohibitif | Migration complète | Critique, données |

**Exemple**:
```yaml
classification:
  reversibility: "hard"
```

**Aide décision**:
- **Easy**: CSS framework, logging library
- **Moderate**: ORM, test framework
- **Hard**: Cloud provider, base de données
- **Irreversible**: Choix langage principal, architecture distribuée

---

### 6️⃣ Scope (Portée)

**Niveau stratégique de la décision**

| Valeur | Description | Horizon Temporel | Niveau |
|--------|-------------|------------------|--------|
| `strategic` | Vision long terme, organisation-wide | 3-5 ans | C-level, CTO |
| `tactical` | Implémentation spécifique, projet-wide | 6-18 mois | Team lead, Architect |
| `operational` | Choix techniques locaux, component-level | 1-6 mois | Developer |

**Exemple**:
```yaml
classification:
  scope: "tactical"
```

**Aide décision**:
- **Strategic**: Multi-cloud strategy, microservices architecture
- **Tactical**: API versioning, poly-index architecture
- **Operational**: Logging format, error handling pattern

---

### 7️⃣ Tech Areas (Domaines Technologiques)

**Technologies/frameworks/plateformes concernés** (liste libre)

**Catégories communes**:

#### Languages & Runtimes
- `java`, `python`, `javascript`, `typescript`, `csharp`, `go`

#### Cloud & Infrastructure
- `azure`, `aws`, `gcp`, `docker`, `kubernetes`, `terraform`, `bicep`

#### Data & Search
- `sql`, `nosql`, `cosmosdb`, `search`, `ontology`, `rdf`, `sparql`

#### Frameworks & Libraries
- `spring`, `react`, `angular`, `express`, `jena`

#### Tools & Services
- `git`, `github-actions`, `azure-devops`, `grafana`, `datadog`

**Exemple**:
```yaml
classification:
  tech_areas:
    - "java"
    - "azure"
    - "search"
    - "ontology"
```

**Règle**: Lister **toutes** les technologies directement impactées.

---

## 📊 Exemple Complet

### ADR-010: Principe de Réutilisabilité (DRY)

```yaml
---
adr: 10
title: "Principe de Réutilisabilité (DRY)"
status: "accepted"
date: 2024-11-15

classification:
  lifecycle: "accepted"
  domain: "architecture"
  impact: "critical"
  quality:
    - "maintainability"
    - "cost"
  reversibility: "hard"
  scope: "strategic"
  tech_areas:
    - "java"
    - "jena"

tags: ["best-practices", "design-principles"]
stakeholders: ["@architecture-team"]
---
```

---

## 🔎 Cas d'Usage

### Recherche par Domain
```bash
# Tous les ADRs infrastructure
grep -l 'domain: "infrastructure"' docs/adr/*.md
```

### Filtrage par Impact
```bash
# ADRs critiques seulement
grep -l 'impact: "critical"' docs/adr/*.md
```

### Recherche par Quality Attribute
```bash
# ADRs impactant performance
grep -l '- "performance"' docs/adr/*.md
```

### Dashboard Automatique (futur)
```bash
# Générer vue par domaine
./scripts/generate-adr-dashboard.sh --by-domain

# Alertes ADRs deprecated
./scripts/check-deprecated-adrs.sh
```

---

## ✅ Checklist Validation Classification

Avant d'accepter un ADR, vérifier:

- [ ] **Lifecycle**: État cohérent avec contenu ADR
- [ ] **Domain**: UN seul domaine principal choisi
- [ ] **Impact**: Niveau justifié dans section Conséquences
- [ ] **Quality**: ≥ 1 attribut qualité listé
- [ ] **Reversibility**: Cohérent avec impact et scope
- [ ] **Scope**: Aligné avec stakeholders et horizon
- [ ] **Tech Areas**: ≥ 1 technologie listée

---

## 📚 Références

### Standards Industrie
- **ISO 25010**: System and software quality models
- **AWS Well-Architected**: 6 pillars (operational excellence, security, reliability, performance, cost, sustainability)
- **Azure Well-Architected**: 5 pillars (similar to AWS)
- **TOGAF**: Architecture domains (Business, Data, Application, Technology)

### Bonnes Pratiques ADR
- [Joel Parker Henderson - ADR GitHub](https://github.com/joelparkerhenderson/architecture-decision-record)
- [ADR.github.io](https://adr.github.io/)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/)

---

## 📝 Notes

**Évolution**: Cette taxonomie peut évoluer. Si changement majeur, créer nouvel ADR et superseder ADR-000.

**Flexibilité vs Rigueur**: La classification vise à être **suffisamment structurée** pour l'IA sans être **trop rigide** pour bloquer l'équipe.

**Priorité**: En cas de doute, mieux vaut **une classification approximative** que **pas de classification du tout**.

---

## 🏷️ Convention Nommage Fichiers (Format Hybride)

### Format Standard

**Pattern** : `XXX-CATÉGORIE-titre-kebab-case.md`

**Structure** :
- `XXX` : Numéro séquentiel 3 chiffres (000-999)
- `CATÉGORIE` : Préfixe domaine UPPER-CASE 4-6 lettres (optionnel)
- `titre-kebab-case` : Titre descriptif minuscules + tirets

### Préfixes Catégories Standards

| Préfixe | Domain YAML | Description |
|---------|-------------|-------------|
| `META` | `devops` | Méta-processus, gouvernance ADR |
| `ARCH` | `architecture` | Design patterns, principes architecturaux |
| `INFRA` | `infrastructure` | Cloud, IaC, déploiement, Azure |
| `SEC` | `security` | IAM, encryption, compliance, RBAC |
| `DATA` | `data` | Ontologies, BDD, ETL, RDF |
| `API` | `api` | REST, GraphQL, intégrations |
| `DEVOPS` | `devops` | CI/CD, monitoring, pipelines |
| `BIZ` | `business` | Processus métier, capabilities |

### Exemples

```
000-META-processus-creation-adr.md
001-ARCH-java-first-architecture.md
010-INFRA-azure-search-deployment.md
015-SEC-zero-secret-repository.md
020-DATA-ontology-driven-design.md
025-API-rest-versioning-strategy.md
030-DEVOPS-ci-cd-pipeline-design.md
035-multi-tenant-architecture.md        # Pas de préfixe si multi-domaines
```

### Règle Catégorie Optionnelle

**UTILISER préfixe quand** :
- ADR **clairement mono-domaine**
- Facilite recherche/filtrage fichiers
- Catégorie évidente et stable

**OMETTRE préfixe quand** :
- ADR **multi-domaines** (ex: API + Security + Data)
- Catégorie ambiguë ou changeante
- En doute → Consulter `classification.domain` dans YAML

### Commandes Recherche par Catégorie

```bash
# ADRs architecture
ls -1 docs/adr/*-ARCH-*.md

# ADRs infrastructure ET security
ls -1 docs/adr/*-{INFRA,SEC}-*.md

# ADRs sans catégorie (multi-domaines)
ls -1 docs/adr/[0-9][0-9][0-9]-[a-z]*.md

# Comptage par catégorie
ls -1 docs/adr/*.md | grep -oE "[A-Z]+" | sort | uniq -c
```

---

**Version**: 2.0  
**Maintenu par**: @architecture-team  
**Dernière mise à jour**: 2025-12-17
