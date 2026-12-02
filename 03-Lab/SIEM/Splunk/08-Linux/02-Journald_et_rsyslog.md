# systemd-journald et rsyslog

**systemd-journald** et **rsyslog** ne sont pas concurrents : journald collecte tout, rsyslog peut ensuite lire ce que journald reçoit pour l'écrire dans des fichiers texte ou l'envoyer sur le réseau. La configuration de la machine détermine où se trouvent les journaux, et donc comment Splunk doit les lire.

```text
Applications ─► systemd-journald ─┬─► journalctl (stockage binaire /var/log/journal)
                                  └─► rsyslog ─► /var/log/syslog, /var/log/auth.log
                                             └─► serveur Syslog distant
```

---

## 1. Comparaison

| Critère | systemd-journald | rsyslog |
|:--|:--|:--|
| **Format** | Binaire, structuré (champs) | Texte, une ligne par message |
| **Stockage** | `/var/log/journal` (persistant) ou `/run/log/journal` (volatil) | `/var/log/*` |
| **Consultation** | `journalctl` | `cat`, `tail`, `grep` |
| **Envoi réseau** | Non (en natif) | Oui (Syslog UDP/TCP/TLS) |
| **Historique** | Arrivé avec systemd | Standard historique |

---

## 2. Identifier la configuration

```bash
systemctl status systemd-journald        # toujours présent avec systemd
systemctl status rsyslog                 # "could not be found" = pas de rsyslog
ls /var/log/journal                      # journal persistant ?
ls -l /var/log/auth.log /var/log/syslog  # fichiers texte ?
journalctl -n 20                         # derniers messages
journalctl --list-boots                  # démarrages enregistrés
```

---

## 3. Conséquence pour Splunk

| Situation | Entrée Splunk |
|:--|:--|
| **rsyslog** installé | `[monitor:///var/log/auth.log]` (fichier texte) |
| **journald seul** | `[journald://<nom>]` : entrée journald du Universal Forwarder Linux |

```ini
# Fichier texte écrit par rsyslog
[monitor:///var/log/auth.log]
index      = linux
sourcetype = linux_secure

# Journal systemd lu directement
[journald://sshd]
journalctl-filter = _SYSTEMD_UNIT=ssh.service
index      = linux
sourcetype = journald
```

> [!WARNING]
> **`[monitor:///var/log/journal]` ne fonctionne pas** : ces fichiers sont binaires. Il faut l'entrée **`journald://`** du forwarder, ou passer par rsyslog.

---

> [!TIP]
> **À retenir**
> - journald = **binaire**, lu avec `journalctl` ; rsyslog = **texte** dans `/var/log` et envoi réseau.
> - Avec rsyslog : `monitor://` ; avec journald seul : **`journald://`**.
> - Vérifier d'abord **ce qui existe** sur la machine avant de configurer la collecte.
