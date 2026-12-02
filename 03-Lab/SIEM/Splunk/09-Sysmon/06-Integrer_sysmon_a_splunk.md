# Intégrer Sysmon à Splunk

Sysmon écrit dans son journal ; il reste à **collecter** ce journal avec le Universal Forwarder et à **exploiter** les événements dans Splunk. Cette fiche décrit l'intégration réalisée dans le lab, y compris le problème rencontré avec l'extraction automatique des champs et la solution par **`rex`**.

```text
Windows 11 : Sysmon ─► Microsoft-Windows-Sysmon/Operational ─► UF ─► TCP 9997 ─► Splunk (index=windows)
```

---

## 1. Collecter le journal

Sur le forwarder Windows, dans `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf` :

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled  = 0
index     = windows
renderXml = true
```

| Paramètre | Rôle |
|:--|:--|
| Stanza | **Nom complet** du canal Sysmon |
| `index = windows` | Index de destination (un index `sysmon` dédié est aussi courant) |
| `renderXml = true` | Envoie l'événement en **XML**, avec tous ses champs `<Data Name='…'>` |

```cmd
cd "C:\Program Files\SplunkUniversalForwarder\bin"
splunk btool inputs list --debug | findstr /i Sysmon
splunk restart
```

---

## 2. Vérifier la réception

```cmd
echo test > C:\Users\hugo1\Downloads\sysmon_test_12.txt
```

```spl
index=windows "sysmon_test_12.txt"
| table _raw
```

```xml
<EventID>11</EventID>
<Data Name='Image'>C:\WINDOWS\system32\cmd.exe</Data>
<Data Name='TargetFilename'>C:\Users\hugo1\Downloads\sysmon_test_12.txt</Data>
<Data Name='User'>windowshugo\hugo1</Data>
```

> [!TIP]
> Les événements Sysmon ont la source **`XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`**. Filtrer dessus est plus précis que rechercher le texte `"Microsoft-Windows-Sysmon"` :
> `index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"`

---

## 3. Installer le Splunk Add-on for Sysmon

Le **TA** (`Splunk_TA_microsoft_sysmon`) apporte l'extraction des champs et la normalisation CIM. Il s'installe sur le **Search Head** (ici, le serveur Splunk) :

```bash
/opt/splunk/bin/splunk install app /tmp/splunk-add-on-for-sysmon_501.spl
/opt/splunk/bin/splunk restart
cat /opt/splunk/etc/apps/Splunk_TA_microsoft_sysmon/VERSION          # 5.0.1
/opt/splunk/bin/splunk btool props list --debug | grep -i sysmon     # stanzas chargées
```

```spl
index=windows "sysmon_test_12.txt"
| table _time host EventCode Image TargetFilename User
```

> [!WARNING]
> **Constat du lab** : les événements arrivaient bien en XML, mais l'extraction automatique de `EventCode` et des autres champs ne fonctionnait pas avec le TA 5.0.1 tel quel. À vérifier : que la **source** et le **sourcetype** reçus correspondent aux stanzas du TA (`btool props list`). En attendant, les champs ont été extraits avec **`rex`**, méthode testée et validée.

---

## 4. Extraire les champs avec rex

Méthode : repérer la balise dans `_raw`, puis l'extraire avec un groupe nommé.

```spl
index=windows "sysmon_test_12.txt"
| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='TargetFilename'>(?<TargetFilename>[^<]+)</Data>"
| rex "<Data Name='User'>(?<User>[^<]+)</Data>"
| table _time host SysmonEventCode Image TargetFilename User
```

| Résultat | Valeur |
|:--|:--|
| `SysmonEventCode` | `11` |
| `Image` | `C:\WINDOWS\system32\cmd.exe` |
| `TargetFilename` | `C:\Users\hugo1\Downloads\sysmon_test_12.txt` |
| `User` | `windowshugo\hugo1` |

| Élément de la regex | Sens |
|:--|:--|
| `(?<Nom>…)` | Crée le champ `Nom` |
| `\d+` | Un ou plusieurs chiffres |
| `[^<]+` | Tout jusqu'au prochain `<` (la fin de la balise) |

Répartition des Event IDs reçus :

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"
| stats count by SysmonEventCode
```

### Rendre l'extraction permanente

Pour ne plus répéter les `rex`, on peut les déclarer une fois dans `props.conf`, sur le serveur Splunk :

```ini
# /opt/splunk/etc/apps/SOC/local/props.conf
[source::XmlWinEventLog:Microsoft-Windows-Sysmon/Operational]
EXTRACT-sysmon_eid   = <EventID>(?<SysmonEventCode>\d+)</EventID>
EXTRACT-sysmon_image = <Data Name='Image'>(?<Image>[^<]+)</Data>
EXTRACT-sysmon_cmd   = <Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>
EXTRACT-sysmon_file  = <Data Name='TargetFilename'>(?<TargetFilename>[^<]+)</Data>
EXTRACT-sysmon_user  = <Data Name='User'>(?<User>[^<]+)</Data>
```

---

## 5. Dépannage

| Symptôme | Vérification |
|:--|:--|
| Rien dans Splunk | L'événement existe-t-il dans l'Observateur ? `btool inputs list \| findstr Sysmon` |
| Erreur dans `splunkd.log` du forwarder | `findstr /i Sysmon "C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log"` |
| `Could not subscribe to Windows Event Log channel … errorCode=5` | **Accès refusé** : le compte du service forwarder ne peut pas lire le canal |

> [!NOTE]
> `errorCode=5` se corrige en exécutant le service sous **Local System** (`sc qc splunkforwarder` pour vérifier), ou mieux, en ajoutant son compte au groupe **Event Log Readers** : c'est le principe du **moindre privilège**.

---

> [!TIP]
> **À retenir**
> - Collecte : **`[WinEventLog://Microsoft-Windows-Sysmon/Operational]`** avec `renderXml = true`.
> - Le **TA Sysmon** s'installe sur le Search Head ; vérifier qu'il s'applique avec **`btool props`**.
> - À défaut, **`rex`** sur le XML (`<Data Name='X'>(?<X>[^<]+)`) ; à rendre permanent avec **`EXTRACT-`** dans `props.conf`.
