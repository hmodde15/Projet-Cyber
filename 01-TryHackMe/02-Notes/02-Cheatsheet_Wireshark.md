# Cheatsheet — Wireshark (et tshark)

**Wireshark** est l'analyseur de paquets de référence : il décode chaque trame, protocole par protocole, et permet de **reconstituer un échange complet** (requête, réponse, fichier transféré). C'est l'outil de **détail** : on y arrive généralement après avoir repéré une piste dans **Brim** (alertes, IP suspecte) ou **NetworkMiner** (hôte, fichier). **tshark** est sa version en ligne de commande, idéale pour extraire des champs en masse.

> [!NOTE]
> Rôle de chaque outil : **Brim** pour savoir **où regarder**, **NetworkMiner** pour **qui** et **quoi**, **Wireshark** pour **le détail exact**.

---

## 1. L'interface

| Zone | Contenu |
|:--|:--|
| **Barre de filtre** | Filtre d'affichage (fond **vert** = syntaxe valide, **rouge** = erreur) |
| **Packet List** (haut) | Une ligne par paquet : n°, temps, source, destination, protocole, info |
| **Packet Details** (milieu) | Les couches décodées (Frame → Ethernet → IP → TCP → HTTP…) |
| **Packet Bytes** (bas) | Les octets bruts en hexadécimal et en ASCII |

| Astuce | Comment |
|:--|:--|
| Afficher l'heure réelle | **View → Time Display Format → Date and Time of Day** |
| Ajouter un champ en colonne | Clic droit sur un champ → **Apply as Column** |
| Filtrer sur une valeur | Clic droit sur un champ → **Apply as Filter → Selected** |
| Aller à un paquet | `Ctrl+G` puis son numéro |
| Marquer un paquet | `Ctrl+M` (puis **File → Export Specified Packets → Marked only**) |
| Commenter un paquet | Clic droit → **Packet Comment** |

---

## 2. Filtres d'affichage

> [!NOTE]
> Les **filtres d'affichage** (`ip.addr == …`) masquent des paquets déjà capturés. Les **filtres de capture** (syntaxe BPF : `host 10.0.0.5`, `port 80`) s'appliquent **avant** l'enregistrement : on ne les utilise pas sur un PCAP existant.

### Opérateurs

| Opérateur | Sens | Exemple |
|:--|:--|:--|
| `==` / `!=` | Égal / différent | `ip.src == 10.0.0.5` |
| `>`, `<`, `>=` | Comparaison | `frame.len > 1000` |
| `&&` / `and` | ET | `ip.dst == 1.2.3.4 && http` |
| `\|\|` / `or` | OU | `http \|\| dns` |
| `!` / `not` | NON | `!arp` |
| `contains` | Contient une chaîne (sensible à la casse) | `http.host contains "evil"` |
| `matches` | Expression régulière (insensible à la casse) | `http.request.uri matches "\\.(exe\|msi\|ps1)$"` |
| `in` | Dans une liste | `tcp.port in {80 443 8080}` |

### Adresses et ports

| Filtre | Effet |
|:--|:--|
| `ip.addr == 10.0.0.5` | Tout le trafic **depuis ou vers** cette IP |
| `ip.src == 10.0.0.5` / `ip.dst == 10.0.0.5` | Source / destination |
| `ip.addr == 10.0.0.0/24` | Un sous-réseau |
| `ip.src == 1.2.3.4 && ip.dst == 10.0.0.5` | Un **sens** précis (serveur → victime) |
| `eth.addr == aa:bb:cc:dd:ee:ff` | Une adresse MAC |
| `tcp.port == 443` / `udp.port == 53` | Un port (source ou destination) |
| `tcp.dstport == 4444` | Port de destination uniquement |

### TCP

| Filtre | Effet |
|:--|:--|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | **SYN** seuls : débuts de connexion, repérage de **scan** |
| `tcp.flags.reset == 1` | **RST** : ports fermés, connexions refusées |
| `tcp.stream eq 14` | Un flux TCP précis |
| `tcp.analysis.flags` | Problèmes TCP (retransmissions, pertes…) |
| `tcp.len > 0` | Paquets qui transportent des données |

### HTTP

