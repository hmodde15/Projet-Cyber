# Boogeyman 1 — 3. Analyse du trafic réseau

Les logs PowerShell ont révélé l'impact : l'attaquant a **lu et exfiltré deux fichiers sensibles**, et l'on connaît ses **domaines**, ses **ports** et son **outil d'exfiltration**. Il reste à exploiter la **capture réseau** : elle contient **toutes les commandes et leurs résultats**, ce qui permet de récupérer le contenu exact des données volées.

---

## 1. Guide d'investigation

| Conseil | Détail |
|:--|:--|
| Partir des **domaines et ports** découverts | `files.bpakcaging.xyz`, `cdn.bpakcaging.xyz`, IP `167.71.211.113` |
| Utiliser **Follow Stream** sur les commandes notables | La capture contient commandes et sorties |
| Reconstituer les données exfiltrées | En reproduisant l'**encodage** vu dans les logs PowerShell |

---

## 2. Questions

### Question 1 — Quel logiciel héberge le serveur de fichiers de l'attaquant ?

**Méthode** : filtre Wireshark `ip.addr == 167.71.211.113 && http`, puis lecture de l'en-tête **`Server`** des réponses.

![Trafic HTTP vers le serveur de fichiers](00-Images/domain1.png)

| Requête | Rôle |
|:--|:--|
| `GET /update` | Le stager récupère le **stage 2** |
| `GET /sb.exe` | Téléchargement d'un **exécutable** (Seatbelt) |
| `GET /sq3.exe` | Téléchargement de **sqlite3**, pour lire une base locale |

Ce serveur ne fait que **servir des fichiers** : les résultats et l'exfiltration partent ailleurs.

**Réponse** : `python` (le serveur est un simple serveur HTTP Python)

### Question 2 — Quelle méthode HTTP le C2 utilise-t-il pour recevoir les résultats des commandes ?

**Méthode** : filtre `http.host contains "bpakcaging.xyz"`.

| Méthode | Usage | Où sont les données |
|:--|:--|:--|
| **GET** | Récupérer une ressource | Dans l'URL |
| **POST** | **Envoyer des données** au serveur | Dans le **corps** de la requête |
| PUT | Créer ou remplacer une ressource | Corps |
| DELETE | Supprimer une ressource | |
| HEAD | Comme GET, sans corps de réponse | |
| OPTIONS | Lister les méthodes autorisées | |

**Réponse** : `POST`

### Question 3 — Quel protocole sert à l'exfiltration ?

**Méthode** : l'outil d'exfiltration est **`nslookup`**, et la capture montre un **volume important de requêtes DNS**.

**Réponse** : `DNS`

### Question 4 — Quel est le mot de passe du fichier exfiltré ?

**Méthode** :

| Étape | Action |
|:-:|:--|
| 1 | Filtre `http contains "sq3"` pour trouver l'exécution de `sq3.exe` |
| 2 | Ouvrir la requête **POST** suivante, qui contient le **résultat** de la commande |
| 3 | Décoder ce résultat dans **CyberChef** |

![Requêtes liées à sq3.exe](00-Images/httpsq3.png)

![Commande sq3.exe envoyée par le C2](00-Images/get.png)

![Résultat renvoyé en POST](00-Images/post1.png)

![Décodage du résultat dans CyberChef](00-Images/cybersq3.png)

**Réponse** : `%p9^3!lL^Mz47E2GaT^y`

> [!WARNING]
> Le **mot de passe maître** du coffre KeePass se trouvait dans les **notes Sticky Notes** de Julianne.

### Question 5 — Quel numéro de carte bancaire contient le fichier exfiltré ?

**Méthode** : reconstituer le fichier `.kdbx` à partir des requêtes DNS, puis l'ouvrir avec le mot de passe.

```bash
# 1. Extraire les noms de domaine interrogés vers le serveur de l'attaquant, sans doublons
tshark -r capture.pcapng -Y "dns && ip.dst == 167.71.211.113" -T fields -e dns.qry.name | awk '!seen[$0]++' > dns.txt

# 2. Garder le sous-domaine (les données en hex), les concaténer et les reconvertir en binaire
grep '\.bpakcaging\.xyz$' dns.txt | cut -d'.' -f1 | tr -d '\n' | xxd -r -p > dns.kdbx

# 3. Ouvrir le coffre
keepass2 dns.kdbx
```

| Commande | Rôle |
|:--|:--|
| `tshark -Y "dns && ip.dst == …" -T fields -e dns.qry.name` | Extrait les noms de domaine des requêtes DNS envoyées à l'attaquant |
| `awk '!seen[$0]++'` | Supprime les doublons en gardant l'ordre |
| `cut -d'.' -f1` | Garde le **premier label**, qui contient un morceau de données en hex |
| `tr -d '\n'` | Recolle les morceaux |
| `xxd -r -p` | Reconvertit l'**hexadécimal en binaire** |

![Reconstitution du fichier avec xxd](00-Images/xxd.png)

![Le coffre KeePass ouvert](00-Images/basekeepass.png)

**Réponse** : `4024007128269551`

---

> [!TIP]
> **À retenir**
> - Deux infrastructures : un **serveur de fichiers** (HTTP Python, en GET) et un **C2** qui reçoit les résultats en **POST**.
> - L'exfiltration **DNS** se reconstitue avec **`tshark`** + **`xxd -r -p`** : chaque sous-domaine est un morceau de fichier en hex.
> - Le mot de passe du coffre, trouvé dans Sticky Notes, rend la fuite **totale**.
