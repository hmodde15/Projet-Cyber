# Core Windows Processes

Pour repérer un processus malveillant, il faut d'abord savoir à quoi ressemble un système **sain**. Les processus système de Windows ont un **comportement très prévisible** : chemin, parent, nombre d'instances, compte d'exécution. Un malware qui se déguise en processus légitime (`svchost.exe`, `lsass.exe`…) se trahit presque toujours sur l'un de ces critères.

> [!IMPORTANT]
> Les cinq questions à poser face à un processus système : **le bon nom ?** (pas de faute de frappe) **le bon chemin ?** **le bon parent ?** **le bon nombre d'instances ?** **le bon compte ?**

---

## 1. L'arbre normal au démarrage

```text
System Idle Process (PID 0)
└── System (PID 4)
    └── smss.exe  (session maître)
        ├── smss.exe (session 0, se termine) ─► csrss.exe
        │                                   └► wininit.exe
        │                                        ├── services.exe ─► svchost.exe (nombreux)
        │                                        ├── lsass.exe
        │                                        └── lsaiso.exe (si Credential Guard)
        └── smss.exe (session 1, se termine) ─► csrss.exe
                                            └► winlogon.exe ─► userinit.exe (se termine) ─► explorer.exe
```

> [!NOTE]
> Plusieurs processus ont un parent qui **se termine** après les avoir lancés (`smss.exe` enfant, `userinit.exe`). Dans les outils, `csrss.exe`, `wininit.exe`, `winlogon.exe` et `explorer.exe` apparaissent donc **sans parent existant** : c'est normal.

---

## 2. La fiche de chaque processus

