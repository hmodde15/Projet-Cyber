# Cluster Manager

Avec un seul Indexer, une panne rend le SIEM **aveugle** : plus d'indexation, plus de recherche, plus d'alertes. Un **Indexer Cluster** répartit et **réplique** les données sur plusieurs Indexers ; le **Cluster Manager** orchestre cet ensemble. Il ne collecte ni ne stocke d'événements : son rôle est uniquement administratif.

---

## 1. Rôle

| Fonction | Détail |
|:--|:--|
| **Réplication** | Chaque bucket existe en plusieurs copies, sur des Indexers différents |
| **Surveillance** | Détecte un Indexer indisponible |
| **Reconstruction** | Recrée automatiquement les copies manquantes |
| **Configuration** | Distribue la même configuration à tous les Indexers (*peers*) |

```text
Search Head ─► Cluster Manager ─► Indexer 1 / Indexer 2 / Indexer 3
                                  (bucket A répliqué sur 1 et 2)
```

---

## 2. Les deux facteurs clés

| Facteur | Signification |
|:--|:--|
| **Replication Factor** (RF) | Nombre de **copies** de chaque bucket dans le cluster |
| **Search Factor** (SF) | Nombre de copies **immédiatement cherchables** (avec leurs fichiers d'index) |

Avec RF = 2, la perte d'un Indexer ne fait perdre **aucune donnée** : la recherche et l'indexation continuent. C'est la **haute disponibilité**.

---

> [!TIP]
> **À retenir**
> - Le Cluster Manager gère un **cluster d'Indexers** et la **réplication** des buckets.
> - **RF** = nombre de copies, **SF** = nombre de copies cherchables.
> - Inutile en Single Instance ; indispensable en production critique.
