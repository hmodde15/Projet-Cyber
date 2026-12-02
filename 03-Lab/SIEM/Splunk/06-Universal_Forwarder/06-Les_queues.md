# Les files d'attente (queues)

Entre la lecture d'un journal et son envoi, les données passent par des **files d'attente** (*queues*) en mémoire. Elles absorbent les écarts de débit : si l'Indexer ralentit ou devient injoignable, les données attendent au lieu d'être perdues. Quand une file est **pleine**, elle bloque les précédentes : c'est la **backpressure**.

---

## 1. Le pipeline

```text
Forwarder : Entrées ─► parsingQueue ─► tcpout queue ─► TCP 9997
Indexer   : parsingQueue ─► aggQueue ─► typingQueue ─► indexQueue ─► disque
```

| File | Où | Rôle |
|:--|:--|:--|
| `parsingQueue` | Forwarder et Indexer | Reçoit les données des entrées |
| `tcpout` | Forwarder | Données en attente d'envoi vers l'Indexer |
| `aggQueue` | Indexer | Découpage en événements, extraction de la date |
| `typingQueue` | Indexer | Transformations (`transforms.conf`, `SEDCMD`) |
| `indexQueue` | Indexer | Écriture sur le disque |

---

## 2. Coupure réseau et backpressure

| Situation | Conséquence |
|:--|:--|
| L'Indexer est **injoignable** | La file `tcpout` se remplit ; le forwarder **arrête de lire** les journaux et reprendra là où il s'était arrêté |
| L'Indexer est **lent** (disque saturé) | `indexQueue` se remplit, puis `typingQueue`, `aggQueue`, `parsingQueue` : le blocage **remonte** jusqu'au forwarder |
| Le forwarder redémarre | Les **fichiers** reprennent à la dernière position lue ; les données **réseau** (UDP) en mémoire sont perdues |

> [!NOTE]
> Pour les fichiers et les journaux Windows, le forwarder mémorise sa **position de lecture** : une coupure retarde les données sans les perdre, tant que les journaux source ne sont pas écrasés entre-temps.

> [!NOTE]
> Le UF limite aussi son débit d'envoi à **256 Ko/s** par défaut (`maxKBps` dans `limits.conf`, stanza `[thruput]`). Sur une machine très bavarde, ce plafond peut créer du retard.

---

## 3. Surveiller les files

```spl
index=_internal source=*metrics.log group=queue
| timechart span=5m max(current_size_kb) by name
```

```spl
index=_internal source=*metrics.log group=queue blocked=true
| stats count by host, name
```

| Signe | Interprétation |
|:--|:--|
| `blocked=true` répété | Une file est saturée |
| Toutes les files de l'Indexer pleines | Problème de **disque** ou de performance de l'Indexer |
| Seule `tcpout` pleine sur un forwarder | Problème **réseau** ou Indexer injoignable |

Dans le lab, c'est ce mécanisme qui a bloqué l'indexation locale quand un `outputs.conf` pointait vers un Indexer injoignable (module 05, fiche 02).

---

> [!TIP]
> **À retenir**
> - Les **queues** tamponnent les données ; une file pleine bloque les précédentes (**backpressure**).
> - Une coupure réseau **retarde** la collecte des fichiers sans la perdre ; le forwarder reprend à sa dernière position.
> - Surveillance : **`metrics.log group=queue`**, rechercher **`blocked=true`**.
