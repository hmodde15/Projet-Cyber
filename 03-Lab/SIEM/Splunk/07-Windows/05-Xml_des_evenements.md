# La structure XML d'un événement

Derrière le message lisible de l'Observateur d'événements, chaque événement Windows est un document **XML**. C'est ce format que reçoit Splunk avec `renderXml = true`, et ce sont ses balises qui deviennent des **champs** de recherche. Lire le XML permet de savoir exactement quel champ interroger.

---

## 1. Afficher le XML

**Observateur d'événements** → un événement → onglet **Details** → **XML View**.

```xml
<Event>
  <System>
    <Provider Name="Microsoft-Windows-Security-Auditing"/>
    <EventID>4624</EventID>
    <Level>0</Level>
    <TimeCreated SystemTime="2026-07-31T14:35:20Z"/>
    <Computer>WIN11-LAB</Computer>
  </System>
  <EventData>
    <Data Name="TargetUserName">Hugo</Data>
    <Data Name="LogonType">2</Data>
    <Data Name="IpAddress">192.168.81.20</Data>
  </EventData>
</Event>
```

---

## 2. Les deux blocs

| Bloc | Contenu | Commun à tous les événements |
|:--|:--|:-:|
| **`<System>`** | Métadonnées : provider, Event ID, niveau, date, machine | Oui |
| **`<EventData>`** | Données **propres** à l'événement, sous forme `<Data Name="…">` | Non |

| Balise | Sens |
|:--|:--|
| `Provider Name` | Composant qui a écrit l'événement |
| `EventID` | Type d'événement |
| `Level` | Gravité (`0` dans le journal Security) |
| `TimeCreated SystemTime` | Horodatage en **UTC** |
| `Computer` | Machine |
| `Data Name="TargetUserName"` | Compte concerné |
| `Data Name="LogonType"` | Type de connexion |
| `Data Name="IpAddress"` | Adresse source |

---

## 3. Correspondance avec Splunk

| XML | Champ Splunk |
|:--|:--|
| `<EventID>` | `EventCode` (et `EventID` en XML) |
| `<Computer>` | `host` / `Computer` |
| `<Provider Name>` | `SourceName` |
| `<Data Name="TargetUserName">` | `TargetUserName` |
| `<Data Name="IpAddress">` | `IpAddress` |

Chaque `<Data Name="X">` devient un champ `X` :

```spl
index=windows EventCode=4624
| table _time host TargetUserName LogonType IpAddress
```

> [!NOTE]
> Avec `renderXml = true`, le sourcetype devient **`XmlWinEventLog`** et l'extraction des champs dépend de l'add-on **Splunk Add-on for Microsoft Windows** (`Splunk_TA_windows`), à installer sur le Search Head.

---

> [!TIP]
> **À retenir**
> - `<System>` = métadonnées communes, `<EventData>` = données propres à l'événement.
> - Chaque **`<Data Name="X">`** devient un champ **`X`** dans Splunk.
> - Lire le XML dans l'Observateur pour savoir **quel champ** rechercher.
