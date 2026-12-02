# Pratique — Enrôlement d'un contrôleur de domaine dans Fleet

Cette fiche enrôle le contrôleur de domaine **ADHUGO** dans Fleet avec un Elastic Agent. Elle ajoute ensuite l'intégration **Windows** à sa politique pour collecter les journaux PowerShell et Sysmon. Elle suppose que la stack est déjà installée (voir [01-Installation](01-Installation.md)).

| Élément | Valeur |
|:--|:--|
| Hôte | ADHUGO (Windows Server, contrôleur de domaine) |
| Politique d'agent | `P1-Windows_Server` |
| Fleet Server | `https://192.168.81.158:8220` |
| Version de l'agent | 9.5.7 |
| Intégrations | **System** (créée avec la politique) + **Windows** |

---

## 1. Ajouter un agent

Dans **Fleet → Agents → Ajouter → Ajouter un agent**, sélectionner la politique `P1-Windows_Server` et laisser **Enregistrer dans Fleet (recommandé)**.

![Choix de la politique P1-Windows_Server](00-Images/01-Ajouter_agent.png)

> [!NOTE]
> À ce stade, la politique ne contient qu'une intégration : **System**. L'intégration Windows est ajoutée à l'étape 4.

## 2. Récupérer la commande d'installation

Kibana génère la commande pour chaque plateforme. Sélectionner **Windows x86_64** dans la liste déroulante.

