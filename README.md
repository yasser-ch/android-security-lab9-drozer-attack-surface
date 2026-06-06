# 🔍 Lab 9 : Analyse de Surface d'Attaque Android avec Drozer

## Repo Name : `android-security-lab9-drozer-attack-surface`

---

## Objectif

Réaliser un **audit défensif** de la surface d'attaque d'une application Android en utilisant **Drozer** pour identifier les composants exposés, évaluer les risques de configuration et proposer des remédiations conformes aux standards OWASP MASVS.

---

## Objectifs Pédagogiques

- Maîtriser Drozer pour l'analyse de sécurité Android
- Identifier les composants Android exposés et leurs vulnérabilités
- Évaluer les risques liés aux composants mal configurés
- Documenter méthodiquement les résultats d'un audit
- Proposer des remédiations conformes à OWASP MASVS

---

## ⚠️ Contexte & Périmètre (Obligatoires)

- Analyses effectuées **uniquement** sur l'émulateur contrôlé
- Application testée spécifiquement conçue pour ce lab
- Aucune donnée réelle manipulée
- Techniques **strictement défensives** (analyse, non-exploitation)

---

## Architecture du Lab

```
PC Hôte
   │
   │  ADB
   ▼
Émulateur Android ←→ Application de test + Agent Drozer
   │
   ▼
Drozer Console (PC Hôte)
```

---

## Prérequis

| Outil | Usage |
|-------|-------|
| Android Studio (4.0+) | AVD Manager |
| ADB | Communication avec l'émulateur |
| Drozer | Console d'analyse |
| Agent Drozer (.apk) | Installé sur l'émulateur |
| VulnerableApp.apk | Application cible du lab |

**Vérification de l'environnement :**
```bash
adb version        # Android Debug Bridge version 1.0.xx
adb devices        # emulator-5554 device
drozer             # Affichage de l'aide Drozer
```

---

## Étape 1 — Configuration de l'Environnement

```bash
# Installer l'agent Drozer sur l'émulateur
adb install drozer-agent.apk

# Installer l'application vulnérable
adb install VulnerableApp.apk

# Configurer le port forwarding
adb forward tcp:31415 tcp:31415
```

**Sur l'émulateur :**
- Ouvrir l'application **Drozer Agent**
- Activer l'option **"Embedded Server"**

**Checkpoints :**
- [ ] Émulateur en cours d'exécution
- [ ] Agent Drozer installé et serveur activé
- [ ] VulnerableApp installée
- [ ] Port forwarding configuré

---

## Étape 2 — Connexion et Validation

```bash
# Lancer la console Drozer
drozer console connect
```

```
dz> device                  # Informations sur l'appareil
dz> list                    # Modules disponibles
dz> run information.device  # Version Android de l'émulateur
```

**Checkpoints :**
- [ ] Console Drozer connectée
- [ ] Commandes Drozer fonctionnelles
- [ ] Informations appareil affichées

---

## Étape 3 — Cartographie des Composants Exposés

```
# Lister toutes les applications
dz> run app.package.list

# Localiser l'application vulnérable
dz> run app.package.list -f vulnerable

# Informations détaillées
dz> run app.package.info -a com.example.vulnerableapp

# Composants exposés
dz> run app.activity.info  -a com.example.vulnerableapp
dz> run app.service.info   -a com.example.vulnerableapp
dz> run app.broadcast.info -a com.example.vulnerableapp
dz> run app.provider.info  -a com.example.vulnerableapp
```

### Tableau Récapitulatif des Composants

| Type | Nom | Exporté | Protection |
|------|-----|---------|-----------|
| Activity | LoginActivity | ✅ Oui | ❌ Aucune |
| Activity | UserProfileActivity | ✅ Oui | Permission |
| Service | DataSyncService | ✅ Oui | ❌ Aucune |
| Receiver | BootReceiver | ✅ Oui | ❌ Aucune |
| Provider | UserDataProvider | ✅ Oui | Lecture/Écriture |

---

## Étape 4 — Vérification des Protections

```
# Manifeste complet
dz> run app.package.manifest com.example.vulnerableapp

# Intent-filters par activité
dz> run app.activity.info -a com.example.vulnerableapp -i

# Permissions des Content Providers
dz> run app.provider.info -a com.example.vulnerableapp -p

# URIs accessibles
dz> run scanner.provider.finduris -a com.example.vulnerableapp
dz> run app.provider.finduri com.example.vulnerableapp
```

**Checkpoints :**
- [ ] Permissions du manifeste analysées
- [ ] Intent-filters identifiés
- [ ] Protections des Content Providers vérifiées
- [ ] Faiblesses documentées

---

## Étape 5 — Analyse des Risques

| Composant | Risque | Scénario d'abus |
|-----------|--------|----------------|
| Activity exportée sans protection | Accès non autorisé à des écrans sensibles | Lancer directement une activité interne, contournant l'authentification |
| Service exporté sans protection | Exécution de fonctionnalités sensibles | Démarrer un service pour effectuer des opérations privilégiées |
| Broadcast Receiver exporté | Déclenchement d'actions non autorisées | Envoyer des intents malveillants |
| Content Provider mal protégé | Accès non autorisé aux données | Lire ou modifier des données sensibles |
| Permissions insuffisantes | Protection inadéquate | Composants accessibles malgré la protection |

---

## Étape 6 — Collecte de Preuves

