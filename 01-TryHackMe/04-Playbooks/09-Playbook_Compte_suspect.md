# Playbook 9 — Compte créé ou ajouté aux administrateurs (Windows)

L'alerte signale la **création d'un compte** (4720), son **ajout à un groupe privilégié** (4732, 4728), sa **réactivation** (4722) ou une **réinitialisation de mot de passe** (4724). C'est une technique de **persistance** très courante : l'attaquant se crée une porte d'entrée qui survit à la suppression du malware.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « New user account created », « User added to Administrators », « Member added to Domain Admins », « Password reset by another account » |
| **Sources** | Security **4720**, **4722**, **4724**, **4732**, **4728**, **4756**, **4624** (corrélation) |
| **MITRE ATT&CK** | T1136.001 / T1136.002 (création de compte), T1098 (manipulation de compte) |
| **Gravité par défaut** | Medium ; **High** si ajout à un groupe d'administrateurs |

---

## Étape 1 — Lire l'événement

| Section de l'événement | Contenu | Question |
|:--|:--|:--|
| **Subject** | **Qui** a fait l'action, avec son **Logon ID** | Est-ce un admin IT connu ? |
| **Object / Target** | **Quel compte** est créé ou modifié | Nom conforme à la convention de l'entreprise ? |
| **Details** | Groupe, attributs (mot de passe sans expiration…) | Groupe **Administrators**, **Domain Admins** ? |

| Event ID | Action |
|:-:|:--|
| **4720** | Compte **créé** |
| **4722** | Compte **activé** (réactivation d'un ancien compte) |
| **4724** | Mot de passe **réinitialisé par un autre compte** |
| **4738** | Compte **modifié** |
| **4732** | Ajout à un **groupe local** (ex. Administrators) |
| **4728** / **4756** | Ajout à un groupe **global** / **universel** (ex. Domain Admins) |

```spl
index=* EventCode IN (4720, 4722, 4724, 4728, 4732, 4756)
| table _time, host, EventCode, SubjectUserName, SubjectLogonId, TargetUserName, Group_Name
| sort _time
```

---

## Étape 2 — Évaluer les signaux suspects

| Signal | Exemple |
|:--|:--|
| Nom **hors convention** ou générique | `backup`, `admin2`, `svc_sysrestore`, `support`, `test123` |
| Nom imitant un compte système | `defaultuser1`, `WDAGUtility` |
| Création puis **ajout aux admins** dans la foulée | 4720 → 4732 en quelques secondes |
| **Horaire** inhabituel | Nuit, week-end |
| **Subject** inattendu | Compte d'un utilisateur standard, compte de service |
| Aucun **ticket** de changement | L'équipe IT ne reconnaît pas l'action |
| Commande en ligne de commande | `net user <x> <mdp> /add`, `net localgroup Administrators <x> /add` |

---

## Étape 3 — Remonter à la session d'origine

Prendre le **SubjectLogonId** de l'événement et chercher le **4624** correspondant : il donne l'**IP source**, le **type de connexion** et l'**heure**.

```spl
index=* host=<machine> EventCode=4624 Logon_ID="<SubjectLogonId>"
| table _time, Account_Name, Logon_Type, Source_Network_Address, Workstation_Name
```

| Constat | Interprétation |
|:--|:--|
| Session RDP (**Type 10**) depuis une IP externe | Accès distant suspect : vérifier une force brute préalable (playbook [6](06-Playbook_Force_brute_Windows.md)) |
| Session ouverte par un processus inconnu | Malware : remonter l'arbre des processus |
| Admin IT, depuis son poste, en journée | Plus crédible : demander confirmation |

---

## Étape 4 — Reconstituer toute la session

```spl
index=* host=<machine> (SubjectLogonId="<logon_id>" OR Logon_ID="<logon_id>" OR LogonId="<logon_id>")
| table _time, EventCode, Image, CommandLine, TargetUserName
| sort _time
```

```text
4624 (connexion suspecte) ─► 4720 (nouveau compte) ─► 4732 (ajout aux admins) ─► 4688 (PowerShell) ─► 7045 (nouveau service)
```

Vérifier aussi : le nouveau compte s'est-il **connecté** depuis ? `index=* EventCode=4624 Account_Name="<nouveau_compte>"`.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Compte inconnu de l'IT, ajouté aux admins | Création par l'équipe IT, avec un **ticket** |
| Session d'origine suspecte (RDP externe, malware) | Onboarding d'un nouvel employé, nom conforme |
| Horaire anormal, nom hors convention | Compte de service créé lors d'un déploiement prévu |

---

## Les IOC à relever

Nom du compte créé ou modifié, groupe, compte **Subject**, Logon ID, IP et poste de la session d'origine, heure, actions réalisées ensuite.

---

## Escalader

Un compte **non reconnu**, surtout ajouté à un groupe d'administrateurs, est un **True Positive** : escalader pour **désactiver** le compte, enquêter sur la session d'origine et chercher les autres persistances.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Tempest](../03-Exercices/02-Tempest/07-Action_On_Objectives_Fully_Owned_Machine.md) | Comptes `shion` et `shuna` créés (4720), `shion` ajouté aux administrateurs (4732) |
| [Benign](../03-Exercices/08-Benign/01-Benign.md) | Compte usurpateur `Amel1a` qui imite `Amelia`, trouvé avec `rare` |

---

> [!TIP]
> **À retenir**
> - **4720** création, **4732** / **4728** ajout à un groupe, **4724** reset de mot de passe.
> - Le **Subject Logon ID** mène au **4624** : IP, type et heure de la session d'origine.
> - Nouveau compte + droits admin + horaire inhabituel = **persistance malveillante**.
