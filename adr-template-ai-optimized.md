---
# 🤖 Machine-Readable Metadata (Frontmatter YAML)
# Permet parsing automatique par agents IA et recherche/filtrage avancé
adr: XXX
title: "[Titre Descriptif de la Décision]"
status: "proposed"  # proposed|accepted|rejected|deprecated|superseded
date: YYYY-MM-DD
superseded_by: null
replaces: null
related_adrs: []
related_issues: []

# 🗂️ Taxonomie ADR (Basée sur bonnes pratiques industrie)
classification:
  # Lifecycle: État dans le cycle de vie
  lifecycle: "proposed"  # proposed|accepted|rejected|deprecated|superseded
  
  # Domain: Domaine architectural principal
  domain: "architecture"  # architecture|infrastructure|security|data|api|devops|test|business
  
  # Impact: Niveau d'impact sur le système
  impact: "high"  # low|medium|high|critical
  
  # Quality Attributes (ASR): Qualités système affectées (ISO 25010)
  quality:
    - "performance"      # latency, throughput, scalability
    - "maintainability"  # modularity, testability, upgradeability
    # Autres: security, reliability, cost, usability, compliance, portability
  
  # Reversibility: Facilité de changement
  reversibility: "moderate"  # easy|moderate|hard|irreversible
  
  # Scope: Portée de la décision
  scope: "tactical"  # strategic|tactical|operational
  
  # Technology Area: Domaines technologiques concernés
  tech_areas:
    - "java"
    - "azure"
    # Autres: search, ontology, database, messaging, frontend, etc.

# Tags libres pour recherche flexible
tags: ["architecture", "backend", "azure"]

# Stakeholders impliqués
stakeholders: ["@architecture-team", "@dev-team"]

# Effort estimé d'implémentation
effort: "medium"  # low|medium|high
---

# ADR XXX: [Titre Descriptif de la Décision]

<!-- PLACEHOLDER: Remplacer XXX par le prochain numéro séquentiel -->
<!-- PLACEHOLDER: Remplacer [Titre Descriptif] par un titre concis et actionable -->

## 📊 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | 🔄 Proposé |
| **Date Décision** | YYYY-MM-DD |
| **Stakeholders** | @architecture-team, @dev-team |
| **Impact** | 🔴 Élevé / 🟡 Moyen / 🟢 Faible |
| **Effort Implémentation** | 🔴 Élevé / 🟡 Moyen / 🟢 Faible |
| **Risque Technique** | 🔴 Élevé / 🟡 Moyen / 🟢 Faible |

<!-- PLACEHOLDER: Remplir le tableau ci-dessus avec les valeurs réelles -->

---

## 🎯 Contexte & Problème

<!-- PLACEHOLDER: Décrire le contexte et le problème ci-dessous -->
<!-- FORMAT: Paragraphes explicatifs + réponses aux questions guidées -->

### Questions Guidées

**1. Quel problème essayons-nous de résoudre?**
- [Décrire le problème principal]
- [Impact actuel du problème]

**2. Quelles sont les contraintes et exigences?**
- **Techniques**: [Ex: Performance, scalabilité, compatibilité]
- **Business**: [Ex: Budget, time-to-market, compliance]
- **Organisationnelles**: [Ex: Compétences équipe, maintenance]

**3. Quel est l'impact si nous ne prenons pas de décision?**
- **Court terme (0-3 mois)**: [Impact immédiat]
- **Moyen terme (3-12 mois)**: [Dégradation progressive]
- **Long terme (12+ mois)**: [Risques majeurs]

**4. Quels facteurs influencent cette décision?**
- **Techniques**: [Versions SDK, limitations plateforme]
- **Business**: [Coûts, opportunités marché]
- **Temporels**: [Deadlines, dépendances projets]

---

## ✅ Décision

<!-- PLACEHOLDER: Décrire la décision prise ci-dessous -->
<!-- FORMAT: Approche + Justification + Principes appliqués -->

### Approche Choisie

[Décrire en détail la solution retenue]

**Exemple**:
> Nous adoptons une **architecture poly-index** permettant de gérer plusieurs bases de connaissances indépendantes via Azure Cognitive Search. Chaque index suivra le pattern de nommage `{prefix}-{index-name}-{resource}-{env}`.

