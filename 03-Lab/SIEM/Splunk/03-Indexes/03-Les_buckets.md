# Les buckets

Un index n'est pas un gros fichier : Splunk le découpe en **buckets**, des dossiers qui contiennent chacun les événements d'une **période de temps**. Ce découpage permet de garder des recherches rapides, de déplacer les données anciennes vers un stockage moins cher et de supprimer facilement ce qui a expiré.

---

## 1. Observer les index du lab

```spl
| rest /services/data/indexes
| table title disabled totalEventCount currentDBSizeMB
```

![Liste des index et de leur volume](00-Images/indexs.png)

| Index | Événements |
|:--|--:|
| `_internal` | 40 255 |
| `_introspection` | 22 742 |
| `_audit` | 1 763 |
| `_configtracker` | 483 |
| `main` | 0 |

---

## 2. La hiérarchie

```text
Splunk ─► Index (_internal, windows…) ─► Buckets ─► Événements
```

Chaque bucket appartient à **un seul** index. Splunk crée un nouveau bucket automatiquement quand le précédent atteint sa limite.

---

## 3. Le cycle de vie

```text
Hot ─► Warm ─► Cold ─► Frozen (supprimé ou archivé)
```

| État | Description | Dossier | Cherchable |
|:--|:--|:--|:-:|
| **Hot** | Bucket **actif** : reçoit les nouveaux événements | `db/hot_v1_<id>` | Oui |
| **Warm** | Fermé en écriture, encore sur le stockage rapide | `db/db_<fin>_<début>_<id>` | Oui |
| **Cold** | Données plus anciennes, stockage moins coûteux possible | `colddb/` | Oui |
| **Frozen** | Rétention dépassée : **supprimé** par défaut, ou archivé | (hors Splunk) | Non |
| **Thawed** | Archive **restaurée** manuellement | `thaweddb/` | Oui |

> [!NOTE]
> Le nom d'un bucket Warm ou Cold contient ses **horodatages** (epoch du dernier et du premier événement) : `db_1753284846_1753284772_0`. Splunk s'en sert pour ignorer les buckets hors de la période recherchée.

![Arborescence des buckets](00-Images/buckets.png)

---

## 4. L'arborescence d'un index

```bash
ls /opt/splunk/var/lib/splunk/audit         # dossier de l'index _audit
# colddb  datamodel_summary  db  thaweddb

ls /opt/splunk/var/lib/splunk/audit/db
# CreationTime  GlobalMetaData  hot_v1_0
```

| Dossier | Contenu |
|:--|:--|
| `db` | Buckets **Hot** et **Warm** (`homePath`) |
| `colddb` | Buckets **Cold** (`coldPath`) |
| `thaweddb` | Buckets **restaurés** (`thawedPath`) |
| `datamodel_summary` | Résumés accélérés des data models |

---

> [!TIP]
> **À retenir**
> - Un index est découpé en **buckets**, chacun couvrant une période de temps.
> - Cycle : **Hot → Warm → Cold → Frozen** ; Frozen = supprimé par défaut.
> - `db` = Hot + Warm, `colddb` = Cold, `thaweddb` = archives restaurées.
