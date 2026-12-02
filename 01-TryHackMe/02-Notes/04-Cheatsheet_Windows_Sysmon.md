# Cheatsheet — Event IDs Windows et Sysmon

Les journaux d'événements Windows sont la principale source de télémétrie d'un poste ou d'un serveur. Combinés à **Sysmon**, qui enrichit fortement la journalisation (processus, réseau, DNS, registre), ils permettent de reconstituer presque toute une attaque. Cette fiche regroupe les **Event IDs** à connaître en SOC.

---

## 1. Les journaux

| Journal | Contenu |
|:--|:--|
| **Security** | Authentification, comptes, privilèges : le plus important en SOC |
| **System** | Services, drivers, démarrage |
| **Application** | Applications |
| **PowerShell/Operational** | Activité PowerShell |
| **Sysmon/Operational** | Journal Sysmon (`Microsoft-Windows-Sysmon/Operational`), s'il est installé |

| Outil | Usage |
|:--|:--|
| **Observateur d'événements** | Interface graphique |
| `Get-WinEvent` | PowerShell |
| `wevtutil` | Ligne de commande |

---

## 2. Journal Security

### Authentification et sessions

| ID | Événement | Intérêt SOC |
|:-:|:--|:--|
| **4624** | Ouverture de session réussie | Qui, d'où, comment (voir le **Logon Type**) |
| **4625** | Échec d'ouverture de session | En masse : **brute force** ou **password spraying** |
| 4634 / 4647 | Fermeture de session | Fin de session |
| **4648** | Connexion avec identifiants explicites (`runas`) | Usage d'identifiants volés, mouvement latéral |
| **4672** | Privilèges spéciaux attribués | Connexion **administrateur** ou **SYSTEM** |

### Logon Types (dans le 4624)

| Type | Sens |
|:-:|:--|
| 2 | **Interactive** (au clavier) |
| 3 | **Réseau** (partage SMB) |
| 4 | **Batch** (tâche planifiée) |
| 5 | **Service** |
| 7 | Déverrouillage |
| 8 | NetworkCleartext (mot de passe en clair sur le réseau) |
| 9 | NewCredentials (`runas /netonly`) |
| 10 | **RemoteInteractive** (RDP) |
| 11 | Identifiants en cache |

### Comptes et groupes

| ID | Événement |
|:-:|:--|
| **4720** | Création d'un compte |
| 4722 / 4725 | Compte activé / désactivé |
| 4723 / 4724 | Changement / réinitialisation de mot de passe |
| 4726 | Compte supprimé |
| 4738 | Compte modifié |
| **4728** | Ajout à un groupe **global** de sécurité (ex. Domain Admins) |
| **4732** | Ajout à un groupe **local** de sécurité (ex. Administrateurs) |
| **4740** | Compte **verrouillé** |

### Kerberos (Active Directory)

| ID | Événement | Intérêt |
|:-:|:--|:--|
| 4768 | Demande de TGT | Connexion au domaine |
| 4769 | Demande de ticket de service | En masse : **Kerberoasting** |
| 4771 | Échec de pré-authentification | Brute force Kerberos |

### Exécution, persistance, effacement

| ID | Événement | Intérêt |
|:-:|:--|:--|
| **4688** | Création de processus | Processus et ligne de commande (si l'audit est activé) |
| 4689 | Fin de processus | |
| **4697** | Installation d'un service | **Persistance** |
| **4698** | Création d'une tâche planifiée | **Persistance** |
| **1102** | **Journal d'audit effacé** | L'attaquant **efface ses traces** : alerte forte |

---

## 3. Journal System

| ID | Événement | Intérêt |
|:-:|:--|:--|
| **7045** | Nouveau service installé | Persistance, outils de type PsExec |
| 7034 | Service arrêté de façon inattendue | Crash |
| 7036 | Service démarré ou arrêté | Changement d'état |

---

## 4. PowerShell

| ID | Journal | Événement |
|:-:|:--|:--|
| **4104** | PowerShell/Operational | **Script Block Logging** : le contenu des scripts exécutés, même décodés |
| 4103 | PowerShell/Operational | Journalisation des modules et pipelines |
| 400 / 800 | Windows PowerShell | Démarrage du moteur / exécution d'un pipeline |

---

## 5. Sysmon

| ID | Événement | Intérêt SOC |
|:-:|:--|:--|
| **1** | **Création de processus** | Ligne de commande, hash, parent : la **filiation** de l'attaque |
| 2 | Modification de la date de création d'un fichier | **Timestomping** |
| **3** | **Connexion réseau** | Processus ↔ IP:port : détection du **C2** |
| 4 | Changement d'état du service Sysmon | Sysmon arrêté (évasion ?) |
| 5 | Fin de processus | À corréler avec l'ID 1 |
| 6 | Chargement d'un driver | Driver malveillant, rootkit |
| **7** | Chargement d'une DLL | Injection, **DLL sideloading** |
| **8** | **CreateRemoteThread** | **Injection de code** dans un autre processus |
| 9 | RawAccessRead | Lecture disque brute |
| **10** | **ProcessAccess** | Accès à **`lsass.exe`** = **vol d'identifiants** |
| **11** | **Création de fichier** | Payload ou outil déposé |
| 12 / 13 / 14 | **Registre** (clé créée, valeur modifiée, renommage) | Persistance (clés **Run**) |
| 15 | Flux de fichier (ADS) | Code caché dans un **Alternate Data Stream** |
| 17 / 18 | Pipe nommé créé / connecté | C2 (Cobalt Strike…) |
| 19 / 20 / 21 | **WMI** | Persistance ou exécution via WMI |
| **22** | **Requête DNS** | Domaines contactés : **C2**, **exfiltration DNS** |
| 23 / 26 | Suppression de fichier (archivée / journalisée) | Effacement de preuves |
| 25 | Process tampering | **Process hollowing**, herpaderping |

---

## 6. Les priorités

| Objectif | Event IDs |
|:--|:--|
| Connexions | **4624**, **4625** (+ Logon Type), **4672** |
| Exécution | **4688**, **Sysmon 1**, **4104** |
| Réseau et C2 | **Sysmon 3**, **Sysmon 22** |
| Vol d'identifiants | **Sysmon 10** (accès à `lsass.exe`) |
| Persistance | **4720**, **4732**, **4698**, **7045**, Sysmon **13** |
| Effacement de traces | **1102** |

---

## 7. Commandes

```powershell
# Les 50 derniers événements Security
Get-WinEvent -LogName Security -MaxEvents 50

# Filtrer sur un Event ID
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625}

# Journal Sysmon
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 50
```

```bat
:: Avec wevtutil
wevtutil qe Security /c:20 /f:text /q:"*[System[(EventID=4624)]]"
```

---

> [!TIP]
> **À retenir**
> - **4624 / 4625** + Logon Type pour les connexions ; **Sysmon 1** pour la filiation des processus.
> - **Sysmon 3 / 22** pour le C2, **Sysmon 10** sur `lsass.exe` pour le vol d'identifiants.
> - **4720, 4732, 4698, 7045** signalent une persistance ; **1102** un effacement de traces.
