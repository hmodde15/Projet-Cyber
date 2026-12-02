# Les métadonnées

Avant de stocker un événement, l'Indexer lui associe des **métadonnées** : des informations qui **décrivent** l'événement sans faire partie de son contenu. Elles sont indexées et permettent de filtrer très vite, sans ouvrir chaque événement.

---

## 1. Les quatre métadonnées principales

| Champ | Ce qu'il indique | Exemples |
|:--|:--|:--|
| `host` | La **machine** qui a produit l'événement | `SRV-AD01`, `PC-WIN11` |
| `source` | L'**origine** précise des données | `WinEventLog:Security`, `/var/log/auth.log` |
| `sourcetype` | Le **format** des données, qui détermine le parsing et l'extraction des champs | `WinEventLog:Security`, `linux_secure`, `syslog` |
| `index` | L'**index** de stockage | `windows`, `linux` |

Elles sont ajoutées par l'**Indexer** pendant l'indexation. Windows écrit le contenu ; Splunk ajoute `host=SRV-AD01`, `sourcetype=WinEventLog:Security`, `index=windows`.

---

## 2. Métadonnées et champs extraits

| Métadonnées | Champs extraits |
|:--|:--|
| `host`, `source`, `sourcetype`, `index` (+ `_time`) | `EventCode`, `user`, `Image`, `CommandLine`, `src_ip` |
| Ajoutées et **indexées** à l'ingestion | Extraits **au moment de la recherche** à partir du contenu |
| Servent à **réduire** le volume à lire | Servent à **affiner** l'analyse |

---

## 3. Écrire des recherches efficaces

On commence par les métadonnées, puis on affine avec les champs :

```spl
index=windows
index=windows host=SRV-AD01
index=windows host=SRV-AD01 sourcetype=WinEventLog:Security
index=windows host=SRV-AD01 sourcetype=WinEventLog:Security EventCode=4624
```

Pour lister ce qui existe dans un index :

```spl
| metadata type=hosts index=windows
| metadata type=sourcetypes index=windows

| tstats count where index=* by index, sourcetype
```

> [!TIP]
> `tstats` lit uniquement les **fichiers d'index** (`.tsidx`), sans ouvrir les événements : c'est la recherche la plus rapide pour compter par métadonnée.

---

> [!TIP]
> **À retenir**
> - **`host`**, **`source`**, **`sourcetype`**, **`index`** sont ajoutés par l'Indexer.
> - Les métadonnées **filtrent**, les champs extraits **affinent**.
> - Toujours commencer une recherche par `index=` et, si possible, `sourcetype=`.
