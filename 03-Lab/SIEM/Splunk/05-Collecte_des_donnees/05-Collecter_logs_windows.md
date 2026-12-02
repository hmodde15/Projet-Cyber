# Collecter les journaux Windows

Les journaux Windows sont parmi les plus importants en SOC : authentification, création de processus, comptes, services. Ils ne sont pas stockés en texte mais en fichiers binaires **`.evtx`**, qu'on ne surveille pas comme un fichier ordinaire : on passe par l'**API Windows**, via le **Universal Forwarder**.

---

## 1. Les journaux

Ils se consultent avec l'**Observateur d'événements** (`eventvwr.msc`).

| Journal | Contenu |
|:--|:--|
| **Security** | Authentification, comptes, privilèges : le plus important en SOC |
| **System** | Services, drivers, démarrage |
| **Application** | Erreurs et événements des applications |
| **Setup** | Installation de mises à jour et de rôles |
| **Forwarded Events** | Événements reçus d'autres machines (WEF) |

| Event ID | Événement |
|:-:|:--|
| **4624** | Connexion réussie |
| **4625** | Échec de connexion |
| 4634 | Déconnexion |
| **4648** | Connexion avec identifiants explicites |
| **4672** | Privilèges spéciaux attribués (admin) |
| **4688** | Création de processus |

Dans Splunk, l'Event ID est dans le champ **`EventCode`** :

```spl
index=windows EventCode=4625
```

---

## 2. Pourquoi passer par le forwarder

Les journaux sont stockés dans `C:\Windows\System32\winevt\Logs\*.evtx`. Ce format **binaire** n'est pas lisible ligne par ligne : un `[monitor://]` ne fonctionne pas.

Le **Universal Forwarder** lit les journaux via l'API Windows, avec une simple stanza :

```ini
[WinEventLog://Security]
disabled = 0
index    = windows
renderXml = true
```

L'installation et la configuration du forwarder Windows sont détaillées dans le module **06-Universal_Forwarder**, et les journaux Windows dans le module **07-Windows**.

---

> [!TIP]
> **À retenir**
> - Les journaux Windows sont en **`.evtx`** (binaire) : on les collecte avec **`[WinEventLog://<journal>]`** via le **Universal Forwarder**.
> - **Security** est le journal clé ; l'Event ID se recherche avec **`EventCode`**.
