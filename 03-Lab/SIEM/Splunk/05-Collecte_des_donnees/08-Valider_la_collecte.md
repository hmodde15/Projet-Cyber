# Valider la collecte

Configurer une source ne suffit pas : il faut **vérifier** que les données arrivent, au bon endroit et dans le bon format. Une collecte silencieusement cassée est un **angle mort** pour le SOC. Cette fiche regroupe les contrôles à faire après chaque nouvelle source.

---

## 1. Côté serveur

| Contrôle | Commande |
|:--|:--|
| Splunk tourne-t-il ? | `/opt/splunk/bin/splunk status`, `ps -ef \| grep splunkd` |
| Fichiers surveillés | `/opt/splunk/bin/splunk list monitor` |
| Configuration réelle des entrées | `/opt/splunk/bin/splunk btool inputs list --debug` |
| Ports UDP en écoute | `ss -lun` |
| Ports TCP en écoute | `ss -ltn` |
| Droits de lecture | `sudo -u hugo cat /var/log/auth.log` |
| Erreurs de Splunk | `tail -f /opt/splunk/var/log/splunk/splunkd.log` |

---

## 2. Côté recherche

```spl
| eventcount summarize=false index=*
```

```spl
index=* earliest=-15m
| stats count by index, sourcetype, host
```

```spl
| tstats latest(_time) as dernier where index=* by index, sourcetype
| eval retard_min = round((now() - dernier) / 60)
| sort - retard_min
```

| Recherche | Vérifie |
|:--|:--|
| `eventcount` | Volume par index |
| `stats count by index, sourcetype, host` | Que chaque source arrive **dans le bon index** avec le **bon sourcetype** |
| `tstats latest(_time)` | Depuis quand une source n'a plus rien envoyé |

Erreurs internes liées à la collecte :

```spl
index=_internal sourcetype=splunkd log_level=ERROR
| stats count by component
```

---

## 3. Erreurs fréquentes

| Symptôme | Cause probable |
|:--|:--|
| Aucun événement | Chemin erroné, Splunk non redémarré, droits de lecture, `outputs.conf` actif |
| Événements dans `main` | `index =` absent ou index inexistant |
| Sourcetype incorrect | `sourcetype =` absent : Splunk en devine un |
| Dates fausses | Parsing de l'horodatage (`props.conf`) ou fuseau horaire |
| Événements coupés ou fusionnés | `LINE_BREAKER`, `SHOULD_LINEMERGE` |

---

> [!TIP]
> **À retenir**
> - Côté serveur : **`splunk list monitor`**, **`btool`**, **`ss`**, **`splunkd.log`**.
> - Côté recherche : `stats count by index, sourcetype, host` et **`tstats latest(_time)`** pour repérer une source muette.
> - Une source qui ne remonte plus = un **angle mort** : la surveiller.
