# Installation de Splunk Enterprise sur Debian 13

**Splunk Enterprise** collecte, indexe et analyse des journaux venant de sources très variées : Windows, Linux, équipements réseau, applications, solutions de sécurité. Son langage de recherche, le **SPL** (*Search Processing Language*), sert à rechercher des événements, construire des tableaux de bord et déclencher des alertes.

Ce laboratoire a pour objectif d'installer Splunk, d'y collecter les journaux Windows et Linux, de déployer Sysmon et d'écrire des requêtes de détection.

| Élément | Valeur |
|:--|:--|
| Système | Debian 13 |
| Version | Splunk Enterprise 10.4.1 |
| Répertoire d'installation | `/opt/splunk` |
| Compte d'exécution | `hugo` (pas root) |
| Interface web | `http://<IP_du_serveur>:8000` |

---

## 1. Préparer le système

```bash
apt update && apt full-upgrade -y && reboot     # Met le système à jour puis redémarre
apt install -y wget curl unzip vim net-tools htop procps lsof
```

| Outil | Usage |
|:--|:--|
| `wget`, `curl` | Télécharger des fichiers, tester une API |
| `unzip` | Décompresser une archive |
| `vim` | Éditer les fichiers de configuration |
| `net-tools`, `lsof` | Vérifier les ports en écoute (`netstat -tlnp`, `lsof -i :8000`) |
| `htop`, `procps` | Surveiller les processus |

---

## 2. Télécharger et installer Splunk

```bash
cd /tmp
wget -O splunk-10.4.1-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/10.4.1/linux/splunk-10.4.1-5a009d941268-linux-amd64.deb"
dpkg -i splunk-10.4.1-linux-amd64.deb        # Installe Splunk dans /opt/splunk
/opt/splunk/bin/splunk version               # Vérifie l'installation
```

---

## 3. Exécuter Splunk avec un compte dédié

> [!IMPORTANT]
> Splunk ne doit pas tourner en **root** : un compte compromis donnerait alors le contrôle total du serveur.

```bash
chown -R hugo:hugo /opt/splunk               # Donne la propriété de Splunk au compte hugo
su - hugo
/opt/splunk/bin/splunk start                 # Premier démarrage : licence + création du compte admin
/opt/splunk/bin/splunk status                # Doit afficher "splunkd is running"
```

Au premier démarrage, Splunk demande d'**accepter la licence**, puis de créer le **compte administrateur** et son **mot de passe**.

Pour un démarrage automatique au boot (en root) :

```bash
/opt/splunk/bin/splunk enable boot-start -user hugo -systemd-managed 1
```

---

## 4. Accéder à l'interface

L'interface web est accessible sur le port **8000** :

```text
http://192.168.1.50:8000
```

![Interface Splunk après installation](00-Images/splunk_install.png)

| Port | Rôle |
|:-:|:--|
| **8000** | Interface web (Splunk Web) |
| **8089** | Port de gestion (API REST, `splunkd`) |
| **9997** | Réception des données des forwarders (à activer) |

---

## 5. Commandes de gestion

| Commande | Effet |
|:--|:--|
| `/opt/splunk/bin/splunk start` | Démarrer |
| `/opt/splunk/bin/splunk stop` | Arrêter |
| `/opt/splunk/bin/splunk restart` | Redémarrer (après une modification de configuration) |
| `/opt/splunk/bin/splunk status` | État du service |
| `/opt/splunk/bin/splunk version` | Version installée |

---

> [!TIP]
> **À retenir**
> - Splunk s'installe dans **`/opt/splunk`** et doit tourner avec un **compte dédié**, pas en root.
> - Ports à connaître : **8000** (web), **8089** (gestion), **9997** (réception des forwarders).
> - Toutes les commandes passent par **`/opt/splunk/bin/splunk`**.
