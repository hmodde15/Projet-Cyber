# Deployment Server

Le **Deployment Server** (DS) administre les Universal Forwarders de façon **centralisée**. Au lieu de modifier `outputs.conf` ou d'ajouter une source de logs sur des centaines de machines une par une, on dépose une **application** sur le DS, qui la distribue automatiquement.

---

## 1. Fonctionnement

```text
Administrateur ─► Deployment Server ─► UF Windows / UF Linux / UF DC…
```

| Élément | Rôle |
|:--|:--|
| **Deployment client** | Le forwarder, qui **interroge régulièrement** le DS (`deploymentclient.conf`) |
| **Application** (app) | Paquet de configuration distribué : `inputs.conf`, `outputs.conf`, scripts, add-ons |
| **Server Class** | **Groupe de machines** qui reçoit un ensemble d'applications |

---

## 2. Les Server Classes

| Server Class | Machines | Applications reçues |
|:--|:--|:--|
| `windows` | Serveurs et postes Windows | Add-on Windows, collecte Sysmon |
| `linux` | Serveurs Linux | Add-on Unix/Linux |
| `domain_controllers` | Contrôleurs de domaine | Collecte des journaux AD |
| `web_servers` | Serveurs web | Collecte Apache/Nginx |

Une machine Linux ne reçoit jamais les applications destinées à Windows.

---

## 3. Limites

Le DS ne gère que les **composants Splunk** (forwarders et leurs apps). Il ne remplace pas un outil de déploiement logiciel comme Ansible ou SCCM.

La mise en place pratique est décrite dans **06-Universal_Forwarder/07-Deployment_server**.

---

> [!TIP]
> **À retenir**
> - Le DS **distribue des applications** aux forwarders, regroupés en **Server Classes**.
> - Les forwarders **interrogent** le DS à intervalle régulier ; c'est `deploymentclient.conf` qui les relie.
