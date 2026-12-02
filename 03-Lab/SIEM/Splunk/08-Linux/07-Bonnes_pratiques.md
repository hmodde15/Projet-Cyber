# Bonnes pratiques de collecte Linux

Collecter les journaux Linux de façon fiable demande de connaître le système de journalisation de chaque machine, de gérer les **droits**, la **rotation** des fichiers, et de vérifier la chaîne de bout en bout.

---

## 1. Avant de configurer

| Pratique | Commande ou exemple |
|:--|:--|
| Identifier le système de journalisation | `systemctl status rsyslog`, `ls /var/log/auth.log`, `journalctl -n 20` |
| Vérifier que l'événement existe **avant** Splunk | `tail -20 /var/log/auth.log`, `journalctl -u ssh -n 20` |
| Vérifier les **droits** de lecture | `ls -l /var/log/auth.log` (`root:adm`), `ls -ld /var/log/journal` |
| Ne collecter que les journaux **utiles** | `auth.log` avant `debug.log` |

---

## 2. Organisation dans Splunk

| Pratique | Exemple |
|:--|:--|
| Index **dédié** | `linux` |
| Sourcetype **explicite** et standard | `linux_secure` pour `auth.log`, `syslog` pour `syslog` |
| Configuration dans une **application** | `etc/apps/SOC/local/inputs.conf` |

---

## 3. La rotation des journaux

**logrotate** renomme et compresse les journaux régulièrement :

```text
auth.log  →  auth.log.1  →  auth.log.2.gz  →  …
```

Splunk suit le fichier **par son contenu** (somme de contrôle des premiers octets), pas par son nom : il ne réindexe pas `auth.log.1`. On évite toutefois de surveiller les archives compressées :

```ini
[monitor:///var/log]
whitelist = (auth|syslog)\.log$
blacklist = \.(gz|bz2|zip)$
```

---

## 4. Ne jamais modifier un journal

Un journal est une **preuve** : on ne le modifie ni ne le vide. Un `auth.log` tronqué ou un `.bash_history` effacé est au contraire un **indice** d'activité malveillante.

---

## 5. Vérifier la chaîne

```text
Événement ─► journalctl / fichier ─► inputs.conf ─► forwarder ─► Indexer ─► SPL
```

| Étape | Vérification |
|:--|:--|
| Fichier | `tail -f /var/log/auth.log` |
| Forwarder | `splunk list monitor`, `splunk list forward-server` |
| Splunk | `index=linux \| stats count by host, sourcetype` |
| Erreurs | `splunkd.log` du forwarder et de l'Indexer |

**Tester après chaque modification** et **documenter** les changements.

---

> [!TIP]
> **À retenir**
> - Identifier **journald / rsyslog**, vérifier les **droits** (`adm`), puis configurer.
> - Splunk gère la **rotation** ; exclure les archives `.gz` avec `blacklist`.
> - Vérifier chaque maillon : fichier, forwarder, index, recherche.
