# Architecture Decision Records (ADR)

Ce répertoire contient les **Architecture Decision Records** du projet **chatbottez-biodecode** (agent Teams BioDecode).

## 📖 Qu'est-ce qu'un ADR?

Un ADR (Architecture Decision Record) documente une décision architecturale significative prise pour le projet, incluant:
- Le **contexte** et la problématique
- La **décision** prise
- Les **alternatives** considérées
- Les **conséquences** (positives et négatives)
- Les **critères** de validation

## 📁 Structure

### Convention de Nommage

Format: `XXX-CATÉGORIE-titre-kebab-case.md`

- `XXX`: Numéro séquentiel sur 3 chiffres
- `CATÉGORIE`: Préfixe optionnel du domaine (META, ARCH, INFRA, SEC, DATA, API, DEVOPS, BIZ)
- `titre-kebab-case`: Titre descriptif en minuscules avec tirets

### Numérotation par Blocs de 100

| Plage | Catégorie | Description |
|-------|-----------|-------------|
| 000-099 | META | Processus, gouvernance, méta-ADR |
| 100-199 | ARCH | Architecture applicative, patterns, design |
| 200-299 | INFRA | Cloud, Azure, infrastructure, IaC |
| 300-399 | SEC | Sécurité, IAM, encryption, compliance |
| 400-499 | DATA | Bases de données, modèles de données |
| 500-599 | API | APIs, intégrations, webhooks |
| 600-699 | DEVOPS | CI/CD, Git workflow, scripts, automatisation |
| 700-799 | BIZ | Processus métier, règles business |

## 📝 ADR Existants

### Meta (000-099)

| # | Titre | Statut | Date | Description |
|---|-------|--------|------|-------------|
| [000](000-META-processus-creation-adr.md) | Processus de Création et Gestion des ADR | ✅ Accepté | 2025-11-21 | Définit le processus formalisé de création et gestion des ADR |
| [001](001-META-structure-documentation.md) | Structure de Documentation par Domaine Technique | ✅ Accepté | 2026-01-02 | Organisation de docs/ par domaine technique (Structure 4) |

### Architecture (100-199)

| # | Titre | Statut | Date | Description |
|---|-------|--------|------|-------------|
| *Aucun ADR dans cette plage actuellement* | | | | |

### DevOps (600-699)

| # | Titre | Statut | Date | Description |
|---|-------|--------|------|-------------|
| [600](600-DEVOPS-strategie-packaging-certification-teams.md) | Stratégie Packaging et Certification Teams | ✅ Accepté | 2025-12-XX | Stratégie de packaging pour certification Teams Store |
| [601](601-DEVOPS-nomenclature-versions-tags.md) | Nomenclature des Versions et Tags Git | ✅ Accepté | 2025-12-08 | Convention de versioning sémantique avec descripteurs (voir 607) |
| [602](602-DEVOPS-git-workflow-et-strategie-versioning.md) | Git Workflow et Stratégie de Versioning | ✅ Accepté | 2025-11-17 | Git Flow avec préfixes utilisateur pour les branches (voir 601, 607) |
| [603](603-DEVOPS-nomenclature-scripts-bash.md) | Nomenclature des Scripts Bash | ✅ Accepté | 2025-11-26 | Format {objet}-{action}.sh pour les scripts |
| [604](604-DEVOPS-makefile-orchestration-first.md) | Orchestration Déploiement Teams Agent | ✅ Accepté | 2025-12-18 | **Makefile comme orchestrateur principal** pour tous les workflows |
| [605](605-DEVOPS-vscode-m365-toolkit-wsl.md) | Configuration VS Code avec M365 Agent Toolkit sous Windows 11 et WSL | ✅ Accepté | 2026-01-02 | Architecture hybride Windows/WSL pour développement agents M365 avec debug F5 |
| [607](607-DEVOPS-systeme-versioning-centralise.md) | Système de Versioning Centralisé | ✅ Accepté | 2026-01-03 | **Source unique de vérité** (env/.version) avec `make version-sync-files` (voir 601, 602, 604) |
| [608](608-DEVOPS-calibration-icones-teams.md) | Calibration des Icônes Teams (color.png et outline.png) | ✅ Accepté | 2026-01-05 | **Pipeline ImageMagick** pour icônes conformes Microsoft Teams (fuzz 10%, threshold 70%) |
| [609](609-DEVOPS-deploiement-multi-tenant.md) | Déploiement Multi-Tenant | ✅ Accepté | 2026-01-06 | Stratégie déploiement multi-tenant avec environnements isolés |
| [610](610-DEVOPS-gestion-resource-groups-multi-tenant.md) | Gestion Resource Groups Multi-Tenant | ✅ Accepté | 2026-01-06 | Gestion des resource groups Azure pour déploiements multi-tenant |

