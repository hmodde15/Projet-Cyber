# Cheatsheet — Analyse réseau (Wireshark, tshark, HTTP)

L'analyse d'une capture réseau permet de voir **qui parle à qui**, **avec quel protocole** et **ce qui a été échangé** : téléchargement d'outils, communications C2, exfiltration. Cette fiche regroupe les filtres Wireshark, les commandes tshark et les techniques de décodage utilisées en investigation.

---

## 1. Filtres d'affichage Wireshark

> [!NOTE]
> Les **filtres d'affichage** se tapent dans la barre de filtre (fond vert = syntaxe valide). Ils sont différents des **filtres de capture**, appliqués avant l'enregistrement.

### Par adresse

| Filtre | Effet |
|:--|:--|
| `ip.addr == 10.0.0.5` | Tout le trafic **depuis ou vers** cette IP |
| `ip.src == 10.0.0.5` | Trafic dont c'est la **source** |
| `ip.dst == 10.0.0.5` | Trafic dont c'est la **destination** |
| `ip.addr == 10.0.0.0/24` | Tout un sous-réseau |

### Par protocole et port

| Filtre | Effet |
|:--|:--|
| `http`, `dns`, `tcp`, `udp` | Un protocole |
| `tcp.port == 443` | Un port TCP (source ou destination) |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Les **SYN** seuls : débuts de connexion, utiles pour repérer un scan |

### Opérateurs

| Opérateur | Sens | Exemple |
|:--|:--|:--|
| `&&` | ET | `ip.dst == 1.2.3.4 && http` |
| `\|\|` | OU | `http \|\| dns` |
| `!` ou `not` | NON | `!arp` |
| `contains` | Contient une chaîne | `http.host contains "bpak"` |

### HTTP

| Filtre | Effet |
|:--|:--|
| `http.request` | Toutes les requêtes |
| `http.response` | Toutes les réponses |
| `http.request.method == "GET"` | Les GET |
| `http.request.method == "POST"` | Les POST (envoi de données, souvent l'exfiltration) |
| `http.request.uri contains "login"` | Filtrer sur l'URL |
| `http.host == "exemple.com"` | Filtrer sur le domaine |

### DNS

| Filtre | Effet |
|:--|:--|
| `dns.qry.name contains "bpak"` | Requêtes vers un domaine |
| `dns.flags.response == 0` | Les **requêtes** seulement (pas les réponses) |
| `dns.qry.type == 1` | Requêtes de type **A** |

### Suivre un échange

| Action | Résultat |
|:--|:--|
| Clic droit → **Follow → TCP / HTTP Stream** | Toute la conversation (requête + réponse) dans l'ordre |
| **File → Export Objects → HTTP** | Récupère les fichiers transférés |

---

## 2. Rappel HTTP

| Méthode | Usage | Où sont les données |
|:--|:--|:--|
| **GET** | Récupérer une ressource | Dans l'**URL** |
| **POST** | Envoyer des données | Dans le **corps** |
| PUT | Créer ou remplacer une ressource | Corps |
| DELETE | Supprimer une ressource | URL |
| HEAD | Comme GET, sans corps de réponse | |
| OPTIONS | Lister les méthodes autorisées | |

> [!IMPORTANT]
> **GET vers un C2** : le malware **reçoit** (commande, payload, outil).
> **POST vers un C2** : le malware **envoie** (résultat, fichier exfiltré).

| Code | Catégorie |
|:--|:--|
| 2xx | Succès (`200 OK`) |
| 3xx | Redirection (`301`, `302`) |
| 4xx | Erreur client (`403`, `404`) |
| 5xx | Erreur serveur (`500`) |

---

## 3. tshark

| Option | Rôle |
|:--|:--|
| `-r capture.pcapng` | Lire une capture |
| `-Y "filtre"` | Filtre d'affichage (même syntaxe que Wireshark) |
| `-T fields` | Sortie en champs bruts |
| `-e champ` | Champ à afficher (avec `-T fields`) |
| `-c N` | Limiter à N paquets |
| `-q` | Mode silencieux (avec les statistiques) |

```bash
# Résumé de la capture
tshark -r capture.pcapng

# HTTP vers un hôte
tshark -r capture.pcapng -Y "http && ip.dst == 1.2.3.4"

# Noms de domaine demandés
tshark -r capture.pcapng -Y "dns" -T fields -e dns.qry.name

# URL HTTP demandées
tshark -r capture.pcapng -Y "http.request" -T fields -e http.host -e http.request.uri

# Plusieurs champs
tshark -r capture.pcapng -T fields -e ip.src -e ip.dst -e tcp.port
```

---

## 4. Traitement de texte

| Commande | Rôle |
|:--|:--|
| `sort -u` | Trie et supprime les doublons (**change l'ordre**) |
| `awk '!seen[$0]++'` | Supprime les doublons **en gardant l'ordre** |
| `cut -d'.' -f1` | Garde le premier champ, découpé sur `.` |
| `tr -d '\n'` | Supprime les retours à la ligne |
| `grep 'motif$'` | Lignes qui **finissent** par le motif |
| `grep -i` | Recherche insensible à la casse |

---

## 5. Décodage

| Encodage | Comment le reconnaître | Décoder |
|:--|:--|:--|
| **Hexadécimal** | Uniquement `0-9` et `A-F` | `xxd -r -p` |
| **Base64** | `A-Z a-z 0-9 + /`, souvent terminé par `=` | `base64 -d` |
| **Base64 UTF-16LE** (PowerShell `-EncodedCommand`) | Base64 qui donne des octets nuls une fois décodé | `base64 -d \| iconv -f UTF-16LE -t UTF-8` |

```bash
file fichier.bin                    # type réel du fichier (archive, kdbx, image…)
xxd fichier.bin | head              # premiers octets (magic bytes)
```

---

## 6. Cas pratique : reconstituer une exfiltration DNS

Les données volées sont encodées en **hex** et envoyées dans des **sous-domaines** DNS (vu dans Boogeyman 1).

```bash
# 1. Requêtes DNS vers le serveur de l'attaquant, sans doublons, dans l'ordre
tshark -r capture.pcapng -Y "dns && ip.dst == <IP_C2>" -T fields -e dns.qry.name \
  | awk '!seen[$0]++' > exfil.txt

# 2. Garder la partie hex, la recoller et la reconvertir en binaire
grep '\.domaine\.xyz$' exfil.txt | cut -d'.' -f1 | tr -d '\n' | xxd -r -p > fichier_vole.bin

# 3. Identifier le fichier reconstitué
file fichier_vole.bin
```

> [!WARNING]
> Le **mot de passe** d'une archive ou d'un coffre reconstitué n'est pas dans le fichier : il faut le chercher ailleurs (logs PowerShell, commandes de l'attaquant).

---

> [!TIP]
> **À retenir**
> - Filtres clés : `ip.addr`, `http.request`, `dns.qry.name contains`, et **Follow Stream** pour lire un échange.
> - **GET** = le malware reçoit, **POST** = il envoie.
> - `tshark -T fields -e` + `awk`, `cut`, `tr`, `xxd -r -p` suffisent pour reconstituer une exfiltration.
