# Cheatsheet — Splunk (recherche SPL en investigation)

**Splunk** est un SIEM : il centralise les logs (Windows, Sysmon, pare-feu, web…) et permet de les interroger avec le langage **SPL** (*Search Processing Language*). En SOC N1, on l'utilise pour **trier une alerte**, retrouver ce qu'a fait un utilisateur ou un processus, et construire une **chronologie**. Cette fiche couvre la **recherche** ; l'installation et l'architecture sont documentées dans le lab `03-Lab/SIEM/Splunk`.

> [!NOTE]
> Une recherche SPL se lit de **gauche à droite** : on filtre d'abord les événements, puis chaque `|` transforme le résultat de l'étape précédente, comme un pipe Linux.

---

## 1. Structure d'une recherche

```spl
index=main sourcetype=WinEventLog:Security EventCode=4625
| stats count by Account_Name, Source_Network_Address
| sort - count
```

| Partie | Rôle |
|:--|:--|
| `index=main` | **Où** chercher (toujours le préciser : plus rapide) |
| `sourcetype=…` | **Quel type** de log |
| `EventCode=4625` | **Filtre** sur un champ |
| `\| stats …` | **Transformation** du résultat |

| Élément de l'interface | Rôle |
|:--|:--|
| **Time picker** | La période : à régler **en premier** (*All time* dans les rooms THM) |
| **Fields** (barre de gauche) | Les champs extraits, avec les valeurs les plus fréquentes : clic = filtre rapide |
| **Events / Statistics / Visualization** | Les vues du résultat |
| Clic sur une valeur d'un événement | **Add to search** / **Exclude from search** |

> [!TIP]
> Premier réflexe sur un environnement inconnu : voir quels index et sourcetypes existent.
> ```spl
> | eventcount summarize=false index=* | table index
> index=* | stats count by index, sourcetype
> ```

---

## 2. Filtrer

| Syntaxe | Effet | Exemple |
|:--|:--|:--|
| `champ=valeur` | Égal (nom de champ **sensible** à la casse, valeur non) | `User=admin` |
| `champ!=valeur` | Différent | `EventCode!=4624` |
| `AND` / `OR` / `NOT` | Logique (**en majuscules**) ; `AND` est implicite | `EventCode=4625 OR EventCode=4771` |
| `*` | Joker | `Image=*powershell*` |
| `champ IN (a, b)` | Liste | `EventCode IN (4624, 4625)` |
| `"texte"` | Recherche libre dans l'événement brut | `"mimikatz"` |
| `>`, `<`, `>=` | Comparaison numérique | `bytes>100000` |

> [!WARNING]
> `NOT champ=valeur` garde aussi les événements **sans** ce champ ; `champ!=valeur` ne garde que ceux qui **ont** le champ. Le résultat n'est pas le même.

---

## 3. Les commandes essentielles

### Afficher

| Commande | Rôle | Exemple |
|:--|:--|:--|
| `table` | Tableau avec les champs choisis | `\| table _time, host, User, CommandLine` |
| `fields` | Garder (`+`) ou retirer (`-`) des champs | `\| fields - _raw` |
| `rename` | Renommer une colonne | `\| rename src_ip AS "IP source"` |
| `head N` / `tail N` | N premiers / derniers résultats | `\| head 10` |
| `sort` | Trier (`-` = décroissant) | `\| sort - count` ou `\| sort _time` |
| `dedup` | Supprimer les doublons sur un champ | `\| dedup User` |
| `reverse` | Inverser l'ordre | `\| reverse` |

### Compter et agréger

| Commande | Rôle | Exemple |
|:--|:--|:--|
| `stats count by` | Compter par valeur | `\| stats count by User` |
| `stats dc()` | Nombre de valeurs **distinctes** | `\| stats dc(DestinationPort) by SourceIp` |
| `stats values()` | Lister les valeurs distinctes | `\| stats values(CommandLine) by Image` |
| `stats min(_time) max(_time)` | Premier et dernier événement | `\| stats min(_time) as first max(_time) as last by host` |
| `top` | Valeurs les **plus** fréquentes | `\| top limit=10 Image` |
| `rare` | Valeurs les **moins** fréquentes (souvent les plus intéressantes) | `\| rare Image` |
| `timechart` | Évolution dans le temps | `\| timechart span=1h count by EventCode` |

### Calculer et extraire

| Commande | Rôle | Exemple |
|:--|:--|:--|
| `eval` | Créer ou modifier un champ | `\| eval len=len(CommandLine)` |
| `where` | Filtrer **après** un calcul | `\| where len > 500` |
| `rex` | Extraire avec une regex | `\| rex field=_raw "user=(?<user>\w+)"` |
| `convert ctime()` | Rendre un timestamp lisible | `\| convert ctime(first) ctime(last)` |
| `transaction` | Regrouper des événements liés en une session | `\| transaction User maxspan=10m` |

> [!TIP]
> **`rare`** est l'arme du hunter : le processus lancé **une seule fois**, l'utilisateur qui ne se connecte jamais, le User-Agent inhabituel.

---

## 4. Event IDs Windows utiles

