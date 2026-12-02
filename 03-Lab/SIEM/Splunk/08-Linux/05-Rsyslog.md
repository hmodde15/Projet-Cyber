# rsyslog

**rsyslog** écrit les messages système dans des **fichiers texte** de `/var/log` et peut les **envoyer** à un serveur distant. Sur Debian 13, il n'est pas installé par défaut : on l'ajoute pour retrouver `auth.log` et `syslog`, que Splunk surveille facilement.

---

## 1. Installation et gestion

```bash
apt update && apt install -y rsyslog
systemctl enable --now rsyslog
systemctl status rsyslog
```

| Commande | Effet |
|:--|:--|
| `systemctl start` / `stop` / `restart rsyslog` | Gérer le service |
| `systemctl enable rsyslog` | Démarrage automatique |
| `rsyslogd -N1` | **Vérifier la syntaxe** de la configuration |

| Fichier | Rôle |
|:--|:--|
| `/etc/rsyslog.conf` | Configuration principale |
| `/etc/rsyslog.d/*.conf` | Règles supplémentaires (à privilégier) |

---

## 2. Les règles

Format : **`facility.priorité   destination`**

```text
auth,authpriv.*    /var/log/auth.log
kern.*             -/var/log/kern.log
*.*;auth,authpriv.none   -/var/log/syslog
```

| Facility | Source |
|:--|:--|
| `auth`, `authpriv` | Authentification (SSH, sudo) |
| `cron` | Tâches planifiées |
| `daemon` | Services |
| `kern` | Noyau |
| `mail` | Messagerie |
| `user` | Applications utilisateur (dont `logger`) |
| `local0` à `local7` | Applications personnalisées |

| Syntaxe | Sens |
|:--|:--|
| `auth.*` | Toutes les priorités de `auth` |
| `auth.err` | `err` **et plus grave** |
| `auth.=err` | Uniquement `err` |
| `auth.none` | Exclure `auth` |

Les priorités sont les mêmes que pour journald : `debug` < `info` < `notice` < `warning` < `err` < `crit` < `alert` < `emerg`.

---

## 3. Envoyer vers un serveur distant

```bash
nano /etc/rsyslog.d/90-remote.conf
```

```text
*.*   @192.168.1.100:514      # UDP (un @)
*.*   @@192.168.1.100:514     # TCP (deux @), recommandé
```

```bash
rsyslogd -N1 && systemctl restart rsyslog
```

---

## 4. Lien avec Splunk

```ini
[monitor:///var/log/auth.log]
disabled   = false
index      = linux
sourcetype = linux_secure
```

```bash
logger -p auth.notice "Test SOC"     # écrit dans auth.log
tail -f /var/log/auth.log
```

---

> [!TIP]
> **À retenir**
> - Règle rsyslog : **`facility.priorité destination`** ; `auth,authpriv.*` → `auth.log`.
> - Envoi distant : **`@`** = UDP, **`@@`** = TCP.
> - Toujours valider avec **`rsyslogd -N1`** avant de redémarrer.
