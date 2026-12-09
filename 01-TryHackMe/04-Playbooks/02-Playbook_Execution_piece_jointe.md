# Playbook 2 — Exécution d'une pièce jointe (Office, LNK, double extension)

L'EDR ou le SIEM signale qu'un **document Office**, un **raccourci LNK** ou un **fichier à double extension** a lancé un processus. C'est le moment où un phishing devient une **infection** : il faut reconstituer la chaîne d'exécution et savoir jusqu'où le malware est allé.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Office application spawned a child process », « Suspicious execution from Downloads », « LNK launching PowerShell » |
| **Sources** | Sysmon **1** (processus), **11** (fichiers), **3** (réseau), **22** (DNS) ; EDR |
| **MITRE ATT&CK** | T1204.002 (exécution par l'utilisateur), T1566.001, T1059 |
| **Gravité par défaut** | **High** |

---

## Étape 1 — Lire l'alerte

| Champ | Ce qu'on en tire |
|:--|:--|
| **Parent** | `winword.exe`, `excel.exe`, `outlook.exe`, `explorer.exe` |
| **Enfant** | `powershell.exe`, `cmd.exe`, `wscript.exe`, `mshta.exe`, `msdt.exe`, `rundll32.exe` |
| **Ligne de commande** | Téléchargement ? Encodage ? Chemin du fichier ? |
| **Utilisateur et poste** | Qui a ouvert le fichier |

| Parent → enfant | Verdict |
|:--|:--|
| `explorer.exe → winword.exe` | Normal : l'utilisateur ouvre un document |
| `winword.exe → powershell.exe` | **Macro malveillante** probable |
| `winword.exe → msdt.exe` | **Follina** (CVE-2022-30190) |
| `explorer.exe → powershell.exe` juste après la création d'un `.lnk` | **LNK piégé** |
| `explorer.exe → facture.pdf.exe` | **Double extension** exécutée |
| Chemin sur `E:\`, `F:\` | Exécution depuis une **clé USB** |

---

## Étape 2 — Retrouver le fichier d'origine

```spl
index=* host=<poste> EventCode=11
  (TargetFilename="*\\Downloads\\*" OR TargetFilename="*\\Temp\\*" OR TargetFilename="*.lnk")
| table _time, Image, TargetFilename
| sort _time
```

| Séquence typique | Interprétation |
|:--|:--|
| Event 11 `invoice.zip` → Event 11 `invoice.pdf.exe` → Event 1 `invoice.pdf.exe` | Archive téléchargée, extraite, puis exécutée |
| Event 11 `Visit our website!.lnk` → Event 1 `explorer.exe → powershell.exe` | Le LNK ne laisse **pas** de trace d'exécution : on voit sa **création** puis PowerShell |
| Event 1 `chrome.exe` puis `winword.exe` ouvre `free_magicules.doc` | Document téléchargé puis ouvert |

---

## Étape 3 — Reconstituer l'arbre des processus

Remonter avec `ParentProcessId`, puis descendre avec les enfants :

```spl
index=* host=<poste> EventCode=1
| table _time, ProcessId, ParentProcessId, ParentImage, Image, CommandLine
| sort _time
```

```text
explorer.exe ─► winword.exe ─► powershell.exe -enc … ─► curl.exe / certutil ─► C:\Temp\payload.exe ─► connexion C2
```

| Pour chaque processus, noter… |
|:--|
| Le **chemin** (`C:\Users\Public`, `AppData`, `Temp`, `ProgramData` = suspect) |
| La **ligne de commande** complète |
| Le **hash** (champ `Hashes`) |
| Le **ProcessId**, pour les recherches suivantes |

> [!TIP]
> Une commande PowerShell encodée se décode dans CyberChef : **From Base64** puis **Decode text (UTF-16LE)**. Voir le [playbook 3](03-Playbook_PowerShell_suspect.md).

---

## Étape 4 — Qu'a fait le malware ensuite ?

| Question | Event Sysmon | Requête |
|:--|:-:|:--|
| A-t-il **téléchargé** autre chose ? | 11 | `EventCode=11 Image="*powershell.exe"` |
| A-t-il contacté **Internet** ? | 3 | `EventCode=3 ProcessId=<pid>` |
| Quels **domaines** ? | 22 | `EventCode=22 ProcessId=<pid>` |
| A-t-il **persisté** ? | 13, 11 | Clé Run, dossier Startup, `schtasks` (playbooks [10](10-Playbook_Tache_planifiee_service.md) et [11](11-Playbook_Cle_Run_Startup.md)) |
| A-t-il fait de la **reconnaissance** ? | 1 | `whoami`, `net user`, `ipconfig` (playbook [12](12-Playbook_Reconnaissance_poste.md)) |

---

## Étape 5 — Enrichir et mesurer l'étendue

| Indicateur | Action |
|:--|:--|
| Hash du document et des payloads | VirusTotal, MalwareBazaar |
| Domaines et IP contactés | VirusTotal, AbuseIPDB, date de création du domaine |
| Même hash ou même domaine sur d'autres postes ? | `index=* ("<domaine>" OR "<sha256>") \| stats count by host` |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Office lance PowerShell avec **téléchargement** ou **encodage** | Macro métier connue, documentée, signée (ex. export comptable) |
| Fichier exécuté depuis `Downloads` / `Temp` avec double extension | Installeur légitime téléchargé par l'IT |
| Hash ou domaine connus comme malveillants | Hash d'un logiciel signé par un éditeur connu |

---

## Les IOC à relever

Nom et hash du document, chaîne de processus, URL et domaines de téléchargement, fichiers déposés (chemins complets), IP de C2, mécanismes de persistance.

---

## Escalader

Une pièce jointe malveillante **exécutée** est un **True Positive à escalader immédiatement** : le poste doit être **isolé** par le L2 / l'IR. Le rapport précise l'heure d'ouverture, la chaîne de processus et les IOC.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Tempest](../03-Exercices/02-Tempest/02-Initial_Access_Malicious_Document.md) | `free_magicules.doc` → `msdt.exe` (**Follina**) → PowerShell encodé |
| [Boogeyman 1](../03-Exercices/03-Boogeyman1/02-Endpoint_Security.md) | **LNK** qui lance un PowerShell encodé, exécuté **en mémoire** |
| [Boogeyman 2](../03-Exercices/04-Boogeyman2/02-Spear_Phishing_Human_Ressources.md) | Macro → `update.js` (**wscript**) → `updater.exe` |
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | ISO → HTA (**mshta**) → DLL (**rundll32**) |

---

> [!TIP]
> **À retenir**
> - Le **parent** fait le verdict : `winword.exe → powershell.exe` n'est jamais anodin.
> - Un LNK se détecte par sa **création** (Sysmon 11) suivie de `explorer.exe → powershell.exe`.
> - Toujours dérouler la suite : **téléchargement (11) → réseau (3, 22) → persistance (13) → reconnaissance (1)**.
