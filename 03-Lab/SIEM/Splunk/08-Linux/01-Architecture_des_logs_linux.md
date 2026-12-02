# Architecture des logs Linux

Sous Linux, il n'y a pas un journal unique comme l'Observateur d'événements, mais **deux systèmes** qui coexistent : **systemd-journald** (journal binaire moderne) et **rsyslog** (fichiers texte historiques dans `/var/log`). Savoir lequel est utilisé sur une machine décide de **ce que l'on collecte** avec Splunk.

```text
Noyau / services / applications ─► systemd-journald ─► (rsyslog) ─► /var/log/*  ─► Universal Forwarder ─► Splunk
```

---

## 1. Les acteurs

| Acteur | Rôle |
|:--|:--|
| **Noyau** | Messages matériels, drivers, pare-feu (`kern`) |
| **Services et applications** | sshd, sudo, cron, serveurs web |
| **systemd-journald** | Collecte **tous** les messages et les stocke en **binaire** (`journalctl`) |
| **rsyslog** | Écrit les messages en **texte** dans `/var/log` et peut les envoyer à un serveur distant |

---

## 2. Selon la distribution

| Distribution | Journalisation par défaut |
|:--|:--|
| **Debian 12 / 13** | **journald seul** : pas de `/var/log/syslog` ni d'`auth.log` sans rsyslog |
| Ubuntu | journald + rsyslog |
| RHEL / Rocky | journald + rsyslog (`/var/log/messages`, `/var/log/secure`) |

> [!IMPORTANT]
> Sur le serveur **Debian 13** du lab, il faut **installer rsyslog** pour retrouver `auth.log`, ou collecter directement journald.

---

## 3. Windows et Linux

| Windows | Linux |
|:--|:--|
| Journaux d'événements | journald + fichiers `/var/log` |
| Observateur d'événements | `journalctl`, `tail`, `less` |
| Fichiers `.evtx` (binaires) | Fichiers **texte** ou journal **binaire** |
| Event ID numérique | Messages texte (programme + contenu) |
| Journal **Security** | `auth.log` (Debian) / `secure` (RHEL) |
| Universal Forwarder | Universal Forwarder |

---

> [!TIP]
> **À retenir**
> - Deux systèmes : **journald** (binaire, `journalctl`) et **rsyslog** (texte, `/var/log`).
> - **Debian 13** n'a que journald par défaut : installer rsyslog pour avoir `auth.log`.
> - L'équivalent du journal Security est **`auth.log`** (Debian) ou **`secure`** (RHEL).
