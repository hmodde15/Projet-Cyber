# Introduction au Universal Forwarder

Dans un SI, les journaux sont produits sur des dizaines ou des milliers de machines. Le **Universal Forwarder** (UF) est l'agent Splunk qu'on installe sur chacune d'elles : il lit les journaux localement et les envoie à l'Indexer. Ce module installe un UF sur le poste **Windows 11** du laboratoire et le relie au serveur Splunk.

```text
Windows 11 (UF) ──┐
Windows Server (UF) ─┼──► TCP 9997 ──► Splunk Enterprise (Debian, 192.168.81.148)
Debian (UF) ─────┘
```

---

## 1. Universal Forwarder et Splunk Enterprise

| Fonction | Universal Forwarder | Splunk Enterprise |
|:--|:-:|:-:|
| Collecte | Oui | Oui |
| Transmission | Oui | Oui |
| Indexation | Non | Oui |
| Recherche SPL | Non | Oui |
| Tableaux de bord, alertes | Non | Oui |
| Interface web | Non | Oui |

Le UF est volontairement **minimal** : faible consommation CPU et mémoire, aucune interface, configuration par fichiers ou en ligne de commande.

---

## 2. Les éléments à connaître

| Élément | Valeur |
|:--|:--|
| **Port d'envoi** | TCP **9997** (vers l'Indexer) |
| **Port de gestion** | TCP **8089** (API, Deployment Server) |
| `inputs.conf` | **Quoi** collecter |
| `outputs.conf` | **Où** envoyer |
| Installation Windows | `C:\Program Files\SplunkUniversalForwarder` |
| Installation Linux | `/opt/splunkforwarder` |

---

## 3. Où installer un forwarder

| Machine | Ce qu'on collecte |
|:--|:--|
| **Contrôleurs de domaine** | Journaux Security (authentification, comptes) : priorité absolue |
| **Serveurs** Windows et Linux | Journaux système, applicatifs, web |
| **Postes de travail** | Security, Sysmon, PowerShell |
| Serveur **Syslog** central | Fichiers écrits par rsyslog pour les équipements réseau |

---

> [!TIP]
> **À retenir**
> - Le UF **collecte** et **transmet**, sans indexer ni chercher.
> - **`inputs.conf`** = quoi, **`outputs.conf`** = où ; envoi sur **TCP 9997**.
> - Priorité de déploiement : **contrôleurs de domaine**, serveurs, puis postes.
