# Installation d'Elastic Stack 9.x sur Debian

**Elastic Stack** sert ici de SIEM pour s'entraîner à la détection et à la réponse à incident. Cette fiche déploie **Elasticsearch**, **Kibana**, un **Fleet Server** et des **Elastic Agents** sur une VM Debian, puis enrôle un contrôleur de domaine Windows de la maquette Active Directory. Elle a été testée sur VMware.

```text
Machines surveillées                              VM Elastic (Debian)
Elastic Agent ──► Fleet Server (8220) ──► Elasticsearch (9200, HTTPS) ◄── Kibana (5601) ◄── navigateur
(logs, Sysmon, EDR)
```

| Composant | Rôle | Port |
|:--|:--|:--|
| **Elasticsearch** | Stockage, indexation, recherche | 9200 (HTTPS) |
| **Kibana** | Interface web, dashboards, Elastic Security (SIEM) | 5601 |
| **Fleet Server** | Gestion centralisée des agents | 8220 |
| **Elastic Agent** | Collecte des journaux sur les machines | |

---

## 1. Prérequis

| Élément | Valeur |
|:--|:--|
| Système | VM Debian 12 ou 13 **dédiée** |
| RAM | **8 Go** conseillés (4 Go minimum) |
| CPU / disque | 2 vCPU, 50 Go |
| Réseau | **IP fixe** (`ip a`) ; ce guide utilise `192.168.X.X` |
| Droits | `sudo` |


```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https gpg curl
```

---

## 2. Ajouter le dépôt Elastic

```bash
curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | \
  sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | \
  sudo tee /etc/apt/sources.list.d/elastic-9.x.list

sudo apt update
```

---

## 3. Elasticsearch

```bash
sudo apt install -y elasticsearch
```

> [!IMPORTANT]
> **Copier immédiatement le mot de passe du compte `elastic`** affiché en fin d'installation. La sécurité (TLS + authentification) est activée par défaut.

En cas de perte :

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
```

```

### Démarrer et tester

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now elasticsearch
curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://localhost:9200
```

Résultat attendu : un JSON contenant `"tagline" : "You Know, for Search"`.

---

## 4. Kibana

```bash
sudo apt install -y kibana
```

Dans `/etc/kibana/kibana.yml` :

```yaml
server.host: "0.0.0.0"                           # écoute sur toutes les interfaces
server.publicBaseUrl: "http://192.168.X.X:5601"  # la VRAIE IP de la VM, jamais 0.0.0.0
```

### Générer les clés de chiffrement

Obligatoires pour **Fleet** et les **alertes** :

```bash
sudo /usr/share/kibana/bin/kibana-encryption-keys generate -q
```

Copier les **3 lignes** `xpack.*.encryptionKey` à la fin de `kibana.yml`.

```bash
sudo systemctl enable --now kibana
```

---

## 5. Relier Kibana à Elasticsearch

```bash
# Jeton d'enrôlement, valable 30 minutes
sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
```

| # | Action |
|:-:|:--|
| 1 | Ouvrir `http://192.168.X.X:5601` (**http**, pas https) et coller le jeton |
| 2 | Saisir le code de vérification : `sudo /usr/share/kibana/bin/kibana-verification-code` |
| 3 | Se connecter avec `elastic` et le mot de passe de l'étape 3 |

---

## 6. Fleet Server

**Management → Fleet → Add Fleet Server → Quick Start**

| Paramètre | Valeur |
|:--|:--|
| Nom | `fleet-server-lab` |
| URL | `https://192.168.X.X:8220` |
| Politique | **Generate Fleet Server policy** |
| Méthode d'installation | Onglet **Linux Tar** |


### Vérifier la sortie

**Fleet → Settings → Outputs** → sortie par défaut :

| Paramètre | Valeur |
|:--|:--|
| Hosts | `https://192.168.X.X:9200` (**pas** `localhost`) |
| Advanced YAML | `ssl.verification_mode: none` (lab uniquement : certificat autosigné) |

---

## 7. Enrôler une machine Windows (contrôleur de domaine)

### Créer la politique

**Fleet → Agent policies → Create** : `AD-Windows`, avec les intégrations :

| Intégration | Contenu |
|:--|:--|
| **System** | Journal Security (4624, 4625, 4720, 4728…) |
| **Windows** | PowerShell, PowerShell Operational, Sysmon, Windows Defender |

