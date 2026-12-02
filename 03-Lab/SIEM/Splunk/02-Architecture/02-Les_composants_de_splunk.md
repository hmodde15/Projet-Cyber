# Les composants de Splunk

Splunk est une plateforme **modulaire** : chaque composant a un rôle précis dans la collecte, le traitement, le stockage ou l'exploitation des données. Dans un laboratoire, plusieurs composants cohabitent sur une seule machine ; en entreprise, ils sont répartis sur des serveurs dédiés pour la performance, la disponibilité et la montée en charge.

---

## 1. Vue d'ensemble

```text
Sources : Windows, Linux, pare-feu, applications, cloud, Sysmon
      │
      ▼
Universal Forwarder ─► Heavy Forwarder (optionnel) ─► Indexer(s) ─► Search Head ─► Utilisateur
```

| Composant | Catégorie | Fonction | Dans le lab |
|:--|:--|:--|:--|
| **Universal Forwarder** | Collecte | Lit et envoie les journaux | Oui (Windows, Linux) |
| **Heavy Forwarder** | Collecte et traitement | Filtre, transforme, redirige | Non |
| **Indexer** | Stockage | Parse, indexe et stocke | Oui |
| **Search Head** | Exploitation | Recherches, tableaux de bord, alertes | Oui (avec l'Indexer) |
| **Deployment Server** | Administration | Distribue la configuration aux forwarders | Plus tard |
| **License Manager** | Administration | Contrôle le volume indexé | Non (licence locale) |
| **Cluster Manager** | Administration | Réplique les données entre Indexers | Non |

---

## 2. Les architectures

| Architecture | Description | Usage |
|:--|:--|:--|
| **Single Instance** | Search Head + Indexer sur un seul serveur | Laboratoire, tests, petits volumes |
| **Distribuée** | Search Head(s) et Indexers séparés | Production |
| **Clusterisée** | Plusieurs Indexers répliqués, gérés par un Cluster Manager | Haute disponibilité |

---

> [!TIP]
> **À retenir**
> - Quatre composants font tourner Splunk : **Forwarder** (collecte), **Indexer** (stockage), **Search Head** (recherche) et, en option, **Heavy Forwarder** (traitement).
> - Trois composants servent à l'**administration** : Deployment Server, License Manager, Cluster Manager.
> - Le lab est une **Single Instance**.
