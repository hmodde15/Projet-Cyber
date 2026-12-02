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

## 8. Investigation approfondie (pivots N2)

### 8.1 D'où vient l'acteur ? (corrélation LogonId → 4624)

Chaque action est rattachée à une session de connexion identifiée par un `LogonId`.
On le récupère sur l'événement d'attaque, puis on retrouve la session d'origine.

**Étape A — LogonId de l'acteur**, depuis l'événement 4728 :
```
event.code : "4728" and user.target.name : "AttaqueTest210"
```
![LogonId de l'acteur sur l'événement 4728](00-Images/04-Analyse_08_LogonId_acteur.png)

```
winlog.event_data.SubjectLogonId = 0x15d6a9
```

**Étape B — retrouver la session** (événement 4624 portant le même identifiant) :
```
event.code : "4624" and winlog.event_data.TargetLogonId : "0x15d6a9" and host.name : "adhugo"
```
![Session d'ouverture 4624 : LogonType 2 et IP source](00-Images/04-Analyse_09_Session_4624.png)

| Champ | Valeur | Lecture |
|---|---|---|
| `winlog.event_data.LogonType` | **2** | Connexion **interactive** (console locale) |
| `host.ip` / `source.ip` | `192.168.81.149` (+ `fe80::...`) | L'IP de **adhugo** lui-même |
| Heure d'ouverture | 11:00:34 | Session réutilisée jusqu'à l'action de 13:43 |

**Conclusion :** l'action a été réalisée en **session interactive locale**, directement
sur la console du DC (cohérent avec le lab, où la commande a été tapée sur place).

> **Grille de lecture SOC — ce que le LogonType change au verdict :**
> - **Type 2** (ici) → accès physique/console local.
> - **Type 10** depuis une **IP externe** → compromission **RDP** à distance : scénario d'attaque réel.
> - **Type 3** → accès réseau (partage, PsExec, mouvement latéral).
>
> Dans une vraie intrusion, c'est **ce champ** qui dit si l'attaquant était au clavier
> sur place ou pilotait la machine à distance.

### 8.2 Le compte créé a-t-il servi ?

```
event.code : "4624" and user.name : "AttaqueTest210"
```
![Aucune connexion du compte AttaqueTest210](00-Images/04-Analyse_10_Compte_inutilise.png)

**Aucun résultat** : le compte `AttaqueTest210` **n'a jamais ouvert de session**. Il a
été créé comme **porte dérobée dormante**, mais pas encore utilisé. Le détecter à ce
stade, avant toute exploitation, est exactement l'intérêt de la règle de corrélation.

### 8.3 Pivots restants

- **Origine de `mal.ps1`** — le fichier est dans `C:\Users\Administrateur\Downloads\` ;
  chercher l'event Sysmon 11 (création de fichier) pour savoir d'où il vient.
- **Hash du fichier** — via Sysmon 15 (hash au téléchargement), Sysmon 23/26 (suppression
  archivée), ou `Get-FileHash` sur la machine. Le hash vu dans l'event 1 est celui de
  l'interpréteur (`powershell.exe`), **pas** du script.
- **Timeline Elastic** — assembler la chronologie dans **Security → Chronologies** pour
  une vue unique partageable.

---
