# Première connexion vers Splunk Enterprise

Le forwarder est installé et Splunk écoute sur le port 9997. Il reste à **vérifier, étape par étape, que la connexion est établie** et que les premières données arrivent. Cette vérification se fait des deux côtés.

---

## 1. Les vérifications

| # | Vérification | Où | Commande | Résultat attendu |
|:-:|:--|:--|:--|:--|
| 1 | Splunk écoute | Debian | `ss -ltn \| grep 9997` | `LISTEN … 0.0.0.0:9997` |
| 2 | Le port est joignable | Windows | `Test-NetConnection 192.168.81.148 -Port 9997` | `TcpTestSucceeded : True` |
| 3 | Destination configurée | Windows | `.\splunk.exe list forward-server` | `Active forwards: 192.168.81.148:9997` |
| 4 | Connexion établie | Debian | `ss -tn \| grep 9997` | `ESTAB 192.168.81.148:9997 192.168.81.151:…` |
| 5 | Données reçues | Splunk | `index=_internal host=<poste>` | Événements du forwarder |

![Test de connectivité vers le port 9997](00-Images/test.png)

![Destination active du forwarder](00-Images/config.png)

![Connexion établie côté Splunk](00-Images/com.png)

---

## 2. Les premières données

Même sans `inputs.conf`, le forwarder envoie ses **propres journaux internes** : c'est la preuve que la chaîne fonctionne.

```spl
index=_internal host=<NomDuPosteWindows>
| stats count by source
```

La destination a été écrite par l'installeur dans :

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf
```

Il reste à dire **quoi collecter** : c'est le rôle de `inputs.conf` (fiche suivante).

---

## 3. Dépannage

| Symptôme | Cause probable |
|:--|:--|
| `TcpTestSucceeded : False` | Pare-feu de Debian ou de Windows, mauvaise IP, réception non activée |
| `Configured but inactive forwards` | L'Indexer refuse ou n'écoute pas |
| Connexion établie mais rien dans `_internal` | Vérifier `splunkd.log` des deux côtés |

| Journal | Emplacement |
|:--|:--|
| Forwarder | `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log` |
| Indexer | `/opt/splunk/var/log/splunk/splunkd.log` |

---

> [!TIP]
> **À retenir**
> - Vérifier **dans l'ordre** : écoute (`ss`), réseau (`Test-NetConnection`), destination (`list forward-server`), connexion établie, données.
> - Les journaux **`_internal`** du forwarder prouvent que la chaîne fonctionne avant même de configurer `inputs.conf`.
