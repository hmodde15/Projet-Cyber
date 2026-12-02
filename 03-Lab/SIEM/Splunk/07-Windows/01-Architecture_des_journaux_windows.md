# Architecture des journaux Windows

Windows enregistre en permanence ce qui se passe sur le système : connexions, création de processus, services, erreurs. Ces **événements** sont la principale source de télémétrie d'un poste ou d'un serveur Windows, et la base de nombreuses détections SOC. Ce module explique comment ils sont structurés, consultés, activés et collectés.

---

## 1. Création d'un événement

```text
Action (connexion, processus…) ─► Composant Windows (provider) ─► Journal (.evtx) ─► Universal Forwarder ─► Splunk
```

---

## 2. Les composants d'un événement

| Élément | Description | Exemple |
|:--|:--|:--|
| **Event ID** | Identifiant du type d'événement | `4624` (connexion réussie) |
| **Provider** (source) | Composant qui a écrit l'événement | `Microsoft-Windows-Security-Auditing` |
| **Level** | Gravité | Information, Warning, Error, Critical |
| **TimeCreated** | Date et heure | `2026-07-31T14:35:20Z` |
| **Computer** | Machine | `WIN11-LAB` (devient `host` dans Splunk) |
| **User** / données | Compte et détails propres à l'événement | `TargetUserName`, `LogonType`, `IpAddress` |

| Level | Signification |
|:--|:--|
| Information | Fonctionnement normal |
| Warning | Situation inhabituelle |
| Error | Une erreur s'est produite |
| Critical | Erreur grave |

> [!NOTE]
> Le journal **Security** n'utilise pas ces niveaux mais **Audit Success** / **Audit Failure**.

---

## 3. Les journaux

| Journal | Contenu |
|:--|:--|
| **Security** | Audit : authentification, comptes, processus |
| **System** | Services, drivers, démarrage |
| **Application** | Applications |
| **Setup** | Installations et mises à jour |
| **Forwarded Events** | Événements reçus d'autres machines (WEF) |
| **Applications and Services Logs** | Journaux spécialisés : Sysmon, PowerShell, Defender, TaskScheduler |

Ils sont stockés dans **`C:\Windows\System32\winevt\Logs\`** au format binaire **`.evtx`** (`Security.evtx`, `System.evtx`…). Splunk les lit via l'API Windows :

```ini
[WinEventLog://Security]
disabled = 0
index    = windows
```

---

> [!TIP]
> **À retenir**
> - Un événement = **Event ID** + **provider** + **niveau** + **date** + **machine** + **données**.
> - Journaux clés : **Security**, **System**, **Application**, et les journaux spécialisés (Sysmon, PowerShell).
> - Stockage **`.evtx`** dans `winevt\Logs`, collecte par **`[WinEventLog://…]`**.
