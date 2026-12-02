# Installer Sysmon

Installation de Sysmon sur le poste **Windows 11** du laboratoire. Sysmon s'installe en une commande, en tant que **service** et **driver**, et crée son propre journal.

---

## 1. Télécharger

Télécharger **Sysmon.zip** depuis la page Sysinternals de Microsoft Learn, puis l'extraire dans `C:\Tools\Sysmon`.

![Page de téléchargement de Sysmon](00-Images/sysmon.png)

| Fichier | Usage |
|:--|:--|
| `Sysmon64.exe` | Windows **64 bits** (à utiliser) |
| `Sysmon.exe` | Windows 32 bits |
| `Sysmon64a.exe` | Windows ARM64 |

---

## 2. Installer

Dans un **PowerShell administrateur** :

```powershell
cd C:\Tools\Sysmon
.\Sysmon64.exe -accepteula -i
```

![Installation de Sysmon](00-Images/install.png)

| Option | Effet |
|:--|:--|
| `-accepteula` | Accepte la licence Sysinternals |
| `-i` | Installe le service (`-i config.xml` pour installer directement avec une configuration) |
| `-c <fichier>` | Charge ou met à jour une configuration |
| `-c` | Affiche la configuration **en cours** |
| `-s` | Affiche le **schéma** de configuration |
| `-u` | Désinstalle |

---

## 3. Vérifier

| Vérification | Commande |
|:--|:--|
| Service actif | `Get-Service Sysmon64` (doit être **Running**) |
| Processus | `Get-Process Sysmon64` |
| Configuration en cours | `.\Sysmon64.exe -c` |
| Journal présent | Observateur → Applications and Services Logs → Microsoft → Windows → **Sysmon → Operational** |

![Journal Sysmon Operational](00-Images/journal.png)

---

## 4. Dépannage

| Symptôme | Vérification |
|:--|:--|
| Le service ne démarre pas | Console administrateur ? Antivirus qui bloque ? `Get-Service Sysmon64` |
| Journal absent | Sysmon réellement installé ? `.\Sysmon64.exe -c` |
| Peu d'événements | Aucune configuration chargée : fiche 03 |

---

> [!TIP]
> **À retenir**
> - Installation : **`Sysmon64.exe -accepteula -i`** dans une console administrateur.
> - `-c fichier.xml` charge une configuration, `-c` seul affiche celle en cours, `-u` désinstalle.
> - Vérifier le service **Sysmon64** et le journal **Sysmon/Operational**.
