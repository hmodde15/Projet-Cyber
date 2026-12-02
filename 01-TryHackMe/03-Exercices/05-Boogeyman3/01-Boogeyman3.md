# Boogeyman 3 — 1. Du PDG au contrôleur de domaine

Sans déclencher aucune défense de **Quick Logistics LLC**, le groupe **Boogeyman** a compromis un employé et attendu son heure. Depuis cette boîte mail compromise, il cible maintenant le **PDG, Evan Hutchinson**. L'e-mail paraissait douteux, mais Evan a ouvert la pièce jointe ; comme **rien ne s'est passé**, il a signalé l'e-mail à l'équipe sécurité.

![L'e-mail reçu par le PDG](00-Images/mail.png)

**Mission** : analyser la compromission et en évaluer l'impact, à partir des logs centralisés dans **Elastic (Kibana)**.

| Élément | Constat initial |
|:--|:--|
| **Pièce jointe** | Trouvée dans le dossier **Téléchargements** du PDG |
| **Contenu** | Une image **ISO** contenant un faux PDF |
| **Période** | Du **29 au 30 août 2023** |

![La pièce jointe dans Téléchargements](00-Images/pdf.png)

![Le contenu de l'ISO](00-Images/dvd.png)

---

## 1. Guide d'investigation

| Event ID Sysmon | Utilisation |
|:-:|:--|
| **1** | Création de processus : suivre la chaîne d'exécution |
| **3** | Connexion réseau : trouver le C2 |
| **11** | Création de fichier |
| **22** | Requête DNS |

> [!TIP]
> Dans Kibana, ajouter les colonnes `process.name`, `process.pid`, `process.command_line`, `process.parent.name`, `user.name` et `host.name` rend la chronologie bien plus lisible.

---

## 2. Accès initial et exécution

### Question 1 — Quel est le PID du processus qui a exécuté le stage 1 ?

**Méthode** : filtrer sur `event.code: 1` et l'utilisateur **Evan**. On voit **`mshta.exe`**, lancé par `explorer.exe`, qui ouvre le faux PDF.

![mshta.exe lancé par explorer.exe](00-Images/pid.png)

**Réponse** : `6392`

> [!NOTE]
> Le « PDF » est en réalité un fichier **HTA** (application HTML), exécuté par **`mshta.exe`**, un binaire Windows légitime (LOLBin).

### Question 2 — Le stage 1 a copié un fichier ailleurs. Quelle est la ligne de commande ?

**Réponse** :

```bat
"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat
```

### Question 3 — Quelle ligne de commande a exécuté ce fichier ?

**Réponse** :

```bat
"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer
```

> [!NOTE]
> `review.dat` est en réalité une **DLL** : l'extension `.dat` sert de camouflage, et **`rundll32.exe`** appelle sa fonction exportée `DllRegisterServer`.

### Question 4 — Quel est le nom de la tâche planifiée créée pour la persistance ?

![Création de la tâche Review](00-Images/review.png)

**Réponse** : `Review`

La tâche, créée en PowerShell avec `Register-ScheduledTask`, relance chaque jour `rundll32.exe …\review.dat,DllRegisterServer`.

### Question 5 — Quels sont l'IP et le port du C2 ? (format `IP:port`)

**Méthode** : filtrer sur `event.code: 3` et afficher `destination.ip` et `destination.port`.

![Connexion vers le C2](00-Images/165.png)

**Réponse** : `165.232.170.151:80`

---

## 3. Élévation de privilèges et vol d'identifiants

### Question 6 — Quel processus a servi à contourner l'UAC ?

**Méthode** : l'attaquant est **administrateur local**, mais en contexte non élevé. En parcourant les processus, on trouve **`fodhelper.exe`**.

![fodhelper.exe dans les logs](00-Images/fodhelper.png)

![Technique de contournement de l'UAC](00-Images/fodhelper2.png)

**Réponse** : `fodhelper.exe`

> [!NOTE]
> `fodhelper.exe` est un binaire Windows **auto-élevé** qui lit une clé de registre dans `HKCU` ; l'attaquant y place sa commande, qui s'exécute alors en **haute intégrité sans invite UAC**.

### Question 7 — Quel lien GitHub a servi à télécharger l'outil de vol d'identifiants ?

**Méthode** : filtrer sur `github.com` avec `event.code: 1`. Sysmon 22 (DNS) ne donne que le domaine ; l'URL complète est dans la **ligne de commande PowerShell**.

![Téléchargement de Mimikatz](00-Images/mimi.png)

**Réponse** : `https://github.com/gentilkiwi/mimikatz/releases/download/2.2.0-20220919/mimikatz_trunk.zip`

### Question 8 — Quels identifiants l'attaquant a-t-il extraits et réutilisés ? (format `utilisateur:hash`)

**Méthode** : filtrer sur `*mimi*` et afficher `process.command_line`. On voit `sekurlsa::logonpasswords`, puis un **Pass-the-Hash** (`sekurlsa::pth`).

![Commande Mimikatz avec le hash](00-Images/hash.png)

**Réponse** : `itadmin:F84769D250EB95EB2D7D8B4A1C5613F2`

---

## 4. Mouvement latéral

### Question 9 — Quel fichier l'attaquant a-t-il lu sur un partage distant ?

```powershell
ls FileSystem::\\WKSTN-1327.quicklogistics.org\ITFiles
cat FileSystem::\\WKSTN-1327.quicklogistics.org\ITFiles\IT_Automation.ps1
```

![Lecture de IT_Automation.ps1](00-Images/automation.png)

**Réponse** : `IT_Automation.ps1`

### Question 10 — Quels nouveaux identifiants l'attaquant a-t-il trouvés ? (format `utilisateur:mot_de_passe`)

![Identifiants en clair dans le script](00-Images/allan.png)

**Réponse** : `QUICKLOGISTICS\allan.smith:Tr!ckyP@ssw0rd987`

> [!WARNING]
> Des **identifiants en clair dans un script partagé** : c'est ce qui permet le mouvement latéral.

### Question 11 — Quel est le nom d'hôte de la machine ciblée par le mouvement latéral ?

**Réponse** : `WKSTN-1327` (visible sur la capture précédente)

### Question 12 — Quel est le processus parent de la commande exécutée sur la deuxième machine ?

**Méthode** : filtrer sur l'utilisateur `allan.smith` et l'hôte `WKSTN-1327`. On voit `whoami.exe` lancé par **`wsmprovhost.exe`**.

![whoami.exe lancé par wsmprovhost.exe](00-Images/wsmprovhost.exe.png)

**Réponse** : `wsmprovhost.exe`

> [!NOTE]
> **`wsmprovhost.exe`** est le processus hôte de **PowerShell Remoting (WinRM)** : tout processus qu'il lance a été exécuté **à distance**.

### Question 13 — Quels identifiants l'attaquant a-t-il extraits sur la deuxième machine ? (format `utilisateur:hash`)

**Méthode** : même technique, Mimikatz sur `WKSTN-1327`.

![Hash du compte administrator](00-Images/admin.png)

**Réponse** : `administrator:00f80f2538dcb54e7adc715c0e7091ec`

---

## 5. Compromission du domaine et impact

### Question 14 — Outre l'administrateur, quel compte l'attaquant a-t-il extrait par DCSync ?

**Méthode** : filtrer sur `dcsync` (`lsadump::dcsync`).

![Attaque DCSync](00-Images/dcsync.png)

**Réponse** : `backupda`

> [!IMPORTANT]
> **DCSync** consiste à se faire passer pour un **contrôleur de domaine** et à demander la **réplication des hashs** de mots de passe. À ce stade, **tout le domaine est compromis**.

### Question 15 — Quel lien a servi à télécharger le ransomware ?

**Méthode** : filtrer sur l'hôte **DC01** et lire les logs.

![Téléchargement du ransomware](00-Images/ransom.png)

**Réponse** : `http://ff.sillytechninja.io/ransomboogey.exe`

---

> [!TIP]
> **À retenir**
> - Chaîne d'exécution : **ISO → HTA (`mshta`) → `xcopy` → DLL déguisée (`rundll32 review.dat`)**, persistance par la tâche **`Review`**.
> - Escalade : **`fodhelper.exe`** (contournement de l'UAC), puis **Mimikatz** (`logonpasswords`, `pth`, `dcsync`).
> - Mouvement latéral : identifiants **en clair** dans un partage, puis **WinRM** (`wsmprovhost.exe`).
> - Le tout aboutit à la **compromission du domaine** et au **ransomware**.
