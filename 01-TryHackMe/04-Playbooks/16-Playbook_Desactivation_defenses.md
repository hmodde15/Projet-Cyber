# Playbook 16 — Désactivation des défenses et effacement des traces

L'alerte signale que l'antivirus a été **désactivé**, qu'une **exclusion** a été ajoutée, que des **journaux ont été effacés** ou que la journalisation a été coupée. Aucun utilisateur légitime n'a de raison de faire cela sur un poste : c'est presque toujours le signe qu'un attaquant **prépare la suite** (exécution d'un malware, ransomware) ou **efface son passage**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Windows Defender real-time protection disabled », « Defender exclusion added », « Security log cleared », « Audit policy changed » |
| **Sources** | Security **1102** (journal effacé), System **104** ; Defender **5001**, **5007** ; Sysmon **1** ; PowerShell **4104** |
| **MITRE ATT&CK** | T1562.001 (désactivation d'outils), T1070.001 (effacement des journaux), T1562.002 (désactivation de la journalisation) |
| **Gravité par défaut** | **High** |

---

## Étape 1 — Identifier l'action

| Action | Trace |
|:--|:--|
| **Defender désactivé** | `Set-MpPreference -DisableRealtimeMonitoring $true`, Defender Event **5001** |
| **Exclusion ajoutée** | `Set-MpPreference -ExclusionPath C:\…` / `Add-MpPreference`, Defender Event **5007** |
| **Journal Security effacé** | Event **1102** |
| **Journal System / autre effacé** | Event **104** (System) ; `wevtutil cl <journal>` |
| **Historique PowerShell effacé** | `Clear-History`, suppression de `ConsoleHost_history.txt` |
| **Service de sécurité arrêté** | `sc stop`, `net stop`, `Stop-Service` sur l'antivirus ou Sysmon |

```spl
index=* (EventCode=1102 OR EventCode=104
         OR CommandLine="*Set-MpPreference*" OR CommandLine="*Add-MpPreference*"
         OR CommandLine="*wevtutil*cl*" OR CommandLine="*Clear-History*")
| table _time, host, User, EventCode, ParentImage, CommandLine
| sort _time
```

---

## Étape 2 — Qui l'a fait, et depuis quoi ?

| Élément | Question |
|:--|:--|
| **Compte** | Administrateur IT ? Compte utilisateur standard ? **SYSTEM** ? |
| **Parent** | `powershell.exe -enc` lancé par un document ou une tâche ? Session RDP externe ? |
| **Heure** | Juste avant l'exécution d'un fichier inconnu ? |

> [!IMPORTANT]
> Un journal effacé ne supprime pas tout : chercher l'activité **juste avant** le 1102 dans les autres journaux (Sysmon, PowerShell, SIEM). Ce qui a été centralisé dans le SIEM **avant** l'effacement reste disponible.

---

## Étape 3 — Que s'est-il passé juste après ?

| Suite typique | Où regarder |
|:--|:--|
| **Téléchargement** d'un exécutable | Sysmon 11, 3 |
| **Exécution** d'un malware ou d'un ransomware | Sysmon 1 |
| **Persistance** | 4698, 7045, Sysmon 13 |
| **Chiffrement** de fichiers | Renommages massifs : playbook [17](17-Playbook_Ransomware.md) |

```spl
index=* host=<machine> earliest=<heure_action>-5m latest=<heure_action>+30m
| table _time, EventCode, Image, CommandLine, TargetFilename, DestinationIp
| sort _time
```

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Defender désactivé par un **script encodé** ou un processus inconnu | Remplacement de Defender par un autre EDR, déployé par l'IT |
| Journal effacé hors maintenance, par un compte non IT | Purge planifiée et documentée (rare sur le journal Security) |
| Action suivie d'un téléchargement ou d'une exécution suspecte | Exclusion ajoutée par l'IT pour un logiciel métier, avec ticket |

---

## Les IOC à relever

Commande exacte, compte, machine, heure, journaux effacés, exclusions ajoutées (chemins), activités observées avant et après.

---

## Escalader

**Escalade immédiate** : l'attaquant est actif et **aveugle les défenses**. Recommander la réactivation de Defender, la **protection contre les falsifications** (*Tamper Protection*) et la vérification de la centralisation des logs.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [PS Eclipse](../03-Exercices/09-PS_Eclipse/01-PS_Eclipse.md) | `Set-MpPreference -DisableRealtimeMonitoring $true` en première instruction du PowerShell encodé, juste avant le téléchargement du ransomware |
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | Contournement de l'UAC avec `fodhelper.exe` pour obtenir des droits élevés sans invite |

---

> [!TIP]
> **À retenir**
> - **1102** = journal Security effacé ; **`Set-MpPreference -Disable…`** = Defender désactivé.
> - Ces actions **précèdent** presque toujours l'exécution d'un malware : regarder les minutes suivantes.
> - Ce qui est déjà dans le **SIEM** survit à l'effacement local.
