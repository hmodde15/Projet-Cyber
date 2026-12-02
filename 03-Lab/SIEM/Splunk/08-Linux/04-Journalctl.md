# journalctl

**`journalctl`** est l'outil de consultation du journal **systemd-journald**. Sur Debian 13 sans rsyslog, c'est le seul moyen de lire les journaux. Il permet de filtrer par service, période, priorité ou démarrage, et sert à vérifier qu'un événement existe **avant** de le chercher dans Splunk.

---

## 1. Les commandes essentielles

| Commande | Effet |
|:--|:--|
| `journalctl` | Tout le journal |
| `journalctl -n 20` | 20 derniers messages |
| `journalctl -f` | Suivi **en temps réel** |
| `journalctl -b` / `-b -1` | Démarrage actuel / précédent |
| `journalctl -k` | Messages du **noyau** |
| `journalctl -u ssh` | Un **service** (`sshd` sous RHEL) |
| `journalctl _COMM=sudo` | Un **programme** |
| `journalctl --no-pager` | Sans pagination (scripts) |

---

## 2. Filtrer par période

```bash
journalctl --since today
journalctl --since "1 hour ago"
journalctl --since "2026-08-01 08:00:00" --until "2026-08-02"
```

---

## 3. Filtrer par priorité

```bash
journalctl -p err          # erreurs et plus grave
journalctl -p warning
```

| Niveau | Valeur | Description |
|:--|:-:|:--|
| `emerg` | 0 | Système inutilisable |
| `alert` | 1 | Action immédiate requise |
| `crit` | 2 | Critique |
| `err` | 3 | Erreur |
| `warning` | 4 | Avertissement |
| `notice` | 5 | Normal mais notable |
| `info` | 6 | Information |
| `debug` | 7 | Débogage |

---

## 4. Formats de sortie

| Option | Format |
|:--|:--|
| `-o short` | Format syslog classique (par défaut) |
| `-o verbose` | Tous les champs |
| `-o json` | JSON (traitement par script) |

---

## 5. Cas SOC

```bash
journalctl -u ssh --since today | grep -E "Failed|Accepted"     # connexions SSH
journalctl _COMM=sudo --since "1 hour ago"                      # usage de sudo
journalctl -u cron --since yesterday                            # tâches planifiées
```

> [!NOTE]
> Lire tout le journal nécessite d'être **root** ou membre du groupe **`systemd-journal`** (ou `adm`).

---

> [!TIP]
> **À retenir**
> - `-u <service>`, `--since`, `-p <niveau>`, `-f`, `-b` couvrent l'essentiel.
> - `_COMM=sudo` filtre par programme ; `-o json` pour les scripts.
> - Vérifier dans `journalctl` **avant** de chercher dans Splunk.
