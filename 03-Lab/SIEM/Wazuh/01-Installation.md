# Installation de Wazuh 4.14 sur Debian 13 (all-in-one)

**Wazuh** est un SIEM / XDR open source. Cette fiche installe ses trois composants (**manager**, **indexer** et **dashboard**) sur une seule VM Debian 13, puis sécurise l'accès avec un pare-feu.

| Composant | Rôle |
|:--|:--|
| **Manager** | Reçoit les événements des agents et applique les règles de détection |
| **Indexer** | Stocke et indexe les alertes (basé sur OpenSearch) |
| **Dashboard** | Interface web de recherche et de visualisation |

> [!IMPORTANT]
> **Prérequis de la VM** : 4 vCPU, 8 Go RAM minimum, 50 Go de disque, IP fixe, accès root.

## 1. Mise à jour du système et dépendances

```bash
apt update && apt full-upgrade -y                                   # Met à jour la liste des paquets puis tout le système
apt install -y curl tar gnupg apt-transport-https lsb-release       # Installe les dépendances nécessaires au script Wazuh
```

## 2. Installation de Wazuh

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh           # Télécharge le script d'installation officiel Wazuh 4.14
bash wazuh-install.sh -a                                            # Installe en all-in-one : manager + indexer + dashboard (ajouter -i si Debian 13 est refusé)
```

## 3. Récupération des mots de passe

```bash
tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt   # Affiche tous les mots de passe générés (dont celui de l'utilisateur admin)
```

## 4. Blocage des mises à jour automatiques de Wazuh

```bash
sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list          # Désactive le dépôt Wazuh pour éviter une mise à jour partielle qui casserait la stack
apt update                                                          # Recharge la liste des paquets sans le dépôt Wazuh
```

## 5. Configuration du pare-feu

```bash
apt install -y ufw                                                  # Installe le pare-feu UFW
ufw allow 22/tcp                                                    # Autorise SSH (à faire AVANT ufw enable sinon tu perds l'accès)
ufw allow 443/tcp                                                   # Autorise l'accès HTTPS au dashboard Wazuh
ufw allow 1514/tcp                                                  # Autorise la communication agents -> manager
ufw allow 1515/tcp                                                  # Autorise l'enrôlement automatique des agents
ufw allow 55000/tcp                                                 # Autorise l'accès à l'API REST Wazuh
ufw enable                                                          # Active le pare-feu avec les règles ci-dessus
```

## 6. Vérification

```bash
systemctl status wazuh-manager wazuh-indexer wazuh-dashboard        # Vérifie que les 3 services Wazuh tournent (active/running)
```

Accès au dashboard : `https://<IP_de_la_VM>`, utilisateur `admin`, mot de passe de l'étape 3.

![Dashboard Wazuh](00-Images/wazuh.png)

---

> [!TIP]
> **À retenir**
> - Installation **all-in-one** : manager, indexer et dashboard sur une seule VM.
> - **Bloquer le dépôt Wazuh** après installation pour éviter une mise à jour partielle qui casserait la stack.
> - Ports : **443** (dashboard), **1514** (agents), **1515** (enrôlement), **55000** (API).
