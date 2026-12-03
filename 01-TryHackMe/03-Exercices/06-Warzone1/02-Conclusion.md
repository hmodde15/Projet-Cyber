# Warzone 1 — 2. Conclusion : vrai positif MirrorBlast

L'alerte est un **vrai positif**. Le poste interne **`172.16.1.102`** (`DESKTOP-6RXUZ74`) a téléchargé **deux installeurs MSI malveillants**, puis a commencé à communiquer avec le C2 **MirrorBlast** `fidufagios.com` via l'interpréteur **REBOL**. MirrorBlast est attribué au groupe **TA505**.

```text
Redirection ─► filter.msi + 10opd3r_load.msi ─► Envoi infos victime ─► REBOL + exemple.rb ─► Persistance Run ─► Beaconing C2
```

---

## 1. La chronologie

| # | Heure | Phase | Ce qui s'est passé |
|:-:|:--|:--|:--|
| 1 | 22:37:32 | **Accès initial** | Le navigateur passe par une redirection `feedproxy.google.com` |
| 2 | 22:38:10 | **Livraison** | Téléchargement de **`filter.msi`** depuis `185.10.68.235` (User-Agent `Windows Installer`) |
| 3 | 22:38:11 | **Découverte** | Requête vers `185.183.96.147` avec `?data=<domaine>:<poste>:<utilisateur>` : la victime **se signale** à l'attaquant |
| 4 | 22:38:12 | **Livraison** | Téléchargement de **`10opd3r_load.msi`** depuis `192.36.27.92` |
| 5 | — | **Exécution** | `filter.msi` dépose `arab.exe` et `arab.bin` dans `C:\ProgramData\001\` |
| 6 | — | **Exécution** | `10opd3r_load.msi`, déguisé en **Google Chrome**, dépose `rebol-view-278-3-1.exe` et `exemple.rb` dans `C:\ProgramData\Local\Google\` |
| 7 | — | **Persistance** | Clé `Software\Microsoft\Windows\CurrentVersion\Run` → valeur **`GoogleChromeC`** qui relance REBOL avec le script |
| 8 | 22:43:03 → | **Command & Control** | Requêtes HTTP régulières vers `fidufagios.com` (`/r?x=`, `/p?x=`, `/m?x=`), User-Agent **`REBOL View 2.7.8.3.1`** |

> [!NOTE]
> Le paramètre `x=` est en **Base64** : `dXVpZD1m…` se décode en `uuid=f327b5b7-…`, un **identifiant unique de la victime** envoyé à chaque beacon.

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Poste infecté** | `172[.]16[.]1[.]102` (`DESKTOP-6RXUZ74`) |
| **C2** | `fidufagios[.]com` / `169[.]239[.]128[.]11:80` |
| **Serveurs de livraison** | `185[.]10[.]68[.]235`, `192[.]36[.]27[.]92` |
| **Collecte d'informations** | `185[.]183[.]96[.]147` |
| **Fichiers téléchargés** | `filter.msi`, `10opd3r_load.msi` |
| **Fichiers déposés** | `C:\ProgramData\001\arab.exe`, `C:\ProgramData\001\arab.bin`, `C:\ProgramData\Local\Google\rebol-view-278-3-1.exe`, `C:\ProgramData\Local\Google\exemple.rb` |
| **Persistance** | Clé Run, valeur `GoogleChromeC` |
| **User-Agent** | `REBOL View 2.7.8.3.1` |
| **Signatures Suricata** | `ET MALWARE MirrorBlast CnC Activity M2/M3`, `ET USER_AGENTS Suspicious User-Agent (REBOL)` |
| **Famille / groupe** | MirrorBlast / TA505 |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Exécution | Msiexec | T1218.007 |
| Exécution | Interpréteur de commandes et de scripts | T1059 |
| Évasion | Usurpation d'un nom légitime (faux Google Chrome) | T1036.005 |
| Persistance | Clé de registre Run | T1547.001 |
| Découverte | Informations sur le système | T1082 |
| C2 | Protocole web | T1071.001 |
| C2 | Encodage des données (Base64) | T1132.001 |

---

## 4. Recommandations

| Mesure | Objectif |
|:--|:--|
| **Isoler** `172.16.1.102` | Couper le C2 et stopper la progression |
| Bloquer `fidufagios.com` et les quatre IP sur le proxy et le pare-feu | Couper l'infrastructure |
| Supprimer les fichiers de `C:\ProgramData\001\` et `C:\ProgramData\Local\Google\`, ainsi que la valeur Run `GoogleChromeC` | Éliminer le malware et sa persistance |
| Rechercher les mêmes IOC sur le reste du parc (SIEM, EDR) | Détecter d'autres postes touchés |
| Réinitialiser le mot de passe de l'utilisateur du poste | Ses informations ont été envoyées à l'attaquant |
| Restreindre l'installation de **MSI** par les utilisateurs | Empêcher la livraison |
| Alerter sur les User-Agents rares (**REBOL**) | Détecter plus tôt ce type de C2 |

---

> [!TIP]
> **À retenir**
> - Démarche **Brim → VirusTotal → NetworkMiner → Wireshark** : alerte, enrichissement, fichiers, détail.
> - Un MSI est une **base de données** : chercher `C:\` dans le flux suffit à révéler ce qu'il installe et où.
> - Signatures à surveiller : User-Agent **REBOL**, MSI téléchargés directement depuis une IP, beaconing régulier avec un paramètre en **Base64**.
