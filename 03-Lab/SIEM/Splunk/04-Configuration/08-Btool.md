# btool

Avec des fichiers `.conf` répartis entre `system/default`, plusieurs applications et `system/local`, il est difficile de savoir quelle valeur Splunk utilise vraiment. **`btool`** affiche la **configuration fusionnée**, telle que Splunk l'applique, et indique avec `--debug` de **quel fichier** vient chaque ligne. C'est l'outil de diagnostic numéro un.

---

## 1. Syntaxe

```bash
/opt/splunk/bin/splunk btool <fichier_sans_.conf> list [stanza] [--debug]
```

| Option | Effet |
|:--|:--|
| `list` | Affiche la configuration fusionnée |
| `[stanza]` | Limite à une stanza (`windows`, `linux_secure`…) |
| `--debug` | Ajoute le **chemin du fichier** d'origine de chaque ligne |
| `--app=<app>` | Limite à une application |
| `check` | Vérifie la **syntaxe** de tous les fichiers (`splunk btool check`) |

---

## 2. Les commandes utiles

| Commande | Affiche |
|:--|:--|
| `splunk btool indexes list windows --debug` | La configuration de l'index `windows` |
| `splunk btool inputs list --debug` | Les sources collectées |
| `splunk btool props list linux_secure --debug` | Les règles d'un sourcetype |
| `splunk btool transforms list --debug` | Les transformations |
| `splunk btool outputs list --debug` | Les destinations |
| `splunk btool server list general --debug` | Les paramètres du serveur |
| `splunk btool check` | Les erreurs de syntaxe |

```bash
/opt/splunk/bin/splunk btool indexes list linux --debug
```

```text
/opt/splunk/etc/apps/SOC/local/indexes.conf    [linux]
/opt/splunk/etc/apps/SOC/local/indexes.conf    homePath = $SPLUNK_DB/linux/db
/opt/splunk/etc/apps/SOC/local/indexes.conf    maxHotBuckets = 10
/opt/splunk/etc/system/default/indexes.conf    maxDataSize = auto
```

Filtrer ce que fournit une application :

```bash
/opt/splunk/bin/splunk btool inputs list --debug | grep "apps/SOC/local"
```

---

## 3. Quand l'utiliser

| Situation | Ce que `btool` révèle |
|:--|:--|
| Une modification n'a aucun effet | Un fichier plus prioritaire écrase la valeur |
| Un index ou une entrée n'apparaît pas | La stanza n'est pas lue (mauvais dossier, faute de frappe) |
| Comportement inattendu | Un paramètre hérité de `default` ou d'une autre app |

> [!NOTE]
> `btool` lit les fichiers **sur le disque**. Si Splunk n'a pas été redémarré, la configuration **en cours d'exécution** peut encore être l'ancienne.

---

> [!TIP]
> **À retenir**
> - `splunk btool <conf> list --debug` = configuration **réelle** + **fichier d'origine** de chaque ligne.
> - `splunk btool check` détecte les **erreurs de syntaxe**.
> - Premier réflexe quand une configuration « ne marche pas ».