| EventCode | Log | Signification |
|:-:|:--|:--|
| **4624** | Security | Connexion réussie (voir `Logon_Type`) |
| **4625** | Security | Échec de connexion (**brute force**) |
| **4634 / 4647** | Security | Déconnexion |
| **4672** | Security | Connexion avec **privilèges spéciaux** (admin) |
| **4688** | Security | Création de processus (si l'audit est activé) |
| **4720** | Security | **Création d'un compte** |
| **4722 / 4724** | Security | Compte activé / mot de passe réinitialisé |
| **4728 / 4732 / 4756** | Security | Ajout à un **groupe** (global / local / universel) |
| **4698** | Security | **Tâche planifiée** créée |
| **7045** | System | **Service installé** |
| **1102** | Security | **Journal effacé** (l'attaquant efface ses traces) |
| **4104** | PowerShell | **Script Block Logging** : le code PowerShell exécuté |

| Logon_Type | Signification |
|:-:|:--|
| 2 | Interactif (devant la machine) |
| 3 | Réseau (partage SMB, PsExec…) |
| 10 | **RDP** |
| 5 | Service |

> [!NOTE]
> Pour les Event IDs **Sysmon** (1, 3, 11, 13, 22…), voir la fiche [Windows Sysmon](04-Cheatsheet_Windows_Sysmon.md). Dans Splunk : `sourcetype=XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` (le nom exact varie selon l'environnement).

---

## 5. Requêtes d'investigation

### Connexions et comptes

```spl
# Brute force : échecs de connexion par compte et par IP
index=* EventCode=4625
| stats count by Account_Name, Source_Network_Address
| sort - count

# Réussite après des échecs (brute force qui a fonctionné)
index=* EventCode IN (4625, 4624) Account_Name=<compte>
| table _time, EventCode, Account_Name, Source_Network_Address, Logon_Type
| sort _time

# Connexions RDP
index=* EventCode=4624 Logon_Type=10
| table _time, host, Account_Name, Source_Network_Address

# Comptes créés et ajouts à un groupe
index=* EventCode IN (4720, 4728, 4732, 4756)
| table _time, host, EventCode, Account_Name, Group_Name
```

### Processus (Sysmon EventCode 1)

```spl
# Processus lancés une seule fois
index=* EventCode=1 | rare limit=20 Image

# Arbre parent → enfant suspect (Office qui lance un shell)
index=* EventCode=1 ParentImage IN ("*winword.exe", "*excel.exe", "*outlook.exe")
| table _time, host, ParentImage, Image, CommandLine

# PowerShell encodé
index=* EventCode=1 Image=*powershell.exe* (CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*")
| table _time, host, User, CommandLine

# Lignes de commande anormalement longues
index=* EventCode=1
| eval len=len(CommandLine)
| where len > 500
| table _time, host, Image, len, CommandLine
```

### Réseau (Sysmon EventCode 3, logs pare-feu / web)

```spl
# Connexions sortantes d'un processus vers l'extérieur
index=* EventCode=3 Image=*<processus>*
| stats count by Image, DestinationIp, DestinationPort

# Scan : une source qui touche beaucoup de ports
index=* EventCode=3
| stats dc(DestinationPort) as ports by SourceIp
| where ports > 50

# Beaconing : connexions régulières vers la même IP
index=* EventCode=3 DestinationIp=<IP>
| timechart span=1m count
```

### Persistance et traces

```spl
# Services et tâches planifiées créés
index=* EventCode IN (7045, 4698)
| table _time, host, EventCode, Service_Name, Service_File_Name, Task_Name

# Clés Run (Sysmon EventCode 13)
index=* EventCode=13 TargetObject="*\\CurrentVersion\\Run*"
| table _time, host, Image, TargetObject, Details

# Journal effacé
index=* EventCode=1102
```

---

## 6. Construire une chronologie

```spl
index=* host=<poste> earliest="06/03/2020:22:00:00" latest="06/03/2020:23:59:00"
| table _time, EventCode, User, Image, CommandLine, DestinationIp
| sort _time
```

| Astuce | Détail |
|:--|:--|
| `earliest=-24h latest=now` | Période relative directement dans la requête |
| Clic sur `_time` d'un événement | **Nearby Events** : voir ce qui s'est passé ± X secondes autour |
| `\| stats min(_time) as first max(_time) as last by <IOC> \| convert ctime(first) ctime(last)` | Première et dernière apparition d'un IOC |

---

## 7. La démarche type

| # | Étape | Requête |
|:-:|:--|:--|
| 1 | Quelles données sont disponibles ? | `index=* \| stats count by index, sourcetype` |
| 2 | Quel est l'événement de départ (alerte) ? | Filtrer sur l'hôte, l'utilisateur ou l'IP de l'alerte |
| 3 | Quels champs sont utiles ? | Barre **Fields** à gauche, valeurs les plus fréquentes |
| 4 | Qu'est-ce qui sort de l'ordinaire ? | `rare`, `stats count by … \| sort count` |
| 5 | Que s'est-il passé avant et après ? | Chronologie triée par `_time`, **Nearby Events** |
| 6 | Quels IOC extraire ? | `stats values()` sur IP, domaines, hashs, fichiers |
| 7 | D'autres machines sont-elles touchées ? | Rechercher les IOC sur `index=*` sans filtre d'hôte |

---

> [!TIP]
> **À retenir**
> - Toujours régler le **time picker** et préciser l'**index** en premier.
> - Le combo de base : **filtre** → `| stats count by …` → `| sort - count`.
> - **`rare`** et `stats dc()` pour trouver l'anormal, **`table … | sort _time`** pour la chronologie.
> - Event IDs à connaître par cœur : **4624, 4625, 4688, 4720, 4732, 7045, 1102, 4104**.
