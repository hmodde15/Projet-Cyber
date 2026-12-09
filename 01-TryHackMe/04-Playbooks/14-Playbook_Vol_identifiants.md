# Playbook 14 — Vol d'identifiants (LSASS, Mimikatz, DCSync)

L'alerte signale une tentative de **vol d'identifiants** : un processus qui **accède à la mémoire de LSASS**, l'exécution de **Mimikatz** ou d'un outil équivalent, un **dump** de LSASS, ou une réplication Active Directory suspecte (**DCSync**). Les identifiants volés permettent le **mouvement latéral** et, au pire, la **prise du domaine** : c'est une alerte critique.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « LSASS memory access », « Mimikatz detected », « Credential dumping », « DCSync attempt », « Pass-the-Hash » |
| **Sources** | Sysmon **10** (ProcessAccess), **1**, **11** ; Security 4624, 4648, 4662 ; historique PowerShell |
| **MITRE ATT&CK** | T1003.001 (LSASS), T1003.006 (DCSync), T1550.002 (Pass-the-Hash), T1552.001 (identifiants dans des fichiers) |
| **Gravité par défaut** | **Critical** |

---

## Étape 1 — Identifier la technique

| Technique | Trace typique |
|:--|:--|
| **Mimikatz** | Ligne de commande ou script contenant `sekurlsa::logonpasswords`, `privilege::debug`, `lsadump::`, `sekurlsa::pth` |
| **Accès à LSASS** | Sysmon **10** avec `TargetImage=*\lsass.exe` depuis un processus inhabituel |
| **Dump de LSASS** | `procdump -ma lsass.exe`, `rundll32 comsvcs.dll, MiniDump`, fichier `.dmp` créé (Sysmon 11) |
| **DCSync** | `lsadump::dcsync` ; un poste qui demande la **réplication** au contrôleur de domaine |
| **Identifiants en clair** | Lecture de scripts (`.ps1`, `.env`, `automation.ps1`), Sticky Notes, coffre KeePass |

```spl
index=* (CommandLine="*sekurlsa*" OR CommandLine="*lsadump*" OR CommandLine="*mimikatz*"
         OR CommandLine="*procdump*lsass*" OR CommandLine="*comsvcs*MiniDump*")
| table _time, host, User, ParentImage, Image, CommandLine
| sort _time
```

```spl
index=* EventCode=10 TargetImage="*\\lsass.exe"
| stats count by host, SourceImage, GrantedAccess
| sort - count
```

> [!NOTE]
> Des processus légitimes accèdent à LSASS (antivirus, EDR, `svchost.exe`). Ce qui alerte, c'est un **SourceImage inattendu** : `powershell.exe`, `rundll32.exe`, un binaire dans `Temp` ou `Public`.

---

## Étape 2 — Comment l'outil est-il arrivé ?

| Question | Où regarder |
|:--|:--|
| Téléchargé ? | Sysmon 11 / 3, PowerShell `Invoke-WebRequest` vers GitHub (`gentilkiwi/mimikatz`) |
| Lancé par qui ? | Event 1 : parent, utilisateur, **niveau de privilège** |
| Privilèges admin obtenus comment ? | Contournement de l'UAC (`fodhelper.exe`), exploit (`PrintSpoofer`), compte admin volé |

---

## Étape 3 — Quels comptes sont compromis ?

| Source | Ce qu'on cherche |
|:--|:--|
| Sortie de commande / script (si journalisée) | Comptes et hashs NTLM affichés |
| Sessions ouvertes sur la machine au moment du dump | Tous les comptes **connectés** sont à considérer comme compromis |
| DCSync | **Tous** les comptes du domaine, dont `krbtgt` et les admins |

---

## Étape 4 — Les identifiants ont-ils été réutilisés ?

```spl
index=* EventCode IN (4624, 4648) Account_Name IN ("<compte1>", "<compte2>")
| table _time, host, Account_Name, Logon_Type, Source_Network_Address, Logon_Process
| sort _time
```

| Signal | Interprétation |
|:--|:--|
| `sekurlsa::pth` dans une commande | **Pass-the-Hash** : connexion avec le hash, sans mot de passe |
| 4624 Type 3 / 9 / 10 avec ces comptes vers d'autres machines | **Mouvement latéral** : playbook [15](15-Playbook_Mouvement_lateral.md) |
| 4648 (identifiants explicites) | Utilisation d'identifiants alternatifs (`runas`) |
| Connexion d'un compte admin depuis un **poste** utilisateur | Réutilisation suspecte |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Commande Mimikatz, dump de LSASS par un processus non légitime | Accès LSASS par l'antivirus / EDR (SourceImage connu, signé) |
| DCSync depuis une machine qui **n'est pas** un contrôleur de domaine | Réplication entre **contrôleurs de domaine** légitimes |
| Outil téléchargé depuis Internet, chemin utilisateur | Test d'intrusion **autorisé** et planifié (vérifier le périmètre) |

---

## Les IOC à relever

Outil et commande exacte, machine, utilisateur et privilèges, comptes exposés, hashs de l'outil, réutilisations observées (machines, heures).

---

## Escalader

**Escalade immédiate, priorité critique**. Le rapport liste les **comptes à réinitialiser** ; après un DCSync, le L2 / l'IR devra réinitialiser tous les comptes, dont **deux fois `krbtgt`**.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | Mimikatz téléchargé depuis GitHub, `sekurlsa::logonpasswords`, **Pass-the-Hash** avec `itadmin`, puis **DCSync** |
| [Tempest](../03-Exercices/02-Tempest/05-Discovery_Internal_Reconnaissance.md) | Mot de passe en clair dans `automation.ps1`, réutilisé pour se connecter |
| [Boogeyman 1](../03-Exercices/03-Boogeyman1/04-Conclusion.md) | Mot de passe maître dans les Sticky Notes, vol du coffre KeePass |

---

> [!TIP]
> **À retenir**
> - Signaux : **`sekurlsa::`**, **`lsadump::`**, Sysmon **10** sur `lsass.exe`, dump `.dmp`.
> - Tous les comptes **connectés** à la machine sont à considérer comme compromis.
> - Chercher la **réutilisation** des identifiants (4624, 4648) : c'est le début du mouvement latéral.
> - DCSync = compromission du **domaine entier**.