### Comment Cette Solution Résout le Problème

[Expliquer point par point comment la décision répond au problème]

1. **Problème X** → Résolu par [mécanisme Y]
2. **Contrainte Z** → Respectée via [approche W]

### Principes Architecturaux Appliqués

- ✅ **Réutilisabilité (DRY)**: [Comment ce principe est appliqué]
- ✅ **Separation of Concerns**: [Comment ce principe est appliqué]
- ✅ **Azure Well-Architected Framework**: [Quels piliers sont respectés]
- ✅ **[Autre principe]**: [Description]

### Technologies/Patterns/Pratiques Utilisées

| Technologie | Version | Rôle | Justification |
|-------------|---------|------|---------------|
| Azure Cognitive Search | API 2024-07-01 | Index management | Standard Microsoft |
| Java SDK | 21 LTS | Implémentation | Support long terme |
| [Autre tech] | [Version] | [Rôle] | [Justification] |

### Domaines de Classification

**Classification complète** (basée sur taxonomie ADR):
- **Lifecycle**: `proposed` → `accepted`
- **Domain**: `architecture` (principal domaine architectural)
- **Impact**: `high` (changement significatif)
- **Quality Attributes**: `performance`, `maintainability` (qualités ISO 25010)
- **Reversibility**: `moderate` (modifiable avec effort)
- **Scope**: `tactical` (implémentation spécifique)
- **Tech Areas**: `java`, `azure` (technologies concernées)

---

## 📊 Matrice de Décision Quantifiée

<!-- PLACEHOLDER: Remplir le tableau ci-dessous avec les scores réels -->
<!-- FORMAT: Évaluation objective sur 10 pour chaque critère -->

| Critère | Poids | Alternative 1 | Alternative 2 | Décision Choisie | Notes |
|---------|-------|---------------|---------------|------------------|-------|
| **Performance** | 30% | 🟡 Moyen (5/10) | 🟢 Élevé (9/10) | 🟢 Élevé (10/10) | P95 latency |
| **Coût** | 25% | 🟢 Faible (9/10) | 🔴 Élevé (3/10) | 🟡 Moyen (6/10) | $$/mois Azure |
| **Complexité Implémentation** | 20% | 🟢 Simple (8/10) | 🟡 Moyen (5/10) | 🟡 Moyen (6/10) | Dev effort |
| **Maintenabilité** | 15% | 🟡 Moyen (6/10) | 🟢 Élevé (8/10) | 🟢 Élevé (9/10) | Long-term cost |
| **Time-to-Market** | 10% | 🟢 Rapide (9/10) | 🔴 Lent (4/10) | 🟢 Rapide (8/10) | Weeks to prod |
| **Score Total Pondéré** | 100% | **7.05** | **6.10** | **8.25** ⭐ | Winner |

### Calcul Détaillé (Pour Validation IA)

```
Alternative 1: (5*0.30) + (9*0.25) + (8*0.20) + (6*0.15) + (9*0.10) = 7.05
Alternative 2: (9*0.30) + (3*0.25) + (5*0.20) + (8*0.15) + (4*0.10) = 6.10
Décision:      (10*0.30) + (6*0.25) + (6*0.20) + (9*0.15) + (8*0.10) = 8.25 ✅
```

### Justification Quantitative

