# Search Head

Le **Search Head** est le composant avec lequel travaillent les analystes : il fournit l'**interface web** (port **8000**), interprète les requêtes **SPL** et affiche les résultats. Il **ne stocke pas** les événements : il interroge les Indexers et assemble leurs réponses.

---

## 1. Le fonctionnement d'une recherche

```text
Analyste ─► Search Head (interprète la SPL) ─► Indexer(s) (cherchent dans leurs index) ─► Search Head (fusionne, trie) ─► Affichage
```

---

## 2. Les fonctionnalités

| Fonctionnalité | Exemple |
|:--|:--|
| **Recherche** | `index=sysmon EventCode=1` |
| **Tableaux de bord** | Connexions par heure, top 10 des utilisateurs, répartition des Event IDs |
| **Alertes** | Plus de 10 échecs de connexion en 5 minutes, création d'un compte admin, PowerShell encodé |
| **Rapports** | Recherches planifiées (quotidiennes, hebdomadaires), envoyées par e-mail |
| **Administration** | Utilisateurs, index, applications, paramètres |

---

## 3. Les architectures

| Contexte | Organisation |
|:--|:--|
| **Lab (Single Instance)** | Search Head et Indexer sur le même serveur Debian |
| **Entreprise** | Un ou plusieurs Search Heads interrogent **plusieurs Indexers** en parallèle (*distributed search*) ; ils peuvent former un **Search Head Cluster** |

---

> [!TIP]
> **À retenir**
> - Le Search Head est l'**interface** de Splunk : SPL, tableaux de bord, alertes, rapports.
> - Il **ne stocke rien** : sans Indexer, il n'a aucune donnée à afficher.
