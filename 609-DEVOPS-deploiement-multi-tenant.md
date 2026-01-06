---
adr: 609
title: "Déploiement Multi-Tenant pour Teams Agents"
status: "accepted"
date: "2026-01-06"
authors: ["Michel Héon"]
classification:
  lifecycle: "active"
  domain: "deployment"
  impact: "high"
  quality: ["reliability", "scalability", "maintainability"]
  reversibility: "low"
  scope: "project"
  tech_areas: ["teams", "m365", "azure", "deployment", "multi-tenant"]
replaces: []
superseded_by: []
related_adrs: [601, 602, 604, 607]
version: "v1.0.7"
note: "Procédure de déploiement multi-tenant basée sur Teams Toolkit V5 et bonnes pratiques Microsoft"
---

# ADR 609: Déploiement Multi-Tenant pour Teams Agents

## 📋 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date décision** | 2026-01-06 |
| **Impact** | 🔴 Élevé (processus production) |
| **Domaine** | Déploiement Multi-Tenant |
| **Réversibilité** | 🟢 Faible (standard établi) |
| **Portée** | Projet chatbottez-biodecode |
| **Auteurs** | Michel Héon |
| **Version** | v1.0.7+ |

## 🎯 Contexte

### Problème Initial

Le projet BioDecode nécessite le déploiement sur **plusieurs tenants Microsoft 365**:
- **Développement**: `dev-01@cotechnoe.net` (tenant interne)
- **Production**: `heon@cotechnoe.com` (tenant client cotechnoe)
- **Futurs tenants**: Possibilité de déployer pour d'autres organisations

Le processus initial utilisait un seul environnement `dev` partagé, causant:
1. **Conflits d'App ID** lors du changement de tenant
2. **Confusion** entre ressources Azure (partagées) et apps Teams (spécifiques au tenant)
3. **Absence de procédure documentée** pour provisioning multi-tenant

### Référence Microsoft

