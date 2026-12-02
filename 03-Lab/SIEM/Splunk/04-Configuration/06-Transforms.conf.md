# transforms.conf

**`transforms.conf`** contient des **transformations** appelées depuis `props.conf` : masquer une donnée sensible, changer l'index ou le sourcetype d'un événement, **jeter** des événements inutiles, ou extraire des champs complexes. `props.conf` dit **quand** appliquer la transformation, `transforms.conf` dit **quoi** faire.

```text
inputs.conf (collecte) ─► props.conf (TRANSFORMS-x = ma_regle) ─► transforms.conf [ma_regle] ─► index
```

---

## 1. Les paramètres

| Paramètre | Rôle |
|:--|:--|
| `REGEX` | Expression régulière à rechercher |
| `FORMAT` | Résultat à écrire (`$1`, `$2` = groupes capturés) |
| `DEST_KEY` | Ce qui est modifié : `_raw` (l'événement), `_MetaData:Index`, `MetaData:Sourcetype`, `queue` |
| `SOURCE_KEY` | Où appliquer la regex (`_raw` par défaut) |

---

## 2. Masquer un mot de passe

Événement reçu :

```text
User=hugo password=SuperSecret123 action=login
```

`transforms.conf` :

```ini
[mask_password]
REGEX    = ^(.*)password=\S+(.*)$
FORMAT   = $1password=********$2
DEST_KEY = _raw
```

`props.conf` :

```ini
[linux_secure]
TRANSFORMS-mask = mask_password
```

Résultat indexé :

```text
User=hugo password=******** action=login
```

> [!WARNING]
> Avec `DEST_KEY = _raw`, **`FORMAT` remplace tout l'événement** : il faut capturer ce qui précède et suit (`$1`, `$2`), sinon l'événement entier devient `password=********`.

Pour un simple remplacement, **`SEDCMD`** dans `props.conf` est plus direct :

```ini
[linux_secure]
SEDCMD-mask = s/password=\S+/password=********/g
```

---

## 3. Autres usages

| Besoin | Configuration |
|:--|:--|
| **Jeter** des événements | `REGEX = EventCode=5156` + `DEST_KEY = queue` + `FORMAT = nullQueue` |
| **Changer d'index** | `DEST_KEY = _MetaData:Index` + `FORMAT = security` |
| **Changer de sourcetype** | `DEST_KEY = MetaData:Sourcetype` + `FORMAT = sourcetype::mon_type` |
| **Extraire des champs** (à la recherche) | Stanza appelée par `REPORT-<nom>` dans `props.conf` |

```ini
# transforms.conf : jeter les événements Windows Filtering Platform
[drop_5156]
REGEX    = EventCode=5156
DEST_KEY = queue
FORMAT   = nullQueue

# props.conf
[WinEventLog:Security]
TRANSFORMS-drop = drop_5156
```

Les événements envoyés dans la **`nullQueue`** ne sont pas indexés et ne comptent pas dans la licence.

---

> [!TIP]
> **À retenir**
> - `transforms.conf` est **appelé** par `props.conf` (`TRANSFORMS-` à l'indexation, `REPORT-` à la recherche).
> - `REGEX` + `FORMAT` + `DEST_KEY` : masquer (`_raw`), router (`_MetaData:Index`), jeter (`nullQueue`).
> - Avec `DEST_KEY = _raw`, **conserver le reste de l'événement** avec des groupes capturés.
