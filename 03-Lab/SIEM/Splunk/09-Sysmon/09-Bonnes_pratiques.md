# Bonnes pratiques Sysmon

Sysmon est très puissant, mais mal configuré il produit soit trop peu d'informations, soit un volume ingérable. Cette fiche résume les règles pour un déploiement utile et maîtrisé.

---

## 1. Configuration

| Pratique | Pourquoi |
|:--|:--|
| Partir d'une configuration **communautaire** (SwiftOnSecurity, sysmon-modular) | Exclusions du bruit Windows déjà faites |
| **Versionner** la configuration (Git) | Savoir ce qui a changé et revenir en arrière |
| Adapter les **exclusions** à son environnement (antivirus, EDR, outils d'administration) | Réduire le bruit légitime propre au parc |
| Ajouter des règles ciblées (accès à `lsass.exe`, Event 10) | Couvrir les techniques prioritaires |
| Vérifier la **compatibilité** `schemaversion` / version de Sysmon | Éviter un échec de chargement |

---

## 2. Volume et performance

| Pratique | Pourquoi |
|:--|:--|
| Limiter les Events **3**, **7** et **22** aux cas utiles | Ce sont les plus volumineux |
| Surveiller le volume par Event ID dans Splunk | Repérer une règle trop large |
| Agrandir le journal Sysmon (`wevtutil sl Microsoft-Windows-Sysmon/Operational /ms:268435456`) | Ne pas perdre d'événements en cas de coupure de la collecte |

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"
| timechart span=1h count by SysmonEventCode
```

---

## 3. Déploiement et collecte

| Pratique | Pourquoi |
|:--|:--|
| Déployer Sysmon et sa configuration par **GPO** ou outil de déploiement | Configuration homogène sur tout le parc |
| Collecter en **XML** (`renderXml = true`) dans un index dédié (`sysmon` ou `windows`) | Champs complets et recherches ciblées |
| Installer le **TA Sysmon**, ou des extractions `props.conf` | Champs disponibles sans `rex` à chaque recherche |
| Donner au forwarder le droit de lire le canal (**Event Log Readers**) | Éviter `errorCode=5` |

---

## 4. Surveiller Sysmon lui-même

Un attaquant peut **arrêter** Sysmon ou **modifier** sa configuration pour devenir invisible.

| Signe | Source |
|:--|:--|
| Service Sysmon arrêté | Event Sysmon **4** (changement d'état), System **7036** |
| Configuration modifiée | Event Sysmon **16** |
| Poste qui n'envoie plus d'événements Sysmon | `\| tstats latest(_time) where index=windows source=*Sysmon* by host` |

---

> [!TIP]
> **À retenir**
> - Configuration **communautaire**, **versionnée** et adaptée au parc.
> - Maîtriser le volume des Events **3, 7, 22** ; agrandir le journal Sysmon.
> - Surveiller Sysmon lui-même : Events **4** et **16**, et les postes devenus muets.
