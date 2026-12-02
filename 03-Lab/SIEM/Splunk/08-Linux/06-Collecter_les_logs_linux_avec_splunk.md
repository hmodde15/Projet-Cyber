# Collecter les logs Linux avec le Universal Forwarder

TP : installer le **Universal Forwarder** sur une machine **Debian** et envoyer son `auth.log` vers Splunk, dans un index dédié **`weblinux`**.

| Machine | Rôle | IP |
|:--|:--|:--|
| Debian 13 | Splunk Enterprise (Indexer) | `192.168.81.148` |
| Debian | Universal Forwarder | `192.168.81.150` |

---

## 1. Côté Splunk : créer l'index

```bash
/opt/splunk/bin/splunk add index weblinux
/opt/splunk/bin/splunk list index | grep weblinux
```

La réception sur le port 9997 doit être active (`splunk enable listen 9997`, module 06).

---

## 2. Côté Debian : installer le forwarder

```bash
cd /tmp
wget https://download.splunk.com/products/universalforwarder/releases/10.4.1/linux/splunkforwarder-10.4.1-5a009d941268-linux-amd64.deb
dpkg -i splunkforwarder-10.4.1-5a009d941268-linux-amd64.deb     # installe dans /opt/splunkforwarder
cd /opt/splunkforwarder/bin
./splunk start --accept-license                                   # création du compte admin du forwarder
./splunk enable boot-start                                        # démarrage automatique
./splunk status
```

---

## 3. Configurer la destination et la collecte

```bash
./splunk add forward-server 192.168.81.148:9997      # écrit outputs.conf
./splunk list forward-server                         # Active forwards: 192.168.81.148:9997
```

```bash
mkdir -p /opt/splunkforwarder/etc/apps/SOC/local
nano /opt/splunkforwarder/etc/apps/SOC/local/inputs.conf
```

```ini
[monitor:///var/log/auth.log]
disabled   = false
index      = weblinux
sourcetype = linux_secure
```

```bash
./splunk restart
./splunk list monitor            # /var/log/auth.log doit apparaître
```

> [!IMPORTANT]
> Le forwarder doit pouvoir **lire** `auth.log` (groupe **`adm`**). Les versions récentes du UF tournent avec un compte dédié (`splunkfwd`) : l'ajouter au groupe `adm`, puis redémarrer le forwarder.

---

## 4. Vérifier

Côté Splunk :

```bash
ss -tn | grep 9997          # ESTAB 192.168.81.148:9997 192.168.81.150:…
```

Côté Debian, générer un événement dans `auth.log` :

```bash
logger -p auth.notice "TEST WEBLINUX $(date)"
tail -5 /var/log/auth.log
```

> [!NOTE]
> Sans `-p auth.notice`, `logger` écrit dans la facility `user`, donc dans `syslog` et non dans `auth.log`.

```spl
index=weblinux
```

![Événement de test reçu dans l'index weblinux](00-Images/weblinux.png)

---

## 5. Dépannage

| Vérification | Commande |
|:--|:--|
| Forwarder actif | `./splunk status` |
| Fichier surveillé | `./splunk list monitor` |
| Destination active | `./splunk list forward-server` |
| Erreurs du forwarder | `tail -50 /opt/splunkforwarder/var/log/splunk/splunkd.log` |
| Indexer en écoute | `ss -ltn \| grep 9997` (sur Splunk) |
| Index existant | `/opt/splunk/bin/splunk list index \| grep weblinux` |

---

> [!TIP]
> **À retenir**
> - `dpkg -i` → `splunk start --accept-license` → `enable boot-start` → **`add forward-server IP:9997`**.
> - Collecte dans **`etc/apps/<app>/local/inputs.conf`**, puis `restart` et **`list monitor`**.
> - L'index doit exister sur **l'Indexer** ; le forwarder doit pouvoir **lire** le fichier.
