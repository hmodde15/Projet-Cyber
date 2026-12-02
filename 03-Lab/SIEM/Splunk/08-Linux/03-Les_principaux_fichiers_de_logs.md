# Les principaux fichiers de logs Linux

Quand rsyslog est actif, les journaux sont écrits sous forme de fichiers texte dans **`/var/log`**. Chacun a un rôle précis ; certains sont essentiels pour un SOC.

```bash
ls -l /var/log
```

---

## 1. Les fichiers système

| Fichier | Contenu | Distribution | Intérêt SOC |
|:--|:--|:--|:--|
| **`auth.log`** | SSH, `sudo`, `su`, comptes | Debian / Ubuntu | **Très élevé** |
| **`secure`** | Équivalent d'`auth.log` | RHEL / Rocky | **Très élevé** |
| `syslog` | Journal général | Debian / Ubuntu | Moyen |
| `messages` | Journal général | RHEL / Rocky | Moyen |
| `kern.log` | Messages du noyau (pare-feu, drivers) | Debian / Ubuntu | Moyen |
| `boot.log` | Démarrage des services | Toutes | Faible |
| `dpkg.log` | Installation et suppression de paquets | Debian / Ubuntu | Moyen |
| `apt/history.log` | Commandes `apt` exécutées | Debian / Ubuntu | Moyen |
| `cron` (RHEL) ou `syslog` (Debian) | Tâches planifiées | | Moyen (persistance) |
| `wtmp` / `btmp` | Connexions réussies / échouées (binaire : `last`, `lastb`) | Toutes | Élevé |

```text
Jul 31 14:25:18 debian sudo: hugo : TTY=pts/0 ; PWD=/home/hugo ; USER=root ; COMMAND=/usr/bin/apt update
```

---

## 2. Les fichiers applicatifs

| Emplacement | Application |
|:--|:--|
| `/var/log/apache2/` | Apache (`access.log`, `error.log`) |
| `/var/log/nginx/` | Nginx |
| `/var/log/mysql/` | MySQL / MariaDB |
| `/var/log/postgresql/` | PostgreSQL |
| `journalctl -u docker` | Docker (dans journald) |

---

## 3. Correspondance avec Windows

| Windows | Linux |
|:--|:--|
| Security | `auth.log` / `secure` |
| System | `syslog` / `messages` |
| Observateur d'événements | `journalctl`, `tail` |
| Event ID | Programme + message |

---

> [!TIP]
> **À retenir**
> - **`auth.log`** (Debian) / **`secure`** (RHEL) : le journal clé du SOC.
> - `syslog` / `messages` pour la vue générale, `dpkg.log` et `apt/history.log` pour les installations.
> - `last` et `lastb` lisent les connexions réussies et échouées.
