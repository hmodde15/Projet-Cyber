# Boogeyman 3 — 2. Conclusion : l'attaque complète

Boogeyman 3 est le dernier volet de la campagne contre **Quick Logistics LLC**. Depuis une boîte mail interne compromise, le groupe cible le **PDG, Evan Hutchinson**, et part de son poste pour aller jusqu'à la **compromission complète de l'Active Directory** et au **téléchargement d'un ransomware**. L'investigation repose sur les logs **Sysmon**, **PowerShell** et **Windows** centralisés dans **Elastic**, entre le 29 et le 30 août 2023.

```text
ISO ─► HTA (mshta) ─► DLL (rundll32) ─► C2 ─► Bypass UAC ─► Mimikatz ─► Partage ITFiles ─► WinRM ─► DCSync ─► Ransomware
```

---

## 1. La chronologie

| # | Phase | Ce qui s'est passé |
|:-:|:--|:--|
| 1 | **Accès initial** (spear phishing) | E-mail venant d'une boîte **interne compromise**, avec une image **ISO** contenant un faux PDF `ProjectFinancialSummary_Q3.pdf`, en réalité un **HTA** ; Evan l'ouvre, « rien ne se passe », mais la charge s'exécute en arrière-plan |
| 2 | **Exécution** | **`mshta.exe`** (PID 6392) copie `review.dat` depuis l'ISO (`D:\`) vers `%TEMP%` avec `xcopy`, puis l'exécute avec **`rundll32.exe review.dat,DllRegisterServer`** : une **DLL déguisée** |
| 3 | **Persistance** | Tâche planifiée **`Review`** créée avec `Register-ScheduledTask`, qui relance la DLL chaque jour |
| 4 | **Command & Control** | La DLL se connecte au C2 **`165.232.170.151:80`** et donne un shell PowerShell à l'attaquant |
| 5 | **Élévation de privilèges** | **`fodhelper.exe`** contourne l'**UAC** sans aucune invite visible |
| 6 | **Accès aux identifiants** | **Mimikatz** téléchargé depuis GitHub ; `sekurlsa::logonpasswords` extrait le hash NTLM de **`itadmin`**, réutilisé en **Pass-the-Hash** |
| 7 | **Découverte** | Énumération du partage `\\WKSTN-1327\ITFiles` et lecture de **`IT_Automation.ps1`**, qui contient les identifiants **en clair** de **`allan.smith`** |
| 8 | **Mouvement latéral** | Rebond sur **`WKSTN-1327`** via **PowerShell Remoting / WinRM** (`wsmprovhost.exe`) ; nouveau Mimikatz, hash de **`administrator`** |
| 9 | **Compromission du domaine** | Attaque **DCSync** (`lsadump::dcsync`) contre le contrôleur de domaine : hashs de `administrator` et **`backupda`** |
| 10 | **Impact** | Téléchargement du ransomware **`ransomboogey.exe`** sur **DC01** |

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Pièce jointe** | Image ISO contenant `ProjectFinancialSummary_Q3.pdf` (HTA) et `review.dat` (DLL) |
| **Persistance** | Tâche planifiée `Review` |
| **C2** | `165.232.170.151:80` |
| **Outils** | Mimikatz (`github.com/gentilkiwi/mimikatz/…/mimikatz_trunk.zip`) |
| **Ransomware** | `hxxp://ff.sillytechninja[.]io/ransomboogey.exe` |
| **Comptes compromis** | `itadmin`, `allan.smith`, `administrator`, `backupda` |
| **Machines** | Poste du PDG, `WKSTN-1327`, `DC01` |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Accès initial | Pièce jointe de spearphishing | T1566.001 |
| Évasion | Contournement de Mark-of-the-Web (ISO) | T1553.005 |
| Exécution | Mshta | T1218.005 |
| Exécution | Rundll32 | T1218.011 |
| Persistance | Tâche planifiée | T1053.005 |
| C2 | Protocole web | T1071.001 |
| Élévation de privilèges | Contournement de l'UAC | T1548.002 |
| Accès aux identifiants | Dump de la mémoire LSASS | T1003.001 |
| Accès aux identifiants | Identifiants dans des fichiers | T1552.001 |
| Mouvement latéral | Pass-the-Hash | T1550.002 |
| Mouvement latéral | WinRM | T1021.006 |
| Accès aux identifiants | DCSync | T1003.006 |
| Impact | Chiffrement des données (ransomware) | T1486 |

---

## 4. Recommandations

| Mesure | Objectif |
|:--|:--|
| **Isoler** le poste du PDG, `WKSTN-1327` et `DC01` | Stopper la progression |
| Réinitialiser **tous** les comptes du domaine, dont **deux fois `krbtgt`** | Les hashs du domaine ont été volés |
| Supprimer la tâche **`Review`** et les fichiers malveillants | Éliminer la persistance |
| Bloquer l'IP du C2 et le domaine `sillytechninja.io` | Couper l'infrastructure |
| Bloquer les pièces jointes **ISO / HTA** | Empêcher l'accès initial |
| Supprimer les **identifiants en clair** des scripts partagés | Supprimer le vecteur de mouvement latéral |
| Retirer les **droits d'administrateur local** inutiles et éviter les comptes privilégiés sur les postes | Limiter le vol d'identifiants |

---

> [!TIP]
> **À retenir**
> - Une pièce jointe ouverte par le PDG mène à la **prise de contrôle totale de l'Active Directory** : c'est la **kill chain complète**.
> - Faiblesses exploitées : formats **ISO / HTA** non bloqués, **admin local**, **identifiants en clair** dans un partage, comptes privilégiés réutilisés sur des postes.
> - Signatures à surveiller : `mshta` → `rundll32`, `fodhelper.exe`, Mimikatz, **`wsmprovhost.exe`**, **DCSync**.
