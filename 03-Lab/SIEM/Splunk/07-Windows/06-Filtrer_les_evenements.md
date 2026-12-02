# Filtrer les événements Windows

Un journal Security contient des milliers d'événements par heure. Il faut savoir **filtrer** rapidement sur la machine elle-même, dans l'Observateur d'événements ou en PowerShell, pour vérifier une hypothèse ou investiguer sans SIEM.

---

## 1. Dans l'Observateur d'événements

**Windows Logs → Security → Filter Current Log…**

| Critère | Exemple |
|:--|:--|
| **Logged** (période) | Dernière heure, 24 heures, plage personnalisée |
| **Event level** | Critical, Error, Warning |
| **Event IDs** | `4625` ou `4624,4625,4672` ; exclusion avec `-4634` |
| **User** | `Administrator` |
| **Keywords** | Audit Success, Audit Failure |

### Filtre XML

L'onglet **XML** du filtre permet des requêtes **XPath** plus précises, par exemple sur un champ de `EventData` :

```xml
<QueryList>
  <Query Id="0">
    <Select Path="Security">
      *[System[(EventID=4625)]] and *[EventData[Data[@Name='TargetUserName']='Administrator']]
    </Select>
  </Query>
</QueryList>
```

---

## 2. En PowerShell

```powershell
# Les 10 derniers événements Security
Get-WinEvent -LogName Security -MaxEvents 10

# Un Event ID (filtrage côté Windows : rapide)
Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4625 }

# Plusieurs Event IDs sur les dernières 24 h
Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4624,4625; StartTime=(Get-Date).AddDays(-1) }

# Un champ précis avec XPath
Get-WinEvent -LogName Security -FilterXPath "*[EventData[Data[@Name='TargetUserName']='Administrator']]"

# Export CSV
Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4625 } |
  Select-Object TimeCreated, Id, Message | Export-Csv echecs.csv -NoTypeInformation
```

> [!TIP]
> Toujours filtrer avec **`-FilterHashtable`** ou **`-FilterXPath`** plutôt qu'avec `Where-Object` : le filtre est appliqué par Windows, au lieu de charger tout le journal en mémoire.

---

> [!TIP]
> **À retenir**
> - Observateur : **Filter Current Log** (Event IDs, période, utilisateur), onglet **XML** pour les filtres XPath.
> - PowerShell : **`Get-WinEvent -FilterHashtable @{LogName=…; Id=…}`**.
> - Filtrer **côté source**, jamais en chargeant tout le journal.
