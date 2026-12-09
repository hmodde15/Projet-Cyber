# Playbook 15 — Mouvement latéral

L'alerte signale qu'un compte ou une machine **rebondit vers d'autres systèmes internes** : connexions RDP entre postes, exécution à distance via **WinRM** ou **PsExec**, **WMIC** avec `/node:`, connexions SSH internes, Pass-the-Hash. L'attaquant n'est plus sur une seule machine : il **s'étend** vers les serveurs et les contrôleurs de domaine.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Remote execution via WinRM », « PsExec service installed », « Internal RDP from workstation », « Admin account used on multiple hosts » |
| **Sources** | Security **4624** (Types 3 et 10), **4648**, **7045** ; Sysmon **1** (`wsmprovhost.exe`, `wmiprvse.exe`), **3** (ports 445, 3389, 5985) |
| **MITRE ATT&CK** | T1021.001 (RDP), T1021.002 (SMB / admin shares), T1021.006 (WinRM), T1047 (WMI), T1550.002 (Pass-the-Hash) |
| **Gravité par défaut** | **High** à **Critical** |

---

## Étape 1 — Identifier la technique

| Technique | Port | Trace sur la machine **cible** |
|:--|:-:|:--|
| **RDP** | 3389 | 4624 **Type 10** depuis une IP interne |
| **PsExec / SMB** | 445 | 4624 **Type 3** + **7045** (service `PSEXESVC` ou nom aléatoire) |
| **WinRM / PowerShell Remoting** | 5985 / 5986 | Processus enfants de **`wsmprovhost.exe`** |
| **WMI** | 135 + dynamiques | Processus enfants de **`wmiprvse.exe`** ; sur la source : `wmic /node:<cible> process call create` |
| **Pass-the-Hash** | 445 | 4624 Type 3 avec `Logon Process: NtLmSsp`, après un `sekurlsa::pth` |
| **SSH** (Linux) | 22 | `Accepted publickey/password` depuis une IP interne |

---

## Étape 2 — Cartographier les connexions internes

```spl
index=* EventCode=4624 Logon_Type IN (3, 10) Source_Network_Address="10.*"
| stats count, dc(host) as cibles, values(host) as machines by Account_Name, Source_Network_Address
| sort - cibles
```

| Signal | Interprétation |
|:--|:--|
| Un compte qui se connecte à **beaucoup de machines** en peu de temps | Propagation |
| Un **poste utilisateur** qui ouvre des sessions sur des **serveurs** | Inhabituel : les admins passent par des bastions |
| Compte admin utilisé depuis une machine **déjà suspecte** | Identifiants volés |
| Connexions vers le **contrôleur de domaine** | Cible finale |

---

## Étape 3 — Voir ce qui a été exécuté sur la cible

```spl
index=* host=<cible> EventCode=1 ParentImage IN ("*wsmprovhost.exe", "*wmiprvse.exe", "*PSEXESVC.exe", "*services.exe")
| table _time, User, ParentImage, Image, CommandLine
| sort _time
```

```spl
index=* host=<cible> EventCode=7045
| table _time, Service_Name, Service_File_Name, Service_Account
```

| Constat | Interprétation |
|:--|:--|
| `wsmprovhost.exe → powershell.exe → mimikatz` | Commandes **à distance** via WinRM |
| Service au nom aléatoire pointant vers `\\ADMIN$\…` ou `C:\Windows\…exe` | Exécution type **PsExec** |
| `wmiprvse.exe → powershell.exe -enc` | Exécution à distance via **WMI** |

---

## Étape 4 — Remonter à la machine source et aux identifiants

| Question | Méthode |
|:--|:--|
| D'où vient la connexion ? | `Source_Network_Address` du 4624 → machine source |
| Quel compte ? Comment l'attaquant l'a-t-il obtenu ? | Dump LSASS, identifiants en clair, force brute : playbook [14](14-Playbook_Vol_identifiants.md) |
| Y a-t-il un **tunnel** ? | Outils comme **Chisel** (`ch.exe … R:socks`), connexions sortantes persistantes |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Source = machine déjà **compromise** | Admin IT depuis un **bastion** ou son poste d'administration |
| Compte volé, Pass-the-Hash, outils offensifs exécutés | Outil de déploiement (SCCM, Ansible) qui utilise WinRM / PsExec, documenté |
| Propagation rapide vers de nombreuses machines | Maintenance planifiée avec ticket |

---

## Les IOC à relever

Machine source et machines cibles, comptes utilisés, technique (RDP, WinRM, PsExec, WMI), commandes exécutées à distance, services créés, chronologie des rebonds.

---

## Escalader

**Escalade immédiate** : plusieurs machines sont touchées. Le rapport donne la **carte des rebonds** (source → cibles, heures, comptes) pour que le L2 / l'IR isole les machines et réinitialise les comptes.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | Rebond vers `WKSTN-1327` via **WinRM** (`wsmprovhost.exe`) avec des identifiants trouvés en clair, puis vers le DC |
| [Tempest](../03-Exercices/02-Tempest/05-Discovery_Internal_Reconnaissance.md) | Tunnel **SOCKS inversé** (Chisel) pour atteindre **WinRM** sur le port 5985 |

---

> [!TIP]
> **À retenir**
> - Côté cible : **4624 Type 3 / 10** depuis une IP interne, **7045** (PsExec), enfants de **`wsmprovhost.exe`** (WinRM) ou **`wmiprvse.exe`** (WMI).
> - Un compte qui touche **beaucoup de machines** en peu de temps = propagation.
> - Toujours remonter à la **machine source** et à l'**origine des identifiants**.
