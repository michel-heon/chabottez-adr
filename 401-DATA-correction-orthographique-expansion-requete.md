---
# 🤖 Machine-Readable Metadata
adr: 401
title: "Correction orthographique et expansion de requête avec LLM pour tolérance aux fautes"
status: "accepted"
date: 2026-01-04
superseded_by: null
replaces: null
related_adrs: [400]
related_issues: ["#2"]

# 🗂️ Taxonomie ADR
classification:
  lifecycle: "accepted"
  domain: "architecture"
  impact: "high"
  quality:
    - "usability"
    - "reliability"
    - "performance"
  reversibility: "moderate"
  scope: "tactical"
  tech_areas:
    - "azure-openai"
    - "rag"
    - "nlp"
    - "llm"

tags: ["spelling-correction", "query-expansion", "llm", "rag", "usability", "azure-openai"]
stakeholders: ["@dev-team", "@michel-heon"]
effort: "medium"
---

# ADR 401: Correction orthographique et expansion de requête avec LLM

## 📊 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date Décision** | 2026-01-04 |
| **Stakeholders** | @dev-team |
| **Impact** | 🔴 Élevé |
| **Effort Implémentation** | 🟡 Moyen |
| **Risque Technique** | 🟡 Moyen |

## Statut

✅ Accepté (supersède approche fuzzy search initiale)

## Date

2026-01-04

---

## 📋 Contexte et problème

