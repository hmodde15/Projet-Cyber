# Playbook 12 — Reconnaissance sur un poste (Discovery)

L'alerte signale une **rafale de commandes de reconnaissance** sur une machine : `whoami`, `ipconfig`, `net user`, `systeminfo`, `tasklist`, `netstat`… Prises une à une, ces commandes sont banales ; **en chaîne**, lancées par un processus inattendu, elles signent un attaquant qui **découvre** la machine qu'il vient de compromettre.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Multiple discovery commands executed », « Suspicious whoami execution », « Enumeration via net.exe » |
| **Sources** | Sysmon **1**, Security 4688, historique PowerShell ; sous Linux : auditd, `.bash_history` |
| **MITRE ATT&CK** | T1033 (utilisateur), T1082 (système), T1016 (réseau), T1087 (comptes), T1057 (processus), T1518.001 (logiciels de sécurité) |
| **Gravité par défaut** | Medium ; **High** si le parent est un malware ou une application web |

---

## Étape 1 — Lister les commandes et leur enchaînement

```spl
index=* host=<machine> EventCode=1
  (Image="*whoami.exe" OR Image="*ipconfig.exe" OR Image="*net.exe" OR Image="*net1.exe"
   OR Image="*systeminfo.exe" OR Image="*tasklist.exe" OR Image="*netstat.exe" OR Image="*nltest.exe")
| table _time, User, ParentImage, Image, CommandLine
| sort _time
```

| Cible | Commandes Windows | Commandes Linux |
|:--|:--|:--|
| **Utilisateur et droits** | `whoami /priv`, `net user`, `net localgroup administrators` | `whoami`, `id`, `groups`, `sudo -l` |
| **Système** | `systeminfo`, `hostname`, `wmic product get name` | `uname -a`, `hostname`, `cat /etc/os-release` |
| **Réseau** | `ipconfig /all`, `netstat -ano`, `arp -a` | `ip a`, `ss -tnlp`, `netstat -tnlp` |
| **Domaine** | `net group "Domain Admins" /domain`, `nltest /dclist` | |
| **Processus / sécurité** | `tasklist`, `Get-MpPreference`, `Get-Service` | `ps aux \| egrep "edr\|splunk\|elastic"` |
| **Identifiants** | `findstr /si password`, `dir /s *pass*` | `cat /etc/shadow`, `find / -name id_rsa`, `grep -r pass` |

---

## Étape 2 — Le parent décide du verdict

| Parent | Verdict |
|:--|:--|
| `cmd.exe` ouvert par `explorer.exe`, utilisateur admin IT | Probablement **légitime** |
| `invoice.pdf.exe`, binaire inconnu dans `Temp` | **Malware** en reconnaissance automatique |
| `powershell.exe` lancé par un document Office | **Infection** en cours |
| `wsmprovhost.exe` | Commandes à distance via **WinRM** |
| Sous Linux : `www-data`, `nginx`, `python3 app.py` | **Application web compromise** (injection ou web shell) |

> [!IMPORTANT]
> `whoami` + `ipconfig` + `net user` en chaîne, lancés par `cmd.exe` ou `powershell.exe`, chez un utilisateur qui **n'est pas** un admin IT : penser immédiatement **attaquant en reconnaissance**.

---

## Étape 3 — Reconstituer l'arbre des processus

Remonter de parent en parent (`ParentProcessId` → `ProcessId`) jusqu'à l'origine :

```text
explorer.exe ─► invoice.pdf.exe ─► cmd.exe ─► whoami / ipconfig / net user / tasklist
```

Sous Linux, avec auditd :

```bash
ausearch -i -x whoami          # trouver la commande et son ppid
ausearch -i --pid <ppid>       # remonter au parent
ausearch -i --ppid <ppid>      # voir les autres enfants
```

---

## Étape 4 — Que s'est-il passé ensuite ?

| Suite possible | Où regarder | Playbook |
|:--|:--|:--|
| Téléchargement d'outils | Sysmon 11, 3 | [5](05-Playbook_Telechargement_executable.md) |
| Vol d'identifiants | Accès à LSASS, Mimikatz | [14](14-Playbook_Vol_identifiants.md) |
| Rebond vers d'autres machines | 4624 Type 3/10, WinRM | [15](15-Playbook_Mouvement_lateral.md) |
| Persistance | 4698, 7045, Sysmon 13 | [10](10-Playbook_Tache_planifiee_service.md), [11](11-Playbook_Cle_Run_Startup.md) |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Chaîne de commandes lancée par un binaire inconnu ou un document | Admin IT en dépannage, en journée, depuis sa console |
| Recherche de **l'antivirus** ou d'**identifiants** | Script d'inventaire connu (SCCM, agent de supervision) |
| Lancée par un service web ou `www-data` sous Linux | Outil de diagnostic du support, documenté |

---

## Les IOC à relever

Liste ordonnée des commandes, processus parent (chemin + hash), utilisateur, machine, heure de début et de fin de la rafale, découvertes sensibles (fichiers d'identifiants lus).

---

## Escalader

Reconnaissance lancée par un processus **malveillant** ou une **application compromise** : **True Positive**, escalade immédiate. La machine est déjà compromise ; l'attaquant prépare la suite.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Tempest](../03-Exercices/02-Tempest/05-Discovery_Internal_Reconnaissance.md) | `whoami`, `net users`, `netstat` (WinRM sur 5985), lecture de `automation.ps1` contenant un mot de passe |
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | Énumération d'un partage et lecture d'un script contenant des identifiants **en clair** |

---

> [!TIP]
> **À retenir**
> - Une commande seule n'est rien ; une **chaîne** de commandes de découverte est un signal fort.
> - Le **parent** décide : `explorer.exe → cmd.exe` normal, `invoice.pdf.exe → cmd.exe` malveillant.
> - La reconnaissance annonce la suite : **outils, identifiants, mouvement latéral, persistance**.
