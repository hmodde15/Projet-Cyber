# Les Event IDs

L'**Event ID** est le numéro qui identifie le **type** d'événement : `4624` signifie toujours « connexion réussie », quelle que soit la machine. C'est le premier critère de recherche et de détection. Dans Splunk, il se trouve dans le champ **`EventCode`**.

---

## 1. Les Event IDs à connaître (journal Security)

| Event ID | Événement | Catégorie |
|:-:|:--|:--|
| **4624** | Ouverture de session réussie | Authentification |
| **4625** | Échec d'ouverture de session | Authentification |
| 4634 | Fermeture de session | Authentification |
| **4648** | Connexion avec identifiants explicites (`runas`) | Authentification |
| **4672** | Privilèges spéciaux attribués (admin) | Privilèges |
| 4776 | Validation d'identifiants **NTLM** | Authentification |
| 4768 / 4769 | Ticket Kerberos **TGT** / ticket de **service** | Kerberos |
| 4771 | Échec de pré-authentification Kerberos | Kerberos |
| **4688** | Création de processus | Exécution |
| 4689 | Fin de processus | Exécution |
| **4698** | Création de tâche planifiée | Persistance |
| **4720** | Création de compte | Comptes |
| 4722 / 4725 | Compte activé / désactivé | Comptes |
| 4726 | Compte supprimé | Comptes |
| 4738 | Compte modifié | Comptes |
| **4732** / 4733 | Membre **ajouté** / **retiré** d'un groupe local | Groupes |
| **4740** | Compte verrouillé | Comptes |
| 5140 | Accès à un partage réseau | Accès |
| **1102** | Journal d'audit effacé | Anti-forensic |

---

## 2. Lecture SOC des principaux

| Event ID | Ce qu'on surveille |
|:-:|:--|
| **4624** | Type de connexion (`LogonType` 3 = réseau, 10 = RDP), source, horaires inhabituels |
| **4625** | **Rafales** d'échecs : brute force ou password spraying |
| **4672** | Connexion d'un compte privilégié |
| **4688** | Processus suspects : `cmd.exe`, `powershell.exe`, `reg.exe`, `net.exe`, `wmic.exe` lancés par un parent inhabituel |
| **4720** | Création de compte, à rapprocher d'un ajout à un groupe admin (**4732**) |
| **4740** | Verrouillages répétés : attaque en cours |

> [!NOTE]
> Un Event ID n'est **pas une attaque** en soi : des milliers de 4624 sont normaux. C'est le **contexte** (compte, horaire, volume, source, parent) qui rend un événement suspect.

---

## 3. Dans Splunk

```spl
index=windows EventCode=4625

index=windows EventCode IN (4624, 4625)
| stats count by EventCode, host

index=windows EventCode=4625
| stats count by TargetUserName, IpAddress
| where count > 10
```

---

> [!TIP]
> **À retenir**
> - Incontournables : **4624, 4625, 4672, 4688, 4720, 4732, 4740, 1102**.
> - Dans Splunk : **`EventCode=`**.
> - Le **contexte** (volume, compte, source, parent) fait la détection, pas l'Event ID seul.
