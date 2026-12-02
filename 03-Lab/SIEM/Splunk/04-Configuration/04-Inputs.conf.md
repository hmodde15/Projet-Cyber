# inputs.conf

**`inputs.conf`** définit **quoi collecter** : un fichier, un dossier, un port réseau, un journal Windows. Pour chaque source, il indique aussi dans quel **index** ranger les événements et quel **sourcetype** leur attribuer. On le configure sur la machine qui collecte : forwarder ou instance Splunk.

---

## 1. Structure

```ini
[monitor:///var/log/auth.log]      ← la source à surveiller
disabled   = false                 ← entrée active
index      = linux                 ← index de destination
sourcetype = linux_secure          ← format des données
```

| Paramètre | Rôle |
|:--|:--|
| `disabled` | `false` = active, `true` = désactivée |
| `index` | Index de destination (sinon `main`) |
| `sourcetype` | Format des données, qui détermine le parsing |
| `host` | Remplace le nom d'hôte détecté |
| `whitelist` / `blacklist` | Fichiers à inclure ou exclure (regex) dans un dossier |
| `crcSalt = <SOURCE>` | Force la lecture de fichiers au début identique (rotations) |

---

## 2. Les types d'entrées

| Stanza | Source |
|:--|:--|
| `[monitor:///var/log/syslog]` | Un **fichier**, lu en continu |
| `[monitor:///var/log/apache2/]` | Un **dossier** (tous ses fichiers) |
| `[WinEventLog://Security]` | Un **journal Windows** |
| `[splunktcp://9997]` | Réception des **forwarders** Splunk |
| `[tcp://5140]` | Réception de données brutes en **TCP** |
| `[udp://514]` | Réception de **syslog** en UDP |
| `[script://./bin/script.sh]` | Sortie d'un **script** |

> [!IMPORTANT]
> Pour recevoir les données d'un **Universal Forwarder**, l'entrée est **`[splunktcp://9997]`**, pas `[tcp://9997]` : le forwarder utilise le protocole Splunk, pas du texte brut.

---

## 3. Sourcetypes courants

| Source | Sourcetype |
|:--|:--|
| `/var/log/auth.log` | `linux_secure` |
| `/var/log/syslog` | `syslog` |
| Apache | `access_combined` |
| IIS | `ms:iis:auto` |
| Sysmon | `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` |

---

## 4. Mise en pratique

```bash
nano /opt/splunk/etc/apps/SOC/local/inputs.conf
```

```ini
[monitor:///var/log/auth.log]
disabled   = false
index      = linux
sourcetype = linux_secure
```

![inputs.conf de l'application SOC](00-Images/inputs.png)

```bash
/opt/splunk/bin/splunk restart
```

```spl
index=linux sourcetype=linux_secure
```

> [!WARNING]
> Splunk tourne avec le compte **`hugo`** : il doit pouvoir **lire** le fichier. Sous Debian, `auth.log` appartient au groupe **`adm`** : `usermod -aG adm hugo`, puis redémarrer Splunk.

---

> [!TIP]
> **À retenir**
> - `inputs.conf` = **quoi** collecter, vers quel **index**, avec quel **sourcetype**.
> - `monitor://` pour les fichiers, `WinEventLog://` pour Windows, **`splunktcp://9997`** pour les forwarders.
> - Le compte qui exécute Splunk doit avoir le **droit de lecture** sur les fichiers surveillés.
