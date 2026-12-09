# Playbook 3 — PowerShell suspect

L'alerte signale un `powershell.exe` lancé avec des **options d'évasion** (`-EncodedCommand`, `-W Hidden`, `-Exec Bypass`) ou des fonctions de **téléchargement et d'exécution en mémoire** (`IEX`, `DownloadString`, `Invoke-WebRequest`). PowerShell est un outil d'administration légitime : le verdict se joue sur les **arguments**, le **parent** et le **contenu décodé**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « PowerShell EncodedCommand », « Suspicious PowerShell download cradle », « Hidden PowerShell window » |
| **Sources** | Sysmon **1**, PowerShell **4104** (Script Block Logging), Security 4688, `ConsoleHost_history.txt` |
| **MITRE ATT&CK** | T1059.001 (PowerShell), T1027 (obfuscation), T1105 (transfert d'outils) |
| **Gravité par défaut** | **High** |

---

## Étape 1 — Lire la ligne de commande

| Argument | Signification | Signal |
|:--|:--|:--|
| `-EncodedCommand` / `-enc` / `-e` | Commande en **Base64 UTF-16LE** | Fort : l'attaquant cache le contenu |
| `-W Hidden` / `-WindowStyle Hidden` | Fenêtre **invisible** | Fort |
| `-Exec Bypass` / `-ExecutionPolicy Bypass` | Ignore la politique d'exécution | Moyen à fort |
| `-NoP`, `-NonI` | Sans profil, non interactif | Moyen, souvent combiné |
| `IEX` / `Invoke-Expression` | **Exécute** une chaîne de code | Fort |
| `DownloadString`, `DownloadFile`, `Invoke-WebRequest`, `wget`, `iwr` | **Télécharge** | Fort si combiné avec IEX ou un `.exe` |
| `Set-MpPreference -Disable…` | **Désactive Defender** | Critique (playbook [16](16-Playbook_Desactivation_defenses.md)) |

```spl
index=* EventCode=1 Image="*powershell.exe"
  (CommandLine="*-enc*" OR CommandLine="*EncodedCommand*" OR CommandLine="*IEX*"
   OR CommandLine="*DownloadString*" OR CommandLine="*Hidden*" OR CommandLine="*bypass*")
| table _time, host, User, ParentImage, CommandLine
| sort _time
```

---

## Étape 2 — Décoder la commande

| Étape | Outil |
|:-:|:--|
| 1 | Copier la chaîne après `-enc` |
| 2 | CyberChef : **From Base64** |
| 3 | CyberChef : **Decode text → UTF-16LE (1200)** |
| 4 | S'il reste du Base64, du **Gzip** ou du `-join` : recommencer (*Gunzip*, *From Base64*) |

En terminal : `echo <b64> | base64 -d | iconv -f UTF-16LE -t UTF-8`.

| Ce qu'on cherche dans le code décodé | Exemple |
|:--|:--|
| **URL** de téléchargement | `http://886e-181-215-214-32.ngrok.io/OUTSTANDING_GUTTER.exe` |
| **Chemin** d'écriture | `C:\Windows\Temp\`, `C:\ProgramData\` |
| **Persistance** | `schtasks /create`, clé Run |
| **Évasion** | `Set-MpPreference -DisableRealtimeMonitoring $true` |

> [!TIP]
> Si le **Script Block Logging** est activé, l'Event **4104** contient déjà le script **décodé** : `index=* EventCode=4104 | table _time, host, ScriptBlockText`.

---

## Étape 3 — Qui a lancé PowerShell ?

| Parent | Interprétation |
|:--|:--|
| `explorer.exe` (console ouverte à la main) | Possible activité admin : vérifier l'utilisateur |
| `winword.exe`, `excel.exe`, `outlook.exe` | **Macro** : playbook [2](02-Playbook_Execution_piece_jointe.md) |
| `wscript.exe`, `mshta.exe`, `cmd.exe` lancé par un fichier inconnu | **Chaîne d'infection** |
| `svchost.exe` / `taskeng.exe` | Lancé par une **tâche planifiée** : playbook [10](10-Playbook_Tache_planifiee_service.md) |
| `wsmprovhost.exe` | **PowerShell Remoting (WinRM)** : playbook [15](15-Playbook_Mouvement_lateral.md) |
| `services.exe` | Lancé par un **service** |

---

## Étape 4 — Qu'a fait le processus ?

```spl
index=* host=<poste> (EventCode=3 OR EventCode=11 OR EventCode=22) Image="*powershell.exe"
| table _time, EventCode, DestinationIp, DestinationPort, QueryName, TargetFilename
| sort _time
```

| Event | Question |
|:-:|:--|
| **3** | Vers quelle IP et quel port s'est-il connecté ? |
| **22** | Quels domaines a-t-il résolus ? |
| **11** | Quels fichiers a-t-il créés (`.exe`, `.ps1`, `.dll`) ? |
| **1** (enfants) | Quels processus a-t-il lancés ? |

Pour une session **interactive** (RDP), Sysmon ne voit qu'un `powershell.exe` : lire `C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt`.

---

## Étape 5 — Enrichir

URL, domaines et IP extraits du code décodé dans **VirusTotal**, **AbuseIPDB**, **URLhaus** ; hash des fichiers déposés dans **VirusTotal**. Rechercher les mêmes indicateurs sur tout le parc.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Code décodé qui **télécharge et exécute** | Script d'administration connu (SCCM, Intune, inventaire), déployé par l'IT |
| Parent Office, script ou binaire inconnu | Utilisateur admin, heure ouvrée, script identifié et attendu |
| Désactivation de Defender, chemin `Temp` / `Public` | Encodage utilisé par un outil d'entreprise documenté |

---

## Les IOC à relever

Ligne de commande **encodée et décodée**, URL et domaines, fichiers déposés et leurs hashs, IP contactées, compte et poste.

---

## Escalader

Un PowerShell qui **télécharge et exécute** du code, ou qui **désactive les défenses**, est un **True Positive** : escalade immédiate. Joindre la commande décodée au rapport.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [PS Eclipse](../03-Exercices/09-PS_Eclipse/01-PS_Eclipse.md) | `-exec bypass -enc` : Defender désactivé, téléchargement depuis **ngrok**, tâche en SYSTEM |
| [Boogeyman 1](../03-Exercices/03-Boogeyman1/01-Email_Analysis.md) | `iex (new-object net.webclient).downloadstring(...)` décodé depuis le LNK |
| [Tempest](../03-Exercices/02-Tempest/03-Initial_Access_Stage2_Execution.md) | PowerShell caché qui lance `certutil` au logon |

---

> [!TIP]
> **À retenir**
> - Arguments qui doivent alerter : **`-enc`**, **`-W Hidden`**, **`-Exec Bypass`**, **`IEX`**, **`DownloadString`**.
> - Décodage : **From Base64** + **Decode text (UTF-16LE)** ; l'Event **4104** donne directement le script.
> - Le **parent** et les événements **3 / 11 / 22** du processus confirment le verdict.
