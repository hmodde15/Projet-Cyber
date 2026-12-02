# Section 22 — Alerting and Monitoring

La **surveillance** observe en continu l'état, les performances et les événements des systèmes ; l'**alerting** prévient les bonnes personnes quand une condition anormale apparaît. C'est le cœur du travail en SOC. Cette section couvre les baselines, la collecte et la corrélation des journaux (**SIEM**), la réponse aux alertes, **SNMP**, **SCAP**, l'analyse des flux réseau (**NetFlow**, **Zeek**) et la vue unifiée (*single pane of glass*).

---

## 1. Surveiller et définir une référence

| Surveillance | Objet | Exemples |
|:--|:--|:--|
| **System** | Ressources d'un système | CPU, mémoire, disque, processus |
| **Application** | Logiciels | Temps de réponse, erreurs, transactions |
| **Infrastructure** | Physique et virtuelle | Serveurs, VM, réseau, stockage |

Une **baseline** décrit le comportement **habituel** : elle permet de repérer les **écarts**, d'anticiper les problèmes et de distinguer une variation normale d'une anomalie. Elle doit être **mise à jour** quand l'environnement change. Un écart est un **signal à examiner**, pas une preuve d'incident.

---

## 2. Les activités de surveillance

| Activité | Rôle |
|:--|:--|
| **Log aggregation** | Centraliser les journaux pour rechercher, **corréler**, investiguer, auditer |
| **Alerting** | Notifier (e-mail, SMS, application, ticket) quand une condition est remplie |
| **Scanning** | Vulnérabilités et conformité de configuration (Nessus, OpenVAS, Qualys) |
| **Reporting** | Synthèses et rapports détaillés |
| **Archiving** | Conservation **longue** des journaux, protégée contre l'accès et la modification |

Événements à surveiller : échecs de connexion répétés, **changements de privilèges**, connexions réseau suspectes, **changements de configuration**, interruptions.

> [!WARNING]
> Trop d'alertes mal réglées provoquent la **fatigue d'alerte** : les vraies alertes sont noyées et ignorées. D'où l'**alert tuning**.

---

## 3. Répondre aux alertes

| Étape | Action |
|:--|:--|
| **Investigate** | Collecter le contexte : vrai ou faux positif ? |
| **Escalate** | Transmettre au bon niveau ou à la bonne équipe |
| **Initiate action** | Ticket, procédure d'incident, mesure autorisée |
| **Document** | Décisions, preuves, actions |

| Notion | Définition |
|:--|:--|
| **Remediation** | Résoudre le problème : correctif, reconfiguration, correction de règle ou de permission |
| **Quarantine** | **Isoler** temporairement un appareil, un fichier ou un compte suspect pour limiter la propagation et permettre l'analyse |
| **Validation** | **Vérifier** que la remédiation a fonctionné : rescan, version installée, tests, métriques |
| **Alert tuning** | Ajuster seuils, filtres, règles et fenêtres pour réduire les **faux positifs** sans créer de **faux négatifs** |

---

## 4. SNMP

**SNMP** supervise les équipements réseau : disponibilité, utilisation des interfaces, événements.

| Élément | Rôle |
|:--|:--|
| **Manager** | Système de supervision qui interroge et reçoit les notifications |
| **Agent** | Composant de l'équipement qui expose les données |
| **MIB** (*Management Information Base*) | **Structure** hiérarchique des données gérables |
| **OID** (*Object Identifier*) | **Identifiant** unique d'une donnée dans la MIB |
| **Get** | Le manager **lit** une valeur (port 161) |
| **Trap** | L'équipement **envoie spontanément** une alerte (port 162) |

| Version | Sécurité |
|:--|:--|
| **SNMPv1** | Chaîne de communauté **en clair** |
| **SNMPv2c** | Toujours des communautés en clair |
| **SNMPv3** | **Authentification** et **chiffrement** : à utiliser |

---

## 5. Le SIEM

