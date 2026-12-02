# outputs.conf sur le forwarder

Sur le forwarder, **`outputs.conf`** dit **où envoyer** les données collectées. L'installeur Windows l'a déjà créé à partir du *Receiving Indexer* saisi ; cette fiche détaille son contenu et ses options de fiabilité.

| Système | Emplacement |
|:--|:--|
| Windows | `C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf` |
| Linux | `/opt/splunkforwarder/etc/system/local/outputs.conf` |

---

## 1. Structure

```ini
[tcpout]
defaultGroup = indexers

[tcpout:indexers]
server = 192.168.81.148:9997
```

| Élément | Rôle |
|:--|:--|
| `[tcpout]` | Paramètres généraux ; `defaultGroup` = groupe utilisé par défaut |
| `[tcpout:<groupe>]` | Un groupe d'Indexers |
| `server` | Liste `IP:port` des Indexers du groupe |

---

## 2. Fiabilité

| Fonction | Configuration | Effet |
|:--|:--|:--|
| **Répartition de charge** | `server = idx1:9997, idx2:9997` | Le forwarder alterne entre les Indexers |
| **Basculement** | Plusieurs `server` | Si un Indexer tombe, les données vont aux autres |
| **Accusé de réception** | `useACK = true` | L'Indexer confirme chaque bloc : rien n'est perdu si la connexion coupe |
| **Chiffrement TLS** | `useSSL = true`, `clientCert`, `sslRootCAPath` (et la configuration TLS côté Indexer) | Protège les journaux en transit |
| **Compression** | `compressed = true` (des deux côtés) | Réduit la bande passante |

```ini
[tcpout:production]
server = 192.168.1.10:9997, 192.168.1.11:9997
useACK = true
```

---

## 3. Vérifier

| Commande | Vérifie |
|:--|:--|
| `.\splunk.exe btool outputs list --debug` | Configuration effective |
| `.\splunk.exe list forward-server` | Destinations **actives** / inactives |
| `Test-NetConnection 192.168.81.148 -Port 9997` | Joignabilité (Windows) |
| `nc -zv 192.168.81.148 9997` | Joignabilité (Linux) |

| Symptôme | Cause probable |
|:--|:--|
| `Configured but inactive forwards` | Réception non activée, pare-feu, mauvaise IP |
| Connexion refusée | Port fermé sur l'Indexer (`splunk enable listen 9997`) |

---

> [!TIP]
> **À retenir**
> - `[tcpout]` + `defaultGroup` + `[tcpout:groupe]` + `server = IP:9997`.
> - Plusieurs `server` = **répartition de charge** et **basculement** ; **`useACK = true`** = pas de perte.
> - Vérification : **`list forward-server`**.
