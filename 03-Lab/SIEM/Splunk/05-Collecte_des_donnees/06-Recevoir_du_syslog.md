# Recevoir des messages Syslog

Les équipements réseau (pare-feu, routeurs, switchs) et de nombreuses appliances ne peuvent pas accueillir de forwarder : ils **envoient** leurs journaux sur le réseau au format **Syslog**. Splunk peut les recevoir directement en écoutant un port.

```text
Pare-feu / routeur ─► UDP ou TCP 514 ─► Splunk
```

---

## 1. Le format Syslog

```text
Jul 27 21:18:32 firewall sshd[1234]: Failed password for root from 192.168.1.50
```

| Élément | Valeur |
|:--|:--|
| Date et heure | `Jul 27 21:18:32` |
| Hôte | `firewall` |
| Programme et PID | `sshd[1234]` |
| Message | `Failed password for root from 192.168.1.50` |

| Port | Protocole | Caractéristique |
|:--|:--|:--|
| **514** | UDP | Le plus courant, mais **sans garantie** de réception |
| 514 | TCP | Fiable : accusé de réception |
| **6514** | TCP + TLS | **Chiffré** |

---

## 2. Configurer la réception

Créer d'abord l'index `syslog` (module 03), puis :

```ini
[udp://514]
connection_host = ip         ← host = IP de l'émetteur
index           = syslog
sourcetype      = syslog
```

```bash
/opt/splunk/bin/splunk restart
ss -lun | grep 514           # Splunk écoute-t-il ?
```

> [!WARNING]
> Les ports **inférieurs à 1024** ne peuvent être ouverts que par **root**. Si Splunk tourne avec `hugo`, il ne peut pas écouter sur 514 : utiliser un port haut (`[udp://5514]`) ou placer un **rsyslog** devant Splunk, qui écrit dans des fichiers surveillés.

> [!NOTE]
> En production, on ne reçoit pas le Syslog directement dans Splunk : un serveur **rsyslog** ou **syslog-ng** réceptionne et écrit dans des fichiers, lus par un forwarder. Les messages ne sont ainsi pas perdus pendant un redémarrage de Splunk.

---

## 3. Tester

```bash
logger "Premier message Syslog"                   # message local
echo "<14>Test depuis nc" | nc -u -w1 <IP_Splunk> 514
```

```spl
index=syslog
```

| Dépannage | Commande |
|:--|:--|
| Le port est-il ouvert ? | `ss -lun` |
| Les paquets arrivent-ils ? | `tcpdump -i any port 514` |
| Les données sont-elles dans un autre index ? | `index=* sourcetype=syslog` |

---

> [!TIP]
> **À retenir**
> - Syslog : **UDP 514** (rapide, sans garantie), **TCP 514** (fiable), **6514** (TLS).
> - Stanza `[udp://514]` + `connection_host = ip`.
> - Port < 1024 = **root** requis ; en production, passer par un **rsyslog** intermédiaire.
