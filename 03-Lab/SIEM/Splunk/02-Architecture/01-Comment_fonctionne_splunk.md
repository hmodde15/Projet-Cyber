# Comment fonctionne Splunk

Une recherche comme `index=windows EventCode=4625` ne lit pas un fichier texte : elle interroge des données qui ont été **collectées**, **transmises**, **analysées** et **indexées** en amont. Comprendre ce cycle aide à administrer Splunk, à résoudre les problèmes d'indexation et à écrire des recherches efficaces.

---

## 1. Le cycle d'un événement

```text
Source (Windows, Linux…) ─► Universal Forwarder ─► Indexer ─► Index ─► Search Head ─► Analyste
```

| # | Étape | Composant | Ce qui se passe |
|:-:|:--|:--|:--|
| 1 | **Création** | Machine source | Un système écrit un événement (connexion, commande `sudo`, création de processus) |
| 2 | **Collecte** | Universal Forwarder | Lit l'événement, sans le transformer |
| 3 | **Transmission** | Universal Forwarder | L'envoie à l'Indexer (TCP **9997**) |
| 4 | **Parsing** | Indexer | Découpe les événements, extrait la date, applique les règles de parsing |
| 5 | **Indexation** | Indexer | Ajoute les métadonnées, compresse et écrit dans un **index** |
| 6 | **Recherche** | Search Head | Envoie la requête SPL aux Indexers et affiche les résultats |

---

## 2. Les composants

| Composant | Rôle |
|:--|:--|
| **Universal Forwarder** | Collecte les journaux sur les machines |
| **Heavy Forwarder** | Collecte, filtre et transforme avant l'envoi |
| **Indexer** | Reçoit, analyse et stocke les données |
| **Search Head** | Exécute les recherches SPL, affiche tableaux de bord et alertes |
| **Deployment Server** | Distribue la configuration aux forwarders |
| **License Manager** | Gère les licences et le volume indexé |
| **Cluster Manager** | Gère un cluster d'Indexers (réplication) |

---

## 3. L'architecture du laboratoire

Le lab est une **Single Instance** : Search Head et Indexer sur le même serveur.

```text
 Windows Server (UF) ──┐
 Windows 11 (UF + Sysmon) ──┼──► Debian 13 : Splunk Enterprise (Search Head + Indexer) ◄── navigateur :8000
 Debian (UF) ──────────┘
```

---

> [!TIP]
> **À retenir**
> - Un événement est **créé**, **collecté** (UF), **transmis** (9997), **parsé** et **indexé** (Indexer), puis **recherché** (Search Head).
> - Le lab est une **Single Instance** ; en entreprise, chaque composant a son propre serveur.
