# Introduction à la collecte des données

Un SIEM ne vaut que par les données qu'il reçoit. La **collecte** consiste à faire entrer dans Splunk les journaux des systèmes, applications et équipements réseau. Ce module met en pratique les différentes méthodes, d'abord en local sur le serveur Splunk, puis à distance.

---

## 1. Le parcours d'une donnée

| Étape | Fichier | Rôle |
|:--|:--|:--|
| Collecte | `inputs.conf` | **Quoi** lire |
| Interprétation | `props.conf` | **Comment** découper et dater |
| Transformation | `transforms.conf` | Masquer, router, filtrer |
| Indexation | `indexes.conf` | **Où** stocker |
| Recherche | SPL | Exploiter |

---

## 2. Les sources

| Source | Exemple |
|:--|:--|
| Linux | `/var/log/auth.log`, `/var/log/syslog` |
| Windows | Journaux d'événements (Security, System), Sysmon |
| Web | Apache `access.log`, Nginx `error.log` |
| Réseau | Pare-feu, routeurs, switchs (Syslog) |
| Applications | Fichiers `.log` |

---

## 3. Les méthodes

| Méthode | Stanza | Usage |
|:--|:--|:--|
| Surveiller un **fichier** | `[monitor:///chemin/fichier]` | Logs écrits sur le disque |
| Surveiller un **dossier** | `[monitor:///chemin/dossier]` | Plusieurs fichiers, nouveaux fichiers détectés |
| Recevoir du **réseau** | `[udp://514]`, `[tcp://…]` | Équipements qui envoient en Syslog |
| **Universal Forwarder** | `[splunktcp://9997]` côté Indexer | Machines distantes : **méthode standard** |

| Collecte | Principe |
|:--|:--|
| **Locale** | Splunk lit les fichiers de **sa propre machine** (fiches 02 à 04) |
| **Distante** | Un **forwarder** lit sur la machine source et envoie à l'Indexer en TCP 9997 (module 06) |

---

> [!TIP]
> **À retenir**
> - Collecte : **`inputs.conf`** ; interprétation : `props.conf` ; stockage : `indexes.conf`.
> - Méthodes : fichier, dossier, réseau (Syslog), **Universal Forwarder** (standard en production).