### Tests & QA (700-799)

| # | Titre | Statut | Date | Description |
|---|-------|--------|------|-------------|
| [706](706-TEST-processus-test-rag.md) | Processus de Test RAG | ✅ Accepté | 2026-01-02 | Définit les processus de test pour le système RAG |
| [707](707-TEST-post-deploiement.md) | Test Post-Déploiement Automatisé | ✅ Accepté | 2026-01-06 | Test automatique après déploiement (21 tests - 100% succès) |

## 🚀 Comment Créer un Nouvel ADR

### 1. Vérifier le Besoin

Un ADR est requis pour:
- ✅ Décisions architecturales significatives
- ✅ Choix avec conséquences à long terme
- ✅ Alternatives multiples nécessitant justification
- ✅ Décisions affectant plusieurs composants

### 2. Choisir le Numéro et la Catégorie

```bash
# Exemple: créer un ADR pour le choix d'un framework de tests
# Catégorie DEVOPS (600-699), prochain numéro disponible: 609
cp adr-template-ai-optimized.md 609-DEVOPS-framework-tests-unitaires.md
```

### 3. Compléter le Template

Éditer le fichier en suivant la structure du [template](adr-template-ai-optimized.md):
- Frontmatter YAML complet (metadata machine-readable)
- Sections obligatoires (contexte, décision, conséquences, alternatives)
- Classification taxonomique (voir [TAXONOMY.md](TAXONOMY.md))

### 4. Soumettre pour Revue

```bash
# Créer une branche feature (convention ADR 602)
git checkout -b michel-heon/adr-609-tests-framework

# Commiter l'ADR
git add docs/adr/609-DEVOPS-framework-tests-unitaires.md
git commit -m "docs(adr): ADR 609 - Framework de tests unitaires"

# Pousser et créer une PR
git push origin michel-heon/adr-609-tests-framework
```

### 5. Synchroniser la Version (si applicable)

Si l'ADR modifie des fichiers de configuration nécessitant un bump de version:

```bash
# Utiliser le Makefile comme orchestrateur (ADR 604, 607)
make version-status              # Vérifier version actuelle
make version-patch DESC=adr-609  # Bump version PATCH avec descripteur (ADR 601)
make version-sync-files          # Synchroniser env/.version → package.json + manifest.json
```

## 📚 Ressources

- **[ADR 000](000-META-processus-creation-adr.md)**: Processus complet de création et gestion des ADR
- **[Template](adr-template-ai-optimized.md)**: Template optimisé pour l'IA avec structure complète
- **[Taxonomie](TAXONOMY.md)**: Classification et métadonnées standardisées

## 🔄 États du Cycle de Vie

| Emoji | État | Description |
|-------|------|-------------|
| 🔄 | Brouillon | En cours de rédaction |
| 🔄 | Proposé | Prêt pour revue/validation |
| ✅ | Accepté | Décision approuvée et appliquée |
| ❌ | Rejeté | Proposition refusée (archivée) |
| ⚠️ | Déprécié | Remplacé par un ADR plus récent |
| ➡️ | Supersédé | Remplacé (voir `superseded_by` field) |

## 💡 Bonnes Pratiques

1. **Un ADR = Une décision**: Ne pas combiner plusieurs décisions dans un seul ADR
2. **Contexte d'abord**: Expliquer pourquoi la décision est nécessaire avant de la décrire
3. **Alternatives documentées**: Toujours inclure les options rejetées avec justification
4. **Conséquences honnêtes**: Documenter les trade-offs et limitations
5. **Métriques quantifiées**: Utiliser des critères mesurables quand possible
6. **Liens croisés**: Référencer les ADR, issues, et PRs connexes via `related_adrs` dans frontmatter YAML
7. **Makefile d'abord**: Pour toute automatisation, utiliser le Makefile comme orchestrateur (ADR 604)
8. **Nomenclature cohérente**: Suivre ADR 601 (tags), ADR 602 (branches), ADR 603 (scripts)

## 🔗 ADRs Liés (Versioning & DevOps)

Le système de versioning est documenté dans **3 ADRs complémentaires**:
- **ADR 601**: Format des tags Git (`v{MAJOR}.{MINOR}.{PATCH}-{descripteur}`)
- **ADR 602**: Workflow Git (branches `utilisateur/feature-name`)
- **ADR 607**: Automatisation versioning (`env/.version` + Makefile)
- **ADR 604**: Makefile comme orchestrateur principal

**Commandes essentielles:**
```bash
make version-status       # Voir version et état Git
make version-patch DESC=  # Bump PATCH avec descripteur
make version-sync-files   # Synchroniser version dans JSON
```

## 🤝 Contact

Pour questions sur les ADR: @michel-heon, @architecture-team

---

_Dernière mise à jour: 2026-01-02_
