# Dépannage du Universal Forwarder

« Les données n'arrivent pas » est le problème le plus courant avec un forwarder. Plutôt que de tout vérifier au hasard, on suit la chaîne **dans l'ordre**, de la source à l'Indexer : la première étape qui échoue est la cause.

---

## 1. La méthode en cinq questions

| # | Question | Commande | Résultat attendu |
|:-:|:--|:--|:--|
| 1 | Le **service** tourne-t-il ? | Windows : `Get-Service SplunkForwarder` · Linux : `systemctl status SplunkForwarder` ou `splunk status` | `Running` / `splunkd is running` |
| 2 | La **collecte** est-elle configurée ? | `splunk btool inputs list --debug` | Les stanzas attendues, `disabled = 0` |
| 3 | La **destination** est-elle active ? | `splunk list forward-server` | `Active forwards: IP:9997` |
| 4 | Le **réseau** passe-t-il ? | `Test-NetConnection <IP> -Port 9997` · `nc -zv <IP> 9997` | Connexion réussie |
| 5 | L'**Indexer** écoute-t-il ? | `ss -ltn \| grep 9997` | `LISTEN` |

```text
Service ? ─► Collecte ? ─► Destination ? ─► Réseau ? ─► Indexer ? ─► Données visibles ?
```

---

## 2. Les journaux

| Machine | Emplacement |
|:--|:--|
| Forwarder Windows | `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log` |
| Forwarder Linux | `/opt/splunkforwarder/var/log/splunk/splunkd.log` |
| Indexer | `/opt/splunk/var/log/splunk/splunkd.log` |

```bash
grep -E "ERROR|WARN" splunkd.log | tail -20
```

```powershell
Select-String -Path splunkd.log -Pattern "ERROR|WARN" | Select-Object -Last 20
```

Les journaux du forwarder arrivent aussi dans Splunk, ce qui évite de se connecter à la machine :

```spl
index=_internal host=<poste> log_level IN (ERROR, WARN)
| stats count by component
```

---

## 3. Côté Splunk

```spl
index=* host=<poste> | stats count by index, sourcetype
| eventcount summarize=false index=*
```

---

## 4. Les causes fréquentes

| Problème | Symptôme | Correction |
|:--|:--|:--|
| Mauvaise IP dans `outputs.conf` | Destination inactive | Corriger `server =` |
| Port bloqué | `Test-NetConnection` échoue | Ouvrir **9997** sur le pare-feu de l'Indexer |
| Réception non activée | Connexion refusée | `splunk enable listen 9997` |
| Journal mal orthographié | Rien pour ce journal | `[WinEventLog://Security]`, pas `Securitty` |
| Index inexistant | Données absentes | Créer l'index sur l'**Indexer** |
| Droits insuffisants (Linux) | Fichier ignoré | Ajouter le compte du forwarder au groupe `adm` |

---

## 5. Diagnostic complet

```bash
splunk diag
```

Génère une archive avec la configuration et les journaux, utile pour une analyse approfondie ou le support Splunk.

---

> [!TIP]
> **À retenir**
> - Suivre la chaîne **dans l'ordre** : service → collecte → destination → réseau → Indexer.
> - **`btool`**, **`list forward-server`**, **`Test-NetConnection` / `nc`**, **`ss`** couvrent 90 % des cas.
> - Les erreurs du forwarder sont consultables dans **`index=_internal host=<poste>`**.
