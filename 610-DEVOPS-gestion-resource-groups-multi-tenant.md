---
adr: 610
title: "Gestion des Resource Groups et RESOURCE_SUFFIX Multi-Tenant"
status: "accepted"
date: "2026-01-06"
authors: ["Michel Héon"]
classification:
  lifecycle: "active"
  domain: "infrastructure"
  impact: "high"
  quality: ["scalability", "maintainability", "cost-optimization"]
  reversibility: "medium"
  scope: "project"
  tech_areas: ["azure", "teams", "multi-tenant", "infrastructure"]
replaces: []
superseded_by: []
related_adrs: [609, 602, 607]
version: "v1.0.8"
note: "Stratégie de gestion des Resource Groups et RESOURCE_SUFFIX pour déploiements multi-tenant Azure"
---

# ADR 610: Gestion des Resource Groups et RESOURCE_SUFFIX Multi-Tenant

## 📋 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date décision** | 2026-01-06 |
| **Impact** | 🔴 Élevé (architecture infrastructure) |
| **Domaine** | Infrastructure Azure Multi-Tenant |
| **Réversibilité** | 🟡 Moyenne (nécessite migration ressources) |
| **Portée** | Projet chatbottez-biodecode |
| **Auteurs** | Michel Héon |
| **Version** | v1.0.8+ |

## 🎯 Contexte

### Problème Initial

Lors du déploiement multi-tenant sur Azure avec Teams Toolkit, plusieurs questions se posent:

1. **Resource Groups**: Partager entre environnements ou séparer par tenant/environnement?
2. **RESOURCE_SUFFIX**: Réutiliser entre environnements ou générer unique par environnement?
3. **Ressources Azure**: Quelles variables vider lors du changement de configuration?

### Cas d'Usage Réel

Issue: Déploiement production cotechnoe.com
- **Initialement**: Réutilisation des ressources dev (`rg-chatbottez-biodecode-01`, `RESOURCE_SUFFIX=c448d9`)
- **Besoin**: Resource Group dédié production (`rg-chatbottez-biodecode-prod-01`)
- **Question**: Comment gérer le changement sans conflit de noms Azure?

### Documentation Microsoft

