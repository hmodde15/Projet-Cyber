# 03 — Règle de détection : compte créé puis élevé en admin du domaine

> Mise en place d'une règle de **corrélation EQL** dans Elastic Security qui détecte
> un schéma d'attaque classique en Active Directory : la création d'un compte suivie
> de son élévation immédiate en administrateur du domaine.
> Inclut la suppression du bruit, la création automatique de cas et le guide d'investigation.

---

## 1. Objectif

Détecter qu'un attaquant, après compromission, crée un compte et l'ajoute aussitôt
à un groupe privilégié pour établir une **persistance discrète avec des droits élevés**.

| Événement Windows | Signification |
|---|---|
| `4720` | Un compte utilisateur a été créé |
| `4728` | Un compte a été ajouté à un groupe de sécurité global (ex. Admins du domaine) |

Pris isolément, chacun peut être légitime. **Leur enchaînement en moins de 10 minutes**
est le signal d'alerte. La corrélation réduit fortement les faux positifs par rapport à
une simple détection d'ajout à un groupe.

**Prérequis :** agent Elastic déployé sur le contrôleur de domaine, audit AD activé
(sous-catégories *Gestion des comptes* et *Ouverture de session*). Voir le document
d'installation pour ces étapes.

---

## 2. Type de règle

**Security → Rules → Create new rule**.

