# Indexer

L'**Indexer** est le cœur de Splunk : il reçoit les événements, les **analyse** (parsing), leur ajoute des **métadonnées**, les **compresse** et les **stocke** dans des index. C'est aussi lui qui exécute la recherche quand le Search Head l'interroge.

---

## 1. Le traitement d'un événement

```text
Réception ─► Parsing ─► Métadonnées ─► Compression ─► Écriture dans un bucket ─► Recherche
```

| Étape | Ce que fait l'Indexer |
|:--|:--|
| **Réception** | Reçoit les données des forwarders (9997), du syslog, de TCP/UDP, de scripts ou d'API |
| **Parsing** | Découpe le flux en événements, extrait la **date**, applique `props.conf` et `transforms.conf` |
| **Métadonnées** | Associe `host`, `source`, `sourcetype` et `index` |
| **Compression et stockage** | Écrit les données compressées et leurs fichiers d'index dans des **buckets** |
| **Recherche** | Parcourt ses buckets et renvoie les résultats au Search Head |

---

## 2. Les métadonnées

| Champ | Description | Exemple |
|:--|:--|:--|
| `host` | La machine qui a produit l'événement | `SRV-AD01` |
| `source` | L'origine précise (fichier, canal) | `/var/log/auth.log`, `WinEventLog:Security` |
| `sourcetype` | Le format des données, qui détermine le parsing | `linux_secure`, `WinEventLog:Security` |
| `index` | L'index de stockage | `windows` |

```spl
index=windows host=SRV-AD01 sourcetype=WinEventLog:Security
```

---

## 3. Le stockage en buckets

Les données vieillissent à travers des **buckets** :

```text
Hot (écriture) ─► Warm ─► Cold ─► Frozen (supprimé ou archivé)
```

Le détail est dans le module **03-Indexes**.

---

## 4. En entreprise

Plusieurs Indexers se partagent les données : chacun en stocke une partie et tous cherchent **en parallèle**. Un **Cluster Manager** peut répliquer les données entre eux.

---

> [!TIP]
> **À retenir**
> - L'Indexer **parse**, **enrichit** (`host`, `source`, `sourcetype`, `index`), **compresse** et **stocke**.
> - Les données sont rangées dans des **buckets** Hot → Warm → Cold → Frozen.
> - Il écoute les forwarders sur le port **9997**.
