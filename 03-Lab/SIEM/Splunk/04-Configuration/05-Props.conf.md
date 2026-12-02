# props.conf

**`props.conf`** indique à Splunk **comment interpréter** les données : où commence et finit un événement, où se trouve la date, quels champs extraire, quelles transformations appliquer. Chaque stanza vise un **sourcetype** (ou une source, ou un hôte).

---

## 1. Structure

```ini
[linux_secure]                    ← s'applique à tous les événements de ce sourcetype
SHOULD_LINEMERGE = false
LINE_BREAKER     = ([\r\n]+)
TIME_PREFIX      = ^
TIME_FORMAT      = %b %d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 15
TRUNCATE         = 10000
```

| Stanza | Cible |
|:--|:--|
| `[linux_secure]` | Un **sourcetype** |
| `[source::/var/log/auth.log]` | Une **source** |
| `[host::SRV-AD01]` | Un **hôte** |

---

## 2. Les paramètres courants

### Découpage et horodatage (à l'indexation)

| Paramètre | Rôle | Exemple |
|:--|:--|:--|
| `SHOULD_LINEMERGE` | Fusionner plusieurs lignes en un événement | `false` = une ligne = un événement |
| `LINE_BREAKER` | Regex qui sépare les événements | `([\r\n]+)` |
| `TIME_PREFIX` | Ce qui précède la date | `^`, `timestamp=` |
| `TIME_FORMAT` | Format de la date (`strptime`) | `%b %d %H:%M:%S` → `Jul 24 10:15:08` |
| `MAX_TIMESTAMP_LOOKAHEAD` | Nombre de caractères où chercher la date | `15` |
| `TRUNCATE` | Taille maximale d'un événement (octets) | `10000` |
| `TRANSFORMS-<nom>` | Appelle une transformation à l'indexation (`transforms.conf`) | `TRANSFORMS-mask = mask_password` |
| `SEDCMD-<nom>` | Remplacement façon `sed` sur l'événement brut | `s/password=\S+/password=****/g` |

### Extraction de champs (à la recherche)

| Paramètre | Rôle |
|:--|:--|
| `EXTRACT-<nom>` | Extrait des champs avec une regex nommée |
| `REPORT-<nom>` | Appelle une extraction définie dans `transforms.conf` |
| `KV_MODE` | Extraction automatique `clé=valeur` (`auto`, `xml`, `json`, `none`) |

```ini
[linux_secure]
EXTRACT-ssh = Accepted \w+ for (?<user>\S+) from (?<src_ip>\S+)
```

> [!IMPORTANT]
> Les paramètres d'**indexation** (découpage, date, `TRANSFORMS`, `SEDCMD`) s'appliquent là où les données sont **parsées** : sur l'**Indexer** ou un Heavy Forwarder, **pas sur un Universal Forwarder**. Les extractions (`EXTRACT`, `REPORT`) s'appliquent sur le **Search Head**.

---

## 3. Mise en pratique

```bash
nano /opt/splunk/etc/apps/SOC/local/props.conf
```

```ini
[linux_secure]
SHOULD_LINEMERGE = false
TIME_FORMAT = %b %d %H:%M:%S
```

```bash
/opt/splunk/bin/splunk restart
/opt/splunk/bin/splunk btool props list linux_secure --debug
```

---

> [!TIP]
> **À retenir**
> - `props.conf` = **comment interpréter** un sourcetype : découpage, date, extractions.
> - Une ligne = un événement : `SHOULD_LINEMERGE = false` ; date : `TIME_PREFIX` + `TIME_FORMAT`.
> - Le parsing se fait sur l'**Indexer** (ou HF), les extractions sur le **Search Head**.
