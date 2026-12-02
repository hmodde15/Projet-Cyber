# Générer ses premiers événements Windows

TP de bout en bout : provoquer des actions sur le poste **Windows 11**, vérifier qu'elles créent les bons événements dans l'**Observateur d'événements**, puis les retrouver dans **Splunk**. Cette double vérification valide toute la chaîne : audit, journal, forwarder, index.

| Prérequis | Vérification |
|:--|:--|
| Audit configuré | `auditpol /get /category:*` |
| Forwarder actif | `Get-Service SplunkForwarder` |
| Données reçues | `index=windows` renvoie des événements |

---

## 1. Les exercices

| # | Action | Event ID | Recherche Splunk |
|:-:|:--|:-:|:--|
| 1 | Verrouiller (`Win + L`) puis se reconnecter | **4624** | `index=windows EventCode=4624 \| table _time host TargetUserName LogonType` |
| 2 | Se tromper de mot de passe à l'ouverture de session | **4625** | `index=windows EventCode=4625 \| table _time TargetUserName IpAddress FailureReason` |
| 3 | `net user TestSOC Password123! /add` | **4720** | `index=windows EventCode=4720 \| table _time SubjectUserName TargetUserName` |
| 4 | `net user TestSOC /delete` | **4726** | `index=windows EventCode=4726` |
| 5 | Lancer `cmd.exe`, `powershell.exe`, `notepad.exe` | **4688** | `index=windows EventCode=4688 \| table _time NewProcessName ParentProcessName CommandLine` |

Pour chaque exercice : **Observateur → Security → Filter Current Log → Event ID**, puis la recherche Splunk.

| Champ | Sens |
|:--|:--|
| `SubjectUserName` | Le compte qui **a fait** l'action |
| `TargetUserName` | Le compte **concerné** par l'action |
| `LogonType` | 2 = interactive, 3 = réseau, 7 = déverrouillage, 10 = RDP |
| `NewProcessName` / `ParentProcessName` | Processus créé / processus parent |

---

## 2. Vue d'ensemble

```spl
index=windows EventCode IN (4624, 4625, 4688, 4720, 4726)
| stats count by EventCode
```

---

## 3. Dépannage

| Symptôme | Cause | Vérification |
|:--|:--|:--|
| Rien dans l'Observateur | Audit non activé pour cette catégorie | `auditpol /get /category:*` |
| Présent dans l'Observateur, absent de Splunk | Forwarder, `inputs.conf`, index | `splunk list forward-server`, `btool inputs list` |
| Pas de 4688 | *Process Creation* non audité | `auditpol /get /subcategory:"Process Creation"` |
| 4688 sans ligne de commande | Option « Inclure la ligne de commande » désactivée | Fiche 07 |

---

> [!TIP]
> **À retenir**
> - Valider chaque source en **deux temps** : l'événement existe sur la machine, puis dans Splunk.
> - **`SubjectUserName`** = qui agit, **`TargetUserName`** = qui est visé.
> - Absent de l'Observateur = problème d'**audit** ; absent de Splunk seulement = problème de **collecte**.
