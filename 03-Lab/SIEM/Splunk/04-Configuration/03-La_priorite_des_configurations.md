# La priorité des configurations

Un même paramètre peut être défini dans plusieurs fichiers : `system/default`, une application, `system/local`. Splunk **fusionne** tous ces fichiers et, en cas de conflit, applique un **ordre de priorité**. Le connaître évite de chercher pendant des heures pourquoi un réglage n'est pas pris en compte.

---

## 1. L'ordre de priorité

Pour les paramètres globaux (index, collecte, parsing), du **plus fort** au **plus faible** :

| Priorité | Emplacement |
|:-:|:--|
| 1 (forte) | `etc/system/local/` |
| 2 | `etc/apps/<app>/local/` |
| 3 | `etc/apps/<app>/default/` |
| 4 (faible) | `etc/system/default/` |

> [!NOTE]
> Entre plusieurs applications, la priorité suit l'**ordre alphabétique** des noms de dossiers (en majuscules, `A` est prioritaire sur `Z`). Les objets de recherche (tableaux de bord, recherches sauvegardées) suivent une autre logique, liée à l'utilisateur et à l'application courante.

---

## 2. Exemple

| Fichier | Valeur |
|:--|:--|
| `apps/SOC/default/indexes.conf` | `maxHotBuckets = 3` |
| `apps/SOC/local/indexes.conf` | `maxHotBuckets = 10` |
| **Résultat** | **`maxHotBuckets = 10`** (`local` l'emporte sur `default`) |

Les paramètres qui ne sont pas en conflit sont **cumulés** : la configuration finale est la fusion de tous les fichiers.

---

## 3. Vérifier la configuration réelle

**`btool`** affiche la configuration fusionnée et, avec `--debug`, le **fichier d'origine** de chaque ligne :

```bash
/opt/splunk/bin/splunk btool indexes list windows --debug
```

```text
/opt/splunk/etc/apps/SOC/local/indexes.conf   [windows]
/opt/splunk/etc/apps/SOC/local/indexes.conf   maxHotBuckets = 10
/opt/splunk/etc/system/default/indexes.conf   maxDataSize = auto
```

Le détail de `btool` est dans la fiche **08-Btool**.

---

> [!TIP]
> **À retenir**
> - Priorité : **`system/local` > `app/local` > `app/default` > `system/default`**.
> - Les paramètres sans conflit se **cumulent** ; en cas de conflit, le plus prioritaire gagne.
> - **`btool ... --debug`** montre quel fichier fournit chaque valeur.
