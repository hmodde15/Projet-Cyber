# PS Eclipse — 2. Conclusion : le ransomware BlackSun

La crainte du client est **fondée** : le poste de Keegan (`DESKTOP-TBV8NEF`) a été touché par le ransomware **BlackSun**. Une commande PowerShell encodée a **désactivé Windows Defender**, téléchargé un binaire depuis un tunnel **ngrok** et l'a exécuté en **SYSTEM** via une tâche planifiée. Un script PowerShell a ensuite chiffré des fichiers, déposé une note de rançon et changé le fond d'écran.

```text
PowerShell -enc ─► Defender désactivé ─► OUTSTANDING_GUTTER.exe (ngrok) ─► schtasks /RU SYSTEM ─► script.ps1 (BlackSun) ─► Chiffrement + note + fond d'écran
```

---

## 1. La chronologie (16 mai 2022)

| # | Phase | Ce qui s'est passé |
|:-:|:--|:--|
| 1 | **Exécution** | `powershell.exe -exec bypass -enc …` lancé sous le compte de **keegan** |
| 2 | **Évasion** | `Set-MpPreference -DisableRealtimeMonitoring $true` : protection en temps réel de **Defender désactivée** |
| 3 | **Téléchargement** | `OUTSTANDING_GUTTER.exe` récupéré depuis `886e-181-215-214-32.ngrok.io` vers `C:\Windows\Temp\` |
| 4 | **Élévation / persistance** | Tâche planifiée `OUTSTANDING_GUTTER.exe` en **`/RU SYSTEM`**, déclenchée par l'événement 777, puis lancée avec `/Run` : le binaire s'exécute à 13:34:23 en **`NT AUTHORITY\SYSTEM`**, avec `svchost.exe` (Planificateur de tâches) comme parent |
| 5 | **Command & Control** | Le binaire contacte `9030-181-215-214-32.ngrok.io` (`3.22.30.40`) |
| 6 | **Téléchargement** | `C:\Windows\Temp\script.ps1` déposé : en réalité **`BlackSun.ps1`** (38/61 sur VirusTotal) |
| 7 | **Impact** | Fichiers chiffrés avec l'extension **`.BlackSun`**, note `BlackSun_README.txt`, fond d'écran `blacksun.jpg` |

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Poste / utilisateur** | `DESKTOP-TBV8NEF` / `keegan` |
| **URL de téléchargement** | `hxxp://886e-181-215-214-32[.]ngrok[.]io/OUTSTANDING_GUTTER[.]exe` |
| **C2** | `9030-181-215-214-32[.]ngrok[.]io` (`3[.]22[.]30[.]40`) |
| **Binaire** | `C:\Windows\Temp\OUTSTANDING_GUTTER.exe` |
| **Script** | `C:\Windows\Temp\script.ps1` = `BlackSun.ps1` |
| **SHA-256 du script** | `e5429f2e44990b3d4e249c566fbf19741e671c0e40b809f87248d9ec9114bef9` |
| **Tâche planifiée** | `OUTSTANDING_GUTTER.exe` (`/RU SYSTEM`, déclencheur EventID 777) |
| **Note de rançon** | `C:\Users\keegan\Downloads\vasg6b0wmw029hd\BlackSun_README.txt` |
| **Fond d'écran** | `C:\Users\Public\Pictures\blacksun.jpg` |
| **Extension des fichiers chiffrés** | `.BlackSun` |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Exécution | PowerShell | T1059.001 |
| Évasion | Commande obfusquée (Base64) | T1027 |
| Évasion | Désactivation des outils de sécurité | T1562.001 |
| Commande et contrôle | Transfert d'outils depuis l'extérieur | T1105 |
| Commande et contrôle | Proxy / tunnel (ngrok) | T1090 |
| Exécution / élévation | Tâche planifiée | T1053.005 |
| Impact | Chiffrement des données | T1486 |
| Impact | Défiguration interne (fond d'écran) | T1491.001 |

---

## 4. Recommandations

| Mesure | Objectif |
|:--|:--|
| **Isoler** `DESKTOP-TBV8NEF` | Empêcher la propagation du chiffrement |
| **Réactiver** Defender et activer la **protection contre les falsifications** (*Tamper Protection*) | Empêcher `Set-MpPreference` de le désactiver |
| Supprimer la tâche `OUTSTANDING_GUTTER.exe` et les fichiers de `C:\Windows\Temp\` | Éliminer la persistance |
| Restaurer les fichiers chiffrés depuis une **sauvegarde** | Récupérer les données sans payer |
| Bloquer `*.ngrok.io` (et autres services de tunnel non utilisés) | Couper la livraison et le C2 |
| Alerter sur `powershell -enc` / `-exec bypass` et sur `Set-MpPreference -Disable*` | Détecter plus tôt |
| Activer le **Script Block Logging** (Event ID 4104) | Voir le code PowerShell réellement exécuté |

---

> [!TIP]
> **À retenir**
> - Le décodage de la commande PowerShell donne **toute l'attaque d'un coup** : désactivation de l'antivirus, téléchargement, persistance.
> - Une tâche planifiée en **`/RU SYSTEM`** est un moyen simple d'obtenir les **privilèges maximaux**.
> - Les IOC d'un ransomware : **extension** des fichiers chiffrés, **note de rançon**, **fond d'écran** modifié.
