# Les principaux journaux Windows

Chaque journal Windows a sa fonction. Savoir lequel contient quoi permet de choisir ce qu'on **collecte** dans Splunk et où **chercher** pendant une investigation.

---

## 1. Les journaux de Windows Logs

| Journal | Contenu | Usage principal | Exemples |
|:--|:--|:--|:--|
| **Security** | Événements d'**audit** | **Cybersécurité** | 4624, 4625, 4688, 4720 |
| **System** | Composants Windows : services, drivers, arrêts | Diagnostic, persistance | 7045 (service installé), 6005/6006 (démarrage/arrêt du journal) |
| **Application** | Événements des logiciels | Dépannage applicatif | Crash d'application (1000) |
| **Setup** | Installation de rôles et de mises à jour | Déploiement | |
| **Forwarded Events** | Événements reçus d'autres machines | Centralisation **WEF** | |

> [!IMPORTANT]
> Le journal **Security** n'enregistre que ce que la **stratégie d'audit** autorise. Sans audit de *Process Creation*, il n'y a **aucun 4688**, même si des processus sont lancés (fiche 07).

---

## 2. Les journaux spécialisés utiles au SOC

Dans **Applications and Services Logs** :

| Journal | Contenu |
|:--|:--|
| `Microsoft-Windows-Sysmon/Operational` | Télémétrie Sysmon (module 09) |
| `Microsoft-Windows-PowerShell/Operational` | **4104** : contenu des scripts PowerShell |
| `Microsoft-Windows-Windows Defender/Operational` | Détections antivirus (1116, 1117) |
| `Microsoft-Windows-TaskScheduler/Operational` | Tâches planifiées |
| `Microsoft-Windows-TerminalServices-*` | Sessions RDP |

---

## 3. Ce que l'on collecte

```ini
[WinEventLog://Security]
index = windows

[WinEventLog://System]
index = windows

[WinEventLog://Application]
index = windows

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
index = windows
```

---

> [!TIP]
> **À retenir**
> - **Security** = audit, le journal du SOC ; **System** = services (7045) ; **Application** = logiciels.
> - Le contenu de Security dépend de la **stratégie d'audit**.
> - Compléter avec **PowerShell/Operational**, **Sysmon** et **Defender**.
