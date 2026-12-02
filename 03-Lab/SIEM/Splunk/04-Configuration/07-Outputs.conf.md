# outputs.conf

**`outputs.conf`** définit **où envoyer** les données collectées. On le configure sur les **forwarders** : il indique l'adresse et le port de l'Indexer (ou d'un groupe d'Indexers).

```text
Forwarder : inputs.conf (quoi) ─► outputs.conf (où) ─► TCP 9997 ─► Indexer : inputs.conf [splunktcp://9997]
```

---

## 1. Configuration minimale

```ini
[tcpout]
defaultGroup = indexers                  ← groupe utilisé par défaut

[tcpout:indexers]
server = 192.168.1.100:9997              ← Indexer de destination
```

| Stanza / paramètre | Rôle |
|:--|:--|
| `[tcpout]` | Paramètres généraux d'envoi |
| `defaultGroup` | Groupe de destination par défaut |
| `[tcpout:<groupe>]` | Définition d'un groupe d'Indexers |
| `server` | Adresse(s) `IP:port` des Indexers |
| `useACK = true` | L'Indexer **accuse réception** : aucune perte si la connexion tombe |

---

## 2. Plusieurs Indexers

```ini
[tcpout]
defaultGroup = production

[tcpout:production]
server = 192.168.1.100:9997, 192.168.1.101:9997, 192.168.1.102:9997
```

Le forwarder **répartit** automatiquement les données entre les Indexers (*load balancing*) et bascule si l'un d'eux tombe.

---

## 3. Vérifier la connexion

| Vérification | Commande |
|:--|:--|
| Le port est-il joignable ? | `nc -zv 192.168.1.100 9997` |
| Destination configurée côté forwarder | `splunk list forward-server` |
| Configuration effective | `splunk btool outputs list --debug` |
| L'Indexer écoute-t-il ? | `ss -tlnp \| grep 9997` (sur l'Indexer) |

> [!NOTE]
> Côté Indexer, la réception doit être activée : `[splunktcp://9997]` dans `inputs.conf`, ou **Settings → Forwarding and receiving → Configure receiving**, ou `splunk enable listen 9997`.

---

> [!TIP]
> **À retenir**
> - `outputs.conf` = **où** envoyer : `[tcpout]` + `defaultGroup` + `[tcpout:groupe]` + `server`.
> - Port standard : **9997** ; la réception doit être activée sur l'Indexer.
> - Plusieurs `server` = **répartition de charge** et basculement automatique.
