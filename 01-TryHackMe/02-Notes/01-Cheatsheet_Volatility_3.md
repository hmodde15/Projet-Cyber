# Cheatsheet — Volatility 3 (analyse mémoire)

**Volatility 3** extrait des artefacts d'un **dump de mémoire vive** : processus, connexions réseau, DLL, fichiers, code injecté. En SOC, il sert à confirmer une compromission et à extraire des **IOC** qui n'existent parfois **qu'en RAM**.

> [!NOTE]
> On travaille sur une **copie figée** de la mémoire : aucune preuve n'est altérée, et le malware ne peut pas se défendre.

---

## 1. Syntaxe

```bash
vol -f <dump> <plugin> [options]
python3 vol.py -f <dump> <plugin> [options]    # depuis les sources
vol -f <dump> -h                               # lister les plugins
```

| Option | Rôle |
|:--|:--|
| `-f <dump>` | Le fichier mémoire à analyser |
| `-o <dossier>` | Dossier de sortie des fichiers extraits (doit être inscriptible) |
| `--pid <PID>` | Cibler un processus (option du plugin) |

| Volatility 2 | Volatility 3 |
|:--|:--|
| `--profile=Win7SP1x64` obligatoire | **Détection automatique** de l'OS |
| `pslist` | `windows.pslist` (plugin **préfixé par l'OS** : `windows.`, `linux.`, `mac.`) |

---

## 2. Les plugins par usage

### Identifier le système

| Plugin | Ce qu'il affiche |
|:--|:--|
| `windows.info` | OS, build, architecture : **premier réflexe** sur un dump inconnu |

### Processus

| Plugin | Ce qu'il affiche | Particularité |
|:--|:--|:--|
| `windows.pslist` | Les processus, depuis la **liste chaînée** du noyau | Inclut les processus terminés et leur heure de fin |
| `windows.psscan` | Les processus, en **scannant** les structures `_EPROCESS` | Voit les processus **cachés** (rootkits), avec des faux positifs possibles |
| `windows.pstree` | Les processus en **arbre** parent → enfant | Idéal pour repérer une **filiation anormale** |
| `windows.cmdline` | La **ligne de commande** de chaque processus | Révèle le chemin et les arguments |

> [!IMPORTANT]
> Un processus présent dans **`psscan`** mais **absent** de **`pslist`** a été retiré de la liste chaînée : c'est une tentative de **dissimulation**.

### Réseau

| Plugin | Ce qu'il affiche |
|:--|:--|
| `windows.netscan` | Connexions et ports, en scannant les structures réseau |
| `windows.netstat` | Connexions, en parcourant les structures actives (instable sur les anciens builds) |

> [!TIP]
> Si les plugins réseau échouent, **`bulk_extractor`** peut extraire un PCAP du dump.

### DLL et fichiers

| Plugin | Ce qu'il affiche |
|:--|:--|
| `windows.dlllist --pid <PID>` | Les **DLL chargées** par un processus, qui révèlent ses capacités (réseau, crypto) |
| `windows.filescan` | **Tous les fichiers** présents en mémoire, avec leur chemin |

### Détection et hunting

| Plugin | Ce qu'il détecte |
|:--|:--|
| `windows.malfind` | **Code injecté** : zones mémoire exécutables sans fichier sur disque ; un en-tête `MZ` signale un exécutable injecté |
| `windows.yarascan` | Les correspondances avec des **règles YARA** |
| `windows.ssdt` | Le **SSDT hooking** (rootkit qui détourne les fonctions système) |
| `windows.modules` | Les **drivers chargés** (liste chaînée) |
| `windows.driverscan` | Les drivers en scannant la mémoire, y compris ceux que `modules` rate |

> [!NOTE]
> `ssdt`, `modules` et `driverscan` produisent beaucoup de lignes : à lancer **après** avoir une piste, pour confirmer.

---

## 3. Extraire et fouiller la mémoire d'un processus

Le combo **dump → strings → grep** :

```bash
# 1. Extraire la mémoire du processus suspect (génère pid.1640.dmp)
vol -f dump.raw -o /home/user windows.memmap.Memmap --pid 1640 --dump

# 2. Chercher un IOC dans le texte lisible
strings pid.1640.dmp | grep -i "user-agent"

# Plusieurs termes à la fois
strings pid.1640.dmp | grep -iE "http|\.exe|powershell"

# Avec 3 lignes de contexte avant et après
strings pid.1640.dmp | grep -i "user-agent" -A 3 -B 3
```

| Terme à chercher | Pour trouver |
|:--|:--|
| `http`, IP, nom de domaine | Le **C2** ou les URL de téléchargement |
| `.exe`, `.dll`, `.ps1` | Les fichiers déposés |
| `powershell`, `cmd` | Les commandes exécutées |
| `HKLM\...\Run` | La **persistance** |
| `base64`, `bitcoin`, `mutex` | Charges encodées, rançon, signature du malware |

---

## 4. La démarche type

| # | Étape | Plugin |
|:-:|:--|:--|
| 1 | Quel système ? | `windows.info` |
| 2 | Quel processus est anormal (nom, parent, chemin) ? | `windows.pstree`, `windows.cmdline` |
| 3 | Vers quelle IP communique-t-il ? | `windows.netscan` |
| 4 | Quelque chose se cache-t-il ? | `windows.pslist` vs `windows.psscan` |
| 5 | Que sait faire le processus ? | `windows.dlllist --pid` |
| 6 | Quels IOC contient sa mémoire ? | `windows.memmap --dump` + `strings \| grep` |
| 7 | Quels fichiers a-t-il déposés ? | `windows.filescan \| grep` |
| 8 | Injection ou rootkit ? | `windows.malfind`, `windows.ssdt`, `windows.modules` |

---

> [!TIP]
> **À retenir**
> - Premier réflexe : **`windows.info`**, puis **`windows.pstree`**.
> - **`pslist` vs `psscan`** révèle les processus cachés ; **`malfind`** révèle le code injecté.
> - **`memmap --dump`** + **`strings | grep`** pour extraire les IOC d'un processus.
