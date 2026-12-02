# Mettre en place un Deployment Server

Configurer chaque forwarder à la main devient vite impossible. Le **Deployment Server** (DS) centralise cette configuration : on prépare des **applications** sur le serveur, on définit quelles machines les reçoivent (**Server Classes**), et les forwarders viennent les chercher automatiquement.

```text
Deployment Server (8089) ◄── interrogation régulière ── UF Windows / UF Linux / UF DC
        │                                                     │
        └── envoie les apps de leur Server Class ─────────────┘──► données vers l'Indexer (9997)
```

---

## 1. Les composants

| Élément | Rôle | Emplacement |
|:--|:--|:--|
| **Deployment Server** | Héberge et distribue les applications | Instance Splunk Enterprise |
| **Deployment apps** | Applications à distribuer | `$SPLUNK_HOME/etc/deployment-apps/` sur le DS |
| **Server Classes** | Quelles machines reçoivent quelles apps | `serverclass.conf` ou **Settings → Forwarder management** |
| **Deployment client** | Le forwarder, qui interroge le DS | `deploymentclient.conf` sur le UF |

| Port | Usage |
|:--|:--|
| 8000 | Interface web |
| **8089** | Port de gestion : **forwarders ↔ Deployment Server** |
| 9997 | Données forwarders → Indexer |

---

## 2. Préparer les applications

```text
/opt/splunk/etc/deployment-apps/
├── Windows-Logs/local/inputs.conf      ← journaux Security, System
├── Sysmon/local/inputs.conf            ← journal Sysmon
└── Outputs/local/outputs.conf          ← destination commune
```

```ini
# Windows-Logs/local/inputs.conf
[WinEventLog://Security]
disabled = 0
index    = windows

[WinEventLog://System]
disabled = 0
index    = windows
```

Séparer **outputs** et **inputs** en applications distinctes permet de changer la destination de tous les forwarders en modifiant une seule app.

---

## 3. Relier un forwarder

Sur le forwarder :

```powershell
.\splunk.exe set deploy-poll 192.168.81.148:8089
.\splunk.exe restart
```

Cette commande écrit `deploymentclient.conf`. Le forwarder apparaît ensuite dans **Settings → Forwarder management** du DS.

---

## 4. Les Server Classes

| Server Class | Machines | Applications |
|:--|:--|:--|
| `Windows` | Postes et serveurs Windows | `Windows-Logs`, `Sysmon`, `Outputs` |
| `Linux` | Serveurs Linux | `Linux-Logs`, `Outputs` |
| `DC` | Contrôleurs de domaine | `Windows-Logs`, `AD-Logs`, `Outputs` |

Les machines sont sélectionnées par **nom d'hôte**, **IP** ou **type d'OS**. Cocher **Restart Splunkd** sur une app pour que le forwarder redémarre après l'avoir reçue.

---

## 5. Commandes et dépannage

| Commande | Où | Effet |
|:--|:--|:--|
| `splunk reload deploy-server` | DS | Recharge les apps et Server Classes sans redémarrer |
| `splunk list deploy-clients` | DS | Liste les forwarders connus |
| `splunk display app` | Forwarder | Liste les apps installées |
| `splunk btool deploymentclient list --debug` | Forwarder | Adresse du DS configurée |

| Problème | Vérification |
|:--|:--|
| Le forwarder n'apparaît pas | Port **8089** joignable ? `deploymentclient.conf` correct ? |
| L'app n'est pas reçue | Le client correspond-il aux filtres de la Server Class ? |
| Erreurs | `splunkd.log` : composants **`DeploymentClient`** (forwarder) et **`DeploymentServer`** (DS) |

---

> [!TIP]
> **À retenir**
> - Les apps se préparent dans **`etc/deployment-apps/`** et s'attribuent par **Server Class**.
> - Le forwarder se relie avec **`splunk set deploy-poll <DS>:8089`**.
> - Après modification sur le DS : **`splunk reload deploy-server`**.
