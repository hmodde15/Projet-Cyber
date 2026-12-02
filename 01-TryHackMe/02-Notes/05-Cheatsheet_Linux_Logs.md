# Cheatsheet — Investigation des logs Linux

Sur un système Linux compromis, les traces de l'attaquant se trouvent dans les **journaux d'authentification**, l'**historique des commandes** et les **mécanismes de persistance** (cron, services, clés SSH). Cette fiche regroupe les emplacements à connaître et les commandes pour les exploiter.

---

## 1. Les journaux

La plupart sont dans **`/var/log/`**, avec des noms qui varient selon la distribution.

| Fichier | Contenu | Distribution |
|:--|:--|:--|
| **`/var/log/auth.log`** | Authentification, `sudo`, SSH | Debian / Ubuntu |
| **`/var/log/secure`** | Authentification, `sudo`, SSH | RHEL / CentOS |
| `/var/log/syslog` | Journal système général | Debian / Ubuntu |
| `/var/log/messages` | Journal système général | RHEL / CentOS |
| `/var/log/kern.log` | Messages du noyau | Debian / Ubuntu |
| `/var/log/cron` | Tâches cron | RHEL (dans `syslog` sous Debian) |
| `/var/log/apache2/`, `/var/log/httpd/`, `/var/log/nginx/` | Logs web (`access.log`, `error.log`) | |

### Les fichiers binaires

| Fichier | Contenu | Commande pour le lire |
|:--|:--|:--|
| `/var/log/wtmp` | Connexions réussies | `last` |
| `/var/log/btmp` | Connexions échouées | `lastb` |
| `/var/run/utmp` | Sessions ouvertes | `who`, `w` |
| `/var/log/lastlog` | Dernière connexion de chaque compte | `lastlog` |
| `/var/log/faillog` | Compteurs d'échecs | `faillog` |

---

## 2. L'authentification

C'est le journal le plus important : connexions SSH, usage de `sudo`, création de comptes.

```bash
# Échecs de connexion SSH (brute force ?)
grep "Failed password" /var/log/auth.log

# Connexions SSH réussies
grep -E "Accepted (password|publickey)" /var/log/auth.log

# Commandes sudo exécutées
grep "COMMAND=" /var/log/auth.log

# Création de comptes et de groupes
grep -iE "useradd|usermod|groupadd" /var/log/auth.log
```

```bash
# Top des IP qui ont échoué en SSH
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr

# Comptes les plus ciblés
grep "Failed password" /var/log/auth.log | awk '{print $9}' | sort | uniq -c | sort -nr
```

> [!NOTE]
> Pour un utilisateur inexistant, la ligne devient `Failed password for invalid user X` : le nom d'utilisateur est alors en `$11`.

---

## 3. Les comptes

| Fichier | Contenu |
|:--|:--|
| `/etc/passwd` | Les comptes (UID, shell, répertoire personnel) |
| `/etc/shadow` | Les mots de passe hachés |
| `/etc/group` | Les groupes (dont `sudo` ou `wheel`) |
| `/etc/sudoers`, `/etc/sudoers.d/` | Qui peut utiliser `sudo` |

```bash
# Comptes avec UID 0 (= root) : tout autre que root est une backdoor
awk -F: '$3 == 0 {print $1}' /etc/passwd

# Comptes disposant d'un shell de connexion
grep -vE "nologin|false" /etc/passwd
```

---

## 4. L'historique des commandes

```bash
cat ~/.bash_history          # commandes d'un utilisateur
cat /root/.bash_history      # commandes de root
```

> [!WARNING]
> L'historique n'est écrit qu'**à la fermeture du shell** et peut être désactivé ou vidé. Un fichier vide ou absent est un indice en soi.

---

## 5. La persistance

| Emplacement | Commande |
|:--|:--|
| Cron utilisateur | `crontab -l` (ou `crontab -l -u <user>`) |
| Cron système | `cat /etc/crontab`, `ls -la /etc/cron.*` |
| Services systemd | `systemctl list-units --type=service`, `ls -la /etc/systemd/system/` |
| Clés SSH ajoutées | `cat ~/.ssh/authorized_keys` |
| Scripts de connexion | `~/.bashrc`, `~/.profile`, `/etc/profile.d/` |

---

## 6. Les commandes d'investigation

### Les connexions

| Commande | Ce qu'elle affiche |
|:--|:--|
| `last` | Connexions réussies |
| `lastb` | Connexions **échouées** (brute force) |
| `who` | Sessions ouvertes |
| `w` | Sessions ouvertes et activité en cours |
| `lastlog` | Dernière connexion de chaque compte |

### journalctl (systemd)

| Commande | Effet |
|:--|:--|
| `journalctl` | Tout le journal |
| `journalctl -u ssh` | Un service (`sshd` sous RHEL) |
| `journalctl --since "1 hour ago"` | Une fenêtre de temps |
| `journalctl -p err` | Les erreurs seulement |
| `journalctl -f` | Suivi en temps réel |

### auditd

| Commande | Effet |
|:--|:--|
| `ausearch -m USER_LOGIN` | Événements d'un type donné |
| `ausearch -k <clé>` | Événements d'une règle d'audit |
| `aureport` | Rapports de synthèse |

### Le traitement de texte

| Commande | Rôle |
|:--|:--|
| `grep -i "motif"` | Rechercher sans tenir compte de la casse |
| `grep -E "a\|b"` | Plusieurs motifs (OU) |
| `tail -n 100` / `tail -f` | Dernières lignes / suivi en temps réel |
| `less` | Lecture paginée |
| `awk '{print $N}'` | Extraire une colonne |
| `cut -d: -f1` | Découper sur un délimiteur |
| `sort \| uniq -c \| sort -nr` | Compter et classer les occurrences |
| `wc -l` | Compter les lignes |

---

## 7. La démarche type

| # | Étape | Question |
|:-:|:--|:--|
| 1 | **Authentification** (`auth.log`, `secure`) | Qui s'est connecté, d'où ? Brute force ? |
| 2 | **Comptes** (`/etc/passwd`, UID 0, `sudoers`) | Un compte suspect ou une backdoor ? |
| 3 | **Historique** (`.bash_history`) | Qu'a fait l'attaquant ? |
| 4 | **Persistance** (cron, services, clés SSH) | Comment reste-t-il ? |
| 5 | **Réseau et web** (logs web, connexions) | Vecteur d'entrée, C2 ? |
| 6 | **Corrélation des horodatages** | La chronologie complète de l'attaque |

> [!WARNING]
> Un attaquant peut **effacer ou modifier** les journaux. L'absence de logs est elle-même un indice. En forensic, on travaille sur une **copie** du disque, pas sur le système en production.

---

> [!TIP]
> **À retenir**
> - **`auth.log` / `secure`** en premier : SSH, `sudo`, création de comptes.
> - Chercher les comptes **UID 0**, les **clés SSH** ajoutées, les entrées **cron** et les **services** inconnus.
> - `grep | awk | sort | uniq -c | sort -nr` pour classer les IP et comptes suspects.
