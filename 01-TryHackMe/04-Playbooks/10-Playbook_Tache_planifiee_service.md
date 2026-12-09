# Playbook 10 — Tâche planifiée ou service suspect (Windows)

L'alerte signale la **création d'une tâche planifiée** (4698, `schtasks /create`) ou l'**installation d'un service** (7045, 4697, `sc create`). C'est la méthode de **persistance** la plus utilisée : le malware se relance au démarrage ou à intervalle régulier, souvent avec les droits **SYSTEM**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Potential Task Scheduler Identified », « Suspicious scheduled task created », « New service installed » |
| **Sources** | Security **4698** (tâche), **4697** (service) ; System **7045** (service) ; Sysmon **1** (`schtasks.exe`, `sc.exe`) |
| **MITRE ATT&CK** | T1053.005 (tâche planifiée), T1543.003 (service Windows) |
| **Gravité par défaut** | Medium ; **High** si la tâche lance un fichier dans un dossier utilisateur ou tourne en SYSTEM |

---

## Étape 1 — Comprendre le contexte

| Question | Observation à faire |
|:--|:--|
| **Quel type de machine ?** | Une tâche est banale sur un serveur de sauvegarde, **beaucoup plus suspecte** sur un poste utilisateur |
| **Qui l'a créée ?** | Rôle de l'utilisateur dans l'annuaire : admin système ou employé des RH ? |
| **Quand ?** | Heure ouvrée ou nuit ? |
| **Est-ce isolé ?** | Une tâche déployée par l'IT existe sur **des dizaines** de machines |

```spl
index=* EventCode=4698 "<nom_de_la_tâche>"
| stats count by host
```

---

## Étape 2 — Lire le contenu de la tâche ou du service

Pour une tâche, le champ **`Message`** du 4698 contient sa définition XML :

| Section | Contenu | Ce qui doit alerter |
|:--|:--|:--|
| **Triggers** | **Quand** elle s'exécute | Au démarrage (`onstart`), à chaque connexion (`onlogon`), toutes les X minutes, sur un **Event ID** précis |
| **Exec / Command** | **Ce qu'elle lance** | `powershell`, `certutil`, `cmd /c`, un exécutable dans `Temp`, `Public`, `AppData`, `ProgramData` |
| **Principal / RunAs** | **Sous quel compte** | **SYSTEM** = privilèges maximaux |

Ou directement depuis la ligne de commande (Sysmon 1) :

```spl
index=* EventCode=1 (Image="*schtasks.exe" CommandLine="*/create*") OR (Image="*sc.exe" CommandLine="*create*")
| table _time, host, User, ParentImage, CommandLine
| sort _time
```

| Option `schtasks` | Signification |
|:--|:--|
| `/TN` | Nom de la tâche (souvent **imite Windows** : `WindowsUpdate`, `OfficUpdater`) |
| `/TR` | Programme lancé |
| `/SC ONSTART`, `ONLOGON`, `DAILY`, `ONEVENT` | Déclencheur |
| `/RU SYSTEM` | Exécution en **SYSTEM** |
| `/F` | Écrase une tâche existante |

Pour un service : `index=* EventCode=7045 | table _time, host, Service_Name, Service_File_Name, Service_Start_Type, Service_Account`.

---

## Étape 3 — Analyser le programme lancé

| Contrôle | Méthode |
|:--|:--|
| **Chemin** | `C:\Windows\Temp\`, `C:\Users\…\AppData\Local\Temp\`, `C:\Users\Public\`, `C:\ProgramData\` = suspect |
| **Nom** | Imite un fichier système : `update.exe`, `svchost32.exe` |
| **Hash** | Sysmon 1 (`Hashes`) → VirusTotal |
| **Commande** | Téléchargement (`certutil -urlcache`), PowerShell encodé → décoder (playbook [3](03-Playbook_PowerShell_suspect.md)) |
| **Domaine** contacté | VirusTotal, URLhaus : typosquatting ? |

---

## Étape 4 — La tâche s'est-elle exécutée ?

```spl
index=* host=<machine> EventCode=1 Image="*<programme>*"
| table _time, User, Image, ParentImage, CommandLine
```

| Parent du programme | Origine |
|:--|:--|
| `svchost.exe` (service *Schedule*) | **Tâche planifiée** |
| `services.exe` | **Service** |
| `User = NT AUTHORITY\SYSTEM` | Exécuté avec les **privilèges maximaux** |

---

## Étape 5 — Comment la tâche a-t-elle été créée ?

Remonter le **parent** de `schtasks.exe` / `sc.exe` : `powershell.exe` encodé, `cmd.exe` lancé par un document, malware inconnu ? Puis chercher l'accès initial (phishing, force brute, téléchargement).

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Programme dans un dossier **utilisateur** ou **Temp** | Tâche d'un logiciel connu (Google Update, OneDrive, antivirus), signée |
| `certutil`, PowerShell encodé ou téléchargement dans la commande | Déploiement IT documenté, présent sur de nombreuses machines |
| Nom qui imite Windows, créateur sans rôle technique | Admin système, en journée, avec ticket |
| `/RU SYSTEM` + déclencheur `onstart` sur un poste | |

---

## Les IOC à relever

Nom de la tâche ou du service, commande complète, déclencheur, compte d'exécution, programme lancé (chemin + hash), URL / domaine, créateur et machine.

---

## Escalader

Une tâche ou un service qui lance un **programme malveillant** est un **True Positive** : escalader pour supprimer la persistance, analyser le programme et trouver l'**accès initial**.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [PS Eclipse](../03-Exercices/09-PS_Eclipse/01-PS_Eclipse.md) | `schtasks /Create … /SC ONEVENT … /RU SYSTEM` puis `/Run` ; binaire lancé par `svchost.exe` en SYSTEM |
| [Benign](../03-Exercices/08-Benign/01-Benign.md) | Tâche `OfficUpdater` qui lance `update.exe` depuis `Temp` au démarrage |
| [Boogeyman 2](../03-Exercices/04-Boogeyman2/02-Spear_Phishing_Human_Ressources.md) | Tâche `Updater` quotidienne qui exécute une charge stockée dans le registre |
| [Tempest](../03-Exercices/02-Tempest/07-Action_On_Objectives_Fully_Owned_Machine.md) | Service `TempestUpdate2` en démarrage automatique vers `final.exe` |

---

> [!TIP]
> **À retenir**
> - **4698** = tâche, **7045** / **4697** = service ; Sysmon 1 montre `schtasks /create` et `sc create`.
> - Lire **Triggers**, **Exec** et **Principal** : `Temp` + `SYSTEM` + `onstart` = persistance malveillante.
> - Le programme lancé par une tâche a pour parent **`svchost.exe`** ; par un service, **`services.exe`**.
