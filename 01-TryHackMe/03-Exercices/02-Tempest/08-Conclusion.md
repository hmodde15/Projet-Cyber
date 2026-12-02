# Tempest — 8. Conclusion : l'attaque complète

L'incident Tempest reconstitue une chaîne d'attaque complète sur le poste de l'utilisateur **benimaru** (machine **TEMPEST**) : d'un simple clic sur un document piégé jusqu'au **contrôle total en SYSTEM**, avec plusieurs mécanismes de persistance et un C2 caché dans du trafic HTTP banal.

```text
Document piégé ─► Follina ─► Persistance Startup ─► Stage 2 + C2 ─► Reconnaissance ─► Tunnel SOCKS + WinRM ─► SYSTEM ─► Persistances
```

---

## 1. La chronologie

| # | Phase | Ce qui s'est passé |
|:-:|:--|:--|
| 1 | **Accès initial** | benimaru télécharge et ouvre **`free_magicules.doc`** avec Chrome ; Word lance **`msdt.exe`** et exploite **Follina (CVE-2022-30190)** pour exécuter un PowerShell encodé |
| 2 | **Exécution** | PowerShell télécharge **`update.zip`** depuis `phishteam[.]xyz` (`167.71.199.191`), l'extrait dans le **dossier Startup**, puis supprime l'archive |
| 3 | **Persistance (logon)** | À l'ouverture de session, l'implant lance un PowerShell caché qui utilise **`certutil`** pour télécharger et exécuter **`first.exe`** dans `C:\Users\Public\Downloads\` |
| 4 | **Command & Control** | `first.exe` (écrit en **Nim**) dialogue avec **`resolvecyber[.]xyz:80`** en HTTP : commandes via `GET /9ab62b5`, résultats en **Base64** dans le paramètre `q` |
| 5 | **Reconnaissance et accès** | Énumération (`whoami`, `net users`, `netstat` révèle **WinRM** sur 5985), vol du mot de passe **`infernotempest`** dans `automation.ps1`, tunnel **SOCKS inversé** avec **Chisel** (`ch.exe` vers `167.71.199.191:8080`), puis authentification en **WinRM** |
| 6 | **Élévation de privilèges** | **PrintSpoofer** (`spf.exe`) abuse de **SeImpersonatePrivilege** pour obtenir **SYSTEM** et lancer **`final.exe`** (C2 sur le port 8080) |
| 7 | **Persistance et objectifs** | Comptes **`shion`** et **`shuna`** (4720), `shion` ajouté aux **administrateurs** (4732), changement du mot de passe Administrateur, service **`TempestUpdate2`** en démarrage automatique vers `C:\ProgramData\final.exe` |

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Document** | `free_magicules.doc` |
| **Domaines** | `phishteam[.]xyz`, `resolvecyber[.]xyz` |
| **IP** | `167.71.199.191`, `167.71.122.162` |
| **URL** | `hxxp://phishteam[.]xyz/02dcf07/index.html`, `…/update.zip`, `…/first.exe`, `…/ch.exe` |
| **Fichiers** | `first.exe`, `ch.exe` (Chisel), `spf.exe` (PrintSpoofer), `final.exe` |
| **Hash `first.exe`** | `CE278CA242AA2023A4FE04067B0A32FBD3CA1599746C160949868FFC7FC3D7D8` |
| **Hash `ch.exe`** | `8A99353662CCAE117D2BB22EFD8C43D7169060450BE413AF763E8AD7522D2451` |
| **Hash `spf.exe`** | `8524FBC0D73E711E69D60C64F1F1B7BEF35C986705880643DD4D5E17779E586D` |
| **Comptes** | `shion`, `shuna` |
| **Service** | `TempestUpdate2` |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Accès initial | Exploitation pour l'exécution côté client (Follina) | T1203 |
| Exécution | PowerShell | T1059.001 |
| Persistance | Dossier Startup | T1547.001 |
| Téléchargement d'outils | Ingress Tool Transfer (`certutil`, `iwr`) | T1105 |
| C2 | Protocole web, encodage Base64 | T1071.001, T1132.001 |
| Discovery | Comptes, groupes, connexions réseau | T1087, T1069, T1049 |
| Accès aux identifiants | Identifiants dans des fichiers | T1552.001 |
| Mouvement / accès distant | Proxy (Chisel), WinRM | T1090, T1021.006 |
| Élévation de privilèges | Usurpation de jeton (PrintSpoofer) | T1134.001 |
| Persistance | Création de compte local, service Windows | T1136.001, T1543.003 |

---

> [!TIP]
> **À retenir**
> - **Une seule pièce jointe** a suffi pour passer d'un clic à un **contrôle total** de la machine.
> - L'attaquant a utilisé **beaucoup d'outils légitimes** : `msdt`, PowerShell, `certutil`, WinRM, `sc.exe`, `net`.
> - Persistance **multiple** : dossier Startup, comptes admin, service auto-start ; il faut **toutes** les trouver pour remédier.
> - Méthode : **Sysmon** (processus, DNS) + **journaux Windows** (comptes) + **PCAP** (contenu du C2).
