# 04 — Analyse d'une alerte : élévation de privilèges Active Directory

> Investigation pas à pas de l'alerte générée par la règle de corrélation
> [03-Regle_Detection_Elevation_Privileges](03-Regle_Detection_Elevation_Privileges.md).
> Objectif : reconstituer l'incident de bout en bout, de l'alerte jusqu'au contenu
> exact du script utilisé par l'attaquant.

---

## 1. Point de départ : le cas

La règle a créé automatiquement un cas regroupant les alertes du compte concerné.

![Cas ouvert pour le compte AttaqueTest210](00-Images/04-Analyse_01_Cas_ouvert.png)

Le cas **« Compte créé puis élevé en admin du domaine (<10min) - Grouping by AttaqueTest210 »**
contient 3 alertes, toutes de sévérité **Critical**.

![Description du cas, regroupement par user.target.name](00-Images/04-Analyse_02_Cas_description.png)

| Élément | Valeur |
|---|---|
| Compte concerné | `AttaqueTest210` |
| Hôte | `adhugo` (le contrôleur de domaine) |
| Alertes associées | 3 |
| Utilisateurs associés | 1 |

---

## 2. Les alertes et les observables

![Alertes du cas et observables extraits](00-Images/04-Analyse_03_Cas_alertes.png)

Les 3 alertes portent **le même compte** (`user.target.name = AttaqueTest210`) mais
des `TargetUserName` différents : `AttaqueTest210` (création), `Admins du domaine`
(ajout au groupe) et un événement de gestion de compte sans groupe. C'est la signature
attendue : un compte créé puis élevé, décomposé en plusieurs événements Windows.

**Observables extraits automatiquement :**
| Nom | Type |
|---|---|
| `adhugo` | Host name |
| `64ababb6-...dfa45` | Agent id |

La raison affichée est sans ambiguïté : *iam event by **Administrateur** on **adhugo***.
L'action a donc été réalisée depuis le compte **Administrateur**.

---

## 3. Confirmer l'ajout au groupe privilégié (event 4728)

Dans Discover, filtre `event.code : "4728"`.