| Filtre | Effet |
|:--|:--|
| `http.request` / `http.response` | Requêtes / réponses |
| `http.request.method == "POST"` | Les POST (envoi de données, souvent l'exfiltration) |
| `http.host == "exemple.com"` | Filtrer sur le domaine |
| `http.request.uri contains "login"` | Filtrer sur l'URL |
| `http.user_agent contains "REBOL"` | Filtrer sur le User-Agent |
| `http.response.code == 200` | Réponses réussies |
| `http.content_type contains "msi"` | Type de contenu renvoyé |

### DNS

| Filtre | Effet |
|:--|:--|
| `dns` | Tout le DNS |
| `dns.qry.name contains "evil"` | Requêtes vers un domaine |
| `dns.flags.response == 0` | Les **requêtes** seulement |
| `dns.qry.type == 1` / `== 16` | Type **A** / **TXT** (TXT = tunneling possible) |
| `dns.a == 1.2.3.4` | Réponses qui renvoient cette IP |
| `len(dns.qry.name) > 50` | Noms anormalement longs (exfiltration DNS) |

### TLS (trafic chiffré)

| Filtre | Effet |
|:--|:--|
| `tls.handshake.type == 1` | **Client Hello** |
| `tls.handshake.extensions_server_name` | Le **SNI** : le domaine visé, lisible même en HTTPS |
| `tls.handshake.extensions_server_name contains "evil"` | Filtrer sur le SNI |

### Windows et réseau local

| Filtre | Effet |
|:--|:--|
| `smb2` | Partages de fichiers SMB |
| `kerberos.CNameString` | Comptes utilisateurs Kerberos |
| `dhcp.option.hostname` | **Nom d'hôte** annoncé en DHCP |
| `nbns` | Noms NetBIOS |
| `arp.duplicate-address-detected` | **ARP spoofing** (deux MAC pour une IP) |
| `icmp` | Ping, tunneling ICMP |

### Chercher partout

| Filtre | Effet |
|:--|:--|
| `frame contains "password"` | Chaîne n'importe où dans le paquet |
| `frame matches "(?i)cmd\\.exe"` | Regex insensible à la casse |

---

## 3. Les fonctions d'investigation

### Suivre un échange

| Action | Résultat |
|:--|:--|
| Clic droit → **Follow → TCP Stream** | Toute la conversation dans l'ordre (client en **rouge**, serveur en **bleu**) |
| **Follow → HTTP Stream** | Idem, avec le HTTP décodé (gzip, chunked) |
| Champ **Find** dans la fenêtre Follow | Chercher une chaîne dans l'échange (ex. `C:\`) |
| **Show data as** | ASCII, Hex Dump, Raw (pour **Save as…** un fichier brut) |

### Chercher dans les paquets

**Edit → Find Packet** (`Ctrl+F`) :

| Paramètre | Choix |
|:--|:--|
| Type | **Display filter**, **Hex value**, **String**, Regex |
| Où chercher (avec String) | **Packet list**, **Packet details** ou **Packet bytes** |

> [!TIP]
> Pour trouver un chemin Windows dans un fichier transféré (MSI, script) : **String** + **Packet bytes** + `C:\`. Méthode utilisée dans **Warzone 1**.

### Extraire des fichiers

| Menu | Protocoles |
|:--|:--|
| **File → Export Objects → HTTP** | Fichiers téléchargés en HTTP |
| **File → Export Objects → SMB** | Fichiers copiés via partages Windows |
| **File → Export Objects → TFTP / IMF / DICOM** | Autres protocoles (IMF = e-mails) |

> [!WARNING]
> Les fichiers exportés sont **réellement écrits sur le disque**. Si c'est un malware : **VM d'analyse uniquement**, et **ne jamais l'exécuter**. On calcule son hash (`sha256sum`) pour VirusTotal.

### Le menu Statistics

| Menu | Usage |
|:--|:--|
| **Capture File Properties** | Durée, nombre de paquets, dates de début et de fin |
| **Protocol Hierarchy** | Répartition des protocoles : un protocole inattendu saute aux yeux |
| **Conversations** | Qui parle à qui, volumes échangés (onglets IPv4, TCP, UDP) |
| **Endpoints** | Liste des hôtes, triables par volume |
| **Resolved Addresses** | Correspondances IP ↔ noms de domaine |
| **HTTP → Requests** | Toutes les URL demandées, regroupées par hôte |
| **DNS** | Statistiques des requêtes DNS |
| **I/O Graphs** | Activité dans le temps : un **beaconing** régulier forme un motif |

> [!TIP]
> Premier réflexe sur un PCAP inconnu : **Capture File Properties**, **Protocol Hierarchy**, puis **Conversations** triées par octets.

---

## 4. Rappel HTTP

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
> Un GET peut aussi **envoyer** des données encodées dans l'URL (`?x=<Base64>`), comme dans Tempest et Warzone 1.

| Code | Catégorie |
|:--|:--|
| 2xx | Succès (`200 OK`) |
| 3xx | Redirection (`301`, `302`) |
| 4xx | Erreur client (`403`, `404`) |
| 5xx | Erreur serveur (`500`) |

---

## 5. Repérer une attaque

| Ce qu'on cherche | Filtre / méthode |
|:--|:--|
| **Scan SYN** (Nmap `-sS`) | `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size <= 1024` + beaucoup de ports pour une même source |
| **Scan TCP Connect** (Nmap `-sT`) | `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size > 1024` |
| **ARP spoofing / MITM** | `arp.duplicate-address-detected` ou `arp.opcode == 2` en masse |
| **Téléchargement d'un payload** | `http.request.uri matches "\\.(exe\|dll\|msi\|ps1\|hta)$"` |
| **Beaconing C2** | Mêmes requêtes à intervalles réguliers (**I/O Graphs**, colonne Time) |
| **Exfiltration DNS** | `len(dns.qry.name) > 50`, sous-domaines en hex ou Base64 |
| **Tunneling ICMP** | `icmp && data.len > 64` |
| **Identifiants en clair** | `ftp.request.command == "PASS"`, `http.authorization`, `pop`, `imap` |

---

## 6. tshark

| Option | Rôle |
|:--|:--|
| `-r capture.pcapng` | Lire une capture |
| `-Y "filtre"` | Filtre d'affichage (même syntaxe que Wireshark) |
| `-T fields` | Sortie en champs bruts |
| `-e champ` | Champ à afficher (avec `-T fields`) |
| `-c N` | Limiter à N paquets |
| `-q -z <stat>` | Statistiques (`conv,ip`, `http,tree`, `io,phs`) |
| `--export-objects http,dossier/` | Extraire les fichiers HTTP |

```bash
# Résumé de la capture
tshark -r capture.pcapng

# HTTP vers un hôte
tshark -r capture.pcapng -Y "http && ip.dst == 1.2.3.4"

# Noms de domaine demandés
tshark -r capture.pcapng -Y "dns" -T fields -e dns.qry.name

# URL HTTP demandées
tshark -r capture.pcapng -Y "http.request" -T fields -e http.host -e http.request.uri

# SNI des connexions HTTPS
tshark -r capture.pcapng -Y "tls.handshake.type == 1" -T fields -e ip.dst -e tls.handshake.extensions_server_name

# Conversations IP et hiérarchie des protocoles
tshark -r capture.pcapng -q -z conv,ip
tshark -r capture.pcapng -q -z io,phs

# Extraire les fichiers HTTP
tshark -r capture.pcapng --export-objects http,export/
```

---

## 7. Traitement de texte

| Commande | Rôle |
|:--|:--|
| `sort -u` | Trie et supprime les doublons (**change l'ordre**) |
| `sort \| uniq -c \| sort -rn` | Compte les occurrences, les plus fréquentes en premier |
| `awk '!seen[$0]++'` | Supprime les doublons **en gardant l'ordre** |
| `cut -d'.' -f1` | Garde le premier champ, découpé sur `.` |
| `tr -d '\n'` | Supprime les retours à la ligne |
| `grep 'motif$'` | Lignes qui **finissent** par le motif |
| `grep -i` | Recherche insensible à la casse |

---

## 8. Décodage

| Encodage | Comment le reconnaître | Décoder |
|:--|:--|:--|
| **Hexadécimal** | Uniquement `0-9` et `A-F` | `xxd -r -p` |
| **Base64** | `A-Z a-z 0-9 + /`, souvent terminé par `=` | `base64 -d` |
| **Base64 UTF-16LE** (PowerShell `-EncodedCommand`) | Base64 qui donne des octets nuls une fois décodé | `base64 -d \| iconv -f UTF-16LE -t UTF-8` |
| **URL encoding** | `%20`, `%3D`… | CyberChef → *URL Decode* |

```bash
file fichier.bin                    # type réel du fichier (archive, kdbx, image…)
xxd fichier.bin | head              # premiers octets (magic bytes)
sha256sum fichier.bin               # hash pour VirusTotal
```

| Magic bytes | Type |
|:--|:--|
| `4D 5A` (`MZ`) | Exécutable Windows (EXE, DLL) |
| `D0 CF 11 E0` | Document OLE : ancien Office, **MSI** |
| `50 4B 03 04` (`PK`) | ZIP, et Office moderne (docx, xlsx) |
| `25 50 44 46` (`%PDF`) | PDF |
| `7F 45 4C 46` (`.ELF`) | Exécutable Linux |

---

## 9. Cas pratique : reconstituer une exfiltration DNS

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

## 10. La démarche type

| # | Étape | Où |
|:-:|:--|:--|
| 1 | Que contient la capture (durée, protocoles) ? | **Capture File Properties**, **Protocol Hierarchy** |
| 2 | Qui parle à qui, et combien ? | **Conversations**, **Endpoints** |
| 3 | Quels domaines sont contactés ? | `dns`, **Resolved Addresses**, SNI TLS |
| 4 | Qu'est-ce qui a été demandé en HTTP ? | **Statistics → HTTP → Requests** |
| 5 | Que contient l'échange suspect ? | **Follow → TCP / HTTP Stream** |
| 6 | Quels fichiers ont été transférés ? | **Export Objects** → hash → **VirusTotal** |
| 7 | Quelles données sont parties ? | POST, paramètres d'URL, DNS → décodage |

---

> [!TIP]
> **À retenir**
> - Filtres clés : `ip.addr`, `http.request`, `dns.qry.name contains`, `tls.handshake.extensions_server_name`.
> - **Follow Stream** pour lire un échange, **Export Objects** pour récupérer un fichier, **Find Packet** (String + Packet bytes) pour une chaîne précise.
> - Le menu **Statistics** donne la vue d'ensemble avant de plonger dans les paquets.
> - **GET** = le malware reçoit, **POST** = il envoie, sauf si les données passent dans l'URL.
