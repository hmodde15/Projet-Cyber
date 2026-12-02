# Boogeyman 1 — 2. Analyse du poste : les logs PowerShell

On sait comment la pièce jointe a compromis le poste de Julianne : une commande **PowerShell** a été exécutée, et son payload décodé marque le **point de départ** de l'activité. On analyse maintenant les **logs PowerShell** (`powershell.json`) pour mesurer l'impact.

---

## 1. Guide d'investigation

| Conseil | Détail |
|:--|:--|
| Partir de l'exécution du **payload initial** | Le `downloadstring` vers `files.bpakcaging.xyz` |
| Parser le JSON avec **`jq`** | Les logs sont au format JSON |
| Ignorer les logs **redondants** | Certains ne contiennent aucune information utile |

### Cheatsheet jq

| Objectif | Commande |
|:--|:--|
| Afficher tout le JSON de façon lisible | `cat powershell.json \| jq` |
| Valeurs d'un champ, sans son nom | `cat powershell.json \| jq '.Field1'` |
| Valeurs d'un champ, avec son nom | `cat powershell.json \| jq '{Field1}'` |
| Plusieurs champs | `cat powershell.json \| jq '{Field1, Field2}'` |
| Trier par horodatage | `cat powershell.json \| jq -s -c 'sort_by(.Timestamp) \| .[]'` |
| Trier par horodatage et afficher un champ | `cat powershell.json \| jq -s -c 'sort_by(.Timestamp) \| .[] \| {Field}'` |

Commande utilisée pour reconstituer toute l'activité dans l'ordre :

```bash
cat powershell.json | jq -s -c 'sort_by(.Timestamp) | .[] | {ScriptBlockText}'
```

---

## 2. Questions

### Question 1 — Quels domaines l'attaquant utilise-t-il pour héberger ses fichiers et pour son C2 ? (ordre alphabétique)

![Domaines dans les logs PowerShell](00-Images/domain1.png)

![Domaines dans les logs PowerShell (suite)](00-Images/domain2.png)

**Réponse** : `cdn.bpakcaging.xyz,files.bpakcaging.xyz`

| Domaine | Rôle |
|:--|:--|
| `files.bpakcaging.xyz` | **Hébergement** des payloads et outils |
| `cdn.bpakcaging.xyz` | **C2** : réception des résultats des commandes |

### Question 2 — Quel outil d'énumération a été téléchargé ?

![Téléchargement de Seatbelt](00-Images/seatbelt.png)

**Réponse** : `seatbelt`

> [!NOTE]
> **Seatbelt** est un outil d'énumération Windows en C# qui liste rapidement la configuration de sécurité d'un poste.

### Question 3 — Quel fichier l'attaquant a-t-il lu avec `sq3.exe` ? (chemin complet, antislashs échappés)

![Utilisation de sq3.exe](00-Images/sq3exe.png)

**Réponse** : `C:\\Users\\j.westcott\\AppData\\Local\\Packages\\Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe\\LocalState\\plum.sqlite`

### Question 4 — Quel logiciel utilise ce fichier ?

**Réponse** : `Microsoft Sticky Notes`

> [!NOTE]
> `sq3.exe` est en réalité **`sqlite3.exe`** : il permet de lire la base SQLite où Sticky Notes stocke les notes de l'utilisateur, qui contiennent parfois des mots de passe.

### Question 5 — Quel fichier a été exfiltré ?

![Fichier .kdbx dans les logs](00-Images/kdbx.png)

**Réponse** : `protected_data.kdbx`

### Question 6 — Quel type de fichier utilise l'extension `.kdbx` ?

**Réponse** : une base de mots de passe **KeePass**

### Question 7 — Quel encodage a servi à exfiltrer le fichier ?

![Encodage hexadécimal avant exfiltration](00-Images/hex.png)

**Réponse** : `hex`

### Question 8 — Quel outil a servi à l'exfiltration ?

**Réponse** : `nslookup`

---

## 3. Ce que l'attaquant a fait

| Étape | Action |
|:-:|:--|
| 1 | Télécharge et exécute le stage suivant depuis **`files.bpakcaging.xyz`** |
| 2 | Énumère le poste avec **Seatbelt** |
| 3 | Lit les notes **Sticky Notes** avec `sq3.exe` (sqlite3) |
| 4 | Encode le coffre **KeePass** `protected_data.kdbx` en **hexadécimal** |
| 5 | L'**exfiltre par DNS** avec **`nslookup`** |

---

> [!TIP]
> **À retenir**
> - `jq -s -c 'sort_by(.Timestamp) | .[] | {ScriptBlockText}'` reconstitue **toutes les commandes PowerShell** dans l'ordre.
> - L'attaquant cible les **secrets** : notes Sticky Notes (`plum.sqlite`) et coffre KeePass (`.kdbx`).
> - Exfiltration : fichier encodé en **hex** et envoyé morceau par morceau avec **`nslookup`** (DNS).
