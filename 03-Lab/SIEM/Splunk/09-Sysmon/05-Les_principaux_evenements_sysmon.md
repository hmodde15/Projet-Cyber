# Les principaux événements Sysmon

Chaque Event ID Sysmon répond à une question d'investigation précise. Cette fiche détaille les événements les plus utiles en SOC, avec leurs **champs clés** et ce qu'ils permettent de détecter.

---

## 1. Vue d'ensemble

| Event ID | Événement | Question | Intérêt SOC |
|:-:|:--|:--|:-:|
| **1** | Process Create | Quel programme, lancé par qui, avec quelle commande ? | Très élevé |
| **3** | Network Connection | Quel processus contacte quelle IP et quel port ? | Très élevé |
| 5 | Process Terminated | Quand le processus s'est-il arrêté ? | Faible |
| 7 | Image Loaded | Quelle DLL a été chargée ? | Moyen |
| **10** | Process Access | Quel processus lit la mémoire d'un autre (`lsass.exe`) ? | Élevé |
| **11** | File Create | Quel fichier a été créé, par quel processus ? | Très élevé |
| 12 | Registry Create/Delete | Quelle clé a été créée ou supprimée ? | Élevé |
| **13** | Registry Value Set | Quelle valeur a été écrite ? | Élevé |
| 14 | Registry Rename | Quelle clé ou valeur a été renommée ? | Moyen |
| **22** | DNS Query | Quel processus a résolu quel domaine ? | Très élevé |

---

## 2. Les champs clés

| Event ID | Champs | Exemple suspect |
|:-:|:--|:--|
| **1** | `Image`, `CommandLine`, `ParentImage`, `User`, `Hashes` | `WINWORD.EXE` → `powershell.exe -enc …` |
| **3** | `Image`, `DestinationIp`, `DestinationPort`, `Protocol` | `powershell.exe` → IP externe sur le port 4444 |
| **10** | `SourceImage`, `TargetImage`, `GrantedAccess` | Un outil inconnu ouvre `lsass.exe` en lecture (`0x1010`) |
| **11** | `Image`, `TargetFilename` | `C:\Users\…\Downloads\payload.exe` créé par un navigateur ou un script |
| **13** | `TargetObject`, `Details` | Valeur ajoutée dans `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| **22** | `Image`, `QueryName` | `powershell.exe` résout un domaine inconnu ou très récent |

---

## 3. Lecture SOC

| Domaine | Event IDs | Ce qu'on cherche |
|:--|:--|:--|
| **Exécution** | 1 | Filiation anormale, ligne de commande encodée, LOLBins (`certutil`, `mshta`, `rundll32`) |
| **C2 et exfiltration** | 3, 22 | Processus non navigateur qui communique vers Internet, domaines suspects |
| **Dépôt de charges** | 11 | Exécutables ou scripts dans `Downloads`, `Temp`, `AppData` |
| **Persistance** | 12, 13 | Clés `Run`, `RunOnce`, services |
| **Vol d'identifiants** | 10 | Accès à `lsass.exe` |

---

> [!TIP]
> **À retenir**
> - Priorités : **1** (processus), **3** (réseau), **11** (fichiers), **13** (registre), **22** (DNS), **10** (`lsass`).
> - Le champ **`ParentImage`** de l'Event 1 révèle les filiations anormales.
> - Les Events **3 et 22** relient un **processus** à une **destination réseau**.
