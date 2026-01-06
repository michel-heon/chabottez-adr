# ADR 707 - Test Post-Déploiement Automatisé

**Statut**: Accepté  
**Date**: 2026-01-06  
**Décideurs**: Équipe BioDecode  
**Contexte technique**: Tests, CI/CD, Validation déploiement

---

## Contexte et Problématique

Après le déploiement du bot BioDecode sur Azure (via Teams Toolkit), il est nécessaire de vérifier que:
- L'application est correctement configurée
- Les services Azure sont accessibles (Azure Search, Azure OpenAI)
- Le pipeline RAG fonctionne
- L'agent peut générer des réponses

**Problème**: Sans validation automatisée, les erreurs de déploiement peuvent passer inaperçues et causer des incidents en production.

**Objectif**: Implémenter un test post-déploiement automatique qui valide le bon fonctionnement de tous les composants critiques immédiatement après le déploiement.

---

## Décision

### 1. Script de Test Post-Déploiement

Création de `test/test-deployment.js` qui exécute une batterie de tests:

**Tests Configuration** (6 vérifications):
- Version chargée
- Azure Search Endpoint configuré
- Azure Search Index Name configuré
- Azure OpenAI Endpoint configuré
- Azure OpenAI Deployment configuré
- Azure OpenAI Embedding Deployment configuré

**Tests Azure Cognitive Search** (2 vérifications):
- Connexion établie
- Index contient des documents

**Tests Azure OpenAI** (2 vérifications):
- Connexion établie
- Génération d'embeddings fonctionnelle (1536 dimensions)

**Tests RAG** (5 vérifications):
- Module chargé correctement
- Recherche exécutée
- Documents récupérés
- Stratégie de recherche utilisée
- Score de pertinence acceptable (≥ 0.7)

**Tests Agent End-to-End** (4 vérifications):
- Agent exécuté sans erreur
- Réponse générée
- Réponse substantielle (> 100 caractères)
- Citations présentes dans la réponse

**Tests Bot Endpoint** (1 vérification optionnelle):
- Bot accessible via HTTPS (si déployé sur Azure)

### 2. Intégration dans le Workflow Teams Toolkit

Modification de `.vscode/tasks.json` pour inclure automatiquement le test après `Deploy`:

**Pour l'environnement Sandbox**:
```json
"dependsOn": [
    "Validate prerequisites (Sandbox)",
    "Start local tunnel (Sandbox)",
    "Provision (Sandbox)",
    "Deploy (Sandbox)",
    "Test Deployment (Sandbox)",  // ← NOUVEAU
    "Start application",
    "Sideload App to channel"
]
```

**Pour l'environnement Local**:
```json
"dependsOn": [
    "Validate prerequisites",
    "Start local tunnel",
    "Provision",
    "Deploy",
    "Test Deployment",  // ← NOUVEAU
    "Start application"
]
```

### 3. Commande Makefile

Ajout de `test-deployment` dans `test/Makefile`:
```bash
make test-deployment              # Test avec env local (défaut)
make test-deployment ENV=sandbox  # Test avec env sandbox
make test-deployment ENV=cotechnoe-prod  # Test avec env prod
```

---

## Résultats Attendus

### Format de Sortie

Le test affiche:
1. **Configuration**: 6 vérifications des variables d'environnement
2. **Azure Search**: Connexion + nombre de documents
3. **Azure OpenAI**: Connexion + dimensions embedding
4. **RAG**: Recherche + score de pertinence
5. **Agent**: Génération réponse + aperçu
6. **Bot Endpoint**: Accessibilité (si déployé)
7. **Résumé**: X/Y tests réussis, taux de succès

### Codes de Sortie

- **Exit 0**: Tous les tests réussis → Déploiement validé ✅
- **Exit 1**: Au moins un test échoué → Vérifier configuration ⚠️

### Durée d'Exécution

- **Sans Bot Endpoint**: ~10-15 secondes
- **Avec Bot Endpoint**: ~15-20 secondes

---

## Conséquences

### Positives ✅

1. **Détection précoce d'erreurs**
   - Configuration manquante détectée immédiatement
   - Services Azure inaccessibles identifiés avant production
   - RAG non fonctionnel détecté avant que les utilisateurs ne s'en aperçoivent

2. **Confiance dans les déploiements**
   - Validation automatique = pas besoin de tests manuels
   - Peut être intégré dans une CI/CD

3. **Documentation des composants critiques**
   - Le test sert aussi de checklist des dépendances du système
   - Facilite l'onboarding des nouveaux développeurs

4. **Feedback rapide**
   - Résultats en 10-20 secondes
   - Pas besoin d'ouvrir Teams pour vérifier

