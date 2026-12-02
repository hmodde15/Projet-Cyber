# Requêtes SPL pour Sysmon

Recueil des recherches SPL construites dans le lab pour exploiter Sysmon, des commandes de base jusqu'aux premières recherches de **détection**. Les champs sont extraits du XML avec **`rex`** (voir fiche 06) ; si l'extraction permanente est configurée dans `props.conf`, les lignes `rex` peuvent être retirées.

Point de départ de toutes les recherches :

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
```

---

## 1. Les commandes SPL utilisées

| Commande | Rôle | Exemple |
|:--|:--|:--|
| `rex` | Extraire un champ avec une regex | `\| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"` |
| `search` / `where` | Filtrer après extraction | `\| search SysmonEventCode=11` |
| `table` | Choisir les colonnes | `\| table _time host Image` |
| `stats` | Compter, agréger | `\| stats count by Image` |
| `sort` | Trier | `\| sort - count` |
| `dedup` | Supprimer les doublons | `\| dedup TargetFilename` |
| `top` / `rare` | Valeurs les plus / moins fréquentes | `\| top Image` |
| `earliest` / `latest` | Période | `earliest=-24h latest=now` |

> [!TIP]
> Filtrer **le plus tôt possible** : `index=windows "<EventID>11</EventID>"` est plus rapide que d'extraire l'Event ID sur tous les événements puis de filtrer avec `search`.

---

## 2. Vue d'ensemble

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"
| stats count by host, SysmonEventCode
| sort - count
```

---

## 3. Recherches par type d'événement

### Processus (Event 1)

```spl
index=windows "<EventID>1</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>"
| rex "<Data Name='ParentImage'>(?<ParentImage>[^<]+)</Data>"
| rex "<Data Name='User'>(?<User>[^<]+)</Data>"
| table _time host User ParentImage Image CommandLine
```

### Réseau (Event 3)

```spl
index=windows "<EventID>3</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='DestinationIp'>(?<DestinationIp>[^<]+)</Data>"
| rex "<Data Name='DestinationPort'>(?<DestinationPort>[^<]+)</Data>"
| stats count by Image, DestinationIp, DestinationPort
| sort - count
```

### Fichiers (Event 11)

```spl
index=windows "<EventID>11</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='TargetFilename'>(?<TargetFilename>[^<]+)</Data>"
| table _time host Image TargetFilename
```

### DNS (Event 22)

```spl
index=windows "<EventID>22</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='QueryName'>(?<QueryName>[^<]+)</Data>"
| stats count by Image, QueryName
| sort - count
```

---

## 4. Premières recherches de détection

### Exécutables ou scripts déposés dans un dossier utilisateur

```spl
index=windows "<EventID>11</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='TargetFilename'>(?<TargetFilename>[^<]+)</Data>"
| regex TargetFilename="(?i)\\\\(Downloads|Temp|AppData)\\\\.*\.(exe|dll|ps1|bat|vbs|js)$"
| table _time host Image TargetFilename
```

### PowerShell avec une commande encodée

```spl
index=windows "<EventID>1</EventID>" powershell
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>"
| rex "<Data Name='ParentImage'>(?<ParentImage>[^<]+)</Data>"
| search CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*"
| table _time host ParentImage CommandLine
```

### Office qui lance un interpréteur

```spl
index=windows "<EventID>1</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='ParentImage'>(?<ParentImage>[^<]+)</Data>"
| search ParentImage IN ("*\\WINWORD.EXE", "*\\EXCEL.EXE", "*\\POWERPNT.EXE")
         Image IN ("*\\cmd.exe", "*\\powershell.exe", "*\\wscript.exe", "*\\mshta.exe")
| table _time host ParentImage Image
```

### Persistance dans une clé Run (Event 13)

```spl
index=windows "<EventID>13</EventID>" "CurrentVersion\\Run"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='TargetObject'>(?<TargetObject>[^<]+)</Data>"
| rex "<Data Name='Details'>(?<Details>[^<]+)</Data>"
| table _time host Image TargetObject Details
```

---

## 5. La méthode pour construire une recherche

| # | Étape | Exemple |
|:-:|:--|:--|
| 1 | Vérifier que l'événement existe | `index=windows "sysmon_test_12.txt"` |
| 2 | Afficher le brut | `\| table _raw` |
| 3 | Repérer la balise utile | `<Data Name='TargetFilename'>` |
| 4 | L'extraire | `\| rex "<Data Name='TargetFilename'>(?<TargetFilename>[^<]+)</Data>"` |
| 5 | Vérifier le champ seul | `\| table TargetFilename` |
| 6 | Ajouter les autres champs, filtrer, agréger | `\| stats count by Image` |

---

> [!TIP]
> **À retenir**
> - Base : `index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"`, puis **filtrer tôt** sur l'Event ID.
> - Enchaînement type : **`rex` → `search` / `regex` → `table` ou `stats` → `sort`**.
> - Premières détections : fichiers dans `Downloads` / `Temp`, PowerShell **encodé**, **Office → interpréteur**, clés **Run**.
