# server.conf

**`server.conf`** contient les **paramètres généraux** de l'instance Splunk : son nom, la licence, le clustering, le SSL interne, le KV Store. On le modifie rarement, mais certains réglages (le nom du serveur notamment) sont importants dès qu'il y a plusieurs instances.

---

## 1. Les principales stanzas

| Stanza | Rôle |
|:--|:--|
| `[general]` | Nom de l'instance (`serverName`), clé partagée (`pass4SymmKey`) |
| `[license]` | Mode de licence, adresse du License Manager |
| `[clustering]` | Rôle dans un Indexer Cluster (manager, peer) |
| `[sslConfig]` | Certificats pour les communications internes (port 8089) |
| `[kvstore]` | Base KV Store (port, stockage) |

---

## 2. Nommer l'instance

```bash
nano /opt/splunk/etc/system/local/server.conf
```

```ini
[general]
serverName = SPLUNK-LAB
```

Le `serverName` identifie l'instance dans l'interface, les journaux internes et les architectures distribuées. Avec plusieurs serveurs, des noms **explicites** (`SPLUNK-IDX01`, `SPLUNK-SH01`) évitent les confusions.

```bash
/opt/splunk/bin/splunk restart
/opt/splunk/bin/splunk btool server list general --debug
```

> [!NOTE]
> `server.conf` est un des rares fichiers que l'on modifie souvent dans **`system/local`** : il décrit l'instance elle-même, pas une application.

---

> [!TIP]
> **À retenir**
> - `server.conf` = paramètres de l'**instance** : nom, licence, cluster, SSL, KV Store.
> - **`serverName`** dans `[general]` doit être explicite dès qu'il y a plusieurs serveurs.