Un **SIEM** **centralise** et **corrèle** les événements de sources variées pour détecter les comportements suspects et faciliter l'investigation (Splunk Enterprise Security, Elastic Security, ArcSight, IBM QRadar).

| Sources | Exemples de corrélation |
|:--|:--|
| Serveurs, postes, pare-feu, réseau, bases, applications, VPN, EDR, IDS/IPS, DLP, scanners, sécurité physique | **Échecs de connexion suivis d'un succès** ; transfert volumineux inhabituel ; modification de permissions ; activité anormale d'un compte |

| Collecte | Principe |
|:--|:--|
| **Agent-based** | Agent installé sur chaque système (Splunk UF, Wazuh agent) |
| **Agentless** | Récupération par API, Syslog, protocoles standard |

| Bonne pratique |
|:--|
| Définir le **périmètre** et les événements à collecter, filtrer l'inutile |
| Écrire des **use cases** de détection |
| Définir un **processus de réponse** et utiliser un **ticketing** |
| Planifier du **threat hunting** |
| Conserver une **piste d'audit** |
| **Ajuster** les règles et surveiller la qualité des données |

---

## 6. SCAP

**SCAP** (*Security Content Automation Protocol*) est un ensemble de **standards** pour automatiser les évaluations de vulnérabilités et de conformité de configuration. Ce n'est pas un scanner.

| Standard | Rôle |
|:--|:--|
| **OVAL** | **Langage** pour décrire des vérifications de l'état d'un système |
| **XCCDF** | Format des **checklists** et profils de configuration |
| **ARF** | Format des **rapports** d'évaluation |
| **CCE** | Identifiants des **paramètres de configuration** |
| **CPE** | Nomenclature des **produits et plateformes** |
| **CVE** | Identifiants des **vulnérabilités** |
| **CVSS** | **Score** de gravité |

Un **benchmark** (ex. **CIS Benchmarks**) est une configuration de référence à laquelle comparer un système.

---

## 7. Analyse du trafic réseau

| Méthode | Contenu | Usage |
|:--|:--|:--|
| **Full Packet Capture** (FPC) | **Paquets complets** : en-têtes et contenu | Investigation détaillée ; volumineux |
| **Flow analysis** | **Métadonnées** : IP, ports, protocole, volumes, durées | Vue d'ensemble, tendances, détection d'anomalies ; pas de contenu |

| Outil | Rôle |
|:--|:--|
| **NetFlow** | Export de métadonnées de flux (origine Cisco) |
| **IPFIX** | **Standard** d'export de flux |
| **Zeek** | Observe passivement le trafic et produit des **journaux structurés** (connexions, DNS, HTTP, TLS) |
| **MRTG** | **Graphes** de trafic à partir de SNMP |

---

## 8. La vue unifiée

Une **single pane of glass** réunit plusieurs outils (SIEM, supervision, tickets, sécurité) dans **une seule interface** : gestion simplifiée, suivi des incidents, efficacité du SOC, collaboration, preuves pour l'audit.

Mise en place : définir les besoins → intégrer les sources (**API**, **webhooks**, plugins, connecteurs) → personnaliser les tableaux de bord par rôle → documenter (SOP) → maintenir les intégrations. Sa valeur dépend de la **qualité des données** intégrées.

---

> [!TIP]
> **À retenir**
> - **Baseline** = comportement normal ; **alert tuning** contre la fatigue d'alerte ; **quarantine** isole, **validation** vérifie.
> - SNMP : **MIB** = structure, **OID** = identifiant, **trap** = alerte spontanée ; **SNMPv3** seul sécurisé.
> - **SIEM** = centralisation + corrélation ; collecte **avec ou sans agent**.
> - SCAP : **OVAL** (vérifications), **XCCDF** (checklists), **CPE** (produits), **CVE** (failles), **CVSS** (score) ; **NetFlow / IPFIX** = métadonnées, **FPC** = paquets complets, **Zeek** = journaux structurés.