```
/preuves/
  /activities/
    - exported_activities.txt
    - activity_risks.md
  /services/
    - exported_services.txt
    - service_risks.md
  /receivers/
    - exported_receivers.txt
    - receiver_risks.md
  /providers/
    - exported_providers.txt
    - provider_risks.md
  /manifest/
    - manifest_analysis.md
```

**Pour chaque composant documenter :**
- Nom complet
- État d'exportation
- Protections en place
- Risques identifiés
- Référence OWASP

---

## Tableau de Triage

| ID | Composant | Vulnérabilité | Confiance | Sévérité | Impact | Recommandation | Statut |
|----|-----------|--------------|-----------|---------|--------|---------------|--------|
| V1 | LoginActivity | Exportée sans protection | Élevée | 🔴 Élevée | Contournement d'authentification | `exported=false` | À corriger |
| V2 | UserDataProvider | URI sans permission | Élevée | 🔴 Critique | Fuite de données utilisateur | Ajouter permissions R/W | À corriger |
| V3 | DataSyncService | Service sans validation | Moyenne | 🟡 Moyenne | Synchronisation non autorisée | Valider les intents | À corriger |
| V4 | BootReceiver | Receiver sans validation | Élevée | 🟢 Faible | Déclenchement au démarrage | Valider les intents | À surveiller |
| V5 | UserProfileActivity | Permission faible | Élevée | 🟡 Moyenne | Accès données utilisateur | Permission niveau supérieur | À corriger |

---

## Mapping OWASP MASVS

| ID | Vulnérabilité | Référence MASVS | Description |
|----|--------------|----------------|-------------|
| V1 | Activities exportées | MSTG-PLATFORM-1 | N'exposer que les composants nécessaires |
| V2 | Content Providers | MSTG-STORAGE-2 | Protéger les données sensibles stockées |
| V3 | Services exportés | MSTG-PLATFORM-2 | Valider les entrées externes |
| V4 | Broadcast Receivers | MSTG-PLATFORM-3 | Valider les intents reçus |
| V5 | Permissions faibles | MSTG-AUTH-1 | Mécanismes d'authentification robustes |

---

## Remédiations

### 1. Activities exportées
```xml
<!-- Désactiver l'export des activités internes -->
<activity android:name=".UserProfileActivity" android:exported="false" />
```

### 2. Content Providers
```xml
<!-- Ajouter une permission -->
<provider
    android:name=".UserDataProvider"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.READ_USER_DATA" />

<!-- Déclarer la permission -->
<permission
    android:name="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:protectionLevel="signature" />
```

### 3. Services
```xml
<!-- Désactiver l'export ou ajouter permission -->
<service
    android:name=".DataSyncService"
    android:exported="false" />
```

```java
// Valider les intents dans onStartCommand
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    if (intent == null || !isValidIntent(intent)) {
        stopSelf();
        return START_NOT_STICKY;
    }
    // Suite...
}
```

### 4. Broadcast Receivers
```xml
<receiver
    android:name=".BootReceiver"
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

---

## Template de Rapport Final

```markdown
# Rapport d'Audit de Sécurité — Application Android

## Informations Générales
- Application : VulnerableApp
- Package : com.example.vulnerableapp
- Version : 1.0
- Date d'audit : [DATE]
- Auditeur : [NOM]

## Résumé Exécutif
[Résumé des principales découvertes et de leur impact]

## Méthodologie
- Analyse statique du manifeste Android
- Cartographie des composants exposés avec Drozer
- Vérification des protections en place
- Analyse des risques potentiels

## Découvertes Principales
[3-5 vulnérabilités les plus critiques]

## Recommandations Prioritaires
[3-5 recommandations les plus importantes]

## Annexes
- Annexe A : Tableau de triage complet
- Annexe B : Captures d'écran des preuves
- Annexe C : Mapping OWASP MASVS
```

---

## Checklist de Fin d'Audit

```
## Conformité de l'audit
- [ ] Toutes les étapes du lab suivies
- [ ] Tous les composants Android analysés
- [ ] Tableau de triage complet
- [ ] Remédiations spécifiques et applicables
- [ ] Mapping OWASP MASVS correct

## Absence de données sensibles
- [ ] Aucune donnée utilisateur réelle
- [ ] Aucun mot de passe ou clé
- [ ] Captures d'écran sans infos sensibles

## Qualité du rapport
- [ ] Rapport bien structuré
- [ ] Vulnérabilités clairement expliquées
- [ ] Recommandations précises et actionnables
```

---

## Barème

| Critère | Points | Description |
|---------|--------|-------------|
| Traçabilité | 4 | Documentation complète et méthodique |
| Cartographie | 4 | Identification exhaustive des composants |
| Triage | 3 | Priorisation pertinente des vulnérabilités |
| Mapping OWASP | 3 | Correspondance correcte avec MASVS |
| Remédiations | 4 | Qualité et applicabilité des solutions |
| Qualité du rapport | 2 | Structure, clarté, professionnalisme |
| **Total** | **20** | |

---

## Référence du Lab

- **Numéro du lab :** 9 (Sécurité Android)
- **Titre :** Analyse de Surface d'Attaque Android avec Drozer
- **Outil principal :** Drozer
- **Application cible :** VulnerableApp (lab pédagogique)
- **Concepts clés :** Surface d'attaque, composants exportés, intent security, OWASP MASVS