![Détail de l'événement 4728](00-Images/04-Analyse_04_Event_4728.png)

Champs clés de l'événement :
| Champ | Valeur |
|---|---|
| `event.action` | `added-member-to-group` |
| `event.category` | `iam` |
| `event.outcome` | `success` |
| `agent.name` | `ADHUGO` |

L'ajout au groupe privilégié est confirmé et a **réussi**.

### Qui et sur qui

Le champ `related.user` donne les deux acteurs en une ligne :

![related.user : AttaqueTest210 et Administrateur](00-Images/04-Analyse_05_Related_user.png)

```
related.user : [ AttaqueTest210, Administrateur ]
```

- **Acteur** (celui qui agit) : `Administrateur`
- **Cible** (le compte manipulé) : `AttaqueTest210`

---

## 4. Comment l'attaque a été exécutée (arbre de processus)

Filtre `event.code : "1"` (Sysmon — création de processus) avec les colonnes
`process.parent.name` et `process.name`.

![Arbre de processus : cmd.exe → powershell.exe → mal.ps1](00-Images/04-Analyse_06_Arbre_processus.png)

On lit la filiation :

```
explorer.exe → cmd.exe → powershell.exe  (powershell -ExecutionPolicy Bypass -File "mal.ps1")
```

Points remarquables :
- **`-ExecutionPolicy Bypass`** : contournement de la politique d'exécution, typique d'un script non signé lancé de force.
- Le script `mal.ps1` a aussi été ouvert dans `notepad.exe` depuis `C:\Users\Administrateur\Downloads\` → le fichier réside dans les **téléchargements de l'Administrateur**.

À ce stade on sait **qu'un script a été lancé**, mais pas encore **ce qu'il contient**.

---

## 5. Le contenu exact du script (event 4104)

C'est l'apport du **Script Block Logging** : filtre `event.code : "4104"` et affiche
le champ `powershell.file.script_block_text`.

![Contenu de mal.ps1 via l'événement 4104](00-Images/04-Analyse_07_Script_block_4104.png)

Le SIEM révèle le code réellement exécuté :

```powershell
$u = "AttaqueTest$(Get-Random -Max 999)"
New-ADUser -Name $u -SamAccountName $u -AccountPassword (ConvertTo-SecureString "P@ssw0rd!2026" -AsPlainText -Force) -Enabled $true
Add-ADGroupMember -Identity (Get-ADGroup "$((Get-ADDomain).DomainSID)-512") -Members $u
```

Le script :
1. génère un nom de compte aléatoire (`AttaqueTest` + nombre),
2. crée ce compte avec un mot de passe en clair,
3. l'ajoute au groupe dont le RID est **512** = **Admins du domaine**.

La corrélation est bouclée : le contenu du script correspond exactement à ce que la
règle a détecté (création + élévation).

---

## 6. Chronologie reconstituée

| Heure | Événement | Preuve |
|---|---|---|
| 13:13 | `mal.ps1` ouvert dans Notepad (Downloads de l'Administrateur) | Sysmon event 1 |
| 13:43:32 | `cmd.exe → powershell.exe -File mal.ps1` | Sysmon event 1 |
| 13:43:32 | Exécution du bloc de script (création + ajout) | PowerShell event 4104 |
| 13:46:48 | Compte `AttaqueTest210` créé puis ajouté aux Admins du domaine | Security 4720 / 4728 |
| 13:46 | Alerte Critical + cas auto-créé | Elastic Security |

---

## 7. Verdict

Un script (`mal.ps1`), lancé depuis le compte **Administrateur** sur le contrôleur de
domaine **adhugo**, a **créé un compte et l'a immédiatement promu Admin du domaine**.
Le schéma (création + élévation en quelques secondes, contournement d'ExecutionPolicy,
script dans Downloads) correspond à une technique de **persistance / élévation de
privilèges** — MITRE **T1136.002**, **T1098**, **T1078.002**.

**Actions de réponse :**
1. Désactiver `AttaqueTest210` et le retirer des Admins du domaine.
2. Isoler / investiguer le compte `Administrateur` (compromis ou usage non autorisé ?).
3. Récupérer `mal.ps1` dans les Downloads pour analyse.
4. Documenter le cas et le clôturer.

---

## 8. Éléments manquants pour une analyse complète

Les captures prouvent **l'action et son contenu**, mais une investigation réelle doit
aussi répondre à **« d'où vient l'attaquant »** et **« qu'a-t-il fait ensuite »**.
Ces pivots ne sont pas dans les écrans ci-dessus et sont à récupérer :

1. **Origine de la session (le plus important)**
   Corréler le `LogonId` de l'acteur avec un événement **4624** (ouverture de session)
   pour obtenir l'**IP source** et le **type de connexion** (RDP, réseau, local).
   ```
   event.code : "4624" and user.name : "Administrateur"
   ```
   > C'est ce qui distingue une action locale légitime d'un accès distant malveillant.

2. **Le compte `Administrateur` est-il réellement l'attaquant ?**
   Vérifier s'il se connecte habituellement à cette heure, depuis cette machine.
   Un `Administrateur` piloté à distance = compromission ; un admin local = erreur ou test.

3. **Usage du compte créé après coup**
   Le compte `AttaqueTest210` a-t-il déjà servi ?
   ```
   event.code : "4624" and user.name : "AttaqueTest210"
   ```

4. **Origine de `mal.ps1`**
   Le fichier est dans `C:\Users\Administrateur\Downloads\`. Rechercher l'événement de
   téléchargement / création de fichier (Sysmon event 11) pour savoir d'où il vient.

5. **Hash de l'exécutable**
   Relever `process.hash.sha256` du `powershell.exe` et, si disponible, du script,
   pour comparaison (VirusTotal, listes de binaires connus).

6. **Timeline Elastic**
   Reconstruire la chronologie dans **Security → Chronologies** pour une vue unique
   partageable, plutôt que des recherches Discover séparées.

> Ces étapes sont les **réflexes N2**. Pour un N1, l'essentiel est fait : l'alerte est
> qualifiée, le contenu du script est prouvé, la réponse immédiate est lancée.
