# Collecter les journaux Linux

Mise en pratique sur un vrai journal : **`/var/log/auth.log`**, qui contient les connexions SSH, l'usage de `sudo` et les changements de compte. C'est l'un des journaux les plus utiles en SOC. La difficulté principale est le **droit de lecture** : ces fichiers ne sont pas lisibles par tout le monde.

> [!NOTE]
> Debian 13 enregistre par défaut dans **journald** et n'écrit plus de fichiers texte comme `auth.log`. On installe **rsyslog** pour retrouver ces fichiers. La collecte directe de journald avec le Universal Forwarder est vue au module **08-Linux**.

---

## 1. Installer rsyslog

```bash
apt update && apt install -y rsyslog
systemctl enable --now rsyslog
ls -l /var/log/auth.log /var/log/syslog
```

---

## 2. Autoriser Splunk à lire les journaux

Les fichiers de `/var/log` appartiennent à **`root:adm`**. Le compte qui exécute Splunk doit être membre du groupe **`adm`** :

```bash
ps -ef | grep splunkd            # quel compte exécute Splunk ?
usermod -aG adm hugo             # ajoute hugo au groupe adm
```

> [!IMPORTANT]
> L'appartenance à un groupe n'est prise en compte qu'à la **prochaine session** : se reconnecter avec `hugo`, vérifier avec `groups`, puis **redémarrer Splunk**.

---

## 3. Configurer la collecte

```ini
[monitor:///var/log/auth.log]
disabled   = false
index      = linux
sourcetype = linux_secure
```

```bash
/opt/splunk/bin/splunk restart
```

Le sourcetype **`linux_secure`** est reconnu par Splunk, qui extrait automatiquement des champs comme `user`, `src` ou `process`.

---

## 4. Générer et rechercher des événements

```bash
sudo ls             # événement sudo
su -                # changement d'utilisateur
```

![Événements auth.log dans l'index linux](00-Images/exo3.png)

| Recherche | Objectif |
|:--|:--|
| `index=linux sourcetype=linux_secure` | Tout le journal |
| `index=linux sourcetype=linux_secure sudo` | Usage de `sudo` |
| `index=linux sourcetype=linux_secure "Accepted password"` | Connexions SSH réussies |
| `index=linux sourcetype=linux_secure "Failed password"` | Échecs SSH (brute force ?) |
| `index=linux sourcetype=linux_secure \| stats count by process` | Répartition par programme |

---

## 5. Dépannage

| Commande | Vérifie |
|:--|:--|
| `/opt/splunk/bin/splunk list monitor` | Le fichier est-il surveillé ? |
| `sudo -u hugo cat /var/log/auth.log` | Le compte Splunk peut-il le lire ? (`Permission denied` = groupe `adm` manquant) |
| `groups hugo` | `hugo` est-il dans `adm` ? |
| `tail -f /var/log/auth.log` | Le fichier reçoit-il de nouvelles lignes ? |

---

> [!TIP]
> **À retenir**
> - **`/var/log/auth.log`** (sourcetype `linux_secure`) : SSH, `sudo`, comptes.
> - Le compte qui exécute Splunk doit être dans le groupe **`adm`**, puis Splunk **redémarré**.
> - Sous Debian 13, installer **rsyslog** pour disposer des fichiers texte.
