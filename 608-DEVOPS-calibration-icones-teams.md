---
adr: 608
title: "Calibration des Icônes Microsoft Teams (color.png et outline.png)"
status: "accepted"
date: "2026-01-05"
authors: ["Équipe BioDecode"]
classification:
  lifecycle: "active"
  domain: "packaging"
  impact: "high"
  quality: ["compliance", "user-experience", "maintainability"]
  reversibility: "medium"
  scope: "project"
  tech_areas: ["teams", "packaging", "imagemagick", "icons", "svg", "potrace"]
replaces: []
superseded_by: []
version: "v4.0.0"
---

# ADR 608: Calibration des Icônes Microsoft Teams (color.png et outline.png)

## 📋 Vue d'Ensemble

| Attribut | Valeur |
|----------|--------|
| **Statut** | ✅ Accepté |
| **Date décision** | 2026-01-05 |
| **Impact** | 🔴 Élevé (cause #1 de rejet certification) |
| **Domaine** | Packaging & Certification Teams |
| **Réversibilité** | 🟡 Moyenne (changement source nécessite recalibration) |
| **Portée** | Projet complet |
| **Auteurs** | Équipe BioDecode |
| **Version** | v4.0.0 |

## 🎯 Contexte

Microsoft Teams impose des **exigences strictes** pour les icônes des applications dans le manifeste (`appPackage/`). Les erreurs d'icônes constituent la **cause #1 de rejet lors de la certification Teams Store**, notamment pour `outline.png` qui doit être exclusivement en **blanc pur (RGB 255,255,255)** avec fond transparent.

### Design Actuel (v4.0.0)

**Logo principal** : Inspiré de l'**Homme de Vitruve** de Leonardo da Vinci
- Généré par DALL-E avec prompt optimisé (voir `dall-prompt-for-outline.md`)
- Source haute résolution: `biodecode-logo-outline.png` (1024x1024, fond noir)
- Symbolise : structure humaine, géométrie sacrée, biodécodage psychogénéalogique
- Éléments : figure humaine, cercle, carré, double hélice ADN, livre, généalogie

### Problèmes Identifiés

1. **Outline.png illisible** : Apparaît comme une "grosse tache" sans détails reconnaissables
2. **Non-conformité Microsoft** : Risque de rejet à la certification Teams Store
3. **Paramètres non documentés** : Aucune traçabilité des choix de calibration (fuzz, threshold, crop)
4. **Processus manuel** : Génération d'icônes non reproductible et sujette aux erreurs
5. **Absence de validation** : Pas de vérification automatique de conformité

### Exigences Microsoft Teams

D'après la documentation officielle :
- **[Icons - Microsoft Teams](https://learn.microsoft.com/microsoftteams/platform/resources/schema/manifest-schema#icons)**
- **[App validation guidelines](https://learn.microsoft.com/microsoftteams/platform/concepts/build-and-test/apps-package)**

#### color.png
- **Dimensions** : 192x192 pixels (requis)
- **Format** : PNG 8-bit ou 24-bit
- **Couleurs** : Illimitées
- **Fond** : Transparent recommandé (pas obligatoire)
- **Usage** : Affichage dans Teams (galerie apps, barre latérale)

#### outline.png
- **Dimensions** : 32x32 pixels (requis)
- **Format** : PNG avec canal alpha
- **Couleurs** : **BLANC PUR UNIQUEMENT** (RGB 255,255,255)
- **Fond** : Transparent (alpha=0) obligatoire
- **Contraintes critiques** :
  - ❌ Aucune autre couleur autorisée
  - ❌ Pas de gris, pas de dégradés
  - ❌ Pas de contours colorés
  - ✅ Forme simple et reconnaissable à 32x32
- **Usage** : Affichage en mode sombre et contextes restreints

## 🔍 Décision

### Pipeline de Génération Automatisée (Makefile)

Adoption d'un **Makefile** dans `appPackage/` pour automatiser et standardiser la génération des icônes Teams conformes.

**Architecture du pipeline :**

```
biodecode-logo.png (1024x1024)           biodecode-logo-outline.png (1024x1024, fond noir)
        ↓                                               ↓
    [preprocess]                                [generate_outline]
        ↓                                        (negate + zoom + alpha copy)
biodecode-logo-preprocessed.png                         ↓
        ↓                                           outline.png
    [convert_image]                              (32x32, blanc pur, 195 couleurs)
        ↓
    color.png
    (192x192)
```

### Paramètres de Calibration Optimisés

#### 1. Prétraitement (preprocess)
```makefile
INPUT := biodecode-logo.png
PREPROCESSED := biodecode-logo-preprocessed.png

# Pas de zoom appliqué (copie directe)
cp $(INPUT) $(PREPROCESSED)
```

**Rationale** : L'image source 1024x1024 a déjà les bonnes proportions. Un zoom (testé à 20%, 30%, 40%) dégrade la lisibilité de l'outline.

#### 2. Génération color.png
```makefile
convert $(PREPROCESSED) -resize 192x192 $(COLOR)
convert $(PREPROCESSED) -resize 140x140 -gravity center \
        -background white -extent 192x192 $(COLOR)
```

**Paramètres** :
- Redimensionnement direct à 192x192
- Padding blanc si nécessaire (140x140 → 192x192)
- Préserve les couleurs originales

#### 3. Génération outline.png (CRITIQUE)

**Version v4.0.0 (PNG Haute Résolution Direct)** :
```makefile
convert biodecode-logo-outline.png \
    -negate \                          # 1. Inverser noir→blanc
    -gravity center -crop 70%x70%+0+0 +repage \  # 2. Zoom 30% sur centre
    -resize 32x32 \                    # 3. Resize à dimensions Teams
    -colorspace Gray \                 # 4. Conversion niveaux de gris
    -negate \                          # 5. Re-inverser pour masque alpha
    -background none \                 # 6. Fond transparent
    -alpha copy \                      # 7. Copier intensité → canal alpha
    -fill white -colorize 100% \       # 8. Forcer RGB blanc pur (255,255,255)
    +channel \                         # 9. Libérer canal
    -colorspace sRGB \                 # 10. Conversion finale sRGB
    $(OUTLINE)
```

**Paramètres Critiques (après calibration itérative)** :

| Paramètre | Valeur | Impact | Rationale |
|-----------|--------|--------|-----------|
| **source** | biodecode-logo-outline.png | 🔴 Élevé | PNG haute résolution 1024x1024, fond noir DALL-E optimisé |
| **negate (x2)** | 2 inversions | 🔴 Élevé | 1) Inverser noir→blanc, 2) Créer masque alpha correct |
| **crop** | 70%x70% | 🔴 Élevé | Zoom 30% sur centre pour focus optimal sur figure |
| **alpha copy** | - | 🔴 Élevé | **CRITIQUE**: Copie intensité vers alpha (noir→transparent, blanc→opaque) |
| **fill white colorize 100%** | - | 🔴 Élevé | **CRITIQUE**: Force tous pixels RGB à blanc pur (255,255,255) |
| **colorspace Gray** | Gray | 🔴 Élevé | Conversion niveaux de gris pour meilleur contrôle masque |
| **colorspace sRGB** | sRGB | 🔴 Élevé | Conversion finale pour compatibilité Teams |
| **NO threshold** | - | 🔴 Élevé | **CRITIQUE**: Pas de seuil binaire pour préserver antialiasing (195 couleurs) |

**⚠️ ATTENTION : Antialiasing Obligatoire**

Les spécifications Microsoft Teams **exigent implicitement l'antialiasing** pour des contours lisses. Une image binaire (2 couleurs seulement) produit des contours dentelés inacceptables visuellement.

**Comparaison approches** :
- ❌ **Avec threshold** : 2 couleurs, contours dentelés (aliasing)
- ✅ **Sans threshold** : 195 couleurs, contours lisses (antialiasing conforme)

**Validation antialiasing** :
```bash
identify -verbose outline.png | grep "Colors:"
# Attendu: Colors: 100+ (avec niveaux alpha intermédiaires)
# Rejeté: Colors: 2 (binaire sans antialiasing)
```

### Historique de Calibration

| Itération | Approche | Source | Résultat | Décision |
|-----------|----------|--------|----------|----------|
| v1-v3 | Diverses (SVG, Potrace, etc.) | biodecode-logo.png | Voir historique complet ci-dessous | 🟡 Évolution |
| **v4.0 (ACTUEL)** | **PNG haute résolution direct** | **biodecode-logo-outline.png (fond noir)** | **195 couleurs, 1.2KB, zoom 30%, blanc pur** | ✅ **RETENU** |

**Détails v4.0 - PNG Direct:**
- **Source**: DALL-E génère biodecode-logo-outline.png (1024x1024, fond noir)
- **Workflow simplifié**: Plus de vectorisation SVG, conversion directe PNG→PNG
- **Double négatif**: Technique pour créer masque alpha propre
- **Alpha copy**: Intensité copiée vers canal alpha (noir→transparent)
- **Fill white**: Force RGB blanc pur (255,255,255) sur tous pixels opaques
- **Zoom 30%**: Crop 70%x70% pour focus optimal sur figure centrale
- **Résultat**: 195 couleurs antialiasing, 1.2KB, conformité Teams optimale

### Découverte Critique : Antialiasing

**Analyse de la version originale** (commit initial 0d81269) :
```bash
git show 0d81269:appPackage/outline.png
identify -verbose outline-original.png
```

**Résultats** :
- 23 couleurs différentes avec **pixels semi-transparents**
- 226 pixels blanc opaque (22%)
- 550 pixels transparents (54%)
- **248 pixels SEMI-TRANSPARENTS** avec antialiasing (24%)
- Alpha variable : de 16 à 239 (niveaux intermédiaires)

**Constat** :
Les premières itérations avec `threshold` produisaient des images **binaires** (2 couleurs uniquement : blanc opaque ou transparent) créant des **contours dentelés (aliasing)** au lieu de contours lisses.

**Solution** :
- Supprimer le `threshold` pour préserver les niveaux alpha intermédiaires
- Utiliser filtre **Lanczos** (au lieu de `point`) pour resize avec antialiasing
- Ajuster `contrast-stretch` à 10% (au lieu de 15%) pour préserver subtilités

**Impact** :
- ✅ Contours lisses conformes aux spécifications Microsoft
- ✅ Icône visuellement similaire à la version originale
- ✅ 174 couleurs avec antialiasing vs 2 couleurs binaires

**Analyse des couleurs source** (via ImageMagick) :
```
# ImageMagick pixel enumeration (10 couleurs dominantes):
- Fond clair: #F0ECED (blanc cassé ~94%)
- Bleu clair: #4EA4B3, #1A6D8F
- Vert: #45A03B, #166226, #285046
- Jaune/beige: #DBCD3B
- Orange: #A35E0A
- Vert pâle: #C2DDB3
```

## ✅ Avantages

### Conformité Microsoft
- ✅ outline.png conforme : **blanc pur RGB(255,255,255)** uniquement
- ✅ Dimensions exactes : 192x192 (color) et 32x32 (outline)
- ✅ Transparence correcte : canal alpha vérifié
- ✅ Lisibilité optimisée : détails préservés à 32x32

### Automatisation & Reproductibilité
- ✅ Pipeline Makefile documenté et versionné
- ✅ Génération reproductible sur tout environnement (avec ImageMagick)
- ✅ Validation automatique via `make validate`
- ✅ Nettoyage facile avec `make clean`

### Traçabilité & Maintenance
- ✅ Paramètres documentés avec rationale
- ✅ Historique des itérations de calibration
- ✅ ADR pour référence future
- ✅ Fichier intermédiaire (PREPROCESSED) dans .gitignore

### Qualité & Expérience Utilisateur
- ✅ Icône reconnaissable même à 32x32
- ✅ Contraste optimal en mode sombre
- ✅ Pas de perte de détails critiques
- ✅ Validation via `make check_outline`

## ❌ Inconvénients & Risques

### Dépendances Techniques
- ❌ Nécessite ImageMagick installé (`sudo apt install imagemagick`)
- ❌ Pipeline non portable sur Windows sans WSL/Cygwin
- ⚠️ Versions ImageMagick différentes peuvent donner résultats légèrement différents

### Maintenance
- ❌ Changement du logo source nécessite **recalibration complète**
- ❌ Paramètres (fuzz, threshold) spécifiques à biodecode-logo.png
- ⚠️ Nouvelles couleurs de fond → ajuster `transparent` colors

### Complexité
- ❌ Pipeline multi-étapes peut être difficile à déboguer
- ❌ Compréhension ImageMagick nécessaire pour modifications
- ⚠️ Ratio crop calculé (5.33x) peut surprendre

## 🛠️ Implémentation

### Structure des Fichiers

```
appPackage/
├── Makefile                           # Pipeline génération (NEW)
├── biodecode-logo.png                 # Source 1024x1024 (NEW)
├── biodecode-logo-preprocessed.png    # Intermédiaire (gitignored)
├── color.png                          # 192x192 généré
├── outline.png                        # 32x32 blanc pur généré
├── .gitignore                         # Ignore PREPROCESSED (NEW)
└── manifest.json                      # Référence icons
```

### Commandes Makefile

```bash
# Génération complète
make all              # Génère color.png et outline.png

# Étapes individuelles
make preprocess       # Prépare l'image source
make convert_image    # Génère color.png (192x192)
make generate_outline # Génère outline.png (32x32)

# Validation
make validate         # Valide les deux icônes
make check_outline    # Vérifie outline.png en détail

# Maintenance
make clean            # Supprime fichiers générés
make help             # Affiche l'aide
```

### Vérification Manuelle (après génération)

```bash
# Vérifier dimensions
identify color.png outline.png

# Vérifier outline.png (blanc pur uniquement)
identify -verbose outline.png | grep -E "Colors|Alpha|white"

# Tester dans Teams
# 1. Copier color.png et outline.png dans appPackage/
# 2. Déployer en Sandbox : make deploy (env=sandbox)
# 3. Vérifier affichage dans Teams (mode clair ET sombre)
```

### Prérequis Installation

```bash
# Ubuntu/WSL
sudo apt update
sudo apt install imagemagick

# macOS
brew install imagemagick

# Vérifier installation
convert --version
identify --version
```

## 🔄 Alternatives Considérées

### 1. Génération Manuelle (Rejetée)
**Description** : Utiliser Photoshop/GIMP pour créer icônes manuellement.

**Avantages** :
- Contrôle total sur le résultat
- Pas de dépendances techniques

**Inconvénients** :
- ❌ Non reproductible
- ❌ Erreurs humaines
- ❌ Temps de génération élevé
- ❌ Pas de versioning du processus

**Décision** : ❌ Rejeté - Automatisation prioritaire

### 2. Script Python + Pillow (Considérée)
**Description** : Utiliser Python + PIL/Pillow pour génération.

**Avantages** :
- Multi-plateforme (Windows, macOS, Linux)
- Intégration CI/CD facile
- Manipulations pixel-level précises

**Inconvénients** :
- ⚠️ Dépendance Python + Pillow
- ⚠️ Code plus verbeux que ImageMagick
- ⚠️ Maintenance script Python

**Décision** : 🟡 Alternative viable pour future migration

### 3. Service en Ligne (Rejetée)
**Description** : Utiliser des services comme cloudconvert.com

**Avantages** :
- Pas d'installation locale

**Inconvénients** :
- ❌ Dépendance service externe
- ❌ Pas de versioning du processus
- ❌ Limites API/coûts
- ❌ Sécurité (upload logo)

**Décision** : ❌ Rejeté - Autonomie prioritaire

## 📚 Références

### Documentation Microsoft
- [Teams App Manifest Schema - Icons](https://learn.microsoft.com/microsoftteams/platform/resources/schema/manifest-schema#icons)
- [App Validation Guidelines](https://learn.microsoft.com/microsoftteams/platform/concepts/build-and-test/apps-package)
- [Teams App Package Requirements](https://learn.microsoft.com/microsoftteams/platform/resources/schema/manifest-schema)

### Outils & Technologies
- [ImageMagick Documentation](https://imagemagick.org/script/command-line-processing.php)
- [ImageMagick Convert Options](https://imagemagick.org/script/convert.php)

### ADRs Liés
- [ADR 600](600-DEVOPS-strategie-packaging-certification-teams.md) : Stratégie packaging et certification Teams
- [ADR 604](604-DEVOPS-makefile-orchestration-first.md) : Makefile comme orchestrateur principal

### Projet Source
- [chatbottez-legis-qc](https://github.com/michel-heon/chatbottez-legis-qc) : Pipeline ImageMagick initial adapté

## 📝 Notes d'Implémentation

### Commit Initial
```
feat(packaging): Issue #8 - Generate Teams icons with preprocessing

- Add Makefile adapted from chatbottez-legis-qc
- Implement preprocessing step (no zoom on source)
- Generate color.png (192x192px) from preprocessed source
- Generate outline.png (32x32px, pure white RGB 255,255,255)
- Add validation targets to verify Microsoft Teams compliance
- Install ImageMagick as prerequisite

Pipeline:
1. preprocess: copy source logo (1024x1024)
2. convert_image: generate color.png (192x192)
3. generate_outline: extract outline as pure white (32x32)
   - fuzz 10% (minimal tolerance)
   - threshold 70% (detailed shape)
   - crop 640x640 (ratio 5.33x adjusted)

Refs: Issue #8, ADR 608
```

### Tests de Validation Requis

1. **Validation Technique** :
   ```bash
   make validate
   # Vérifier : Geometry 192x192 et 32x32
   # Vérifier : outline.png Alpha graya(255,0)
   ```

2. **Validation Visuelle** :
   - Afficher outline.png sur fond noir (simuler mode sombre)
   - Vérifier lisibilité à 32x32
   - Confirmer absence de couleurs parasites

3. **Validation Teams** :
   - Déployer en environnement Sandbox
   - Tester affichage dans Teams (mode clair + sombre)
   - Vérifier galerie apps, barre latérale, notifications

4. **Validation Certification** :
   - Soumettre à Microsoft Teams Store
   - Vérifier absence d'erreurs d'icônes
   - Confirmer acceptation certification

## 🔮 Évolutions Futures

### Court Terme (v1.1)
- [ ] Ajouter target `make preview` pour afficher icônes générées
- [ ] Script de validation couleurs (vérifier UNIQUEMENT blanc dans outline.png)
- [ ] Documentation troubleshooting (erreurs ImageMagick courantes)

### Moyen Terme (v2.0)
- [ ] Support multi-logos (différentes marques/produits)
- [ ] Génération icônes adaptatives (différentes tailles)
- [ ] CI/CD automatique (GitHub Actions)
- [ ] Tests unitaires du pipeline

### Long Terme (v3.0)
- [ ] Migration vers Python + Pillow (portabilité Windows)
- [ ] Interface web de prévisualisation
- [ ] Optimisation automatique des paramètres (ML)

## ✍️ Historique des Révisions

| Version | Date | Auteur | Changements |
|---------|------|--------|-------------|
| v1.0.0 | 2026-01-05 | Équipe BioDecode | Version initiale - Calibration fuzz 10% + threshold 70% |
| v1.1.0 | 2026-01-05 | Équipe BioDecode | Ajout approche grayscale + suppression threshold pour antialiasing |
| v4.0.0 | 2026-01-05 | Équipe BioDecode | **PNG Haute Résolution Direct** - Workflow simplifié PNG→PNG, 195 couleurs, zoom 30% |

### v4.0.0 - PNG Haute Résolution Direct (ACTUEL)

#### Nouvelle Méthode: Conversion PNG→PNG Directe
- **Source**: `biodecode-logo-outline.png` (1024x1024, fond noir DALL-E, 224KB)
- **Plus de SVG**: Élimination de la vectorisation SVG intermédiaire (potrace/manuel)
- **Workflow simplifié**: Conversion directe avec ImageMagick uniquement
- **Résultat**: 195 couleurs antialiasing, 1.2KB

#### Technique Double Négatif
- **Étape 1**: `-negate` initial pour inverser fond noir → blanc
- **Étape 2**: Crop 70%x70% (zoom 30% sur centre)
- **Étape 3**: Resize 32x32 + conversion Gray
- **Étape 4**: `-negate` second pour créer masque alpha correct
- **Étape 5**: `-alpha copy` pour copier intensité vers canal alpha
- **Étape 6**: `-fill white -colorize 100%` pour forcer RGB blanc pur

#### Optimisation Zoom
- **Tests progressifs**: 90% (10%), 80% (20%), 70% (30%)
- **Valeur retenue**: **70%x70%** = **zoom 30%** sur centre
- **Résultat**: Focus optimal sur figure Homme de Vitruve

#### Avantages vs v3.0
- ✅ **Workflow plus simple**: Plus besoin de potrace ni SVG
- ✅ **Performance**: Génération plus rapide (une commande vs plusieurs étapes)
- ✅ **Maintenance**: Une seule méthode au lieu de 3 alternatives
- ✅ **Qualité**: 195 couleurs antialiasing (vs 125-198 en v3.0)
- ✅ **Taille optimale**: 1.2KB compact
| v1.2.0 | 2026-01-05 | Équipe BioDecode | Documentation antialiasing obligatoire, analyse version originale, 8 itérations testées |
| v2.0.0 | 2026-01-05 | Équipe BioDecode | Migration vers approche SVG vectorielle (caduceus + ADN), 153 couleurs antialiasing |
| v3.0.0 | 2026-01-05 | Équipe BioDecode | **Homme de Vitruve + Potrace + Stroke épaissi** - Design final optimisé |

### v3.0.0 - Détails des Changements

#### Nouveau Design (Homme de Vitruve)
- **Logo source** : DALL-E avec prompt "Institutional-grade minimalist vector icon inspired by Leonardo da Vinci's Vitruvian Man"
- **Symbolique** : Human-centered knowledge + Biological decoding + Transgenerational structures
- **Fichier** : `biodecode-logo.png` (800x800, JPEG, 138KB)
- **Documentation** : `biodecode-logo-outline.svg.prompt.md`

#### SVG Manuel Raffiné
- **Fichier** : `biodecode-logo-outline.svg` (v3: 56 lignes vs v2: 42 lignes)
- **Éléments ajoutés** :
  - Double position bras (horizontal + diagonal)
  - Double position jambes (vertical + écarté)
  - Carré complet (vs coins uniquement)
  - Détails anatomiques (cou, épaules, hanches, pieds)
  - Lignes de construction subtiles (géométrie sacrée)
- **3 épaisseurs de traits** :
  - `main` : 3.0px (vs 2.0px) - +50%
  - `detail` : 2.5px (vs 1.5px) - +67%
  - `thin` : 1.8px (vs 1.0px) - +80%
- **Résultat** : 198 couleurs antialiasing, **opacité 99%** (vs 33%), 1.6KB

#### Potrace Integration
- **Outil** : potrace 1.16 installé via apt
- **Commande Makefile** : `make trace_outline`
- **Options optimisées** :
  ```bash
  potrace -s -t 50 -a 2.0 -O 2.0 --tight -W 32 -H 32
  ```
- **Résultat** : `biodecode-logo-traced.svg` (337 lignes, 24KB, simplification agressive)
- **Commande génération** : `make generate_outline_from_traced`
- **Alternative** : 125 couleurs antialiasing, 1.3KB

#### Ajustement Zoom color.png
- **Ancienne valeur** : crop 512x512 (~2x zoom)
- **Tests progressifs** :
  - 570x570 (~1.8x) - trop zoomé
  - 627x627 (~1.6x) - encore trop
  - **660x660 (~1.55x)** - ✅ optimal
- **Résultat** : Meilleur cadrage, contexte visible autour de la figure

#### 3 Méthodes de Génération

| Méthode | Commande | Source | Antialiasing | Taille | Opacité | Contrôle |
|---------|----------|--------|--------------|--------|---------|----------|
| **SVG Potrace** (⭐ DÉFAUT) | `make generate_outline` | biodecode-logo-traced.svg (auto) | 125 couleurs | 1.3KB | - | ⭐⭐⭐⭐ |
| **SVG Manuel** | `make generate_outline_manual` | biodecode-logo-outline.svg | 198 couleurs | 1.6KB | 99% | ⭐⭐⭐⭐⭐ |
| **Legacy ImageMagick** | `make generate_outline_legacy` | bitmap processing | 97 couleurs | 808B | - | ⭐⭐ |

**Méthode par défaut**: SVG Potrace - Workflow automatique et reproductible depuis biodecode-logo.png, idéal pour production standard.

**Recommandation qualité maximale**: `make generate_outline_manual` - Contrôle design total, opacité optimale 99%, meilleur rendu visuel.

#### Améliorations Visibilité Teams
- **Problème identifié** : Outline.png apparaissait "pâlotte" dans Teams
- **Cause** : Opacité maximale 33% (alpha 86/255)
- **Solution** : Stroke-width augmenté de 50-80%
- **Résultat** : Opacité 99% (alpha 253/255) - **3x plus visible**

#### Documentation
- **Nouveau fichier** : `appPackage/README.md` (guide complet de génération)
- **Sections** :
  - Commandes Makefile expliquées
  - Comparaison des 3 approches
  - Design symbolique (Homme de Vitruve)
  - Configuration technique détaillée
  - Workflow complet
  - Historique des versions

#### Système de Backup
- **Conservation** : 10 versions historiques (*.1.png à *.10.png)
- **Commandes** : `make backup`, `make history`
- **Automatique** : Backup avant chaque génération

---

**Mots-clés** : `teams`, `packaging`, `icons`, `imagemagick`, `certification`, `outline`, `color`, `calibration`, `makefile`, `devops`

**Catégorie TAXONOMY** : DEVOPS (600-699)
