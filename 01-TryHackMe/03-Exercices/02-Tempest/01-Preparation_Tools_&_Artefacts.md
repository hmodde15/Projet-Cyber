# Tempest — 1. Préparation : artefacts et outils

Avant toute investigation, deux étapes s'imposent : **vérifier l'intégrité des artefacts** fournis (par leur hash) et **préparer les outils** qui permettront de les analyser. Cette partie présente les trois artefacts de l'incident Tempest et les outils utilisés tout au long de l'enquête.

| Artefact | Contenu | Outils d'analyse |
|:--|:--|:--|
| `capture.pcapng` | Capture réseau | **Wireshark**, **Brim** |
| `sysmon.evtx` | Logs **Sysmon** | **EvtxECmd**, **Timeline Explorer**, **SysmonView** |
| `windows.evtx` | Journaux d'événements **Windows** | **EvtxECmd**, **Timeline Explorer**, **Event Viewer** |

> [!NOTE]
> Tous les outils sont accessibles depuis la barre des tâches de la machine d'analyse. Wireshark, Brim et Event Viewer ayant été vus dans les modules précédents, seuls les nouveaux outils sont présentés ici.

---

## 1. Vérifier l'intégrité des artefacts

Comparer le **hash** de chaque artefact est une pratique standard en investigation : elle garantit que les preuves **n'ont pas été modifiées**.

```powershell
PS C:\Users\user> cd '.\Desktop\Incident Files\'
PS C:\Users\user\Desktop\Incident Files> ls

Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----        6/21/2022   1:46 AM       17479060 capture.pcapng
-a----        6/21/2022   1:30 AM        3215360 sysmon.evtx
-a----        6/21/2022   1:29 AM        1118208 windows.evtx

PS C:\Users\user\Desktop\Incident Files> Get-FileHash -Algorithm SHA256 .\capture.pcapng

Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          CB3A1E6ACFB246F256FBFEFDB6F494941AA30A5A7C3F5258C3E63CFA27A23DC6       C:\Users\user\...
```

---

## 2. EvtxECmd et Timeline Explorer

Ces deux outils font partie des **EZTools** d'Eric Zimmerman, une suite d'outils forensiques pour les artefacts Windows.

| Outil | Type | Rôle |
|:--|:--|:--|
| **EvtxECmd** | Ligne de commande | **Convertit** les journaux EVTX en CSV, JSON ou XML |
| **Timeline Explorer** | Graphique | **Filtre et parcourt** le CSV obtenu |

### Étape 1 — Convertir les EVTX en CSV

EvtxECmd n'a pas d'icône : ouvrir PowerShell, puis `cd C:\Tools\EvtxECmd`.

```powershell
# Logs Sysmon
.\EvtxECmd.exe -f 'C:\Users\user\Desktop\Incident Files\sysmon.evtx' --csv 'C:\Users\user\Desktop\Incident Files' --csvf sysmon.csv

# Journaux Windows
.\EvtxECmd.exe -f 'C:\Users\user\Desktop\Incident Files\windows.evtx' --csv 'C:\Users\user\Desktop\Incident Files' --csvf windows.csv
```

| Option | Rôle |
|:--|:--|
| `-f` | Fichier EVTX à convertir |
| `--csv` | Dossier de sortie |
| `--csvf` | Nom du fichier CSV |

> [!WARNING]
> Garder les **guillemets simples** autour des chemins : le dossier `Incident Files` contient un espace.

La sortie donne un résumé utile des événements Sysmon présents :

| Event ID Sysmon | Signification | Nombre |
|:-:|:--|:-:|
| 1 | Création de processus | 238 |
| 3 | Connexion réseau | 92 |
| 11 | Création de fichier | 1 024 |
| 12 / 13 | Registre (création / modification) | 186 / 869 |
| 22 | Requête DNS | 136 |

### Étape 2 — Charger le CSV dans Timeline Explorer

`File > Open`, puis `sysmon.csv` dans `C:\Users\user\Desktop\Incident Files`.

| Fonction | Usage |
|:--|:--|
| Champ en haut de chaque colonne | **Filtrer** la colonne sur une valeur |
| Recherche en haut à droite | Chercher une chaîne dans **toutes** les colonnes |

---

## 3. SysmonView

**SysmonView** est un outil graphique qui **visualise** les logs Sysmon : il regroupe tous les événements liés à un processus donné.

| Étape | Action |
|:-:|:--|
| 1 | Dans l'**Event Viewer**, exporter le journal Sysmon au format **XML** |
| 2 | Dans SysmonView : `File > Import Sysmon Event Logs`, puis choisir le fichier XML |
| 3 | Dans la barre latérale, **rechercher** le processus voulu |
| 4 | Choisir le **chemin de l'image** et le **GUID de session** pour afficher la vue cartographiée |

*Exemple* : la vue résume tous les événements Sysmon liés à `explorer.exe`.

---

## 4. Questions

| Question | Méthode |
|:--|:--|
| Hash SHA256 de `capture.pcapng` | `Get-FileHash -Algorithm SHA256 .\capture.pcapng` |
| Hash SHA256 de `sysmon.evtx` | `Get-FileHash -Algorithm SHA256 .\sysmon.evtx` |
| Hash SHA256 de `windows.evtx` | `Get-FileHash -Algorithm SHA256 .\windows.evtx` |

![Hashes SHA256 des trois artefacts](00-Images/sha.png)

---

> [!TIP]
> **À retenir**
> - Toujours **hasher les artefacts** avant de les analyser, pour prouver leur intégrité.
> - **EvtxECmd** convertit les EVTX en CSV ; **Timeline Explorer** les filtre.
> - **SysmonView** regroupe visuellement les événements d'un même processus.
