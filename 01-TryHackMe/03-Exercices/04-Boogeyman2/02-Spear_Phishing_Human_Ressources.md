# Boogeyman 2 — 2. Spear phishing contre les ressources humaines

**Maxine**, spécialiste des ressources humaines chez Quick Logistics LLC, reçoit une **candidature** pour un poste ouvert. Le CV joint est malveillant et compromet son poste. L'équipe sécurité a repéré des **commandes suspectes** exécutées sur sa machine, ce qui a déclenché l'investigation.

![L'e-mail de candidature](00-Images/mail.png)

---

## 1. L'e-mail et la pièce jointe

### Question 1 — Quelle adresse a envoyé l'e-mail ?

**Méthode** : lire l'en-tête de l'e-mail.

![En-tête de l'e-mail](00-Images/westay.png)

**Réponse** : `westaylor23@outlook.com`

### Question 2 — Quelle est l'adresse de la victime ?

**Réponse** : `maxine.beck@quicklogisticsorg.onmicrosoft.com`

### Question 3 — Quel est le nom du document malveillant ?

![La pièce jointe](00-Images/word.png)

**Réponse** : `Resume_WesleyTaylor.doc`

### Question 4 — Quel est son hash MD5 ?

```bash
md5sum Resume_WesleyTaylor.doc
```

![Hash MD5 du document](00-Images/md5.png)

**Réponse** : `52c4384a0b9e248b95804352ebec6c5b`

---

## 2. La macro et le stage 2

### Question 5 — Quelle URL la macro utilise-t-elle pour télécharger le stage 2 ?

**Méthode** : `olevba Resume_WesleyTaylor.doc` révèle une requête **GET**.

![Macro extraite avec olevba](00-Images/olevba.png)

**Réponse** : `https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.png`

| Élément de la macro | Rôle |
|:--|:--|
| `AutoOpen()` | S'exécute **dès l'ouverture** du document |
| `Microsoft.XMLHTTP` | Télécharge `update.png` |
| `Adodb.Stream` | L'enregistre sous `C:\ProgramData\update.js` |
| `WScript.Shell` | L'exécute avec **`wscript.exe`** |

> [!NOTE]
> Le fichier `update.png` est en réalité un **script JavaScript** : l'extension `.png` sert de **camouflage**.

### Question 6 — Quel processus a exécuté le stage 2 ?

**Réponse** : `wscript.exe`

### Question 7 — Quel est le chemin complet du stage 2 ?

**Réponse** : `C:\ProgramData\update.js`

---

## 3. L'analyse de la mémoire

### Question 8 — Quel est le PID du processus qui a exécuté le stage 2 ?

```bash
vol -f WKSTN-2961.raw windows.pstree
```

![Arbre des processus](00-Images/pidword.png)

**Réponse** : `4260`

### Question 9 — Quel est son PID parent ?

**Réponse** : `1124` (le processus **Word**)

```text
WINWORD.EXE (1124) ─► wscript.exe (4260) ─► updater.exe (6216)
```

### Question 10 — Quelle URL le stage 2 utilise-t-il pour télécharger le binaire malveillant ?

```bash
strings WKSTN-2961.raw | grep -i "boogey"
```

![URL de update.exe dans la mémoire](00-Images/update.png)

**Réponse** : `https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.exe`

### Question 11 — Quel est le PID du processus qui établit la connexion C2 ?

![Processus updater.exe](00-Images/6216.png)

**Réponse** : `6216`

### Question 12 — Quel est le chemin complet de ce processus ?

```bash
vol -f WKSTN-2961.raw windows.cmdline --pid 6216
```

![Ligne de commande du processus 6216](00-Images/cmd.png)

**Réponse** : `C:\Windows\Tasks\updater.exe`

### Question 13 — Quels sont l'IP et le port du C2 ? (format `IP:port`)

```bash
vol -f WKSTN-2961.raw windows.netscan
```

![Connexion réseau vers le C2](00-Images/128.png)

**Réponse** : `128.199.95.189:8080`

### Question 14 — Quel est le chemin complet de la pièce jointe, d'après la mémoire ?

**Méthode** : le parent du stage 2 est **Word (PID 1124)** ; sa ligne de commande contient le chemin du document ouvert.

```bash
vol -f WKSTN-2961.raw windows.cmdline --pid 1124
```

![Ligne de commande de Word](00-Images/word1124.png)

**Réponse** : `C:\Users\maxine.beck\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook\WQHGZCFI\Resume_WesleyTaylor (002).doc`

> [!NOTE]
> `INetCache\Content.Outlook` est le dossier où Outlook stocke **temporairement** les pièces jointes ouvertes.

---

## 4. La persistance

### Question 15 — Quelle commande l'attaquant a-t-il utilisée pour maintenir son accès ?

```bash
strings WKSTN-2961.raw | grep schtasks
```

![Commande schtasks dans la mémoire](00-Images/tasks.png)

**Réponse** :

```bat
schtasks /Create /F /SC DAILY /ST 09:00 /TN Updater /TR 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c \"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String((gp HKCU:\Software\Microsoft\Windows\CurrentVersion debug).debug)))\"'
```

| Élément | Rôle |
|:--|:--|
| `/SC DAILY /ST 09:00 /TN Updater` | Tâche **quotidienne** à 9 h, au nom anodin `Updater` |
| `powershell.exe -NonI -W hidden` | PowerShell **non interactif** et **caché** |
| `gp HKCU:\…\CurrentVersion debug` | Lit la valeur de registre **`debug`** |
| `FromBase64String` + `UNICODE.GetString` | Décode la charge stockée en **Base64** |
| `IEX` | L'**exécute en mémoire** |

> [!IMPORTANT]
> La charge n'est **pas sur le disque** mais **dans le registre** : les outils qui ne surveillent que les fichiers ne la voient pas.

---

> [!TIP]
> **À retenir**
> - Chaîne : **Word (macro `AutoOpen`) → `wscript.exe` (`update.js`) → `updater.exe` (C2 `128.199.95.189:8080`)**.
> - Volatility : **`pstree`** (arbre), **`cmdline --pid`** (chemins), **`netscan`** (C2) ; `strings | grep` pour les URL et commandes.
> - Persistance : tâche **`Updater`** qui exécute une charge **cachée dans le registre**.