Réglages de l'intégration Windows pour le lab :

| Canal | État |
|:--|:--|
| PowerShell, PowerShell Operational | Activé |
| Sysmon Operational | Activé |
| Windows Defender | Activé |
| AppLocker | Désactivé (non configuré) |
| Forwarded | Désactivé (pas de WEF) |
| Perfmon / métriques | Désactivé |
| *Preserve original event* | **Off** partout (double le stockage) |

### Installer l'agent

**Fleet → Add agent** → politique `AD-Windows` → onglet **Windows x86_64** → copier la commande, puis l'exécuter dans un **PowerShell administrateur** sur la cible. Ajouter **`--insecure`** à la ligne d'installation (certificat autosigné du Fleet Server) :

```powershell
.\elastic-agent.exe install --url=https://192.168.X.X:8220 --enrollment-token=XXXX --insecure
```

Répondre `Y`. Résultat attendu : `Elastic Agent has been successfully installed`.

### Installer Sysmon

```powershell
cd C:\Temp
Invoke-WebRequest https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
Expand-Archive Sysmon.zip -DestinationPath .\Sysmon -Force
Invoke-WebRequest https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile .\Sysmon\sysmonconfig.xml
cd .\Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

### Activer l'audit Active Directory

Sans audit, **aucun 4720 ni 4728** n'est généré. Sur le DC, en PowerShell administrateur (noms des sous-catégories d'un Windows en français) :

```powershell
auditpol /set /subcategory:"Gestion des comptes d'utilisateur" /success:enable /failure:enable          # 4720, 4722, 4726…
auditpol /set /subcategory:"Gestion des groupes de sécurité" /success:enable /failure:enable            # 4728, 4732
auditpol /set /subcategory:"Ouvrir la session" /success:enable /failure:enable                          # 4624, 4625
auditpol /set /subcategory:"Validation des informations d'identification" /success:enable /failure:enable  # 4776
gpupdate /force
auditpol /get /category:*
```
---

## 8. Valider la collecte

**Discover**, data view **`logs-*`** :

```text
host.name : "NOM_DE_LA_MACHINE"
```

| Requête KQL | Événements |
|:--|:--|
| `event.code : "1" and event.provider : "Microsoft-Windows-Sysmon"` | Sysmon : création de processus |
| `event.code : ("4720" or "4728")` | Création de compte, ajout à un groupe global |
| `event.code : "4625"` | Échecs de connexion |

---

Pare-feu, si `ufw` est actif :

```bash
sudo ufw allow 5601/tcp   # Kibana
sudo ufw allow 9200/tcp   # Elasticsearch
sudo ufw allow 8220/tcp   # Fleet Server
```

---

## 10. Les fichiers utiles

| Chemin | Contenu |
|:--|:--|
| `/etc/elasticsearch/elasticsearch.yml` | Configuration d'Elasticsearch |
| `/etc/elasticsearch/jvm.options.d/` | Taille du heap |
| `/etc/elasticsearch/certs/` | Certificats TLS |
| `/etc/kibana/kibana.yml` | Configuration de Kibana |
| `/usr/share/elasticsearch/bin/` | Outils : reset-password, enrollment-token |
| `/usr/share/kibana/bin/` | Outils : encryption-keys, verification-code |

---

## 11. Pour aller plus loin

| Fonction | Usage |
|:--|:--|
| **Security → Rules** | Activer les règles Elastic prédéfinies, créer ses règles (*Custom query*, ou *Event Correlation* en **EQL** pour les séquences d'attaque) |
| **Security → Alerts / Cases** | Traiter les alertes et gérer les incidents |
| **KQL** | Recherche dans Discover |
| **ES\|QL**, **EQL** | Requêtes avancées et corrélation |


---

> [!TIP]
> **À retenir**
> - Ordre : **Elasticsearch → Kibana (+ clés de chiffrement) → enrôlement → Fleet Server → agents**.
> - Fleet : sortie sur l'**IP réelle** (pas `localhost`), `--insecure` et `ssl.verification_mode: none` en lab.
> - Pas d'audit AD = pas de **4720 / 4728** : activer la gestion des comptes **et** la gestion des groupes de sécurité.