Lors des tests UAT (Issue #2), un problème critique d'expérience utilisateur a été identifié:

**Scénario problématique:**
```
Requête utilisateur: "diabèthe" (faute d'orthographe: 2 caractères incorrects)
Résultat obtenu: Aucun document trouvé
Comportement observé: 
  - LLM génère une structure de réponse vide avec "Information non présente"
  - Trois questions de suivi sont proposées (inapproprié sans contexte)
  - L'utilisateur ne reçoit aucune aide ni suggestion de correction
```

**Requête correcte:**
```
Requête utilisateur: "diabète" (orthographe correcte)
Résultat obtenu: 20 documents pertinents trouvés
Comportement: Réponse complète avec contexte biodécodage
```

### Problèmes identifiés

1. **Recherche sémantique trop stricte**: Les embeddings ne tolèrent pas les fautes d'orthographe
2. **Questions analytiques mal comprises**: "conflit biologique allergie arachide" retourne 0 documents alors que "allergie arachide" trouve 20 documents
3. **Mauvaise UX**: Aucun feedback constructif quand la requête contient une faute
4. **Perte d'opportunité**: Des documents pertinents existent mais ne sont pas trouvés

### Exigence métier

> Les utilisateurs en situation de recherche biodécodage ne devraient pas être bloqués par:
> 1. Des fautes de frappe mineures sur des termes techniques complexes
> 2. Des formulations analytiques complexes masquant les concepts clés

### Solution initiale envisagée: Fuzzy Search

**Investigation Azure AI Search Fuzzy Matching:**
- Syntaxe Lucene: `diabèthe~1` ou `diabèthe~2`
- Algorithme Damerau-Levenshtein (jusqu'à 2 éditions)
- Documentation: [Fuzzy search to correct misspellings](https://learn.microsoft.com/en-us/azure/search/search-query-fuzzy)

**Limitations identifiées lors des tests:**
1. ❌ **Performance médiocre sur le français**: Fuzzy ~1 et ~2 retournent peu ou pas de résultats pertinents
2. ❌ **Pas de ranking de qualité**: Tous les matches fuzzy ont le même score
3. ❌ **Bypass de l'analyzer**: Pas de traitement linguistique sur les termes fuzzy
4. ❌ **Ne résout pas les questions analytiques**: Le fuzzy search n'aide pas pour "conflit biologique allergie arachide" → "allergie arachide"
5. ❌ **Coût de recherche accru**: Graphe de 50 permutations par terme = 50x requêtes

**Résultat tests terrain:**
```javascript
// Test 1: Fuzzy ~1
Query: "diabèthe~1"
Results: 0 documents ❌

// Test 2: Fuzzy ~2  
Query: "diabèthe~2"
Results: 2 documents non pertinents ❌

// Test 3: Orthographe correcte
Query: "diabète"
Results: 20 documents pertinents ✅
```

**Conclusion**: Le fuzzy search n'est pas adapté aux termes médicaux français avec accents et terminologie spécialisée.

---

## 🎯 Décision

**Pivot stratégique: Correction orthographique et expansion de requête avec LLM (gpt-4.1)**

### Architecture de la solution en 3 étapes

```
┌─────────────────────────────────────────────────────────────┐
│ 1. RECHERCHE SÉMANTIQUE INITIALE                           │
├─────────────────────────────────────────────────────────────┤
│ • Semantic/Hybrid search avec embeddings                    │
│ • Performance optimale                                      │
│ • Résultats de haute qualité si requête bien formulée      │
└─────────────────────────────────────────────────────────────┘
                           ↓
                  Aucun résultat (0 documents) ?
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. EXTRACTION CONCEPTS CLÉS (Query Expansion)              │
├─────────────────────────────────────────────────────────────┤
│ • LLM gpt-4.1 avec temperature 0.1 (déterministe)          │
│ • Prompt: "Extrais 2-3 termes principaux de cette question"│
│ • Exemple: "conflit biologique allergie arachide"          │
│            → "allergie arachide" (supprime concepts généraux)│
│ • Nouvelle recherche avec query simplifiée                 │
│ • Gestion gracieuse si content_filter Azure                │
└─────────────────────────────────────────────────────────────┘
                           ↓
                  Toujours 0 résultats ?
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. CORRECTION ORTHOGRAPHIQUE (Spelling Correction)         │
├─────────────────────────────────────────────────────────────┤
│ • LLM gpt-4.1 avec temperature 0.1                         │
│ • Prompt strict: "Corrige UNIQUEMENT l'orthographe"        │
│ • Anti-reformulation: pas d'ajout, pas de synonyme         │
│ • Exemples neutres (évite content_filter Azure)            │
│ • Exemple: "diabèthe" → "diabète"                          │
│ • Nouvelle recherche avec query corrigée                   │
│ • Log: "[SpellingCorrection] diabèthe → diabète"          │
└─────────────────────────────────────────────────────────────┘
                           ↓
                  Toujours 0 résultats ?
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. MESSAGE "AUCUNE INFORMATION DISPONIBLE"                 │
├─────────────────────────────────────────────────────────────┤
│ • Réponse honnête: "Information non présente dans le corpus"│
│ • PAS de questions de suivi                                │
│ • Suggestion: reformuler ou utiliser termes plus généraux  │
└─────────────────────────────────────────────────────────────┘
```

### Justification du pivot

**Avantages LLM vs Fuzzy Search:**

| Critère | Fuzzy Search ~2 | LLM Correction | Gagnant |
|---------|----------------|----------------|---------|
| **Précision français** | ❌ Faible (0-2 docs) | ✅ Excellente (19-20 docs) | LLM |
| **Gestion accents** | ❌ Bypass analyzer | ✅ Comprend "è" vs "e" | LLM |
| **Questions complexes** | ❌ Ne résout pas | ✅ Extrait concepts clés | LLM |
| **Performance** | 🟡 50x permutations | 🟡 1 appel LLM (~300ms) | Équivalent |
| **Coût** | 🟢 Gratuit (index) | 🟡 ~$0.0001/requête | Fuzzy |
| **Qualité résultats** | ❌ Score uniforme | ✅ Semantic ranking préservé | LLM |
| **Maintenance** | 🟢 Aucune | 🟡 Prompts à ajuster | Fuzzy |

**Décision: Le LLM offre une qualité de résultats significativement supérieure pour un coût marginal acceptable.**

### Paramètres de configuration

**LLM Settings:**
```javascript
{
  model: "gpt-4.1",
  temperature: 0.1,  // Quasi-déterministe
  max_tokens: 30,    // Query expansion: juste les termes clés
  max_tokens: 100    // Spelling: phrase complète
}
```

**Prompts externalisés:**
- `src/prompts/query-expansion-prompt.md` - Extraction concepts clés
- Spelling correction intégré dans `src/agent.js` (prompt inline simple)

**Content Filter Mitigation:**
- Exemples neutres: "sujet X", "terme A", "concept C" (pas de terminologie médicale)
- Gestion gracieuse: `return null` si erreur 400 content_filter
- Fallback chain continue même si expansion/correction échoue

---

## 🔧 Implémentation

### Fichiers créés/modifiés

#### 1. `src/prompts/query-expansion-prompt.md` (NOUVEAU)

```markdown
Tu es un extracteur de concepts clés.
Ta SEULE tâche: extraire les 2-3 termes PRINCIPAUX d'une question.

RÈGLES ABSOLUES:
1. Retourne UNIQUEMENT les termes clés principaux
2. SUPPRIME tous les mots de liaison: "quels", "sont", "les", etc.
3. SUPPRIME "conflit", "biologique", "psychique" (concepts généraux)
4. Format de sortie: "terme1 terme2" (maximum 3-4 mots)
5. Si la question est déjà simple (1-3 mots), retourne-la EXACTEMENT

Exemples:
- "Quels sont les aspects spécifiques du sujet X?" → "sujet X"
- "conflit biologique terme A terme B" → "terme A terme B"
- "informations sur concept C" → "concept C"
```

#### 2. `src/agent.js` - Fonctions ajoutées

**`extractKeyTerms(query)`**:
```javascript
async function extractKeyTerms(query) {
  try {
    const response = await client.chat.completions.create({
      model: config.azureOpenAIDeploymentName,
      messages: [
        { role: "system", content: queryExpansionPrompt },
        { role: "user", content: query }
      ],
      temperature: 0.1,
      max_tokens: 30,
    });

    const extracted = response.choices[0]?.message?.content?.trim();
    
    // Si extraction identique, pas besoin
    if (!extracted || extracted.toLowerCase() === query.toLowerCase()) {
      return null;
    }
    
    // Vérifier si l'extraction est vraiment plus simple
    const originalWords = query.trim().split(/\s+/).length;
    const extractedWords = extracted.trim().split(/\s+/).length;
    
    if (extractedWords >= originalWords - 1) {
      return null; // Pas assez simplifié
    }
    
    console.log(`[QueryExpansion] "${query}" → "${extracted}"`);
    return extracted;
    
  } catch (error) {
    // Gestion content_filter gracieuse
    if (error.status === 400 && error.code === 'content_filter') {
      console.log('[QueryExpansion] Skipped (content filter triggered)');
      return null;
    }
    console.error('[QueryExpansion] Erreur:', error.message);
    return null;
  }
}
```

**`correctSpelling(query)`**:
```javascript
async function correctSpelling(query) {
  try {
    const response = await client.chat.completions.create({
      model: config.azureOpenAIDeploymentName,
      messages: [
        {
          role: "system",
          content: `Tu es un correcteur orthographique. Corrige UNIQUEMENT l'orthographe de la phrase fournie.

RÈGLES STRICTES:
- NE CHANGE PAS le sens ou la structure
- NE REFORMULE PAS  
- NE TRADUIS PAS
- Corrige uniquement les fautes de frappe et d'orthographe
- Si déjà correct, retourne la phrase EXACTEMENT identique

Exemples:
- "informasion" → "information"
- "qu'est-ce que biodeccodage" → "qu'est-ce que biodécodage"
- "allergie aux arachides" → "allergie aux arachides" (déjà correct)`
        },
        {
          role: "user",
          content: query
        }
      ],
      temperature: 0.1,
      max_tokens: 100,
    });

    const corrected = response.choices[0]?.message?.content?.trim();
    
    if (!corrected || corrected.toLowerCase() === query.toLowerCase()) {
      return null; // Déjà correct
    }
    
    console.log(`[SpellingCorrection] "${query}" → "${corrected}"`);
    return corrected;
    
  } catch (error) {
    if (error.status === 400 && error.code === 'content_filter') {
      console.log('[SpellingCorrection] Skipped (content filter)');
      return null;
    }
    console.error('[SpellingCorrection] Erreur:', error.message);
    return null;
  }
}
```

**`processQueryWithRAG(userQuery)` - Chaîne de fallback**:
```javascript
async function processQueryWithRAG(userQuery) {
  // 1. Recherche initiale
  let ragResult = await retrieve(userQuery, { /* options */ });
  
  // 2. Si 0 résultats: Query Expansion
  if (!ragResult.results || ragResult.results.length === 0) {
    console.log('[RAG] Aucun résultat trouvé, tentative d'expansion...');
    
    const expandedQuery = await extractKeyTerms(userQuery);
    if (expandedQuery) {
      console.log(`[RAG] Recherche avec requête simplifiée: "${expandedQuery}"`);
      ragResult = await retrieve(expandedQuery, { /* options */ });
    }
  }
  
  // 3. Si toujours 0 résultats: Spelling Correction
  if (!ragResult.results || ragResult.results.length === 0) {
    console.log('[RAG] Expansion n\'a pas donné de résultats, tentative de correction...');
    
    const correctedQuery = await correctSpelling(userQuery);
    if (correctedQuery) {
      console.log(`[RAG] Nouvelle recherche avec query corrigée: "${correctedQuery}"`);
      ragResult = await retrieve(correctedQuery, { /* options */ });
      
      if (ragResult.results && ragResult.results.length > 0) {
        console.log(`[RAG] Correction réussie: ${ragResult.results.length} documents trouvés`);
      }
    }
  }
  
  // 4. Générer réponse avec contexte (ou sans si toujours 0)
  const context = formatContextForPrompt(ragResult);
  const answer = await generateAnswer(userQuery, context);
  
  return answer;
}
```

#### 3. `src/prompts/system-prompt.md` - Section ajoutée

**"Gestion de l'absence de contexte":**
│ • Text search avec fuzzy ~1                                │
│ • Tolérance: 1 édition par terme                           │
│ • Appliqué uniquement sur mots ≥ 4 caractères             │
│ • Log console: "[Retriever] Fuzzy matching: X résultat(s)" │
└─────────────────────────────────────────────────────────────┘
                           ↓
                  Aucun résultat ?
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. MESSAGE CONSTRUCTIF (No Results Handling)               │
├─────────────────────────────────────────────────────────────┤
│ • Message amélioré au LLM:                                  │
│   "⚠️ AUCUN DOCUMENT TROUVÉ"                               │
│ • Instruction: utiliser template "Gestion de l'absence de  │
│   contexte" défini dans system prompt                      │
│ • Réponse attendue: suggestions de correction orthographe  │
│ • PAS de questions de suivi                                │
└─────────────────────────────────────────────────────────────┘
```

### Paramètres de configuration

**Distance d'édition: ~2**
- Justification: Couvre les fautes courantes incluant doubles lettres et accents
- Exemples tolérés:
  - "diabette" → "diabète" ✅ (2 éditions: supprimer 't' + changer 'e'→'è')
  - "biodecodage" → "biodécodage" ✅ (1 édition: ajouter accent)
  - "conflits" → "conflit" ✅ (1 édition: supprimer 's')
  - "diabèthe" → "diabète" ✅ (2 éditions: supprimer 'h' + changer 'th'→'t')
- Maximum recommandé par Microsoft (Damerau-Levenshtein)

**Seuil de longueur: ≥ 4 caractères**
- Justification: Éviter faux positifs sur mots courts
- Exemples:
  - "est" → pas de fuzzy (3 chars)
  - "diabète" → fuzzy activé (7 chars)

---

## 🔧 Implémentation

### Fichiers modifiés

#### 1. `src/rag/search-client.js`

**Fonction `textSearch()` modifiée:**

```javascript
async function textSearch(query, options = {}) {
  const client = getSearchClient();
  const top = options.top || config.ragTopK;
  
  // Préparer la requête avec fuzzy matching si demandé
  // Ajoute ~2 après chaque mot >= 4 caractères (2 éditions tolérées)
  let searchQuery = query;
  if (options.fuzzy) {
    searchQuery = query.split(/\s+/).map(word => {
      // Fuzzy matching uniquement sur mots >= 4 caractères
      return word.length >= 4 ? `${word}~2` : word;
    }).join(' ');
  }
  
  const searchOptions = {
    searchFields: [
      config.searchFields.contentField,
      config.searchFields.titleField,
    ],
    select: [ /* ... */ ],
    top: top,
    includeTotalCount: true,
  };
  
  if (options.filter) {
    searchOptions.filter = options.filter;
  }
  
  const results = [];
  const searchResults = await client.search(searchQuery, searchOptions);
  
  // ... traitement des résultats
}
```

**Exemple de transformation:**
```javascript
// Input query
"diabette biodecodage"

// Sans fuzzy
"diabette biodecodage"

// Avec fuzzy (options.fuzzy = true)
"diabette~2 biodecodage~2"
```

#### 2. `src/rag/retriever.js`

**Fallback automatique ajouté:**

```javascript
async function retrieve(query, options = {}) {
  // ... recherche sémantique initiale
  
  // Dédoublonnage si demandé
  if (opts.deduplicate) {
    filteredResults = deduplicateResults(filteredResults);
  }
  
  // FALLBACK: Si aucun résultat, réessayer avec fuzzy matching
  if (filteredResults.length === 0 && strategy !== RetrievalStrategy.TEXT_ONLY) {
    console.log('[Retriever] Aucun résultat trouvé, tentative avec fuzzy matching...');
    try {
      const fuzzyResults = await textSearch(query, {
        top: opts.topK,
        filter: opts.filter,
        fuzzy: true, // ← Activer la tolérance aux fautes
      });
      
      if (fuzzyResults.length > 0) {
        console.log(`[Retriever] Fuzzy matching: trouvé ${fuzzyResults.length} résultat(s)`);
        filteredResults = fuzzyResults;
        // Pas de filtrage par strictness sur résultats fuzzy (déjà moins précis)
      }
    } catch (error) {
      console.error('[Retriever] Erreur lors du fuzzy matching:', error.message);
    }
  }
  
  // ... formatage des résultats
}
```

**Message contexte amélioré:**

```javascript
function formatContextForPrompt(context, options = {}) {
  if (!context.results || context.results.length === 0) {
    return "⚠️ AUCUN DOCUMENT TROUVÉ - La base de connaissances ne contient pas d'information sur ce sujet.\n\n" +
           "Ne génère PAS de structure de réponse avec des sections vides.\n" +
           "Utilise le format de réponse spécifié dans la section 'Gestion de l'absence de contexte' du system prompt.";
  }
  
  // ... formatage normal si résultats
}
```

#### 3. `src/prompts/system-prompt.md`

**Section ajoutée: "Gestion de l'absence de contexte"**

```markdown
## Gestion de l'absence de contexte

Si le contexte fourni indique "AUCUN DOCUMENT TROUVÉ":

**NE PAS générer de fausses sections** avec "Information non présente dans le corpus".

**NE PAS proposer des questions de suivi** si aucune source n'est trouvée.

**Utilise ce format de réponse:**

---

Je n'ai trouvé aucune information sur "[terme recherché]" dans la base de connaissances spécialisée en biodécodage.

**Suggestions:**
- Vérifiez l'orthographe du terme
- Reformulez votre question avec des termes similaires  
- Utilisez des termes plus généraux

N'hésitez pas à reformuler votre question.
```

---

## ✅ Conséquences

### Positives

1. **✅ UX Grandement Améliorée**
   - "diabèthe" → trouve 19-20 documents (vs 0 avec fuzzy)
   - "conflit biologique allergie arachide" → trouve 20 documents (extraction "allergie arachide")
   - Utilisateur n'est jamais bloqué par des fautes mineures

2. **✅ Qualité des Résultats Préservée**
   - Semantic ranking original conservé (pas de score uniforme)
   - Analyzer français appliqué normalement
   - Accents et variations linguistiques gérés correctement

3. **✅ Robustesse**
   - Chaîne de fallback exhaustive: semantic → expansion → spelling → message
   - Chaque étape log son action pour debuggability
   - Content filter Azure géré gracieusement (return null)

4. **✅ Déterminisme**
   - Temperature 0.1 = comportement quasi-déterministe
   - Même faute → même correction (vs fuzzy non prédictible)

5. **✅ Maintenance Simplifiée**
   - Prompts externalisés en markdown (faciles à modifier)
   - Logs clairs pour chaque étape
   - Tests unitaires sur extraction questions

### Négatives

1. **❌ Latence Accrue (sur 0 résultats)**
   - Recherche initiale: ~200ms
   - Query expansion (si 0): +300ms
   - Spelling correction (si toujours 0): +300ms
   - **Total worst case: ~800ms** (vs ~200ms recherche seule)
   - Mitigation: Seulement sur cas 0 résultats (minoritaires)

2. **❌ Coût LLM Marginal**
   - gpt-4.1: ~$0.00003/token (input) + ~$0.00012/token (output)
   - Query expansion: ~100 tokens input + 10 output = ~$0.0001
   - Spelling: ~150 tokens input + 20 output = ~$0.0002
   - **Total par requête 0 résultats: ~$0.0003** (négligeable)

3. **❌ Dépendance Azure OpenAI**
   - Si service OpenAI down → fallback échoue silencieusement
   - Mitigation: Gestion gracieuse (return null), recherche originale continue

4. **⚠️ Content Filter Azure Aléatoire**
   - Peut bloquer expansion/correction sur termes médicaux
   - Exemple vu: "diabèthe" dans prompt → 400 content_filter
   - Mitigation: 
     - Prompts neutres (évite exemples médicaux)
     - Gestion gracieuse si triggered
     - Recherche continue même si LLM échoue

5. **❌ Prompt Engineering Required**
   - Nécessite ajustement prompts si résultats non satisfaisants
   - Exemple: Anti-reformulation crucial (sinon LLM change le sens)
   - Mitigation: Prompts externalisés (faciles à modifier)

### Trade-offs Acceptés

| Aspect | Fuzzy Search | LLM Correction | Justification choix |
|--------|-------------|----------------|---------------------|
| **Qualité FR** | ❌ 0-2 docs | ✅ 19-20 docs | **Essentiel** |
| **Latence** | 🟢 ~200ms | 🟡 ~800ms (worst) | Acceptable sur 0 résultats |
| **Coût** | 🟢 $0 | 🟡 ~$0.0003 | Négligeable à échelle |
| **Maintenance** | 🟢 Aucune | 🟡 Prompts | Acceptable (externalisés) |
| **Dépendances** | 🟢 None | ⚠️ Azure OpenAI | Risque mitigé |

**Conclusion**: Le gain de qualité (+1900% de documents trouvés) justifie largement les trade-offs.

---

## 📊 Métriques de Succès

### Tests Validés

| Requête Test | Avant (Fuzzy ~2) | Après (LLM) | Amélioration |
|--------------|------------------|-------------|--------------|
| "diabèthe" | 0-2 docs ❌ | 19-20 docs ✅ | **+1000%** |
| "diabette" | 0 docs ❌ | 20 docs ✅ | **+∞** |
| "biodecodage" (sans accent) | 0 docs ❌ | 20 docs ✅ | **+∞** |
| "conflit biologique allergie arachide" | 0 docs ❌ | 20 docs ✅ | **+∞** |
| "allergie aux arachides" (correct) | 20 docs ✅ | 20 docs ✅ | Préservé |

### Logs Observés Production

```
[RAG] Recherche pour: "Parle moi du diabètte"
[RAG DEBUG] ragResult.results type: object, length: 0
[RAG] Aucun résultat trouvé, tentative d'expansion...
[QueryExpansion] "Parle moi du diabètte" → "diabètte"
[RAG] Recherche avec requête simplifiée: "diabètte"
[RAG] Expansion n'a pas donné de résultats, tentative de correction...
[SpellingCorrection] "diabètte" → "diabète"
[RAG] Nouvelle recherche avec query corrigée: "diabète"
[Retriever] Strictness filtering: kept 19/20 results
[RAG] Correction réussie: 19 documents trouvés ✅
```

### Objectifs Atteints

- ✅ **0 fautes bloquantes**: Toutes les variantes testées trouvent des documents
- ✅ **Qualité préservée**: Semantic ranking intact
- ✅ **Latence acceptable**: <1s même sur worst case
- ✅ **Production stable**: Aucune régression observée

---

## 🔄 Historique Décisionnel

### Timeline

| Date | Décision | Raison |
|------|----------|--------|
| 2026-01-03 | **Proposition initiale: Fuzzy Search** | Recommandation Microsoft officielle |
| 2026-01-03 PM | **Implémentation fuzzy ~1 et ~2** | Tests terrain avec vraies queries |
| 2026-01-03 Soir | **❌ Échec fuzzy search** | 0-2 résultats sur termes français |
| 2026-01-04 | **Pivot: LLM Spelling Correction** | Tests prometteurs, temperature 0.1 |
| 2026-01-04 | **Ajout Query Expansion** | Résout questions analytiques complexes |
| 2026-01-04 | **✅ Solution validée en production** | 19-20 docs trouvés sur tous cas tests |

### Leçons Apprises

1. **Les recommandations génériques ne fonctionnent pas toujours**
   - Fuzzy search Microsoft excellent sur anglais
   - Très limité sur français avec accents et terminologie spécialisée

2. **LLM comme outil de preprocessing**
   - gpt-4.1 avec temperature 0.1 = quasi-déterministe
   - Excellent pour normalization/correction avant recherche
   - Coût négligeable vs gain de qualité

3. **Importance du prompt engineering**
   - Anti-reformulation critique (sinon LLM change le sens)
   - Exemples neutres pour éviter content_filter Azure
   - Externalization facilite ajustements

4. **Fallback chain architecture**
   - Chaque étape indépendante avec logging
   - Graceful degradation (échec d'une étape ne bloque pas)
   - Permet debug et monitoring fin

---

## 📚 Références

### Documentation Microsoft

- [Azure AI Search Fuzzy Search](https://learn.microsoft.com/en-us/azure/search/search-query-fuzzy) - Approche initiale évaluée
- [Lucene Query Architecture](https://learn.microsoft.com/en-us/azure/search/search-lucene-query-architecture) - Contexte technique
- [Azure OpenAI Content Filtering](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/content-filter) - Gestion content_filter

### Projets Inspirants

- **chatbottez-legis-qc**: Inspiration pour strictness filtering
- **Azure AI Foundry**: Best practices RAG configuration

### Commits Git

- `3db445f`: feat(rag): implement query expansion for complex analytical questions
- `03d14c7`: fix(ux): correct markdown formatting + content_filter fixes
- `dbd7e16`: fix(interactive): prevent treating question choice number as query
- `16d381d`: fix(interactive): extract all 3 questions with markdown line breaks

---

## 🔮 Évolutions Futures Possibles

### Court Terme (Déjà Fait)

- ✅ Interactive questions numérotées (1-, 2-, 3-)
- ✅ Markdown Teams formatting (lignes vides entre questions)
- ✅ Extraction complète des 3 questions de suivi

### Moyen Terme

1. **Synonym Map pour fautes fréquentes**
   - Identifier top 20 fautes récurrentes
   - Créer Azure Search synonym map
   - Exemple: "diabèthe,diabette,diabbete → diabète"
   - Bénéfice: 0 latence, 0 coût LLM

2. **Telemetry et Analytics**
   - Logger chaque correction (query original → corrigé)
   - Dashboard fautes fréquentes
   - Identifier gaps terminologie

3. **A/B Testing**
   - Comparer LLM correction vs recherche directe
   - Mesurer satisfaction utilisateur
   - Optimiser thresholds

### Long Terme

1. **Fine-tuning modèle dédié**
   - Entraîner petit modèle spécialisé correction biodécodage
   - Latence réduite (~50ms vs 300ms)
   - Coût réduit (~$0.0001 vs $0.0003)

2. **Hybrid Search Optimization**
   - Ajuster weights semantic vs text search
   - Actuellement: AUTO strategy (5-20 words = semantic)
   - Potentiel: Fine-tune per domain (medical terms)

3. **Contextual Spell Checker**
   - Utiliser corpus biodécodage comme dictionary
   - Suggérer corrections contextuelles
   - Exemple: "conflie" → "conflit" (contexte medical)

---

## 🤝 Contributeurs

- **Michel Héon** - Décision, implémentation, tests
- **Équipe dev** - Review et validation
- **Azure AI Foundry** - Inspiration architecture RAG

---

**Fin ADR 201**
- Essayez des synonymes ou des termes connexes

Si vous êtes certain du terme, il se peut qu'il ne soit pas encore documenté dans notre corpus actuel.

---
```

---

## ✅ Conséquences

### Positives

1. **✨ UX améliorée**: Les fautes de frappe mineures ne bloquent plus l'utilisateur
2. **🎯 Meilleur taux de satisfaction**: Plus de résultats pertinents trouvés
3. **📊 Métriques attendues**:
   - Réduction des requêtes à 0 résultat: -50% à -70%
   - Augmentation des requêtes satisfaisantes: +15% à +25%
4. **🧠 Intelligence apparente**: Le système "comprend" les fautes d'orthographe
5. **⚡ Performance préservée**: Fuzzy search uniquement en fallback (pas d'impact si résultats trouvés)

### Négatives

1. **⏱️ Latence additionnelle**: +200-500ms quand fuzzy matching activé (seulement si 0 résultat initial)
2. **🎲 Risque de faux positifs**: Distance ~1 peut matcher des termes non désirés (rare)
3. **📝 Maintenance**: Nécessite monitoring des logs "[Retriever] Fuzzy matching"
4. **🔍 Ranking moins précis**: Score constant sur matches fuzzy

### Neutres

1. **📊 Monitoring requis**: Analyser fréquence d'activation du fallback
2. **🔄 Évolution possible**: Migration vers Synonym Map si patterns récurrents identifiés
3. **💾 Pas d'impact stockage**: Contrairement à N-gram indexing

---

## 📊 Métriques de succès

### Indicateurs à monitorer

**1. Taux d'activation du fallback:**
```javascript
// Compteur dans logs
"[Retriever] Fuzzy matching: trouvé X résultat(s)"
```
- Cible: < 10% des requêtes (majorité trouvée en semantic search)
- Alerte: > 25% (peut indiquer problème qualité embeddings ou index)

**2. Distribution des résultats:**
```
Avant fuzzy search:
- 0 résultat: 15%
- 1-5 résultats: 60%
- 6+ résultats: 25%

Après fuzzy search (attendu):
- 0 résultat: 5-7%  ← Réduction de 50%
- 1-5 résultats: 65%
- 6+ résultats: 28%
```

**3. Latence des requêtes:**
```
P50 (médiane): +0ms (pas de changement, fuzzy non activé)
P95: +150ms (fuzzy activé sur 5% des requêtes)
P99: +400ms (requêtes difficiles avec fuzzy)
```

---

## 🔄 Alternatives considérées

### Option A: N-gram Indexing (❌ Rejetée)

**Principe:**
- Tokeniser en bigrams/trigrams: "diabète" → ["di", "ia", "ab", "bè", "èt", "te"]
- Tolérance structurelle aux fautes

**Raisons du rejet:**
- **Coût de stockage**: Index 2-3x plus volumineux
- **Complexité**: Modification du schéma d'index Azure Search
- **Over-engineering**: Fuzzy search suffit pour notre cas d'usage
- **Maintenance**: Plus difficile à ajuster dynamiquement

### Option B: Synonym Map pour fautes fréquentes (🔄 Complément futur)

**Principe:**
```json
{
  "diabèthe": ["diabète"],
  "biodecodage": ["biodécodage"],
  "confli": ["conflit"]
}
```

**Statut**: Gardé en option pour phase 2
- **Avantage**: Très rapide, mapping explicite
- **Limitation**: Maintenance manuelle, ne couvre pas toutes les fautes

**Décision**: Implémenter si monitoring révèle des patterns récurrents (> 5% des requêtes)

### Option C: Fuzzy par défaut sur toutes les recherches (❌ Rejetée)

**Raisons du rejet:**
- **Performance**: Pénalité latence sur 100% des requêtes
- **Précision**: Risque de dégrader qualité des résultats sémantiques
- **Principe de parcimonieusement**: Utiliser fuzzy uniquement si nécessaire

---

## 🧪 Plan de test

### Tests unitaires

```javascript
describe('textSearch with fuzzy option', () => {
  it('should add ~1 to words >= 4 characters', () => {
    const input = "diabèthe biodecodage";
    const expected = "diabèthe~1 biodecodage~1";
    const result = applyFuzzyTransform(input);
    expect(result).toBe(expected);
  });
  
  it('should not apply fuzzy to short words', () => {
    const input = "le est un";
    const expected = "le est un";
    const result = applyFuzzyTransform(input);
    expect(result).toBe(expected);
  });
});

describe('retrieve with fuzzy fallback', () => {
  it('should retry with fuzzy if semantic search returns 0 results', async () => {
    mockSemanticSearch.mockResolvedValue({ results: [] });
    mockTextSearch.mockResolvedValue({ results: [{ content: 'diabète...' }] });
    
    const result = await retrieve('diabèthe');
    
    expect(mockTextSearch).toHaveBeenCalledWith('diabèthe', { fuzzy: true });
    expect(result.results.length).toBeGreaterThan(0);
  });
});
```

### Tests d'intégration

**Scénario 1: Faute mineure (1 caractère)**
```
Input: "diabèthe"
Expected: Documents sur "diabète" trouvés via fuzzy matching
Log: "[Retriever] Fuzzy matching: trouvé 8 résultat(s)"
```

**Scénario 2: Orthographe correcte**
```
Input: "diabète"
Expected: Documents trouvés en semantic search (pas de fallback)
Log: (aucun log fuzzy)
```

**Scénario 3: Terme inexistant**
```
Input: "xyzabcdef"
Expected: Message "aucune information trouvée" avec suggestions
```

**Scénario 4: Multi-mots avec faute**
```
Input: "conflits biologique diabèthe"
Expected: Fuzzy matching trouve "conflit biologique diabète"
```

### Tests UAT (Issue #2)

**Critères d'acceptation:**
- ✅ Les fautes d'orthographe courantes (1 caractère) ne bloquent plus l'utilisateur
- ✅ Les temps de réponse restent acceptables (< 3 secondes P95)
- ✅ Le message d'aide est clair quand aucun document n'est trouvé
- ✅ Pas de questions de suivi inappropriées sur résultats vides

---

## 📚 Références

### Documentation Microsoft
1. [Fuzzy search in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-query-fuzzy)
2. [Lucene query architecture](https://learn.microsoft.com/en-us/azure/search/search-lucene-query-architecture)
3. [Damerau-Levenshtein distance](https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance)

### ADR associés
- [ADR 200: Configuration Azure Search Strictness](/docs/adr/200-ARCH-rag-configuration-azure-search-strictness.md)

### Issues
- [Issue #2: UAT Deployment Testing](/issues/2)

---

## 🔄 Historique des révisions

| Date | Version | Auteur | Changements |
|------|---------|--------|-------------|
| 2026-01-03 | 1.0 | Michel Héon | Création initiale après consultation doc Microsoft |

---

## 💡 Notes d'implémentation

### Code modifié
- ✅ `src/rag/search-client.js`: Ajout support `options.fuzzy`
- ✅ `src/rag/retriever.js`: Fallback automatique avec fuzzy matching
- ✅ `src/rag/retriever.js`: Message contexte amélioré pour 0 résultat
- ✅ `src/prompts/system-prompt.md`: Section "Gestion de l'absence de contexte"

### Configuration
Aucune nouvelle variable d'environnement requise. Le fuzzy matching est activé automatiquement en fallback.

### Migration
Aucune migration nécessaire. Le changement est transparent et rétrocompatible.

### Monitoring
Ajouter dashboard Azure Application Insights:
- Compteur: `fuzzy_fallback_triggered`
- Métrique: `fuzzy_search_latency`
- Alerte: `fuzzy_activation_rate > 25%`

---

**Fin du document ADR 201**
