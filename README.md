# LAB 2 : Rooting Android

## 🎯 Mission & Objectifs Pédagogiques
L'objectif central de ce laboratoire est de décrypter les mécanismes du **rooting**, d'en identifier les impacts systémiques, de maîtriser les outils de traçabilité et de garantir la réversibilité de l'environnement de test.

> [!NOTE]
> **Perspective Éducative** : Le "rooting" est le pendant Android du "jailbreak" iOS ou de l'acquisition des privilèges "Administrateur" sous Windows. Il consiste à s'arroger les droits les plus élevés (Super-utilisateur) sur la hiérarchie du système.

---

## ⚖️ Charte d'Éthique et de Sécurité
Pour garantir l'intégrité de vos données et la pérennité de votre matériel, les règles suivantes sont impératives :
*   **Environnement Confiné** : Utilisation exclusive d'applications de test et d'un laboratoire dédié.
*   **Données Non-Réelles** : Manipulation de données fictives uniquement.
*   **Périmètre Strict** : Aucune donnée ne doit s'extraire de l'espace de test.

**Analyse de Risque** : Le non-respect de ces protocoles expose vos informations personnelles à des compromissions majeures ou pourrait entraîner des dommages matériels irréversibles (brick) sur vos appareils personnels.

---

## 🛠️ Validation de l'Écosystème
Avant toute manipulation, assurez-vous de la disponibilité des outils :
```bash
adb devices
```
La sortie doit confirmer la présence de votre **AVD** en état "device".

> [!TIP]
> **Note pour les Novices** : L'**ADB (Android Debug Bridge)** est l'interface pivot permettant d'orchestrer la communication entre votre station de travail et l'appareil Android. En cas d'échec, vérifiez l'instanciation de l'émulateur et la configuration du SDK.

---

## 🚀 Étape 1 : Acquisition des Privilèges (Rooting de l'AVD)
**Justification** : Opérer dans un environnement privilégié mais éphémère pour disséquer l'impact du root sur les contrôles d'intégrité.

**Fondamentaux Techniques** : Un système "rooté" lève les barrières de protection natives. Imaginez détenir le passe-partout universel d'un complexe sécurisé, accédant aux zones les plus critiques.

### Prérequis
- AVD opérationnel.
- Connexion ADB établie.

### Protocole de Rooting (Émulateur uniquement)
```bash
emulator -avd NOM_AVD -writable-system
adb root                # Élévation des privilèges du serveur adb
adb remount             # Montage de /system en mode Lecture/Écriture
```

**Diagnostic des Sorties** :
*   `adb shell id` : La mention `uid=0(root)` valide l'acquisition des droits super-utilisateur.
*   `adb shell getprop ro.boot.verifiedbootstate` : Un état "orange" ou "yellow" signale une rupture d'intégrité.

---

## 📋 Étape 2 : Définition du Périmètre (Audit Readiness)
Un audit rigoureux nécessite une fiche périmètre structurée dans votre rapport :
1.  **Application** : [Nom + Version]
2.  **Infrastructure** : [AVD / Device Laboratoire]
3.  **Cible** : Analyse de l'impact du rooting.
4.  **Nature des Données** : Fictives / Synthétiques.
5.  **Connectivité** : Réseau de test isolé.

**Enjeux Stratégiques** : Sans un périmètre délimité, l'audit perd sa valeur technique et légale. C'est le cadre qui protège l'auditeur et la structure auditée.

---

## 🧹 Étape 3 : Instanciation d'un Environnement Vierge
Préparez un AVD "propre" via Android Studio (Device Manager).
*   **Impératif** : Aucun compte personnel synchronisé.
*   **Validation** : `adb devices`.

> [!CAUTION]
> **Analogie de la Contamination** : Tester sur un environnement déjà utilisé fausse les résultats, tel un chercheur opérant dans une boîte de Pétri contaminée par des résidus antérieurs.

---

## 📦 Étape 4 : Déploiement de l'Application Cible
```bash
adb install app-debug.apk
```
*   **Astuce** : Le bouton "Run" d'Android Studio facilite le déploiement, mais la ligne de commande offre une granularité indispensable à l'automatisation des tests.

---

## 🎭 Étape 5 : Scénarisation des Tests
Établissez des parcours utilisateurs (scénarios) reproductibles :
- Navigation vers l'écran d'accueil.
- Exécution d'une recherche d'item.
- Consultation d'une fiche détaillée.

---

## 📚 Fondements Théoriques de la Sécurité Android

### Architecture de Sécurité (Modèle de l'Oignon)
La protection Android repose sur plusieurs couches interdépendantes :
- **Sandboxing** : Isolation hermétique de chaque application.
- **Permissions** : Contrôle d'accès granulaire aux ressources sensibles.
- **Intégrité Globale** : Protection contre les modifications non autorisées du noyau.

### Verified Boot (La Sentinelle)
Le **Verified Boot** garantit que le code exécuté provient d'une source de confiance.
- **Chain of Trust** : Série de vérifications où chaque composant valide l'authenticité du suivant.
- **Urgence de l'Intégrité** : Si le démarrage est compromis, toutes les barrières de sécurité logicielles peuvent être contournées.

---

## 🛡️ AVB (Android Verified Boot)
L'AVB (Version 2.0) est l'évolution moderne du Verified Boot, intégrant une protection **Anti-Rollback** cruciale (empêchant l'exploitation de failles corrigées via un retour en arrière).
```bash
fastboot getvar avb_boot_state
```

---

## ⚠️ Matrice de Risques et Mesures Défensives

### Risques Majeurs en Laboratoire
- **Concluions Biaisées** : Intégrité non garantie faussant l'analyse.
- **Exposition Externe** : Surface d'attaque accrue si l'appareil quitte le labo.
- **Fuite de Confidentialité** : Risque si des comptes réels sont utilisés.
- **Instabilité Systémique** : Résultats non reproductibles.

### Mesures de Remédiation (Best Practices)
- **Isolation Réseau** : Prévenir toute communication incontrôlée.
- **Wipe Post-Séance** : Réinitialisation (Snapshots) pour effacer toute trace.
- **Traçabilité Rigoureuse** : Horodatage, captures d'écran et logs (`adb logcat`).

---

## 🏁 Synthèse des Commandes & Dépannage
```bash
# Séquence de rooting rapide
adb root && adb remount
adb shell id
adb shell "su -c id"

# Journalisation de preuve
adb logcat -d | tail -n 200 > logcat_root_check.txt
```

> [!WARNING]
> **Troubleshooting** : Si `adb root` échoue sur un build de production ("adbd cannot run as root"), utilisez impérativement une image "Google APIs" ou un appareil de laboratoire déverrouillé.

---

# Realise par :
Niama Naftaoui