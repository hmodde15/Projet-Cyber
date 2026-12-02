# Rétention des données

Sans politique de rétention, les buckets s'accumuleraient jusqu'à **remplir le disque**. La rétention définit **combien de temps** et **combien d'espace** chaque index peut occuper, et quand un bucket change d'état. On la configure dans **`indexes.conf`** ; Splunk l'applique ensuite automatiquement.

---

## 1. Les paramètres de rétention

| Paramètre | Rôle | Exemple |
|:--|:--|:--|
| `frozenTimePeriodInSecs` | **Âge maximal** des données : au-delà, le bucket passe Frozen | `7776000` = **90 jours** |
| `maxTotalDataSizeMB` | **Taille maximale** de l'index : au-delà, les buckets les plus anciens passent Frozen | `500000` ≈ 500 Go |
| `maxDataSize` | Taille d'un bucket Hot avant sa fermeture | `auto` (750 Mo), `auto_high_volume` (10 Go) |
| `maxHotBuckets` | Nombre maximal de buckets Hot simultanés | `3` par défaut |
| `maxWarmDBCount` | Nombre maximal de buckets Warm avant passage en Cold | `300` par défaut |
| `coldToFrozenDir` | Dossier d'**archivage** au lieu de la suppression | `/archives/windows` |

> [!IMPORTANT]
> Le **temps** et la **taille** s'appliquent **en même temps** : le premier seuil atteint l'emporte. Avec 365 jours et 200 Go, si les 200 Go sont atteints en 6 mois, les données de plus de 6 mois sont supprimées.

| Transition | Déclencheur |
|:--|:--|
| Hot → Warm | Taille (`maxDataSize`), nombre de Hot (`maxHotBuckets`), redémarrage |
| Warm → Cold | Nombre de Warm (`maxWarmDBCount`) ou taille du `homePath` |
| Cold → Frozen | Âge (`frozenTimePeriodInSecs`) ou taille totale (`maxTotalDataSizeMB`) |

---

## 2. Où configurer

| Emplacement | Usage |
|:--|:--|
| `/opt/splunk/etc/system/default/indexes.conf` | Valeurs par défaut de Splunk : **ne jamais modifier** (écrasé à la mise à jour) |
| `/opt/splunk/etc/system/local/indexes.conf` | Personnalisation simple (lab) |
| `/opt/splunk/etc/apps/<app>/local/indexes.conf` | **Recommandé** : configuration regroupée dans une **application** |

Une application regroupe tous les fichiers d'un même projet (`indexes.conf`, `inputs.conf`, `props.conf`…) : elle est facile à **sauvegarder**, à **versionner** avec Git et à **déployer** sur plusieurs serveurs.

```text
/opt/splunk/etc/apps/SOC/
├── default/
├── local/
│   └── indexes.conf
└── metadata/
```

---

## 3. Mise en pratique : l'application SOC

```bash
mkdir -p /opt/splunk/etc/apps/SOC/local
nano /opt/splunk/etc/apps/SOC/local/indexes.conf
```

```ini
[windows]
homePath   = $SPLUNK_DB/windows/db
coldPath   = $SPLUNK_DB/windows/colddb
thawedPath = $SPLUNK_DB/windows/thaweddb
frozenTimePeriodInSecs = 7776000     # 90 jours
maxTotalDataSizeMB     = 500000      # ~500 Go maximum
maxDataSize            = auto_high_volume
maxHotBuckets          = 10
```

| Ligne | Effet |
|:--|:--|
| `homePath` | Buckets Hot et Warm dans `windows/db` |
| `coldPath` | Buckets Cold dans `windows/colddb` |
| `thawedPath` | Buckets restaurés dans `windows/thaweddb` |
| `frozenTimePeriodInSecs` | Conservation **90 jours** |
| `maxTotalDataSizeMB` | Index limité à environ **500 Go** |

Vérifier les valeurs par défaut :

```bash
grep -n "frozenTimePeriodInSecs\|maxTotalDataSizeMB" /opt/splunk/etc/system/default/indexes.conf
```

---

> [!TIP]
> **À retenir**
> - Rétention = **`frozenTimePeriodInSecs`** (âge) + **`maxTotalDataSizeMB`** (taille) : le premier seuil atteint s'applique.
> - Frozen = **supprimé** par défaut, sauf si `coldToFrozenDir` est défini.
> - Ne jamais modifier `system/default` : configurer dans une **application** (`apps/SOC/local`).
