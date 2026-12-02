# Installer le Universal Forwarder sur Windows

Installation du UF sur le poste **Windows 11** du laboratoire et préparation du serveur Splunk pour **recevoir** ses données.

| Machine | Rôle | IP |
|:--|:--|:--|
| Debian 13 | Splunk Enterprise (Receiving Indexer) | `192.168.81.148` |
| Windows 11 | Universal Forwarder | `192.168.81.151` |

---

## 1. Activer la réception sur Splunk

```bash
/opt/splunk/bin/splunk enable listen 9997
# Listening for Splunk data on TCP port 9997.

ss -ltn | grep 9997
# LISTEN 0  128  0.0.0.0:9997  0.0.0.0:*
```

Équivalent dans l'interface : **Settings → Forwarding and receiving → Configure receiving → New Receiving Port → 9997**.

> [!NOTE]
> L'avertissement `Server Certificate Hostname Validation is disabled` concerne la vérification TLS de la ligne de commande : il peut être ignoré dans un laboratoire.

---

## 2. Installer le forwarder

Télécharger `splunkforwarder-<version>-x64-release.msi` depuis le site Splunk, puis lancer l'assistant :

| Étape | Valeur |
|:--|:--|
| Licence | Accepter |
| Dossier | `C:\Program Files\SplunkUniversalForwarder` |
| Compte administrateur du UF | `admin` + mot de passe (local au forwarder) |
| Deployment Server | Laisser vide pour l'instant |
| **Receiving Indexer** | `192.168.81.148` port `9997` |

![Configuration du Receiving Indexer dans l'assistant](00-Images/indexer.png)

> [!TIP]
> Installation silencieuse, utile pour un déploiement en masse :
> `msiexec /i splunkforwarder.msi RECEIVING_INDEXER="192.168.81.148:9997" SPLUNKUSERNAME=admin SPLUNKPASSWORD=<mdp> AGREETOLICENSE=Yes /quiet`

---

## 3. Vérifier l'installation

Le service **SplunkForwarder** doit être **Running** (`services.msc`).

![Service SplunkForwarder démarré](00-Images/service.png)

```powershell
Get-Service SplunkForwarder
Get-Process splunkd
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk.exe status
```

| Dossier | Contenu |
|:--|:--|
| `bin` | Exécutables (`splunk.exe`) |
| `etc` | Configuration (`system\local`, `apps`) |
| `var\log\splunk` | Journaux du forwarder (`splunkd.log`) |

---

## 4. Commandes utiles

| Commande | Effet |
|:--|:--|
| `.\splunk.exe start` / `stop` / `restart` | Gérer le forwarder |
| `.\splunk.exe status` | État |
| `.\splunk.exe version` | Version |
| `.\splunk.exe list forward-server` | Destinations configurées et actives |

---

> [!TIP]
> **À retenir**
> - Côté Splunk : **`splunk enable listen 9997`**, puis vérifier avec `ss -ltn`.
> - Côté Windows : MSI avec le **Receiving Indexer** `IP:9997` ; service **SplunkForwarder**.
> - Journaux du forwarder : `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log`.