Selon [Teams Toolkit - Switch Microsoft 365 Tenant](https://github.com/OfficeDev/microsoft-365-agents-toolkit/wiki/How-to-Switch-Microsoft-365-Tenant.md):

> **"When updating AZURE_RESOURCE_GROUP_NAME after provision, you may also require an update to RESOURCE_SUFFIX, because some services require a globally unique name across subscriptions/resource groups."**

Comportement Teams Toolkit lors du changement de configuration:
- **Variables tenant M365** (`TEAMS_APP_ID`, `BOT_TENANT_ID`) → Préservées
- **Variables ressources Azure** (`BOT_ID`, `BOT_AZURE_APP_SERVICE_RESOURCE_ID`) → Peuvent être régénérées
- **Configuration backupée** automatiquement si re-provision avec nouveau tenant/subscription

## ⚖️ Décision

### Principe Architectural

**Trois stratégies possibles selon le besoin:**

```
Option 1: Ressources Partagées (coût minimal)
Option 2: Migration Ressources (transition)
Option 3: Ressources Dédiées (isolation complète) ← RECOMMANDÉ PROD
```

## 📐 Stratégies de Déploiement

### Option 1: Ressources Azure Partagées 💰

**Cas d'usage**: Développement, staging, environnements non-critiques

```bash
# .env.dev
AZURE_RESOURCE_GROUP_NAME=rg-chatbottez-biodecode-01
RESOURCE_SUFFIX=c448d9
BOT_ID=dd0e0f14-dd7e-422e-ac60-7010c558c4d1  # Réutilisé

# .env.cotechnoe-prod
AZURE_RESOURCE_GROUP_NAME=rg-chatbottez-biodecode-01  # ← MÊME RG
RESOURCE_SUFFIX=c448d9                                  # ← MÊME SUFFIX
BOT_ID=dd0e0f14-dd7e-422e-ac60-7010c558c4d1            # ← MÊME BOT
TEAMS_APP_ID=6ec51dbe-a195-45b3-b55e-1832e9b1435f      # ← UNIQUE PAR TENANT
```

**Avantages**:
- ✅ **Coût minimal** (une seule instance App Service B1)
- ✅ **Configuration simplifiée** (pas de duplication)
- ✅ **Partage ressources** OpenAI, Search déjà en place

**Inconvénients**:
- ❌ **Pas d'isolation** entre environnements
- ❌ **Risque impact** lors des mises à jour
- ❌ **Quotas partagés** (OpenAI rate limits)

**Quand utiliser**:
- Développement interne
- Proof of Concept
- Ressources coûteuses (OpenAI, Cognitive Services)

---

### Option 2: Migration de Ressources 🔄

**Cas d'usage**: Transition sans recréer les ressources

```bash
# Déplacer ressources existantes vers nouveau Resource Group
az resource move \
  --ids "/subscriptions/{sub}/resourceGroups/rg-old/providers/Microsoft.Web/sites/botc448d9" \
  --destination-group rg-new

# Mise à jour .env après migration
AZURE_RESOURCE_GROUP_NAME=rg-new  # ← Nouveau RG
RESOURCE_SUFFIX=c448d9             # ← Même suffixe
BOT_ID=dd0e0f14-...                # ← Même Bot ID
BOT_AZURE_APP_SERVICE_RESOURCE_ID=/subscriptions/.../resourceGroups/rg-new/providers/...
```

**Avantages**:
- ✅ **Pas de recréation** ressources
- ✅ **Préserve configuration** existante
- ✅ **Pas de downtime** (si bien orchestré)

**Inconvénients**:
- ⚠️ **Complexité migration** (dépendances, locks)
- ⚠️ **Risque erreurs** manipulation ressources
- ⚠️ **Nécessite scripts** Azure CLI

**Quand utiliser**:
- Refactoring organisation Resource Groups
- Consolidation subscription
- Séparation coûts après coup

---

### Option 3: Ressources Dédiées (RESOURCE_SUFFIX unique) ⭐

**Cas d'usage**: Production, clients externes, isolation complète

```bash
# .env.dev
AZURE_RESOURCE_GROUP_NAME=rg-chatbottez-biodecode-01
RESOURCE_SUFFIX=c448d9

# .env.cotechnoe-prod
AZURE_RESOURCE_GROUP_NAME=rg-chatbottez-biodecode-prod-01  # ← Nouveau RG
RESOURCE_SUFFIX=6799a6                                       # ← Nouveau Suffix
BOT_ID=                                                      # ← Vide (sera généré)
BOT_AZURE_APP_SERVICE_RESOURCE_ID=                          # ← Vide
BOT_DOMAIN=                                                  # ← Sera bot6799a6.azurewebsites.net
```

**Ressources créées**:
- `bot6799a6` (App Service)
- `bot6799a6` (App Service Plan)
- `bot6799a6` (Azure Bot Service)
- Nouveau Microsoft Entra App (nouveau BOT_ID)

**Avantages**:
- ✅ **Isolation complète** par environnement
- ✅ **Pas de conflit** noms Azure (globalement uniques)
- ✅ **Séparation coûts** claire
- ✅ **Sécurité renforcée** (credentials séparés)

**Inconvénients**:
- ❌ **Coûts multipliés** (App Service B1 par environnement ~50$/mois)
- ❌ **Configuration dupliquée** (OpenAI, Search si non partagés)
- ❌ **Maintenance accrue** (plus de ressources à gérer)

**Quand utiliser**:
- ✅ **Production client externe** (SLA)
- ✅ **Environnements critiques** (isolation nécessaire)
- ✅ **Multi-tenant commercial** (facturation séparée)

## 🔧 Implémentation

### Génération RESOURCE_SUFFIX

```bash
# Générer un suffixe aléatoire de 6 caractères
echo $RANDOM | md5sum | head -c 6
# Output: 6799a6
```

### Variables à Vider pour Re-Provision (Option 3)

Selon documentation Microsoft et tests réels:

#### ❌ **Variables à VIDER** (seront régénérées):

```bash
# Ressources Azure Infrastructure
BOT_ID=                                   # Nouveau Microsoft Entra App
BOT_AZURE_APP_SERVICE_RESOURCE_ID=       # Nouveau App Service
BOT_DOMAIN=                               # Nouveau domaine (bot{SUFFIX}.azurewebsites.net)

# Extensions M365 (régénérées automatiquement)
M365_TITLE_ID=                            # Sera régénéré par teamsApp/extendToM365
M365_APP_ID=                              # Lié au M365_TITLE_ID

# Publication (sera régénéré après publish)
TEAMS_APP_PUBLISHED_APP_ID=              # ID app publiée dans Teams Admin Center
```

#### ✅ **Variables à PRÉSERVER**:

```bash
# Configuration Infrastructure
AZURE_SUBSCRIPTION_ID=...                # Subscription inchangée
AZURE_RESOURCE_GROUP_NAME=...            # Nouveau nom RG
RESOURCE_SUFFIX=...                       # Nouveau suffixe unique

# Tenant M365 (inchangé tant que même tenant)
TEAMS_APP_ID=...                          # App Teams déjà créée
TEAMS_APP_TENANT_ID=...                   # ID tenant Azure AD
BOT_TENANT_ID=...                         # Même que TEAMS_APP_TENANT_ID
```

### Script de Reset Environnement

**Script**: `scripts/reset-env.sh`

```bash
#!/bin/bash
# Reset un environnement Teams Toolkit pour re-provision
# Usage: ./scripts/reset-env.sh cotechnoe-prod

set -e

ENV_NAME="${1}"
ENV_FILE="./env/.env.${ENV_NAME}"

if [ -z "$ENV_NAME" ]; then
    echo "❌ Usage: $0 <env-name>"
    echo "   Exemple: $0 cotechnoe-prod"
    exit 1
fi

if [ ! -f "$ENV_FILE" ]; then
    echo "❌ Fichier $ENV_FILE introuvable"
    exit 1
fi

echo "🔄 Reset environnement: $ENV_NAME"
echo "📋 Fichier: $ENV_FILE"
echo ""

# Générer nouveau RESOURCE_SUFFIX
NEW_SUFFIX=$(echo $RANDOM | md5sum | head -c 6)
echo "✨ Nouveau RESOURCE_SUFFIX: $NEW_SUFFIX"

# Backup fichier original
BACKUP_FILE="${ENV_FILE}.backup-$(date +%Y%m%d-%H%M%S)"
cp "$ENV_FILE" "$BACKUP_FILE"
echo "💾 Backup: $BACKUP_FILE"

# Vider les variables à régénérer
sed -i "s/^RESOURCE_SUFFIX=.*/RESOURCE_SUFFIX=$NEW_SUFFIX/" "$ENV_FILE"
sed -i "s/^BOT_ID=.*/BOT_ID=/" "$ENV_FILE"
sed -i "s|^BOT_AZURE_APP_SERVICE_RESOURCE_ID=.*|BOT_AZURE_APP_SERVICE_RESOURCE_ID=|" "$ENV_FILE"
sed -i "s/^BOT_DOMAIN=.*/BOT_DOMAIN=/" "$ENV_FILE"
sed -i "s/^M365_TITLE_ID=.*/M365_TITLE_ID=/" "$ENV_FILE"
sed -i "s/^M365_APP_ID=.*/M365_APP_ID=/" "$ENV_FILE"
sed -i "s/^TEAMS_APP_PUBLISHED_APP_ID=.*/TEAMS_APP_PUBLISHED_APP_ID=/" "$ENV_FILE"

echo ""
echo "✅ Environnement resetté avec succès"
echo ""
echo "📋 Variables vidées:"
echo "   • BOT_ID"
echo "   • BOT_AZURE_APP_SERVICE_RESOURCE_ID"
echo "   • BOT_DOMAIN"
echo "   • M365_TITLE_ID"
echo "   • M365_APP_ID"
echo "   • TEAMS_APP_PUBLISHED_APP_ID"
echo ""
echo "📋 Variables préservées:"
echo "   • TEAMS_APP_ID (app Teams existante)"
echo "   • TEAMS_APP_TENANT_ID (tenant M365)"
echo "   • BOT_TENANT_ID (tenant M365)"
echo ""
echo "🚀 Prêt pour: Teams Toolkit > Provision"
```

**Règle Makefile**: `Makefile`

```makefile
##@ Environment Management

.PHONY: reset-env
reset-env: ## Reset un environnement pour re-provision (Usage: make reset-env ENV=cotechnoe-prod)
	@if [ -z "$(ENV)" ]; then \
		echo "❌ Usage: make reset-env ENV=<env-name>"; \
		echo "   Exemple: make reset-env ENV=cotechnoe-prod"; \
		exit 1; \
	fi
	@./scripts/reset-env.sh $(ENV)
```

**Usage**:

```bash
# Reset environnement cotechnoe-prod
make reset-env ENV=cotechnoe-prod

# Puis provisionner avec nouvelles ressources
# VS Code: Teams Toolkit > Provision (sélectionner cotechnoe-prod)
```

## 📊 Matrice de Décision

| Critère | Option 1 Partagée | Option 2 Migration | Option 3 Dédiée |
|---------|------------------|-------------------|-----------------|
| **Coût** | 💰 Minimal (~50$/mois) | 💰 Identique | 💰💰 Multiplié (~50$/env/mois) |
| **Isolation** | ❌ Aucune | ⚠️ Partielle | ✅ Complète |
| **Complexité Setup** | ✅ Simple | ⚠️ Moyenne | ✅ Simple |
| **Maintenance** | ✅ Légère | ⚠️ Moyenne | ❌ Élevée |
| **Sécurité** | ⚠️ Credentials partagés | ✅ Séparable | ✅ Isolée |
| **Risque Downtime** | ⚠️ Élevé (impact multi-env) | ⚠️ Moyen (migration) | ✅ Faible |
| **Recommandé pour** | Dev/Staging | Transition/Refactoring | **Production Client** |

## 🎯 Recommandations

### Par Type d'Environnement

```yaml
Développement (dev, local):
  strategie: Option 1 (Partagée)
  resource_group: rg-chatbottez-biodecode-01
  resource_suffix: c448d9
  raison: "Coût minimal, itérations rapides"

Staging/QA:
  strategie: Option 1 ou Option 3
  resource_group: rg-chatbottez-biodecode-staging-01
  resource_suffix: "{unique-staging}"
  raison: "Dépend budget vs besoin tests isolation"

Production Interne:
  strategie: Option 1 acceptable
  resource_group: rg-chatbottez-biodecode-01
  resource_suffix: c448d9
  raison: "Même organisation, coût prioritaire"

Production Client Externe:
  strategie: Option 3 (Dédiée) ⭐ OBLIGATOIRE
  resource_group: rg-chatbottez-biodecode-prod-01
  resource_suffix: "{unique-prod}"
  raison: "Isolation SLA, sécurité, facturation"
```

### Checklist Re-Provision

Avant de relancer `Teams: Provision` après changement configuration:

- [ ] **Backup** `.env.{env}` original
- [ ] **Générer** nouveau `RESOURCE_SUFFIX` si Option 3
- [ ] **Vider** variables Azure (`BOT_ID`, `BOT_AZURE_APP_SERVICE_RESOURCE_ID`, etc.)
- [ ] **Préserver** `TEAMS_APP_ID` (app Teams déjà créée)
- [ ] **Préserver** `TEAMS_APP_TENANT_ID` et `BOT_TENANT_ID`
- [ ] **Vérifier** `.env.{env}.user` contient secrets (OpenAI, Search, Bot Password)
- [ ] **Vérifier** Bicep `infra/azure.parameters.json` référence nouvelles variables
- [ ] **Commit** changements avant provision

## 🔗 Références

### Documentation Microsoft
- [Teams Toolkit - Switch Microsoft 365 Tenant](https://github.com/OfficeDev/microsoft-365-agents-toolkit/wiki/How-to-Switch-Microsoft-365-Tenant.md)
- [Azure Resource Manager - Move Resources](https://learn.microsoft.com/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Teams Toolkit - Provision Actions](https://learn.microsoft.com/microsoftteams/platform/toolkit/provision)

### ADR Connexes
- **[ADR 609](609-DEVOPS-deploiement-multi-tenant.md)**: Déploiement Multi-Tenant pour Teams Agents
- **[ADR 602](602-DEVOPS-git-workflow-et-strategie-versioning.md)**: Git Workflow et Stratégie de Versioning
- **[ADR 607](607-DEVOPS-systeme-versioning-centralise.md)**: Système de Versioning Centralisé

## 📝 Historique des Modifications

| Date | Version | Changements | Auteur |
|------|---------|-------------|---------|
| 2026-01-06 | v1.0.0 | Création ADR initial | Michel Héon |

## 🏷️ Tags

`#azure` `#multi-tenant` `#resource-groups` `#teams-toolkit` `#infrastructure` `#cost-optimization` `#security` `#isolation`
