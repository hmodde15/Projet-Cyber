# Boogeyman 2 — 3. Conclusion : l'attaque complète

Le groupe **Boogeyman** revient contre **Quick Logistics LLC**, en visant cette fois **Maxine Beck**, des ressources humaines. Ses techniques ont évolué : un **document Office à macro** remplace l'archive piégée, et l'essentiel des preuves n'existe **qu'en mémoire vive**.

```text
Faux CV ─► Macro AutoOpen ─► update.js (wscript) ─► updater.exe ─► C2 ─► Tâche planifiée + charge dans le registre
```

---

## 1. La chronologie

| # | Phase | Ce qui s'est passé |
|:-:|:--|:--|
| 1 | **Accès initial** (spear phishing) | E-mail *« Resume - Application for Junior IT Analyst Role »* envoyé par `westaylor23@outlook.com`, avec un faux CV **`Resume_WesleyTaylor.doc`** : un prétexte crédible pour les RH |
| 2 | **Exécution (stage 1)** | La macro **`AutoOpen()`** télécharge `update.png` avec `Microsoft.XMLHTTP`, l'enregistre sous **`C:\ProgramData\update.js`** (`Adodb.Stream`) et l'exécute avec **`wscript.exe`** ; le `.png` est un JavaScript **camouflé** |
| 3 | **Exécution (stage 2)** | `update.js` télécharge **`update.exe`**, qui tourne sous le nom **`C:\Windows\Tasks\updater.exe`** (dossier souvent inscriptible et peu surveillé) |
| 4 | **Command & Control** | `updater.exe` se connecte au C2 **`128.199.95.189:8080`** ; l'attaquant y exécute ses commandes |
| 5 | **Persistance** | Tâche planifiée **`Updater`** (quotidienne, 9 h) qui lance un PowerShell caché, lequel exécute une charge **Base64 stockée dans la valeur de registre `debug`** de `HKCU\Software\Microsoft\Windows\CurrentVersion` |
| 6 | **Impact** | Accès **persistant et à distance** au poste, relancé chaque jour même après redémarrage : point d'entrée pour la suite (mouvement latéral, vol de données) |

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Expéditeur** | `westaylor23@outlook.com` |
| **Document** | `Resume_WesleyTaylor.doc` (MD5 `52c4384a0b9e248b95804352ebec6c5b`) |
| **Domaine** | `files.boogeymanisback[.]lol` |
| **URL** | `…/aa2a9c53cbb80416d3b47d85538d9971/update.png`, `…/update.exe` |
| **Fichiers** | `C:\ProgramData\update.js`, `C:\Windows\Tasks\updater.exe` |
| **C2** | `128.199.95.189:8080` |
| **Persistance** | Tâche `Updater`, valeur de registre `HKCU\Software\Microsoft\Windows\CurrentVersion\debug` |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Accès initial | Pièce jointe de spearphishing | T1566.001 |
| Exécution | Macro VBA | T1059.005 |
| Exécution | JavaScript (`wscript`) | T1059.007 |
| Téléchargement d'outils | Ingress Tool Transfer | T1105 |
| Évasion | Déguisement (extension `.png`, nom `updater.exe`) | T1036 |
| C2 | Protocole applicatif sur port non standard | T1071, T1571 |
| Persistance | Tâche planifiée | T1053.005 |
| Évasion | Charge stockée dans le registre, obfusquée | T1027.011, T1112 |

---

## 4. Recommandations

| Mesure | Objectif |
|:--|:--|
| **Isoler** le poste de Maxine | Couper l'accès de l'attaquant |
| Supprimer la tâche **`Updater`** et la valeur de registre **`debug`** | Éliminer la persistance |
| Bloquer `files.boogeymanisback.lol` et `128.199.95.189` | Couper l'infrastructure |
| **Bloquer les macros** des documents venant d'Internet | Empêcher le stage 1 |
| Surveiller **Word → wscript.exe** et les exécutables dans `C:\Windows\Tasks` | Détecter la chaîne |

---

> [!TIP]
> **À retenir**
> - Infection en **trois étapes** : **macro → JavaScript → binaire**, chacune camouflée (`.png`, `ProgramData`, `Windows\Tasks`, `updater.exe`).
> - Persistance **discrète** : la charge est dans le **registre**, pas sur le disque.
> - L'**analyse mémoire** était indispensable : stage 2, URL, connexion C2 et commandes **n'existaient qu'en RAM**.
