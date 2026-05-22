# 🤖 android-ios-master — Skill Claude.ai

> Un skill pour Claude qui transforme ton assistant IA en **expert mobile senior** — Android et iOS — avec toutes les bonnes pratiques, les obligations légales, et les outils pros intégrés.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue.svg)
![Claude.ai](https://img.shields.io/badge/Claude.ai-Skill-orange.svg)

---

## ✨ Ce que ça fait

Une fois installé, Claude applique automatiquement ces règles sur **tous tes projets mobile** :

### 🌍 Règles générales (tous projets)
| Règle | Description |
|---|---|
| 📋 `PROJECT.md` auto | Résumé + arborescence générés au démarrage du projet |
| ✏️ Patch, jamais réécriture | `str_replace` en priorité — jamais le fichier entier réécrit |
| 💬 Commentaires | Chaque fonction et bloc complexe documenté |
| 🗑️ Confirmation avant suppression | Claude demande avant de supprimer quoi que ce soit |
| 📦 Dépendances justifiées | Chaque nouvelle lib signalée + justifiée |
| 🌐 Cohérence de langue | Pas de mélange FR/EN dans le même fichier |

### 🤖 Android (APK / Play Store)
| Règle | Description |
|---|---|
| 🔐 Permissions justifiées | Aucune permission sans raison, runtime uniquement |
| 🧹 ktlint | Linter Kotlin configuré + hook pre-commit auto |
| ⚙️ GitHub Actions | Workflow CI/CD généré sur demande (debug + release signée) |
| ⚖️ `LEGAL_CHECKLIST.md` | RGPD, Data Safety Play Store, IARC — checklist auto |
| 🛡️ Sécurité | HTTPS forcé, EncryptedSharedPreferences, ProGuard, clés API protégées |
| 🔑 Keystore | Avertissement de sauvegarde systématique |

### 🍎 iOS (IPA / App Store)
| Règle | Description |
|---|---|
| 📝 `NSUsageDescription` | Tableau complet des clés Info.plist pour chaque permission |
| 🧹 SwiftLint | Linter Swift configuré + Build Phase Xcode auto |
| 🔒 Privacy Manifest | `PrivacyInfo.xcprivacy` obligatoire depuis 2024 |
| 📊 ATT | App Tracking Transparency configuré avant les SDKs publicitaires |
| ⚖️ `LEGAL_CHECKLIST.md` | RGPD, DSA (UE), Nutrition Label App Store — checklist auto |
| 🛡️ Sécurité | Keychain, ATS, clés API protégées, SSL obligatoire |
| 🔑 Certificats | Avertissement sur la sauvegarde des .p12 + provisioning |
| ✈️ TestFlight | Rappel de tester avant soumission App Store |

---

## 📦 Installation

**1.** Télécharge le fichier `android-ios-master.skill`

**2.** Va sur [claude.ai](https://claude.ai) → **Paramètres** → **Skills**

**3.** Clique **"Installer un skill"** et glisse le fichier `.skill`

**4.** C'est tout. Claude applique les règles automatiquement sur tous tes projets. ✅

---

## ⚙️ Compilation automatique avec GitHub Actions

Le skill inclut un template GitHub Actions prêt à l'emploi pour **compiler et distribuer ton APK Android automatiquement**.

### Comment ça fonctionne

```
git push              →  build Debug APK  →  artifact dispo 7 jours sur GitHub
git tag v1.0.0        →  build Release    →  APK signé + GitHub Release créée automatiquement
git push origin v1.0.0
```

### Mise en place en 3 étapes

**Étape 1 — Demande le fichier à Claude**
```
"Génère le fichier GitHub Actions pour mon projet Android"
```
Claude crée automatiquement `.github/workflows/build.yml` adapté à ton projet.

**Étape 2 — Configure les secrets GitHub**

Va dans ton repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret | Comment l'obtenir |
|---|---|
| `KEYSTORE_BASE64` | `base64 -w 0 mykeystore.jks` dans ton terminal |
| `KEY_ALIAS` | l'alias choisi à la création du keystore |
| `KEYSTORE_PASSWORD` | mot de passe du keystore |
| `KEY_PASSWORD` | mot de passe de la clé |

> ⚠️ **Ne jamais committer ton keystore dans le repo.** Le workflow le récupère uniquement depuis les secrets GitHub.

**Étape 3 — Push et c'est parti**
```bash
git add .github/workflows/build.yml
git commit -m "ci: ajout GitHub Actions"
git push
```

### Ce que le workflow fait exactement

```yaml
# Sur chaque push / PR → master ou main
✅ Vérification ktlint        (le build échoue si code sale)
✅ Build Debug APK
✅ Upload artifact GitHub      (dispo 7 jours)

# Sur chaque tag v*
✅ Build Release APK
✅ Signature avec le keystore  (depuis les secrets GitHub)
✅ Création GitHub Release     (APK signé en pièce jointe)
```

### Créer une release

```bash
git tag v1.0.0
git push origin v1.0.0
```
→ GitHub Actions compile, signe, et publie la release automatiquement. Tes utilisateurs peuvent télécharger l'APK directement depuis la page Releases de ton repo.

---

## 📋 Fichiers générés automatiquement

| Fichier | Quand | Contenu |
|---|---|---|
| `PROJECT.md` | Tout nouveau projet | Description, stack, arborescence, commandes |
| `LEGAL_CHECKLIST.md` | Projet Android ou iOS | Toutes les cases légales à cocher |
| `.swiftlint.yml` | Projet iOS | Config SwiftLint prête à l'emploi |
| `.github/workflows/build.yml` | Sur demande (Android) | CI/CD GitHub Actions complet |
| Hook `pre-commit` | Projet Android | ktlint lancé avant chaque commit |

---

## 🚀 Exemples d'utilisation

```
"Crée un nouveau projet Android avec Jetpack Compose"
→ PROJECT.md + ktlint configuré + LEGAL_CHECKLIST.md générés

"Ajoute la permission caméra"
→ Justification demandée, ajout au Manifest avec commentaire

"Je veux compiler mon APK automatiquement sur GitHub"
→ .github/workflows/build.yml généré et expliqué

"Crée un nouveau projet iOS SwiftUI"
→ PROJECT.md + SwiftLint + LEGAL_CHECKLIST.md avec Privacy Manifest
```

---

## ⚠️ Prérequis

- Un compte [Claude.ai](https://claude.ai) (gratuit ou Pro)
- Pour Android : Android Studio + Gradle
- Pour iOS : Xcode 15+ (Mac uniquement)
- Pour GitHub Actions : un repo GitHub + un keystore Android

---

## 📄 Licence

Ce projet est sous licence **MIT** — libre d'utilisation, modification et distribution.
Voir le fichier [LICENSE](LICENSE) pour les détails.

---

*Skill créé avec ❤️ — compatible Claude Sonnet 4*
