# Anatomie d'un bucket

Un bucket ne contient pas seulement les événements : il embarque aussi des **structures d'index** et des **fichiers de métadonnées**. C'est ce qui permet à Splunk de chercher dans des millions d'événements en quelques secondes sans tout relire.

---

## 1. Le contenu d'un bucket

```bash
find /opt/splunk/var/lib/splunk/audit/db/hot_v1_0 -maxdepth 2
```

```text
hot_v1_0/
├── 1784911669-1784909071-2466659551784399982.tsidx
├── 1784911681-1784911681-2505227116426077789.tsidx
├── Hosts.data
├── Sources.data
├── SourceTypes.data
├── bucket_info.csv
├── .rawSize
└── rawdata/
    ├── journal.zst
    └── slicesv2.dat
```

| Fichier | Rôle |
|:--|:--|
| `rawdata/journal.zst` | Les **événements bruts**, compressés (**Zstandard** ; `journal.gz` sur les anciennes versions) |
| `rawdata/slicesv2.dat` | Positions des blocs dans le journal, pour y accéder directement |
| `*.tsidx` | **Index inversé** (*time-series index*) : pour chaque terme, les événements qui le contiennent |
| `Hosts.data` | Les valeurs de `host` présentes dans le bucket |
| `Sources.data` | Les valeurs de `source` |
| `SourceTypes.data` | Les valeurs de `sourcetype` |
| `bucket_info.csv` | Informations sur le bucket (identifiant, période) |
| `.rawSize` | Taille des données **avant** compression |

---

## 2. Comment se déroule une recherche

```spl
index=_audit action=login
```

```text
Période recherchée ─► Buckets concernés (d'après leurs horodatages)
                  ─► Fichiers .tsidx : où se trouvent "action" et "login" ?
                  ─► Lecture des seuls blocs utiles de journal.zst
                  ─► Résultats
```

Comme le **sommaire d'un livre**, les `.tsidx` évitent de lire tout le journal : Splunk ne décompresse que les portions qui contiennent les termes recherchés.

---

## 3. Explorer un bucket

```bash
cd /opt/splunk/var/lib/splunk/audit/db/hot_v1_0
ls -lh                  # taille des fichiers
ls -lh rawdata          # le journal compressé
cat bucket_info.csv     # informations du bucket
```

> [!WARNING]
> Ne jamais **modifier** ni **supprimer** manuellement un bucket : Splunk gère leur cycle de vie, et une intervention à la main peut corrompre l'index.

---

> [!TIP]
> **À retenir**
> - Les événements sont dans **`rawdata/journal.zst`** ; les **`.tsidx`** servent d'index pour les retrouver.
> - `Hosts.data`, `Sources.data`, `SourceTypes.data` listent les métadonnées du bucket.
> - Splunk lit d'abord les **`.tsidx`**, puis uniquement les blocs utiles du journal.