[Expliquer pourquoi les scores ont été attribués et pourquoi la décision choisie l'emporte]

**Exemple**:
> Bien que l'Alternative 2 offre de meilleures performances brutes (9/10), son coût élevé (3/10) et son time-to-market lent (4/10) la disqualifient. La décision choisie offre le meilleur équilibre avec un score total de 8.25, notamment grâce à son excellente maintenabilité (9/10) et sa performance optimale (10/10).

---

## ⚖️ Conséquences

### ✅ Positives (Bénéfices)

<!-- PLACEHOLDER: Lister les avantages avec métriques quantifiables -->

| Bénéfice | Métrique Cible | Valeur Attendue | Mesure |
|----------|----------------|-----------------|--------|
| Amélioration performance | Latence indexation (p95) | < 2 secondes | Azure Monitor |
| Réduction coûts | Coût mensuel Azure | -20% ($400 → $320) | Cost Management |
| Scalabilité | Support multi-index | Illimité | Code review |
| Maintenabilité | Temps ajout nouvel index | < 30 minutes | Time tracking |

**Détails additionnels**:
- [Bénéfice qualitatif 1]
- [Bénéfice qualitatif 2]

### ⚠️ Négatives (Risques & Limitations)

<!-- PLACEHOLDER: Lister les inconvénients avec stratégies de mitigation -->

| Risque | Impact | Probabilité | Mitigation | Responsable | Deadline |
|--------|--------|-------------|------------|-------------|----------|
| Migration complexe | 🔴 Élevé | 🟡 Moyen | Déploiement Blue/Green | @devops-team | Sprint N+1 |
| Courbe apprentissage | 🟡 Moyen | 🟢 Faible | Formation équipe (2 jours) | @architect | Avant Phase 1 |
| Dépendance Azure | 🔴 Élevé | 🟢 Faible | Abstraction via interface | @dev-team | Sprint N+2 |

**Détails additionnels**:
- [Limitation technique 1]
- [Contrainte opérationnelle 1]

### 🛡️ Stratégies de Mitigation Détaillées

**Mitigation 1: [Nom de la mitigation]**
- **Risque adressé**: [Quel risque]
- **Approche**: [Comment on mitigue]
- **Critères de succès**: [Comment on valide]
- **Responsable**: [@équipe ou @personne]

**Mitigation 2: [Nom de la mitigation]**
- [Même structure]

---

## 🔄 Alternatives Considérées

### Alternative 1: [Nom Descriptif]

**Description**:
[Brève description de l'alternative avec détails techniques]

**Avantages**:
- ✅ [Avantage 1]
- ✅ [Avantage 2]

**Inconvénients**:
- ❌ [Inconvénient 1]
- ❌ [Inconvénient 2]

**Rejetée parce que**:
[Raisons principales du rejet, référence à la matrice de décision]

**Score Matrice**: 7.05/10 (voir tableau ci-dessus)

---

### Alternative 2: [Nom Descriptif]

**Description**:
[Brève description]

**Avantages**:
- ✅ [Avantage 1]

**Inconvénients**:
- ❌ [Inconvénient 1]

**Rejetée parce que**:
[Raisons]

**Score Matrice**: 6.10/10

---

### Alternative 3: [Nom Descriptif]

**Description**:
[Brève description]

**Avantages**:
- ✅ [Avantage 1]

**Inconvénients**:
- ❌ [Inconvénient 1]

**Rejetée parce que**:
[Raisons]

**Score Matrice**: [X.XX]/10

---

## 🚀 Plan d'Implémentation

<!-- PLACEHOLDER: Remplir le plan d'implémentation ci-dessous -->
<!-- FORMAT: Tableaux structurés pour parsing automatique -->

### Phases & Deliverables

| Phase | Durée Estimée | Deliverables | Blockers Potentiels | Critères de Validation | Responsable |
|-------|---------------|--------------|---------------------|------------------------|-------------|
| **Phase 1: Fondations** | 2 semaines | - Config multi-index<br>- Tests unitaires<br>- Documentation | - Accès Azure<br>- Approbation architecture | - CI vert<br>- Code review approuvé | @dev-team |
| **Phase 2: Migration** | 1 semaine | - Scripts migration<br>- Validation données<br>- Rollback plan | - Downtime window<br>- Backup validé | - Zero data loss<br>- Performance baseline | @devops-team |
| **Phase 3: Déploiement** | 3 jours | - Deploy staging<br>- Load testing<br>- Deploy production | - Secrets configurés<br>- Monitoring actif | - Staging OK<br>- Production smoke test | @devops-team |
| **Phase 4: Validation** | 1 semaine | - Métriques succès<br>- Documentation finale<br>- Post-mortem | Aucun | - Tous critères succès atteints | @architecture-team |

### Dépendances & Ordre d'Exécution

<!-- FORMAT: Liste chaînée pour graphe de dépendances -->

```mermaid
graph TD
    A[ADR-005: Architecture API] -->|Pré-requis| B[Phase 1: Fondations]
    B -->|Bloque| C[Phase 2: Migration]
    C -->|Bloque| D[Phase 3: Déploiement]
    D -->|Bloque| E[Phase 4: Validation]
    F[Issue #42: Credentials Azure] -->|Bloque| B
    G[Issue #55: Performance Tests] -->|Bloque| D
```

**Dépendances Explicites**:
- [ ] `ADR-005` (Architecture API) → **Doit être implémenté avant Phase 1**
- [ ] Issue #42 (Credentials Azure) → **Bloquant pour Phase 1**
- [ ] Issue #55 (Performance Tests) → **Bloquant pour Phase 3**

### Checklist Implémentation

#### Phase 1: Fondations
- [ ] Créer `IndexConfig.java` (POJO)
- [ ] Créer `IndexConfigLoader.java` (Properties loader)
- [ ] Créer `IndexRegistry.java` (Singleton)
- [ ] Créer `IndexNameValidator.java` (Validation naming)
- [ ] Tests unitaires couvrant 80%+
- [ ] Documentation Javadoc complète
- [ ] Code review par @architect

#### Phase 2: Migration
- [ ] Script migration `migrate-to-poly-index.sh`
- [ ] Backup complet index existant
- [ ] Validation données migrées
- [ ] Plan rollback testé
- [ ] Dry-run en staging

#### Phase 3: Déploiement
- [ ] Déploiement staging
- [ ] Load testing (1000 req/s)
- [ ] Smoke tests production
- [ ] Monitoring alertes configurées

#### Phase 4: Validation
- [ ] Métriques succès collectées (3 mois)
- [ ] Documentation à jour
- [ ] Post-mortem meeting
- [ ] Lessons learned documentées

---

## 🎯 Critères de Succès & Validation

<!-- PLACEHOLDER: Définir métriques SMART (Specific, Measurable, Achievable, Relevant, Time-bound) -->

### Métriques de Succès (Post-Implémentation)

**Période d'observation**: 3 mois après déploiement production

| Métrique | Valeur Cible | Valeur Baseline | Statut Actuel | Date Mesure | Responsable Suivi |
|----------|--------------|-----------------|---------------|-------------|-------------------|
| **Latence indexation (p95)** | < 2 secondes | 5 secondes | ✅ Atteint: 1.8s | 2024-12-17 | @devops-team |
| **Réduction coûts Azure** | ≥ 20% | $400/mois | ❌ Non atteint: 15% ($340/mois) | 2024-12-17 | @finance-team |
| **Uptime disponibilité** | ≥ 99.9% | 99.5% | ✅ Atteint: 99.98% | 2024-12-17 | @sre-team |
| **Temps ajout nouvel index** | < 30 minutes | 4 heures | ⏳ En cours: 45 min | 2024-12-17 | @dev-team |
| **Satisfaction équipe (1-10)** | ≥ 8/10 | 6/10 | ⏳ Survey prévu | 2025-01-15 | @architect |

### Critères de Re-évaluation

<!-- FORMAT: Conditions déclenchant une review de l'ADR -->

**Déclencher une review complète de cet ADR si UNE des conditions suivantes est remplie**:

#### Conditions Techniques
- ⚠️ Volume données total > 100 TB (actuellement: 50 TB)
- ⚠️ Latence indexation (p95) > 5 secondes pendant 7 jours consécutifs
- ⚠️ Taux d'erreur indexing > 1% pendant 3 jours consécutifs
- ⚠️ Nouvelle version majeure Azure Cognitive Search disponible

#### Conditions Business
- ⚠️ Coût mensuel Azure > $5000 (actuellement: $340)
- ⚠️ Nombre d'index déployés > 50 (actuellement: 3)
- ⚠️ Plainte utilisateur > 10/mois concernant performance

#### Conditions Organisationnelles
- ⚠️ Changement architecture team (> 50% turnover)
- ⚠️ Acquisition/fusion entreprise
- ⚠️ Migration cloud provider (Azure → autre)

**Responsable Review**: @architecture-team  
**Fréquence Review Planifiée**: Tous les 6 mois (prochaine: Q2 2025)  
**Process Review**: Créer Issue GitHub "ADR-XXX Review" + Meeting 2h avec stakeholders

---

## 🔗 Traçabilité & Liens

<!-- PLACEHOLDER: Remplir les liens bidirectionnels ci-dessous -->
<!-- FORMAT: Permet à l'IA de construire un graphe de dépendances -->

### Issues GitHub Liées

| Issue | Type | Relation | Description |
|-------|------|----------|-------------|
| [#42](link) | Feature | **Origine** | Architecture Multi-Index → Cette issue a motivé cet ADR |
| [#55](link) | Bug | **Impacté** | Performance Indexing → Sera résolu par cet ADR |
| [#60](link) | Task | **Dépendance** | Config RBAC → Pré-requis pour implémentation |

### ADRs Connexes

| ADR | Titre | Relation | Impact |
|-----|-------|----------|--------|
| [ADR-005](ADR-005-api-architecture.md) | Architecture API REST | **Pré-requis** | Doit être implémenté avant cet ADR |
| [ADR-012](ADR-012-azure-deployment.md) | Azure Deployment Strategy | **Complément** | Stratégies de déploiement partagées |
| [ADR-018](ADR-018-old-architecture.md) | Mono-Index Architecture | **Remplacé** | Cet ADR supersède ADR-018 |

### Pull Requests Liées

| PR | Titre | Statut | Phase |
|----|-------|--------|-------|
| [#123](link) | feat: Add IndexConfig | ✅ Merged | Phase 1 |
| [#124](link) | feat: Add IndexRegistry | 🔄 In Review | Phase 1 |
| [#125](link) | feat: Migration script | 📋 Draft | Phase 2 |

### Code Impacté (Annotations)

<!-- PLACEHOLDER: Ajouter annotations @ADR dans le code source -->
<!-- FORMAT: Permet à l'IA de scanner automatiquement le codebase -->

**Composants Annotés** (à implémenter):

```java
// src/main/java/com/cotechnoe/kb/config/IndexConfig.java
/**
 * Configuration for multi-index architecture.
 * @ADR(number = XXX, title = "Multi-Index Architecture", status = "accepted")
 */
public class IndexConfig {
    // ...
}
```

```java
// src/main/java/com/cotechnoe/kb/search/service/IndexSchemaGenerator.java
/**
 * Generates Azure Search index schema dynamically.
 * @ADR(number = XXX, title = "Multi-Index Architecture", status = "accepted")
 */
public class IndexSchemaGenerator {
    // ...
}
```

**Commande Scan IA** (future automation):
```bash
# Détecte orphelins si ADR supprimé
grep -r "@ADR(number = XXX" src/main/java
```

---

## 📚 Références & Documentation

<!-- PLACEHOLDER: Ajouter liens vers documentation externe -->

### Documentation Microsoft/Azure
- [Azure Cognitive Search REST API](https://learn.microsoft.com/en-us/rest/api/searchservice/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)

### Discussions & Décisions
- [Architecture Decision Meeting 2024-12-15](link-to-meeting-notes)
- [Slack Thread: Multi-Index Discussion](link-to-slack)
- [RFC: Poly-Index Proposal](link-to-rfc)

### Code Samples & POCs
- [GitHub: Poly-Index POC](link-to-repo)
- [Azure SDK Examples](link-to-examples)

### Standards & Guidelines
- [Company ADR Process](link)
- [Java Coding Standards](link)
- [Azure Naming Conventions](link)

---

## 📝 Notes & Historique

<!-- PLACEHOLDER: Historique des modifications de cet ADR -->
<!-- FORMAT: Changelog chronologique -->

### Changelog

| Date | Auteur | Changement | Raison |
|------|--------|------------|--------|
| 2024-12-17 | @architect | Création initiale ADR-XXX | Issue #42 |
| 2025-01-15 | @devops | Ajout métriques succès réelles | Post-implémentation Phase 1 |
| 2025-03-20 | @architect | Update statut "superseded" | Remplacé par ADR-YYY |

### Notes Additionnelles

- **Contexte Organisationnel**: [Informations non-techniques mais importantes]
- **Leçons Apprises**: [Insights post-implémentation]
- **Considérations Futures**: [Évolutions potentielles]

---

## 🤖 Métadonnées IA (Machine-Only)

<!-- SECTION RÉSERVÉE POUR TRAITEMENT AUTOMATIQUE -->
<!-- NE PAS MODIFIER MANUELLEMENT -->

```json
{
  "adr_id": "XXX",
  "parsing_version": "2.0",
  "generated_at": "YYYY-MM-DDTHH:mm:ssZ",
  "validation_status": "valid",
  "complexity_score": 7.5,
  "dependency_graph": {
    "depends_on": ["ADR-005", "ADR-012"],
    "blocks": ["ADR-YYY"],
    "related": ["ADR-008", "ADR-015"]
  },
  "impact_analysis": {
    "files_modified": 19,
    "tests_added": 45,
    "lines_of_code": 2500
  },
  "review_triggers": [
    {"condition": "volume > 100TB", "last_check": "2024-12-17", "status": "safe"},
    {"condition": "latency > 5s", "last_check": "2024-12-17", "status": "safe"},
    {"condition": "cost > $5000", "last_check": "2024-12-17", "status": "safe"}
  ]
}
```

---

## 📋 Instructions d'Utilisation

### Pour Humains

1. **Copier ce template**: `cp adr-template-ai-optimized.md XXX-CATÉGORIE-titre-decision.md`
2. **Remplacer XXX**: Par le prochain numéro séquentiel (vérifier derniers ADRs)
3. **Choisir CATÉGORIE**: `META`, `ARCH`, `INFRA`, `SEC`, `DATA`, `API`, `DEVOPS`, `BIZ` (optionnel si multi-domaines)
4. **Remplir frontmatter YAML**: Métadonnées + classification 7 dimensions
5. **Compléter placeholders**: Chercher `<!-- PLACEHOLDER:` et remplacer
6. **Remplir matrice décision**: Évaluer objectivement chaque critère sur 10
7. **Valider avec équipe**: Review par stakeholders listés
8. **Committer**: `git commit -m "docs(adr): ADR-XXX [CATÉGORIE] Titre"`
9. **Ajouter à l'index**: Mettre à jour `docs/adr/README.md`

**Exemples noms fichiers** :
```bash
043-ARCH-multi-tenant-architecture.md     # Architecture
044-INFRA-kubernetes-deployment.md        # Infrastructure
045-api-versioning-strategy.md            # Multi-domaines (API+ARCH)
```

### Pour Agents IA

**Commandes de Parsing**:
```bash
# Extraire métadonnées YAML
yq eval '.' ADR-XXX-titre.md | head -15

# Valider structure
grep -E "^## " ADR-XXX-titre.md

# Extraire score décision
grep "Score Total" ADR-XXX-titre.md

# Détecter orphelins code
grep -r "@ADR(number = XXX" src/
```

**Règles de Validation IA**:
- [ ] Frontmatter YAML présent et valide
- [ ] Matrice décision avec scores numériques
- [ ] Critères succès avec métriques SMART
- [ ] Dépendances ADRs/Issues explicites
- [ ] Plan implémentation avec phases
- [ ] Aucun placeholder `[...]` restant

---

## ✅ Checklist Complétude

**Avant de considérer cet ADR comme "Accepté"**, vérifier:

### Minimum Requis (Obligatoire)
- [ ] Frontmatter YAML rempli
- [ ] Section Contexte complète (≥ 200 mots)
- [ ] Section Décision complète (≥ 150 mots)
- [ ] Matrice décision avec ≥ 5 critères
- [ ] Conséquences positives ET négatives listées
- [ ] ≥ 2 alternatives considérées
- [ ] Plan implémentation avec phases
- [ ] Critères de succès définis

### Recommandé (Haute Valeur)
- [ ] Métriques quantifiées dans conséquences
- [ ] Stratégies mitigation pour risques élevés
- [ ] Dépendances ADRs/Issues explicites
- [ ] Références documentation externe
- [ ] Annotations `@ADR` dans code (si implémenté)

### Optionnel (Nice-to-Have)
- [ ] Diagrammes Mermaid
- [ ] Screenshots/wireframes
- [ ] Exemples code
- [ ] Benchmark data

---

**Version Template**: 2.0 (AI-Optimized)  
**Dernière Mise à Jour**: 2024-12-17  
**Auteur Template**: @architecture-team  
**Compatibilité**: Agents IA (ChatGPT, Claude, Copilot) + Humains
