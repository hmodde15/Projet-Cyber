# Playbook 17 — Ransomware

L'alerte signale un comportement de **ransomware** : renommage massif de fichiers avec une **nouvelle extension**, création de **notes de rançon**, changement du **fond d'écran**, suppression des **copies fantômes**. Ou un utilisateur appelle parce que ses fichiers « ont une extension bizarre ». C'est l'alerte la plus urgente : chaque minute, d'autres fichiers sont chiffrés.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Mass file rename », « Ransom note created », « Shadow copy deletion », « Known ransomware hash » |
| **Sources** | Sysmon **11** (fichiers), **1** (processus), **13** (fond d'écran), EDR, partages de fichiers |
| **MITRE ATT&CK** | T1486 (chiffrement), T1490 (suppression des sauvegardes), T1491.001 (défiguration interne) |
| **Gravité par défaut** | **Critical** |

---

## Étape 0 — Prévenir tout de suite

> [!WARNING]
> Sur un ransomware **actif**, le L1 **alerte immédiatement** le L2 / l'IR **avant** de finir l'analyse : l'isolement de la machine est prioritaire. L'investigation continue en parallèle.

---

## Étape 1 — Confirmer le chiffrement

| Indicateur | Requête / observation |
|:--|:--|
| Fichiers avec une **nouvelle extension** | Requête ci-dessous : une extension inconnue en tête du classement |
| **Note de rançon** | `EventCode=11 TargetFilename IN ("*README*", "*DECRYPT*", "*RESTORE*", "*HOW_TO*")` |
| **Fond d'écran** remplacé | Image créée (Sysmon 11), clé `Control Panel\Desktop\Wallpaper` (Sysmon 13) |
| **Copies fantômes** supprimées | `vssadmin delete shadows /all /quiet`, `wmic shadowcopy delete`, `wbadmin delete catalog` |
| Processus qui écrit **des milliers** de fichiers | `EventCode=11 \| stats count by Image \| sort - count` |

```spl
index=* host=<machine> EventCode=11
| rex field=TargetFilename "\.(?<ext>[A-Za-z0-9]+)$"
| stats count by ext
| sort - count
```

---

## Étape 2 — Identifier le processus et l'utilisateur

```spl
index=* host=<machine> EventCode=11 TargetFilename="*.<extension>"
| stats count, earliest(_time) as debut by Image, ProcessId, User
| convert ctime(debut)
```

Puis l'Event **1** du processus : chemin, hash, parent, compte (souvent **SYSTEM** via une tâche planifiée).

---

## Étape 3 — Remonter la chaîne d'attaque

Un ransomware est rarement le début de l'histoire. Remonter dans le temps :

| Étape précédente probable | Playbook |
|:--|:--|
| Défenses désactivées (`Set-MpPreference`) | [16](16-Playbook_Desactivation_defenses.md) |
| Exécution en SYSTEM via une tâche planifiée | [10](10-Playbook_Tache_planifiee_service.md) |
| Script ou exécutable téléchargé | [3](03-Playbook_PowerShell_suspect.md), [5](05-Playbook_Telechargement_executable.md) |
| Vol d'identifiants et mouvement latéral | [14](14-Playbook_Vol_identifiants.md), [15](15-Playbook_Mouvement_lateral.md) |
| Accès initial : phishing, RDP exposé | [1](01-Playbook_Phishing.md), [6](06-Playbook_Force_brute_Windows.md) |

---

## Étape 4 — Identifier la famille

| Indicateur | Outil |
|:--|:--|
| Hash du script / binaire | VirusTotal → **Details → Names** (le vrai nom, ex. `BlackSun.ps1`) |
| Extension, nom de la note | ID Ransomware, recherches TI |
| Contenu de la note | Groupe, contact, menace de **double extorsion** (exfiltration préalable) |

---

## Étape 5 — Mesurer l'étendue

| Question | Recherche |
|:--|:--|
| D'autres machines chiffrent-elles ? | `index=* EventCode=11 TargetFilename="*.<extension>" \| stats count by host` |
| Des **partages réseau** sont-ils touchés ? | Logs du serveur de fichiers, chemins `\\serveur\…` |
| Des données sont-elles **sorties** avant ? | Playbook [18](18-Playbook_Exfiltration.md) : double extorsion |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Extension inconnue sur de nombreux fichiers + note de rançon | Logiciel de **chiffrement** ou de **sauvegarde** légitime (VeraCrypt, BitLocker, archivage) |
| Copies fantômes supprimées | Compression ou migration de fichiers planifiée par l'IT |
| Hash connu comme ransomware | |

---

## Les IOC à relever

Extension ajoutée, nom et chemin de la note, image du fond d'écran, processus de chiffrement (chemin + **hash**), famille, compte, machines touchées, heure de début du chiffrement.

---

## Escalader

**Escalade immédiate, priorité critique.** Recommandations à transmettre : **isoler** les machines touchées, **ne pas les éteindre** sans l'avis de l'IR (preuves en mémoire), protéger les **sauvegardes**, restaurer depuis une sauvegarde saine plutôt que payer.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [PS Eclipse](../03-Exercices/09-PS_Eclipse/01-PS_Eclipse.md) | **BlackSun** : fichiers `.BlackSun`, `BlackSun_README.txt`, fond d'écran `blacksun.jpg`, script renommé `script.ps1` |
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/02-Conclusion.md) | Ransomware `ransomboogey.exe` téléchargé sur le **contrôleur de domaine** après un DCSync |

---

> [!TIP]
> **À retenir**
> - Indicateurs : **extension** nouvelle en masse, **note de rançon**, **fond d'écran**, **copies fantômes** supprimées.
> - On **prévient d'abord**, on analyse ensuite : l'isolement est prioritaire.
> - Le ransomware est la **fin** d'une chaîne : remonter jusqu'à l'accès initial.