Selon [aka.ms/teamsfx-switch-tenant](https://github.com/OfficeDev/TeamsFx/wiki/How-to-Switch-Microsoft-365-Tenant):
> "M365TenantIdNotMatchError may occur when Microsoft 365 tenant you are currently using is different from what recorded in .env file"

La solution recommandée:
- Créer des **environnements séparés** par tenant
- Vider les variables `TEAMS_APP_ID`, `TEAMS_APP_TENANT_ID` pour permettre la création
- Utiliser Teams Toolkit UI pour provision/deploy/publish

### Cas d'Usage Réel

Issue #13: **Déploiement production cotechnoe.com - v1.0.6**
- Développement terminé sur tenant `dev-01@cotechnoe.net`
- Besoin de déployer en **production** sur tenant `heon@cotechnoe.com`
- **Ressources Azure réutilisées** (Bot Service, OpenAI, Search - même subscription)
- **App Teams nouvelle** (TEAMS_APP_ID unique par tenant)

## ⚖️ Décision

### Principe Architectural

**Un environnement = Un tenant M365 + Une configuration Azure**

```
env/
├── .env.dev              → Tenant dev-01@cotechnoe.net (provisioned)
├── .env.local            → Développement local (non-provisioned)
├── .env.{tenant}-prod    → Tenant client production
└── .env.{tenant}-prod.user → Secrets tenant (gitignored)
```

### 1. Nomenclature Environnements

#### Pattern Obligatoire
```
{tenant}-{stage}
```

**Exemples valides:**
- `cotechnoe-prod` ✅ (production cotechnoe.com)
- `acme-prod` ✅ (production acme.com)
- `contoso-staging` ✅ (staging contoso.com)

**Exemples invalides:**
- `cotechnoe.prod` ❌ (Teams Toolkit ne supporte pas les points)
- `prod` ❌ (manque identification tenant)
- `production` ❌ (pas de lien avec tenant)

### 2. Structure Fichiers par Environnement

#### Configuration Publique: `.env.{tenant}-prod`
```bash
# Built-in environment variables
TEAMSFX_ENV={tenant}-prod
APP_NAME_SUFFIX=
FULL_VERSION=1.0.7  # Pas de suffixe pour prod (*-prod pattern)

# Azure Resources (partagées entre tenants)
AZURE_SUBSCRIPTION_ID=...
AZURE_RESOURCE_GROUP_NAME=rg-chatbottez-biodecode-prod-01
RESOURCE_SUFFIX=c448d9
BOT_ID=dd0e0f14-dd7e-422e-ac60-7010c558c4d1  # Réutilisé
BOT_AZURE_APP_SERVICE_RESOURCE_ID=...
BOT_DOMAIN=botc448d9.azurewebsites.net

# Teams App (spécifique au tenant) - VIDE avant provision
TEAMS_APP_ID=
TEAMS_APP_TENANT_ID=
BOT_TENANT_ID=...
M365_TITLE_ID=
M365_APP_ID=
TEAMS_APP_PUBLISHED_APP_ID=
```

**Commitable dans Git** ✅

#### Secrets: `.env.{tenant}-prod.user`
```bash
# Bot Configuration
SECRET_BOT_PASSWORD=...

# Azure OpenAI (partagé)
SECRET_AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=https://openai-cotechnoe.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4.1

# Azure Cognitive Search (partagé)
SECRET_AZURE_SEARCH_ADMIN_KEY=...
AZURE_SEARCH_ENDPOINT=https://search-cotechnoe-ai.search.windows.net
AZURE_SEARCH_INDEX_NAME=biotot-kb-01
AZURE_SEARCH_STRICTNESS=1
AZURE_SEARCH_RETRIEVED_DOCUMENTS=20
```

**Dans .gitignore** ❌ (ne JAMAIS commiter)

#### Configuration Teams Toolkit: `m365agents.{tenant}-prod.yml`
```yaml
# yaml-language-server: $schema=https://aka.ms/m365-agents-toolkits/v1.11/yaml.schema.json
version: v1.11

environmentFolderPath: ./env

provision:
  - uses: teamsApp/create
    with:
      name: chatbottez-biodecod${{APP_NAME_SUFFIX}}
    writeToEnvironmentFile:
      teamsAppId: TEAMS_APP_ID
  
  - uses: arm/deploy
    with:
      subscriptionId: ${{AZURE_SUBSCRIPTION_ID}}
      resourceGroupName: ${{AZURE_RESOURCE_GROUP_NAME}}
      templates:
        - path: ./infra/azure.bicep
          parameters: ./infra/azure.parameters.json
          deploymentName: Create-resources-for-bot
  
  # ... autres actions (validate, zip, update, extendToM365)

deploy:
  - uses: azureAppService/zipDeploy
    with:
      artifactFolder: .
      ignoreFile: .webappignore
      resourceId: ${{BOT_AZURE_APP_SERVICE_RESOURCE_ID}}

publish:
  - uses: teamsApp/publishAppPackage
    with:
      appPackagePath: ./appPackage/build/appPackage.${{TEAMSFX_ENV}}.zip
    writeToEnvironmentFile:
      publishedAppId: TEAMS_APP_PUBLISHED_APP_ID
```

**Requis pour apparaître dans Teams Toolkit dropdown** ✅

### 3. Processus de Déploiement

#### Étape 1: Préparation Environnement

```bash
# 1. Créer branche dédiée (optionnel mais recommandé)
git checkout -b prod/{tenant}-deployment

# 2. Créer fichiers configuration
cp env/.env.dev env/.env.{tenant}-prod
cp env/.env.dev.user env/.env.{tenant}-prod.user

# 3. Éditer .env.{tenant}-prod
# - TEAMSFX_ENV={tenant}-prod
# - Vider TEAMS_APP_ID, TEAMS_APP_TENANT_ID, M365_TITLE_ID, M365_APP_ID
# - Garder BOT_ID, ressources Azure (réutilisation)

# 4. Éditer .env.{tenant}-prod.user avec secrets appropriés
# (copier depuis .env.dev.user si même Azure subscription)

# 5. Créer m365agents.{tenant}-prod.yml
cp m365agents.yml m365agents.{tenant}-prod.yml

# 6. Commit et push
git add env/.env.{tenant}-prod m365agents.{tenant}-prod.yml
git commit -m "feat: Configuration environnement {tenant}-prod"
git push origin prod/{tenant}-deployment
```

#### Étape 2: Connexion M365 Tenant

1. **Ouvrir VS Code** sur le projet
2. **Command Palette** (Ctrl+Shift+P) → `Teams Toolkit: Accounts`
3. **Vérifier compte M365** connecté:
   - Doit être `user@{tenant}.com`
   - **PAS** le compte dev (ex: `dev-01@...`)
4. Si mauvais compte:
   - Se déconnecter
   - Se reconnecter avec compte production

**⚠️ CRITIQUE**: Le tenant M365 détermine où l'app Teams sera créée!

#### Étape 3: Provision (Création App Teams)

1. **Recharger VS Code**: Ctrl+Shift+P → `Developer: Reload Window`
   - Nécessaire pour que Teams Toolkit détecte le nouvel environnement

2. **Vérifier dropdown ENVIRONMENT**:
   - Doit afficher `{tenant}-prod`
   - Si absent: vérifier existence de `m365agents.{tenant}-prod.yml`

3. **Provision**:
   - Command Palette → `Teams Toolkit: Provision`
   - **Sélectionner** `{tenant}-prod` dans le dropdown
   - Attendre fin du provisioning (2-5 minutes)

**Ce qui est créé:**
- ✅ **Teams App** dans tenant M365 (nouveau TEAMS_APP_ID)
- ✅ **M365 Title** et **M365 App ID** (extensions Microsoft 365)
- ⚠️ **Azure Resources**: Réutilise existantes (ne recrée pas)

**Résultat:**
- `.env.{tenant}-prod` mis à jour avec:
  - `TEAMS_APP_ID=<nouveau-uuid>`
  - `TEAMS_APP_TENANT_ID=<tenant-id>`
  - `M365_TITLE_ID=<m365-title>`
  - `M365_APP_ID=<m365-app-id>`

#### Étape 4: Deploy (Déploiement Code Azure)

1. **Deploy**:
   - Command Palette → `Teams Toolkit: Deploy`
   - Sélectionner `{tenant}-prod`
   - Attendre déploiement (3-10 minutes)

**Ce qui est déployé:**
- ✅ Package npm installé
- ✅ Build exécuté (`npm run build --if-present`)
- ✅ Code zippé et uploadé vers Azure App Service
- ✅ App Service redémarré automatiquement

**Connexion Azure:**
- Utilise **Azure CLI** (pas Teams Toolkit)
- Doit être connecté à la **même subscription Azure**
- `az account show` pour vérifier

**⚠️ CRITIQUE - Configuration Application Settings:**

Le deploy envoie **uniquement le code**, pas les secrets! Il faut configurer manuellement les **Application Settings** dans Azure App Service:

```bash
# Configurer toutes les variables d'environnement depuis .env.{tenant}-prod.user
az webapp config appsettings set \
  --name botc448d9 \
  --resource-group rg-chatbottez-biodecode-01 \
  --settings \
    SECRET_BOT_PASSWORD="<valeur-depuis-.user>" \
    SECRET_AZURE_OPENAI_API_KEY="<valeur>" \
    AZURE_OPENAI_API_KEY="<valeur>" \
    AZURE_OPENAI_ENDPOINT="https://openai-cotechnoe.openai.azure.com/" \
    AZURE_OPENAI_DEPLOYMENT_NAME="gpt-4.1" \
    AZURE_OPENAI_DEPLOYMENT_CHAT_NAME="gpt-4.1" \
    AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME="text-embedding-ada-002" \
    AZURE_OPENAI_EMBEDDING_DEPLOYMENT="text-embedding-ada-002" \
    AZURE_OPENAI_API_VERSION="2024-12-01-preview" \
    SECRET_AZURE_SEARCH_ADMIN_KEY="<valeur>" \
    SECRET_AZURE_SEARCH_API_KEY="<valeur>" \
    AZURE_SEARCH_ENDPOINT="https://search-cotechnoe-ai.search.windows.net" \
    AZURE_SEARCH_INDEX_NAME="biotot-kb-01" \
    AZURE_SEARCH_STRICTNESS="1" \
    AZURE_SEARCH_RETRIEVED_DOCUMENTS="20" \
    AZURE_SEARCH_LIMIT_TO_DATA_CONTENT="true" \
    AZURE_SEARCH_LANGUAGE="fr" \
    DEBUG="true"
```

**Variables requises minimales:**
- `SECRET_BOT_PASSWORD`: Password du Bot Framework
- `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`: Azure OpenAI
- `AZURE_OPENAI_DEPLOYMENT_NAME`: Modèle GPT (ex: gpt-4.1)
- `AZURE_OPENAI_EMBEDDING_DEPLOYMENT`: Modèle embeddings (ex: text-embedding-ada-002)
- `AZURE_SEARCH_ENDPOINT`, `SECRET_AZURE_SEARCH_ADMIN_KEY`: Azure AI Search
- `AZURE_SEARCH_INDEX_NAME`: Nom de l'index (ex: biotot-kb-01)

**Vérification:**
```bash
# Vérifier que l'app démarre correctement
az webapp log tail --name botc448d9 --resource-group rg-chatbottez-biodecode-01

# Doit afficher "Application started" sans erreurs
```

**Symptôme si oublié:**
- Bot répond avec erreur générique "Un problème est survenu"
- Logs montrent: `Error: ❌ Variable d'environnement requise manquante: AZURE_OPENAI_EMBEDDING_DEPLOYMENT`

#### Étape 5: Publish (Publication Teams Store)

1. **Publish**:
   - Command Palette → `Teams Toolkit: Publish`
   - Sélectionner `{tenant}-prod`
   - Attendre publication (1-2 minutes)

**Ce qui est publié:**
- ✅ App package validé
- ✅ Soumis au **Teams Admin Center** du tenant
- ✅ `TEAMS_APP_PUBLISHED_APP_ID` généré dans `.env.{tenant}-prod`

**Visibilité:**
- App visible dans **Teams Store** (tenant spécifique)
- Admin peut **approuver/bloquer** dans Admin Center
- Utilisateurs peuvent installer si approuvé

#### Étape 6: Test et Validation

1. **Ouvrir Microsoft Teams** avec compte `@{tenant}.com`
2. **Rechercher app** "BioDecode" dans Store
3. **Installer** l'app
4. **Tester fonctionnalités**:
   - Envoi question (ex: "Qu'est-ce que le psoas?")
   - Vérifier **streaming** des réponses
   - Vérifier **pertinence RAG** (Azure Search)
   - Vérifier **aucune erreur générique**

5. **Tests de régression**:
   - Commandes bot
   - Authentification (si SSO)
   - Accès ressources Azure (OpenAI, Search)

#### Étape 7: Finalisation Git

```bash
# 1. Commit IDs générés par provision
git add env/.env.{tenant}-prod
git commit -m "chore: IDs générés par provision {tenant}-prod

- TEAMS_APP_ID: <uuid>
- M365_TITLE_ID et M365_APP_ID générés
- TEAMS_APP_PUBLISHED_APP_ID: <uuid>"

# 2. Bump version (si applicable)
make version-patch DESC="deploy-{tenant}-prod"
# Crée commit + tag v1.0.X-deploy-{tenant}-prod

# 3. Push changements
git push origin prod/{tenant}-deployment

# 4. Si tests OK: merge vers main
git checkout main
git merge prod/{tenant}-deployment
git push origin main

# 5. Optionnel: tag release
git tag -a v1.0.X-{tenant}-release -m "Release production {tenant}.com"
git push origin v1.0.X-{tenant}-release
```

### 4. Commandes Makefile Multi-Tenant

Le Makefile supporte le déploiement générique via paramètre `ENV`:

```bash
# Lister environnements disponibles
make list-envs

# Afficher instructions provision
make provision ENV={tenant}

# Afficher instructions deploy
make deploy ENV={tenant}

# Afficher instructions publish
make publish ENV={tenant}

# Workflow complet (provision + deploy + publish)
make workflow ENV={tenant}
```

**Note**: Ces commandes affichent les **instructions manuelles** car Teams Toolkit CLI a des limitations avec `m365agents.yml` (ne supporte que `teamsapp.yml`).

## 🎯 Conséquences

### Positives ✅

1. **Isolation Complète par Tenant**
   - Aucun risque de conflit d'App ID
   - Environnements indépendants et parallèles
   - Tests production sans impact sur dev

2. **Réutilisation Ressources Azure**
   - Économie: 1 Bot Service pour tous les tenants
   - Centralisation: Azure OpenAI et Search partagés
   - Flexibilité: Changement config sans redéploiement infra

3. **Processus Reproductible**
   - Documentation claire (ADR 609)
   - Nomenclature cohérente (*-prod pattern)
   - Automatisation partielle (Makefile)

4. **Traçabilité Git**
   - Branche dédiée par déploiement (`prod/{tenant}-deployment`)
   - Tags de release spécifiques (`v1.0.X-{tenant}-release`)
   - Historique clair des changements

5. **Scalabilité**
   - Ajout nouveau tenant = créer 3 fichiers
   - Aucune modification code métier
   - Support tenants illimités

### Négatives ❌

1. **Processus Manuel**
   - Teams Toolkit UI requis (CLI incompatible m365agents.yml)
   - Pas d'automation complète CI/CD possible
   - Dépendance interface graphique VS Code

2. **Duplication Configuration**
   - Fichiers `.env.{tenant}-prod` par tenant
   - Risque désynchronisation secrets
   - Maintenance accrue (updates manuels)

3. **Complexité Cognitive**
   - Comprendre distinction M365 tenant vs Azure subscription
   - Gérer multiples environnements simultanés
   - Documenter chaque tenant déployé

4. **Dépendances Externes**
   - Teams Toolkit extension requis
   - Compte M365 admin pour chaque tenant
   - Permissions Azure appropriées

### Risques ⚠️

1. **Erreur Tenant**
   - Se connecter au mauvais tenant M365
   - → App créée dans mauvais tenant (irréversible sans supprimer)
   - **Mitigation**: Double vérification dans Teams Toolkit: Accounts

2. **Secrets Exposés**
   - Oubli `.gitignore` sur fichiers `.user`
   - → Fuites credentials Azure/OpenAI
   - **Mitigation**: Validation pre-commit hooks

3. **Confusion Ressources**
   - Modifier BOT_ID par erreur
   - → Création nouveau bot inutile
   - **Mitigation**: Documentation claire "ressources partagées"

4. **Version Mismatch**
   - Déployer code différent entre tenants
   - → Comportements incohérents
   - **Mitigation**: Tag Git + FULL_VERSION synchronisée

## 📚 Références

### Documentation Microsoft

- **Switch Tenant Guide**: https://aka.ms/teamsfx-switch-tenant
- **Teams Toolkit V5**: https://aka.ms/teamsfx-v5.0-guide
- **M365 Agents Actions**: https://aka.ms/teamsfx-actions
- **Multi-Tenancy AAD**: https://github.com/OfficeDev/TeamsFx/wiki/Multi-tenancy-Support-for-Microsoft-Entra-app

### Issues GitHub

- **#12546**: teamsApp/create avec TEAMS_APP_ID existant
- **#12081**: AppStudioPlugin.TeamsAppCreateConflict error
- **#11078**: Provision avec existing app ID
- **#12349**: Import projet existant - conflit App ID

### ADRs Liés

- **ADR 601**: Nomenclature versions et tags (descripteur obligatoire)
- **ADR 602**: Git workflow et stratégie versioning
- **ADR 604**: Makefile orchestration-first (commandes génériques)
- **ADR 607**: Système versioning centralisé (FULL_VERSION)

### Issue Projet

- **#13**: Déploiement production cotechnoe.com - v1.0.6

## 🔧 Exemples Pratiques

### Exemple 1: Premier Déploiement Production

**Contexte**: Dev terminé, déployer sur cotechnoe.com

```bash
# 1. Créer environnement
git checkout -b prod/cotechnoe-deployment
cp env/.env.dev env/.env.cotechnoe-prod
cp env/.env.dev.user env/.env.cotechnoe-prod.user
cp m365agents.yml m365agents.cotechnoe-prod.yml

# 2. Éditer .env.cotechnoe-prod
# TEAMSFX_ENV=cotechnoe-prod
# TEAMS_APP_ID=  (vide)
# TEAMS_APP_TENANT_ID=  (vide)
# ... garder BOT_ID, ressources Azure

# 3. Commit
git add env/.env.cotechnoe-prod m365agents.cotechnoe-prod.yml
git commit -m "feat: Configuration environnement cotechnoe-prod"
git push origin prod/cotechnoe-deployment

# 4. VS Code
# - Reload Window
# - Vérifier compte M365: heon@cotechnoe.com
# - Provision → cotechnoe-prod
# - Deploy → cotechnoe-prod
# - Publish → cotechnoe-prod

# 5. Test dans Teams
# - Installer BioDecode
# - Tester questions RAG

# 6. Finaliser
git add env/.env.cotechnoe-prod
git commit -m "chore: IDs générés provision cotechnoe-prod"
make version-patch DESC="deploy-cotechnoe"
git push origin prod/cotechnoe-deployment
git checkout main && git merge prod/cotechnoe-deployment
```

### Exemple 2: Déployer sur Nouveau Client

**Contexte**: Client "Acme Corp" avec tenant acme.com

```bash
# 1. Créer configuration
cp env/.env.cotechnoe-prod env/.env.acme-prod
cp env/.env.cotechnoe-prod.user env/.env.acme-prod.user
cp m365agents.cotechnoe-prod.yml m365agents.acme-prod.yml

# 2. Éditer secrets .env.acme-prod.user
# - Garder même Azure OpenAI/Search (si autorisé)
# - OU pointer vers ressources Acme

# 3. Vider IDs Teams
sed -i 's/^TEAMS_APP_ID=.*/TEAMS_APP_ID=/' env/.env.acme-prod
sed -i 's/^TEAMS_APP_TENANT_ID=.*/TEAMS_APP_TENANT_ID=/' env/.env.acme-prod
sed -i 's/^M365_TITLE_ID=.*/M365_TITLE_ID=/' env/.env.acme-prod
sed -i 's/^M365_APP_ID=.*/M365_APP_ID=/' env/.env.acme-prod

# 4. Suivre processus provision standard
```

### Exemple 3: Rollback Production

**Contexte**: Bug détecté après déploiement cotechnoe-prod

```bash
# 1. Identifier version stable précédente
git tag --list "v*-cotechnoe*"
# v1.0.6-cotechnoe-deployment
# v1.0.7-deploy-cotechnoe  (buggée)

# 2. Checkout version stable
git checkout v1.0.6-cotechnoe-deployment

# 3. Redeploy depuis VS Code
# Deploy → cotechnoe-prod

# 4. Vérifier dans Teams
# 5. Si OK: créer hotfix tag
git tag -a v1.0.6-cotechnoe-hotfix-1 -m "Rollback to stable"
```

## ✅ Checklist Déploiement

Avant chaque déploiement production:

- [ ] **Environnement**:
  - [ ] Fichiers `.env.{tenant}-prod` créés
  - [ ] Fichiers `.env.{tenant}-prod.user` avec secrets corrects
  - [ ] Fichier `m365agents.{tenant}-prod.yml` créé
  - [ ] `TEAMS_APP_ID` vide dans `.env.{tenant}-prod`

- [ ] **Git**:
  - [ ] Branche `prod/{tenant}-deployment` créée
  - [ ] Changements commitées
  - [ ] Branche pushée sur GitHub

- [ ] **Connexion M365**:
  - [ ] Compte M365 vérifié (Teams Toolkit: Accounts)
  - [ ] Compte = `user@{tenant}.com` (PAS dev)
  - [ ] VS Code rechargé (Reload Window)
  - [ ] Environnement visible dans dropdown

- [ ] **Azure**:
  - [ ] Azure CLI connecté
  - [ ] Subscription correcte (`az account show`)
  - [ ] Permissions suffisantes (Contributor)

- [ ] **Provision**:
  - [ ] Provision exécuté sans erreur
  - [ ] `TEAMS_APP_ID` généré
  - [ ] IDs committés dans Git

- [ ] **Deploy**:
  - [ ] Deploy exécuté sans erreur
  - [ ] **Application Settings configurés dans Azure**
  - [ ] App Service démarré
  - [ ] Logs OK (`az webapp log tail`)
  - [ ] Aucune erreur "Variable d'environnement manquante"

- [ ] **Publish**:
  - [ ] Publish exécuté sans erreur
  - [ ] App visible dans Teams Store

- [ ] **Tests**:
  - [ ] App installée dans Teams
  - [ ] Questions RAG testées
  - [ ] Streaming fonctionnel
  - [ ] Aucune erreur générique

- [ ] **Finalisation**:
  - [ ] Version bumpée si applicable
  - [ ] Tag Git créé
  - [ ] Branche mergée dans main
  - [ ] Documentation mise à jour

## 🔄 Évolutions Futures

### Court Terme

1. **Script Bash Helper**
   ```bash
   ./scripts/create-tenant-env.sh acme
   # → Crée automatiquement les 3 fichiers
   ```

2. **Pre-commit Hooks**
   - Vérifier `.user` dans `.gitignore`
   - Valider format TEAMS_APP_ID (UUID)
   - Checker TEAMSFX_ENV cohérent avec nom fichier

3. **Health Check Post-Deploy**
   ```bash
   ./scripts/health-check.sh cotechnoe-prod
   # → Teste endpoint bot, vérifie OpenAI/Search
   ```

### Moyen Terme

4. **Azure DevOps Pipeline**
   - Automatiser deploy (si Microsoft supporte m365agents.yml)
   - Variables par environnement
   - Approbations manuelles production

5. **Monitoring par Tenant**
   - Application Insights tags par TEAMS_APP_ID
   - Dashboards séparés par tenant
   - Alertes spécifiques

6. **Documentation Auto-Générée**
   ```bash
   make docs-tenants
   # → Liste tous les tenants déployés avec statuts
   ```

### Long Terme

7. **Infrastructure as Code (IaC)**
   - Terraform/Bicep pour ressources Azure par tenant
   - Isolation complète si requis (RGPD, compliance)

8. **Self-Service Portal**
   - Interface web pour nouveaux tenants
   - Génération automatique configurations
   - Provisioning orchestré

## 📝 Notes Historiques

### 2026-01-06 - v1.0.7

- **Création ADR 609** suite au déploiement cotechnoe-prod
- Premier déploiement multi-tenant réussi
- Documentation issue #13 comme cas d'usage
- Pattern `*-prod` établi pour nomenclature

### Leçons Apprises

1. **Points `.` vs Tirets `-`**: Teams Toolkit requiert tirets dans noms env
2. **m365agents.yml Requis**: Sans ce fichier, env n'apparaît pas dans dropdown
3. **TEAMS_APP_ID Vide**: DOIT être vide sinon conflit 409
4. **Reload Window Critique**: VS Code ne détecte pas nouveaux env sans reload
5. **CLI Limitations**: Teams CLI incompatible m365agents.yml, utiliser UI
6. **⚠️ Application Settings Azure**: Le deploy ne configure PAS les variables d'environnement - doit être fait manuellement via `az webapp config appsettings set`

---

**Dernière révision**: 2026-01-06 (création initiale)  
**Prochaine révision**: 2026-04-06 (3 mois) ou après 3ème tenant déployé
