# Bonnes pratiques de journalisation Windows

Une bonne journalisation Windows repose sur trois choses : **produire** les bons événements, les **conserver** assez longtemps sur la machine, et vérifier qu'ils **arrivent** dans le SIEM. Cette fiche résume les règles à appliquer.

---

## 1. Produire les bons événements

| Pratique | Pourquoi |
|:--|:--|
| Activer l'**audit avancé** utile (connexion, comptes, processus, stratégie) | Pas d'audit = pas d'événement |
| Activer la **ligne de commande** dans le 4688 | Indispensable pour analyser les processus |
| Activer le **Script Block Logging** PowerShell (4104) | Voir le contenu des scripts, même encodés |
| Déployer **Sysmon** | Télémétrie détaillée (réseau, DNS, injection) |
| Ne pas tout activer (**Object Access** sans ciblage) | Le bruit noie les signaux utiles et coûte en licence |
| Déployer l'audit par **GPO** | Configuration homogène sur tout le parc |

---

## 2. Conserver les événements sur la machine

| Pratique | Pourquoi |
|:--|:--|
| **Augmenter la taille** du journal Security (par défaut 20 Mo) | Sinon les événements sont écrasés en quelques heures sur un serveur chargé, avant même d'être collectés en cas de coupure |
| Garder la rétention en mode **écrasement** + collecte SIEM | Le SIEM devient la copie de référence |

```powershell
wevtutil sl Security /ms:1073741824      # 1 Go
wevtutil gl Security                     # vérification
```

---

## 3. Vérifier que tout arrive

| Pratique | Commande |
|:--|:--|
| Vérifier l'audit régulièrement | `auditpol /get /category:*` |
| Vérifier le forwarder | `Get-Service SplunkForwarder`, `.\splunk.exe status` |
| Vérifier sur la machine **avant** Splunk | Observateur d'événements |
| **Tester après chaque modification** | Générer l'événement, le retrouver dans Splunk |
| Surveiller les sources muettes | `\| tstats latest(_time) where index=windows by host` |

---

## 4. Organiser dans Splunk

| Pratique | Exemple |
|:--|:--|
| Index dédiés | `windows`, `sysmon`, `linux`, `firewall` |
| Sourcetypes cohérents | `XmlWinEventLog` partout (`renderXml = true`) |
| Filtrer les Event IDs inutiles | `blacklist` dans `inputs.conf` (ex. 5156, très bavard) |
| **Documenter** chaque modification d'audit ou de collecte | Traçabilité, reproductibilité |

---

> [!TIP]
> **À retenir**
> - **Produire** (audit, ligne de commande, 4104, Sysmon), **conserver** (taille du journal), **vérifier** (Observateur puis Splunk).
> - Augmenter le journal Security : **`wevtutil sl Security /ms:1073741824`**.
> - Tester et **documenter** chaque modification.
