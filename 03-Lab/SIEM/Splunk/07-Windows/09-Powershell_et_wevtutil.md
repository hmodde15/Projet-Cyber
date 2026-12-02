# PowerShell et wevtutil

La ligne de commande permet de consulter, filtrer et exporter les journaux **plus vite** qu'avec l'interface graphique, à distance et dans des scripts. Deux outils : **`Get-WinEvent`** (PowerShell) et **`wevtutil`** (utilitaire natif).

---

## 1. Get-WinEvent

| Commande | Effet |
|:--|:--|
| `Get-WinEvent -ListLog *` | Lister tous les journaux |
| `Get-WinEvent -ListLog * \| Where-Object RecordCount -gt 0` | Journaux non vides |
| `Get-WinEvent -LogName Security -MaxEvents 10` | 10 derniers événements |
| `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}` | Un Event ID |
| `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)}` | Sur la dernière heure |
| `Get-WinEvent -ComputerName SRV01 -LogName System -MaxEvents 5` | Sur une machine distante |

```powershell
# Tableau lisible
Get-WinEvent -LogName Security -MaxEvents 5 | Format-Table TimeCreated, Id, ProviderName -AutoSize

# Compter les échecs de connexion par compte
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
  ForEach-Object { ([xml]$_.ToXml()).Event.EventData.Data | Where-Object Name -eq 'TargetUserName' | Select-Object -ExpandProperty '#text' } |
  Group-Object | Sort-Object Count -Descending

# Export
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
  Select-Object TimeCreated, Id, Message | Export-Csv echecs.csv -NoTypeInformation
```

---

## 2. wevtutil

| Commande | Effet |
|:--|:--|
| `wevtutil el` | Lister les journaux |
| `wevtutil gl Security` | Configuration du journal (taille, rétention) |
| `wevtutil qe Security /c:10 /rd:true /f:text` | 10 événements les plus **récents**, en texte |
| `wevtutil qe Security /q:"*[System[(EventID=4625)]]" /c:5 /f:text` | Filtre XPath |
| `wevtutil epl Security C:\export\Security.evtx` | **Exporter** le journal |
| `wevtutil sl Security /ms:1073741824` | Fixer la taille maximale à 1 Go |
| `wevtutil cl Security` | **Effacer** le journal (génère un **1102**) |

---

## 3. Quel outil utiliser

| Outil | Usage |
|:--|:--|
| **Observateur d'événements** | Consultation ponctuelle, graphique |
| **Get-WinEvent** | Filtrage, analyse, automatisation, accès distant |
| **wevtutil** | Export, configuration des journaux, scripts `cmd` |

---

> [!TIP]
> **À retenir**
> - **`Get-WinEvent -FilterHashtable @{LogName=…; Id=…}`** pour filtrer efficacement.
> - **`wevtutil qe`** pour lire, **`epl`** pour exporter, **`sl /ms:`** pour agrandir un journal.
> - `wevtutil cl` efface un journal et laisse un **1102** : à surveiller.