### Négatives ⚠️

1. **Temps de déploiement légèrement augmenté**
   - Ajout de 10-20 secondes au workflow
   - Acceptable car évite des débogages longs

2. **Consommation de ressources Azure**
   - Chaque test consomme quelques tokens OpenAI
   - Coût négligeable (~0.0001$ par test)

3. **Maintenance du script**
   - Doit être mis à jour si l'architecture change
   - Ajouter un test si nouvelle dépendance critique

### Neutres ℹ️

1. **Dépendances npm existantes**
   - Utilise les modules déjà présents (`@azure/search-documents`, `@azure/openai`)
   - Pas de nouvelle dépendance

2. **Variables d'environnement**
   - Utilise le même fichier `.env.{env}.user` que l'application
   - Cohérence garantie

---

## Exemples d'Usage

### 1. Test Manuel Post-Déploiement

```bash
cd test/
make test-deployment ENV=cotechnoe-prod
```

**Sortie attendue**:
```
═══════════════════════════════════════════════════════════
🚀 Test Post-Déploiement - BioDecode
═══════════════════════════════════════════════════════════

📋 Test 1: Configuration
✅ Version chargée          Version: 1.0.8
✅ Azure Search Endpoint    Endpoint: https://...
✅ Azure Search Index       Index: biodecode-v1
...

═══════════════════════════════════════════════════════════
📊 RÉSUMÉ DES TESTS
═══════════════════════════════════════════════════════════

Tests réussis:  20/20 (100%)
Tests échoués:  0/20

✅ TOUS LES TESTS ONT RÉUSSI - Déploiement validé!
```

### 2. Test Automatique via Teams Toolkit

Lors de `Teams: Debug (Sandbox)` dans VS Code:
1. Validate prerequisites ✅
2. Start local tunnel ✅
3. Provision ✅
4. Deploy ✅
5. **Test Deployment ✅** ← Exécuté automatiquement
6. Start application ✅

Si le test échoue, le workflow s'arrête avant de démarrer l'application.

### 3. Vérification après Changement de Configuration

Après avoir modifié des variables dans `.env.cotechnoe-prod.user`:
```bash
make test-deployment ENV=cotechnoe-prod
```

Le test valide que:
- Les nouvelles clés API sont valides
- Les nouveaux endpoints sont accessibles
- La nouvelle configuration RAG fonctionne

---

## Alternatives Considérées

### Alternative 1: Tests Manuels Systématiques
**Rejetée**: Trop lent, source d'erreurs humaines, non automatisable.

### Alternative 2: Monitoring Post-Déploiement avec Azure Monitor
**Complémentaire**: Azure Monitor détecte les erreurs en production, mais ne valide pas immédiatement après déploiement. Les deux approches sont nécessaires.

### Alternative 3: Tests Unitaires uniquement
**Insuffisante**: Les tests unitaires ne valident pas l'intégration avec les services Azure réels.

### Alternative 4: Tests End-to-End via Direct Line API
**Complémentaire**: Plus complet mais plus lent (~30 secondes), nécessite DIRECTLINE_SECRET. Utile pour tests avancés, mais trop lourd pour validation post-déploiement systématique.

---

## Plan de Maintenance

### Tests à Ajouter si Nécessaire

1. **Si ajout d'Azure Cosmos DB**: Vérifier connexion et lecture
2. **Si ajout d'Azure Key Vault**: Vérifier accès secrets
3. **Si ajout d'Application Insights**: Vérifier envoi télémétrie
4. **Si ajout d'authentification**: Vérifier token valide

### Critères de Qualité du Test

Un bon test post-déploiement doit:
- ✅ Être rapide (< 30 secondes)
- ✅ Être fiable (pas de faux positifs)
- ✅ Être silencieux en cas de succès
- ✅ Être explicite en cas d'échec (logs détaillés)
- ✅ Retourner un code de sortie approprié (0 ou 1)

### Quand Exécuter le Test

1. **Systématique**: Après chaque `Deploy` via Teams Toolkit
2. **Avant Release**: Avant de créer un tag Git
3. **Après Changement Config**: Après modification `.env.*.user`
4. **Diagnostic**: En cas de problème en production (comparer avec local)

---

## Références

- **ADR 706**: Processus de test RAG
- **ADR 609**: Déploiement multi-tenant
- **ADR 610**: Gestion des resource groups
- **test/test-agent-e2e.js**: Test plus complet avec appel OpenAI
- **test/test-bot-directline.js**: Test via Direct Line API

---

## Historique des Révisions

| Date       | Version | Changements                    |
|------------|---------|--------------------------------|
| 2026-01-06 | 1.0     | Création initiale de l'ADR     |
