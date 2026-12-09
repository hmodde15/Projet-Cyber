# Playbook 11 — Clé Run ou dossier Startup (persistance au logon)

L'alerte signale l'ajout d'une valeur dans une **clé Run** du registre (Sysmon **13**) ou la création d'un fichier dans le **dossier Startup** (Sysmon **11**). Ces deux mécanismes relancent un programme **à chaque ouverture de session** : ils sont simples, discrets et très utilisés par les stealers et les RAT.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Registry Run key modified », « File created in Startup folder », « Autorun persistence » |
| **Sources** | Sysmon **13** (registre), **11** (fichier), **1** (processus `reg.exe`, PowerShell) |
| **MITRE ATT&CK** | T1547.001 (clés Run / dossier Startup) |
| **Gravité par défaut** | Medium ; **High** si le programme est inconnu ou dans un dossier temporaire |

---

## Étape 1 — Identifier l'emplacement modifié

| Emplacement | Portée |
|:--|:--|
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Utilisateur courant |
| `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` | Tous les utilisateurs (droits admin requis) |
| `…\RunOnce` | Une seule exécution au prochain logon |
| `C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\` | Dossier Startup de l'utilisateur |
| `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\` | Dossier Startup commun |

```spl
index=* EventCode=13 TargetObject="*\\CurrentVersion\\Run*"
| table _time, host, User, Image, TargetObject, Details
| sort _time
```

```spl
index=* EventCode=11 TargetFilename="*\\Start Menu\\Programs\\Startup\\*"
| table _time, host, User, Image, TargetFilename
| sort _time
```

---

## Étape 2 — Évaluer la valeur ajoutée

| Élément | Signal suspect |
|:--|:--|
| **Nom de la valeur** | Générique ou trompeur : `Updater`, `WindowsHelper`, `GoogleChromeC`, `debug` |
| **Données (Details)** | Chemin dans `Temp`, `Public`, `AppData`, `ProgramData` ; `powershell -enc` ; `mshta`, `rundll32` |
| **Processus qui écrit** (`Image`) | `powershell.exe`, `reg.exe`, `cmd.exe`, un exécutable inconnu |
| **Fichier dans Startup** | Ce dossier est normalement **presque vide** : `.lnk`, `.vbs`, `.bat`, `.exe` inconnus = suspect |

> [!NOTE]
> Certains malwares stockent leur **charge elle-même** (en Base64) dans une valeur de registre, et la tâche ou la clé Run ne fait que la lire et l'exécuter. Lire **toutes** les valeurs modifiées par le même processus.

---

## Étape 3 — Remonter au processus qui a écrit

Prendre le **ProcessId** de l'Event 13 / 11, puis retrouver son Event **1** : ligne de commande, parent, utilisateur, hash.

```spl
index=* host=<machine> EventCode=1 ProcessId=<pid>
| table _time, User, ParentImage, Image, CommandLine, Hashes
```

| Chaîne observée | Interprétation |
|:--|:--|
| `winword.exe → powershell.exe → reg add …\Run` | Persistance posée **par la macro** |
| `invoice.pdf.exe → reg.exe` | Persistance posée **par le malware** |
| Installeur signé d'un éditeur connu | Logiciel légitime (Teams, OneDrive, Spotify) |

---

## Étape 4 — Le programme s'est-il exécuté ?

Au logon, le programme a pour parent **`explorer.exe`** (normal en apparence) :

```spl
index=* host=<machine> EventCode=1 Image="*<programme>*"
| table _time, User, ParentImage, CommandLine
```

Puis vérifier ses connexions (Sysmon **3**, **22**) : playbook [13](13-Playbook_Communication_C2.md).

---

## Étape 5 — Enrichir

Hash du programme dans **VirusTotal**, domaines et IP contactés, recherche de la même valeur de registre sur les autres postes.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Programme inconnu dans un dossier temporaire ou public | Logiciel d'entreprise connu, signé, dans `Program Files` |
| Valeur écrite par PowerShell, `reg.exe` lancé par un script ou un document | Installation par l'utilisateur d'un logiciel autorisé |
| PowerShell encodé ou LOLBin dans la valeur | Raccourci Startup créé par l'IT |

---

## Les IOC à relever

Clé et nom de valeur, données complètes, fichier Startup (chemin), processus qui a écrit, programme lancé (chemin + hash), utilisateur et poste.

---

## Escalader

Une clé Run ou un fichier Startup qui lance un **programme malveillant** est un **True Positive** : escalader avec la chaîne complète. Supprimer uniquement la clé ne suffit pas : il faut trouver l'**infection d'origine**.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Tempest](../03-Exercices/02-Tempest/03-Initial_Access_Stage2_Execution.md) | Implant extrait dans le **dossier Startup**, relancé à chaque logon |
| [Boogeyman 2](../03-Exercices/04-Boogeyman2/02-Spear_Phishing_Human_Ressources.md) | Charge Base64 stockée dans la valeur **`debug`** de `HKCU\Software\Microsoft\Windows\CurrentVersion` |
| [Warzone 1](../03-Exercices/06-Warzone1/02-Conclusion.md) | Valeur Run **`GoogleChromeC`** qui relance l'interpréteur REBOL |

---

> [!TIP]
> **À retenir**
> - **Sysmon 13** sur `…\CurrentVersion\Run`, **Sysmon 11** dans `…\Startup\`.
> - Juger le **chemin** du programme, le **nom** de la valeur et le **processus qui a écrit**.
> - Au logon, le parent est `explorer.exe` : ne pas se laisser rassurer, regarder le **chemin**.
