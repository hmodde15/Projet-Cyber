# Universal Forwarder

Le **Universal Forwarder** (UF) est l'**agent léger** de Splunk, installé sur les machines qui produisent les journaux. Il lit les événements et les envoie à l'Indexer, avec un impact minimal sur la machine. C'est en général le premier composant déployé.

---

## 1. Rôle et fonctionnement

```text
Machine Windows / Linux ─► Universal Forwarder ─► TCP 9997 ─► Indexer
```

| Il fait | Il ne fait pas |
|:--|:--|
| Lire des fichiers et des journaux Windows | Stocker des données |
| Envoyer vers un ou plusieurs Indexers | Exécuter des recherches SPL |
| Reprendre la lecture après un redémarrage, là où il s'était arrêté | Parser en profondeur (rôle de l'Indexer ou du Heavy Forwarder) |
| Chiffrer le flux en **TLS** (si configuré) | Afficher des tableaux de bord |

---

## 2. Les sources collectées

| Windows | Linux |
|:--|:--|
| Journaux d'événements (Security, System, Application) | `/var/log/syslog`, `/var/log/auth.log`, `/var/log/messages` |
| Sysmon, PowerShell | Journal systemd |
| Registre, Performance Monitor | Logs Apache, Nginx |
| Fichiers de logs applicatifs | Fichiers personnalisés |

---

## 3. Les fichiers de configuration

| Fichier | Rôle |
|:--|:--|
| `inputs.conf` | **Quoi** collecter |
| `outputs.conf` | **Où** envoyer |
| `deploymentclient.conf` | Lien avec le **Deployment Server** |

Leur mise en pratique est détaillée dans le module **06-Universal_Forwarder**.

---

> [!TIP]
> **À retenir**
> - Le UF est un **agent de collecte** léger : il lit et transmet, sans stocker.
> - **`inputs.conf`** dit quoi collecter, **`outputs.conf`** où l'envoyer.
> - Port par défaut vers l'Indexer : **9997**.
