# Surveiller un répertoire

Quand une application écrit dans **plusieurs fichiers**, ou en crée de nouveaux (rotation, un fichier par jour), on surveille le **dossier** entier. Splunk indexe tous les fichiers présents et **détecte automatiquement** les nouveaux.

---

## 1. Préparer le dossier

```bash
mkdir -p ~/splunk-labs/logs
echo "Application 1 démarrée" >> ~/splunk-labs/logs/application1.log
echo "Application 2 démarrée" >> ~/splunk-labs/logs/application2.log
```

---

## 2. Surveiller le dossier

```ini
[monitor:///home/hugo/splunk-labs/logs]
disabled   = false
index      = main
sourcetype = tutorial_directory
```

```bash
/opt/splunk/bin/splunk restart
```

| Paramètre utile | Effet | Exemple |
|:--|:--|:--|
| `whitelist` | Ne lit que les fichiers qui correspondent (regex) | `whitelist = \.log$` |
| `blacklist` | Ignore les fichiers qui correspondent | `blacklist = \.(gz\|zip)$` |
| `recursive` | Parcourt les sous-dossiers (`true` par défaut) | `recursive = false` |

---

## 3. Ajouter un fichier et vérifier

```bash
echo "Application 3 démarrée"        >> ~/splunk-labs/logs/application3.log
echo "Premier utilisateur connecté"  >> ~/splunk-labs/logs/application3.log
```

```spl
index=main sourcetype=tutorial_directory
| stats count by source
| sort -count
```

![Événements des trois fichiers, répartis par source](00-Images/exo2.png)

Le champ **`source`** indique le **fichier** d'origine : c'est lui qui permet de distinguer les fichiers d'un même dossier.

---

## 4. Dépannage

| Symptôme | Vérification |
|:--|:--|
| Aucun événement | Chemin du dossier, redémarrage, droits de lecture sur le dossier **et** les fichiers |
| Nouveaux fichiers non détectés | `whitelist` / `blacklist` trop restrictifs, fichier vide |
| Mauvais index | Valeur `index =` |

---

> [!TIP]
> **À retenir**
> - `[monitor:///dossier]` indexe **tous les fichiers** du dossier et les **nouveaux** automatiquement.
> - `whitelist` / `blacklist` filtrent les fichiers lus ; `source` identifie le fichier d'origine.
