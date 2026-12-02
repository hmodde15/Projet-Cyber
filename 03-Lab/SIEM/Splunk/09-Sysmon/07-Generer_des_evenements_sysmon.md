# Générer des événements Sysmon

TP : provoquer volontairement chaque type d'événement Sysmon sur le poste Windows 11, puis le retrouver dans Splunk. Cela valide la configuration Sysmon et la collecte, et apprend à reconnaître chaque événement.

> [!IMPORTANT]
> Un événement n'est généré que si son type est **activé** par la configuration Sysmon. L'Event 3 (réseau), par exemple, est souvent limité pour réduire le volume.

Recherche de base :

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| sort - _time
```

---

## 1. Les exercices

| Event ID | Action à réaliser | Recherche |
|:-:|:--|:--|
| **1** | `notepad.exe`, `calc.exe`, `whoami.exe` | `"<EventID>1</EventID>" "whoami.exe"` |
| **3** | `powershell -Command "Invoke-WebRequest https://example.com"` | `"<EventID>3</EventID>"` |
| **11** | `echo test > C:\Users\hugo1\Downloads\sysmon_event_11.txt` | `"sysmon_event_11.txt"` |
| **12** | `reg add HKCU\Software\SysmonLab\TestKey` puis `reg delete HKCU\Software\SysmonLab\TestKey /f` | `"<EventID>12</EventID>" "SysmonLab"` |
| **13** | `reg add HKCU\Software\SysmonLab /v TestValue /t REG_SZ /d "HelloSysmon" /f` | `"HelloSysmon"` |
| **14** | `Rename-ItemProperty -Path HKCU:\Software\SysmonLab -Name TestValue -NewName NewName` | `"<EventID>14</EventID>"` |
| **22** | `nslookup example.com` ou `Resolve-DnsName example.com` | `"<EventID>22</EventID>" "example.com"` |

> [!NOTE]
> `ping` ne génère pas d'Event 3 : il utilise **ICMP**, et Sysmon ne journalise que les connexions **TCP et UDP**. `reg.exe` n'a pas de commande de renommage : on utilise **`Rename-ItemProperty`** en PowerShell. Les événements de registre dépendent aussi des clés surveillées par la configuration.

Nettoyage :

```cmd
reg delete HKCU\Software\SysmonLab /f
```

---

## 2. Extraire les champs utiles

```spl
index=windows "<EventID>1</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>"
| rex "<Data Name='ParentImage'>(?<ParentImage>[^<]+)</Data>"
| table _time host ParentImage Image CommandLine
```

```spl
index=windows "<EventID>3</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='DestinationIp'>(?<DestinationIp>[^<]+)</Data>"
| rex "<Data Name='DestinationPort'>(?<DestinationPort>[^<]+)</Data>"
| table _time host Image DestinationIp DestinationPort
```

```spl
index=windows "<EventID>22</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='QueryName'>(?<QueryName>[^<]+)</Data>"
| table _time host Image QueryName
```

---

## 3. Bilan

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex "<EventID>(?<SysmonEventCode>\d+)</EventID>"
| stats count by SysmonEventCode
| sort SysmonEventCode
```

| Domaine | Event ID | Questions |
|:--|:-:|:--|
| Processus | 1 | Quel programme ? Quelle commande ? Quel parent ? Quel utilisateur ? |
| Réseau | 3 | Quel processus ? Quelle IP ? Quel port ? |
| Fichiers | 11 | Quel fichier ? Créé par quel processus ? |
| Registre | 12 / 13 / 14 | Quelle clé ? Quelle valeur ? Quelle opération ? |
| DNS | 22 | Quel processus ? Quel domaine ? |

---

> [!TIP]
> **À retenir**
> - Chaque Event ID se déclenche par une action simple : processus, `Invoke-WebRequest`, fichier, `reg add`, `nslookup`.
> - **`ping` ne produit pas d'Event 3** (ICMP).
> - Si un événement manque, vérifier d'abord la **configuration Sysmon**.