![Création d'une règle depuis la page Règles de détection (SIEM)](00-Images/03-Regle_01_Creer_regle.png)

Choisir le type **Corrélation d'événements** (Event Correlation / EQL). C'est le seul
type qui permet de détecter une **séquence** d'événements liés dans le temps.

![Sélection du type Corrélation d'événements](00-Images/03-Regle_02_Type_correlation.png)

---

## 3. Définition de la règle

### Index
```
logs-*
```
(laisser les autres index patterns par défaut, ils sont ignorés s'ils n'existent pas)

### Requête EQL
```eql
sequence by user.target.name with maxspan=10m
  [any where event.code == "4720"]
  [any where event.code == "4728"]
```

| Élément | Rôle |
|---|---|
| `sequence by user.target.name` | Corrèle les deux événements sur **le même compte** |
| `with maxspan=10m` | Les deux doivent survenir en **moins de 10 minutes** |
| `[... 4720]` puis `[... 4728]` | D'abord la **création**, ensuite l'**élévation** (l'ordre compte) |

> **Choix du champ de corrélation :** `user.target.name` est le champ ECS qui porte le
> compte concerné dans les deux événements. Ne pas utiliser `winlog.event_data.TargetSid` :
> dans le 4728, ce champ désigne le **groupe**, pas le compte, et la séquence ne matche jamais.

### Suppression des alertes (anti-bruit)
- **Supprimer les alertes par** : `user.target.name`
- **Par période de temps** : `5 minutes`

> Un même compte peut générer plusieurs événements proches. La suppression par
> `user.target.name` garantit **1 compte = 1 alerte**. Ne pas utiliser `agent.id` :
> cela fusionnerait deux attaques distinctes sur la même machine.

![Source, requête EQL et suppression des alertes](00-Images/03-Regle_03_Requete_EQL.png)

---

## 4. À propos de la règle

| Champ | Valeur |
|---|---|
| **Nom** | Compte créé puis élevé en admin du domaine (<10min) |
| **Sévérité** | Critique |
| **Score de risque** | 85 |
| **Balises** | Active Directory, Privilege Escalation, Persistence, T1098 |

![Nom, description, sévérité, score de risque et balises](00-Images/03-Regle_04_A_propos.png)

### Faux positifs documentés
- Promotion légitime d'un administrateur validée par un ticket ou une demande RH.
- Provisionnement automatisé de comptes de service par un outil d'administration connu.

### MITRE ATT&CK
| Tactique | Technique |
|---|---|
| Persistence (TA0003) | T1136.002 — Create Account: Domain Account |
| Persistence (TA0003) | T1098 — Account Manipulation |
| Privilege Escalation (TA0004) | T1078.002 — Valid Accounts: Domain Accounts |

![Faux positifs, tactiques MITRE ATT&CK et champs en surbrillance](00-Images/03-Regle_05_MITRE_surbrillance.png)

### Champs en surbrillance
Affichés en haut de chaque alerte pour un diagnostic immédiat :
```
user.target.name
winlog.event_data.SubjectUserName
host.name
winlog.event_data.TargetUserName
```

### Guide d'investigation
```markdown
# Élévation de privilèges — Admin du domaine

> **Priorité : CRITIQUE** — Un compte a obtenu un contrôle total sur l'annuaire.

## Résumé du scénario

| Étape | Événement | Signification |
|:---:|:---:|:---|
| 1 | `4720` | Un compte a été **créé** |
| 2 | `4728` | Ce compte a été **ajouté à un groupe admin** |
| Délai | < 10 min | Actions rapprochées → suspect |

Les valeurs (compte, auteur, machine) sont dans les **Champs en surbrillance** ci-dessus.

## Analyse

1. **Qualifie l'ancienneté du compte** — recherche le `4720` associé. Un compte créé quelques minutes avant son élévation est un indicateur fort.
2. **Vérifie la légitimité de l'auteur** — gère-t-il habituellement les comptes ? Un compte standard = suspect.
3. **Valide le caractère planifié** — ticket, demande RH, changement approuvé. Aucune trace → incident.

## Réponse

| Si suspect | Action |
|:---:|:---|
| 1 | Désactiver le compte |
| 2 | Le retirer du groupe admin |
| 3 | Escalader au N2 et informer le responsable |
| 4 | Consigner les constats dans le cas |

## MITRE ATT&CK
`T1136.002` · `T1098` · `T1078.002`
```

> Le Markdown est rendu dans le guide d'investigation et dans la description d'un
> modèle de cas, mais **pas** dans le champ Description de la règle (texte brut).

![Guide d'investigation en Markdown et auteur de la règle](00-Images/03-Regle_06_Guide_investigation.png)

---

## 5. Planification

| Paramètre | Valeur |
|---|---|
| S'exécute toutes les | 5 minutes |
| Temps de récupération supplémentaire | 1 à 11 minutes (légèrement > fenêtre de non-couverture) |

![Planification de la règle](00-Images/03-Regle_07_Planification.png)

---

## 6. Actions — création automatique de cas

Action **Cases** :
| Champ | Valeur |
|---|---|
| Regrouper par type de champ | `user.target.name` |
| Fenêtre temporelle | 7 jours |
| Nombre maximal de cas | 5 |
| Fréquence | Par exécution de règle |

> Le regroupement par `user.target.name` est **aligné** avec la suppression :
> même compte → 1 alerte → 1 cas.

![Action Cases : regroupement par user.target.name](00-Images/03-Regle_08_Action_cases.png)

---

## 7. Test et validation

Sur le contrôleur de domaine, en PowerShell admin (nom unique à chaque test) :

```powershell
$u = "AttaqueTest$(Get-Random -Max 999)"
New-ADUser -Name $u -SamAccountName $u -AccountPassword (ConvertTo-SecureString "P@ssw0rd!2026" -AsPlainText -Force) -Enabled $true
Add-ADGroupMember -Identity (Get-ADGroup "$((Get-ADDomain).DomainSID)-512") -Members $u
Write-Host "$u créé à $(Get-Date -Format HH:mm:ss)"
```

> `...-512` est le RID des **Admins du domaine** : fonctionne quelle que soit la langue de l'AD.

**Résultat attendu** (sous 5 min) :
- 1 alerte dans **Security → Alerts**, sévérité Critical
- 1 cas auto-créé dans **Security → Cases**, regroupé par compte
- Les champs en surbrillance et le guide d'investigation remplis dans l'alerte

Aperçu de la règle finalisée :

![Aperçu de la règle : À propos et Définition](00-Images/03-Regle_09_Apercu_final.png)

---

## 8. Points clés retenus

- Une règle de **séquence** (EQL) est plus pertinente qu'une détection d'événement
  isolé : elle distingue une vraie attaque d'une opération d'administration normale.
- Le **champ de corrélation** doit exister et porter la même valeur dans tous les
  événements de la séquence (`user.target.name`, pas `TargetSid`).
- La **suppression** et le **regroupement des cas** doivent viser la même unité
  d'incident (ici le compte) pour éviter le bruit sans masquer d'attaques distinctes.
- Un ajout à un groupe génère **un seul** 4728 ; plusieurs alertes proviennent
  d'essais qui se chevauchent, pas de l'ajout lui-même.
```

---

## 9. Pour aller plus loin

- Brancher une **action e-mail / webhook** pour notifier un outil externe (ex. ticket GLPI).
- Décliner le même principe sur d'autres séquences : Kerberoasting (4769), DCSync (4662),
  création de tâche planifiée suspecte, etc.
- Comparer la détection Elastic avec l'équivalent Wazuh / Splunk sur la même maquette.
