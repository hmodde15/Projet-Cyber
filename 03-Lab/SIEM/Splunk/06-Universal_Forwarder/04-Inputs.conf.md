# inputs.conf sur le forwarder

Sur le forwarder, **`inputs.conf`** dit **quoi collecter** : journaux Windows, fichiers, dossiers. Chaque stanza précise aussi l'**index** de destination, qui doit exister sur l'Indexer.

| Système | Emplacement (lab) | Recommandé en production |
|:--|:--|:--|
| Windows | `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf` | `…\etc\apps\<app>\local\inputs.conf` |
| Linux | `/opt/splunkforwarder/etc/system/local/inputs.conf` | `/opt/splunkforwarder/etc/apps/<app>/local/inputs.conf` |

---

## 1. Collecter les journaux Windows

```ini
[WinEventLog://Security]
disabled = 0
index    = windows

[WinEventLog://System]
disabled = 0
index    = windows

[WinEventLog://Application]
disabled = 0
index    = windows
```

![inputs.conf du forwarder Windows](00-Images/inputconf.png)

| Paramètre | Rôle |
|:--|:--|
| `[WinEventLog://<journal>]` | Le **nom exact** du journal (sensible à l'orthographe) |
| `disabled = 0` | Entrée active |
| `index` | Index de destination (`windows`, créé au module 03) |
| `renderXml = true` | Envoie l'événement en **XML** (plus complet, sourcetype `XmlWinEventLog`) |
| `start_from = oldest` | Lit aussi l'historique existant |
| `current_only = 1` | Ne lit que les nouveaux événements |
| `blacklist1 = EventCode="5156"` | Exclut des Event IDs bruyants |

---

## 2. Collecter des fichiers

```ini
[monitor://C:\Logs\application.log]
disabled   = 0
index      = applications
sourcetype = application_log

[monitor://C:\Logs]
disabled   = 0
recursive  = true
index      = applications
sourcetype = application_log
```

---

## 3. Appliquer et vérifier

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk.exe btool inputs list --debug
.\splunk.exe restart
```

```spl
index=windows
| stats count by host, sourcetype
```

![Événements Windows reçus dans l'index windows](00-Images/windows.png)

---

## 4. Erreurs fréquentes

| Symptôme | Cause |
|:--|:--|
| Forwarder connecté, aucun événement | Stanza absente ou `disabled = 1` |
| Rien dans l'index attendu | **L'index n'existe pas sur l'Indexer** : les événements sont rejetés |
| Un journal manque | Nom mal orthographié (`Securitty`) |
| Journal Sysmon ou PowerShell vide | Nom complet requis : `Microsoft-Windows-Sysmon/Operational` |

---

> [!TIP]
> **À retenir**
> - Windows : **`[WinEventLog://Security]`**, `index = windows` ; fichiers : **`[monitor://C:\chemin]`**.
> - L'**index doit exister sur l'Indexer**, sinon les données sont perdues.
> - Après modification : **`btool inputs list --debug`** puis **`restart`**.