![Commande d'installation générée par Kibana](00-Images/02-Commande_installation.png)

> [!WARNING]
> Kibana signale que l'intégration **System** nécessite des **privilèges racine**. Sur un contrôleur de domaine, il ne faut pas utiliser `--unprivileged`. Ce mode crée un compte local `elastic-agent-user`, ce qui est impossible sur un DC : l'enrôlement échoue et l'agent se désinstalle tout seul.

## 3. Installer l'agent sur l'AD

Lancer ce script dans PowerShell ISE **en administrateur** :

```powershell
cls
$ProgressPreference = 'SilentlyContinue'
Set-Location C:\
Remove-Item "C:\elastic-agent-*" -Recurse -Force -ErrorAction SilentlyContinue

Invoke-WebRequest -Uri https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.5.7+build202611302114-windows-x86_64.zip -OutFile elastic-agent-9.5.7+build202611302114-windows-x86_64.zip
Expand-Archive .\elastic-agent-9.5.7+build202611302114-windows-x86_64.zip -DestinationPath . -Force
Set-Location .\elastic-agent-9.5.7+build202611302114-windows-x86_64

.\elastic-agent.exe install --url=https://192.168.81.158:8220 --enrollment-token=<ENROLLMENT_TOKEN> --insecure --force

Start-Sleep -Seconds 15
& "C:\Program Files\Elastic\Agent\elastic-agent.exe" status
```

| Option | Rôle |
|:--|:--|
| `Remove-Item "C:\elastic-agent-*"` | Supprime les restes d'une tentative précédente |
| `--insecure` | Accepte le certificat auto-signé du Fleet Server |
| `--force` | Supprime la confirmation `[Y/n]`, qui bloque PowerShell ISE |

Pendant l'installation, Kibana attend que l'agent se connecte :

![Kibana en écoute de l'agent](00-Images/03-Ecoute_agent.png)

La sortie attendue se termine par `Successfully enrolled the Elastic Agent.` puis `Elastic Agent has been successfully installed.`.

L'agent apparaît alors **Sain** dans **Fleet → Agents** :

![Agent ADHUGO Sain sur P1-Windows_Server](00-Images/07-Agent_sain.png)

## 4. Ajouter l'intégration Windows

Dans **Fleet → Politiques d'agent → P1-Windows_Server → Ajouter une intégration**, choisir **Windows** et lui donner une description.

![Paramètres de l'intégration Windows](00-Images/04-Integration_Windows.png)

Activer les canaux à collecter :

| Canal | Contenu |
|:--|:--|
| **Forwarded** | Événements transférés (`ForwardedEvents`) |
| **Powershell** | Journal Windows PowerShell |
| **Powershell Operational** | `Microsoft-Windows-PowerShell/Operational` (Script Block Logging, 4104) |
| **Sysmon Operational** | `Microsoft-Windows-Sysmon/Operational` |

![Canaux de l'intégration Windows](00-Images/05-Canaux_Windows.png)

Valider avec **Enregistrer et déployer les modifications**. La politique contient maintenant les deux intégrations :

![Intégrations de la politique P1-Windows_Server](00-Images/06-Integrations_politique.png)

> [!IMPORTANT]
> Les journaux **Security**, **System** et **Application** (4624, 4625, 4720…) ne sont pas collectés par l'intégration Windows, mais par l'intégration **System**. L'intégration Windows ajoute PowerShell et Sysmon. Le canal Sysmon ne reçoit des événements qu'une fois Sysmon installé sur l'hôte.

## 5. Déployer Sysmon sur l'AD

**Sysmon** (Sysinternals) enrichit la journalisation Windows : création de processus avec ligne de commande et hash, connexions réseau, chargement de pilotes, accès à LSASS, etc. Il écrit dans le canal `Microsoft-Windows-Sysmon/Operational`, que l'intégration Windows collecte déjà. La configuration utilisée est celle de **SwiftOnSecurity**, une base reconnue qui filtre le bruit.

Lancer ce script dans PowerShell ISE **en administrateur** :

```powershell
cls
$ProgressPreference = 'SilentlyContinue'
New-Item -ItemType Directory C:\Sysmon -Force | Out-Null
Set-Location C:\Sysmon

# Téléchargement de Sysmon et de la configuration SwiftOnSecurity
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
Expand-Archive .\Sysmon.zip -DestinationPath . -Force
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig-export.xml

# Installation avec la configuration
.\Sysmon64.exe -accepteula -i .\sysmonconfig-export.xml

# Vérification
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 | Format-Table TimeCreated, Id, Message -AutoSize
```

| Commande | Rôle |
|:--|:--|
| `Sysmon64.exe -accepteula -i <config>` | Installe le service `Sysmon64` et le pilote `SysmonDrv` avec la configuration |
| `Get-Service Sysmon64` | Doit afficher **Running** |
| `Get-WinEvent -LogName "…Sysmon/Operational"` | Affiche les derniers événements Sysmon en local |

> [!NOTE]
> Dans ISE, la sortie de Sysmon s'affiche en rouge avec `NativeCommandError`. Ce n'est pas une erreur : Sysmon écrit sur le flux d'erreur. Le message `Sysmon64 started` confirme l'installation.

Commandes utiles par la suite :

| Commande | Rôle |
|:--|:--|
| `.\Sysmon64.exe -c` | Affiche la configuration active |
| `.\Sysmon64.exe -c .\sysmonconfig-export.xml` | Recharge une configuration modifiée sans réinstaller |
| `.\Sysmon64.exe -u force` | Désinstalle Sysmon |

### Vérifier la remontée dans Kibana

Dans **Discover**, sur la vue de données `logs-*` :

```
event.dataset : "windows.sysmon_operational" and host.name : "ADHUGO"
```

Pour générer des événements à coup sûr, lancer `notepad.exe` (Event ID **1**, création de processus) ou `Resolve-DnsName elastic.co` (Event ID **22**, requête DNS), puis filtrer par `event.code`.

| Event ID | Événement Sysmon |
|:--|:--|
| 1 | Création de processus |
| 3 | Connexion réseau |
| 11 | Création de fichier |
| 13 | Modification de registre |
| 22 | Requête DNS |

---

> [!TIP]
> **À retenir**
> - Sur un contrôleur de domaine, l'agent s'installe **en mode privilégié** (sans `--unprivileged`).
> - `--insecure` est nécessaire tant que le Fleet Server utilise un certificat auto-signé.
> - **System** collecte Security, System et Application ; **Windows** collecte PowerShell et Sysmon.
> - Une modification de politique est poussée automatiquement aux agents et augmente le numéro de révision.
> - Sysmon s'installe avec une configuration (`-i <config>`) et se met à jour avec `-c <config>` ; ses événements arrivent dans `windows.sysmon_operational`.