| Processus | Rôle | Chemin | Parent | Instances | Compte |
|:--|:--|:--|:--|:--|:--|
| **System** | Threads du noyau | (noyau `ntoskrnl.exe`) | System Idle Process (PID 0) | 1, **PID 4** | SYSTEM |
| **smss.exe** | Session Manager : crée les sessions | `C:\Windows\System32\` | System | 1 maître (+ copies temporaires) | SYSTEM |
| **csrss.exe** | Client/Server Runtime : console, threads, API Windows | `C:\Windows\System32\` | `smss.exe` (terminé) | 1 **par session** (souvent 2) | SYSTEM |
| **wininit.exe** | Initialisation de la session 0 | `C:\Windows\System32\` | `smss.exe` (terminé) | **1** | SYSTEM |
| **services.exe** | Service Control Manager : lance les services | `C:\Windows\System32\` | `wininit.exe` | **1** | SYSTEM |
| **svchost.exe** | Hôte des services en DLL | `C:\Windows\System32\` | **`services.exe`** | **Nombreuses** | SYSTEM, LOCAL SERVICE, NETWORK SERVICE, utilisateurs |
| **lsass.exe** | Authentification, politique de sécurité, jetons | `C:\Windows\System32\` | **`wininit.exe`** | **1** | SYSTEM |
| **winlogon.exe** | Ouverture de session interactive, Ctrl+Alt+Suppr | `C:\Windows\System32\` | `smss.exe` (terminé) | 1 **par session interactive** | SYSTEM |
| **explorer.exe** | Bureau, barre des tâches, explorateur de fichiers | **`C:\Windows\`** | `userinit.exe` (terminé) | 1 **par utilisateur connecté** | **L'utilisateur** |

---

## 3. Le détail et les signes d'alerte

### System (PID 4)

| Normal | Suspect |
|:--|:--|
| PID **4**, aucun chemin d'image, parent PID 0 | Un autre PID, un chemin sur disque, plusieurs instances |

### smss.exe

Crée la **session 0** (services, isolée) et la **session 1** (utilisateur), puis charge les variables d'environnement et le fichier d'échange. Chaque copie enfant lance `csrss.exe` et `wininit.exe` ou `winlogon.exe`, puis **se termine**.

| Suspect |
|:--|
| Plusieurs instances **qui restent actives** ; un parent autre que **System** ; un chemin hors `System32` |

### csrss.exe

| Suspect |
|:--|
| Un parent **existant** ; un chemin hors `System32` ; un nom approchant (`cssrs.exe`, `csrsss.exe`) |

### wininit.exe

Lance **`services.exe`**, **`lsass.exe`** et **`lsaiso.exe`** dans la session 0.

| Suspect |
|:--|
| **Plusieurs** instances ; un parent existant ; des enfants inattendus |

### services.exe

Gère les services, dont la configuration est stockée dans `HKLM\System\CurrentControlSet\Services`.

| Suspect |
|:--|
| Plusieurs instances ; un parent autre que **`wininit.exe`** |

### svchost.exe

Le processus **le plus imité** par les malwares, car il existe en de nombreux exemplaires. Chaque instance héberge un groupe de services, indiqué par le paramètre **`-k`**.

```text
C:\Windows\system32\svchost.exe -k netsvcs -p -s Schedule
```

| Suspect |
|:--|
| Un parent autre que **`services.exe`** ; **pas de paramètre `-k`** ; un chemin hors `System32` ; une faute de frappe (`scvhost.exe`, `svch0st.exe`) ; une connexion réseau vers une IP inconnue |

### lsass.exe

Vérifie les identifiants à la connexion, crée les **jetons d'accès** et écrit dans le journal Security. Il garde des **secrets en mémoire** (hashs, tickets Kerberos), ce qui en fait la cible des outils de **vol d'identifiants** (Mimikatz).

| Suspect |
|:--|
| **Plusieurs** instances ; un parent autre que **`wininit.exe`** ; un chemin hors `System32` ; un nom approchant (`lsasss.exe`, `lsas.exe`) ; un processus qui **accède à sa mémoire** (Sysmon **10**) |

### winlogon.exe

Gère l'écran de connexion (`LogonUI.exe`), charge le profil utilisateur (`NTUSER.DAT`) et lance **`userinit.exe`**, qui démarre le shell défini dans `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`.

| Suspect |
|:--|
| Un parent existant ; une valeur **`Shell`** autre que `explorer.exe` ; une valeur **`Userinit`** modifiée (persistance) |

### explorer.exe

| Suspect |
|:--|
| Un chemin autre que `C:\Windows\explorer.exe` ; un compte **SYSTEM** ; un parent existant ; des **connexions réseau sortantes** inhabituelles ; des enfants comme `powershell.exe -enc` |

---

## 4. Les techniques de déguisement

| Technique | Exemple | Comment la repérer |
|:--|:--|:--|
| **Typosquatting** du nom | `scvhost.exe`, `lsasss.exe`, `expl0rer.exe` | Lire le nom lettre par lettre |
| **Mauvais chemin** | `C:\Users\Public\svchost.exe` | Comparer au chemin attendu |
| **Mauvais parent** | `svchost.exe` lancé par `explorer.exe` | Comparer au parent attendu |
| **Instances en trop** | Deux `lsass.exe` | Compter les instances |
| **Process hollowing** | Un vrai `svchost.exe` dont le code est remplacé | Sysmon **25**, Volatility **`malfind`** |

---

## 5. Les outils

| Outil | Usage |
|:--|:--|
| **Process Explorer** (Sysinternals) | Arbre, chemin, signature, ligne de commande, connexions |
| **System Informer** (ex-Process Hacker) | Même usage, plus détaillé |
| **Sysmon (ID 1)** | Création de processus avec parent, ligne de commande, hash |
| **Volatility** | `windows.pstree`, `windows.cmdline` sur un dump mémoire |

```powershell
# Processus avec PID, parent et ligne de commande
Get-CimInstance Win32_Process | Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine

# Chemin d'un processus précis
Get-Process lsass | Select-Object Name, Id, Path
```

```bat
:: Services hébergés par chaque svchost.exe
tasklist /svc /fi "imagename eq svchost.exe"
```

---

> [!TIP]
> **À retenir**
> - **Une seule instance** : `System` (PID 4), `wininit.exe`, `services.exe`, `lsass.exe`.
> - **Parents attendus** : `services.exe` → `svchost.exe` ; `wininit.exe` → `services.exe` et `lsass.exe`.
> - Tous sont dans **`C:\Windows\System32\`**, sauf **`explorer.exe`** (`C:\Windows\`), le seul à tourner sous le **compte de l'utilisateur**.
> - **`svchost.exe` sans `-k`** ou **un accès à `lsass.exe`** sont des alertes classiques.
