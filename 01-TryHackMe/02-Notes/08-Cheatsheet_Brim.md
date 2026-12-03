# Cheatsheet — Brim / Zui (analyse de PCAP par les logs)

**Brim** (renommé **Zui** en 2023) transforme un PCAP en **logs Zeek** et en **alertes Suricata**, puis permet de les interroger avec un langage de requête. On ne lit plus des milliers de paquets : on interroge des logs déjà structurés (connexions, DNS, HTTP, fichiers…). C'est l'outil de **vue d'ensemble** : on l'ouvre en premier pour savoir **où regarder**, avant de creuser dans Wireshark.

> [!NOTE]
> Brim n'est **pas** un outil de lecture paquet par paquet. Pour le détail d'un échange, on bascule vers **Wireshark** (bouton **Packets** sur une connexion).

---

## 1. Quand l'utiliser

| Outil | Vue | Question à laquelle il répond |
|:--|:--|:--|
| **Brim** | Logs Zeek + alertes Suricata | « Qu'est-ce qui cloche dans ce PCAP ? » |
| **NetworkMiner** | Par machine, fichiers extraits | « Qui est cette machine, qu'a-t-elle échangé ? » |
| **Wireshark** | Paquet par paquet | « Que s'est-il passé exactement dans cet échange ? » |

| Atout de Brim | Limite |
|:--|:--|
| Rapide sur les **gros PCAP** | Pas de lecture brute des paquets |
| Alertes **Suricata** intégrées | Dépend des règles Suricata embarquées |
| Requêtes, agrégations, tris | Syntaxe propre à apprendre |

---

## 2. L'interface

| Élément | Rôle |
|:--|:--|
| **Pools** | Les PCAP / logs importés (glisser-déposer un PCAP pour le charger) |
| **Queries** (panneau gauche) | Requêtes prédéfinies : *Activity Overview*, *Suricata Alerts*, *HTTP Requests*, *File Activity*… |
| **Histogramme** | Répartition des événements dans le temps : un pic = activité à regarder |
| **Barre de requête** | Là où on tape les filtres |
| **Clic droit sur une valeur** | *Filter == value*, *Pivot to logs*, *Count by field* |
| **Bouton Packets** | Ouvre la connexion sélectionnée dans **Wireshark** |

> [!TIP]
> Premier réflexe sur un PCAP inconnu : lancer les requêtes prédéfinies **Activity Overview** puis **Suricata Alerts by Category**.

---

## 3. Syntaxe de base

| Élément | Sens | Exemple |
|:--|:--|:--|
| `_path=="xxx"` | Choisir le **type de log** Zeek | `_path=="dns"` |
| `champ==valeur` | Filtrer sur un champ | `id.resp_p==4444` |
| `"texte"` ou texte libre | Recherche dans tous les champs | `"evil.xyz"` |
| `and`, `or`, `not` | Opérateurs logiques | `_path=="http" and method=="POST"` |
| `\|` | Enchaîner les opérateurs (pipe) | `_path=="dns" \| count() by query` |

| Opérateur | Rôle |
|:--|:--|
| `cut a, b, c` | N'afficher que ces champs |
| `count() by champ` | Compter par valeur |
| `sort champ` / `sort -r champ` | Trier (croissant / **décroissant**) |
| `uniq` / `uniq -c` | Supprimer les doublons / les compter |
| `head N` / `tail N` | Les N premiers / derniers résultats |
| `put x := a + b` | Créer un champ calculé |

> [!WARNING]
> Le champ de comptage n'a pas le même nom selon l'opérateur : **`count`** après `count() by …`, mais **`_uniq`** après `uniq -c`. Après `uniq -c`, écrire `sort -r _uniq` (ou `sort -r` sans champ) ; `sort -r count` renvoie *Sort field count not present in input*.

### Les types de logs Zeek (`_path`)

| `_path` | Contenu | Champs utiles |
|:--|:--|:--|
| `conn` | Toutes les connexions | `id.orig_h`, `id.resp_h`, `id.resp_p`, `proto`, `duration`, `orig_bytes`, `resp_bytes`, `conn_state` |
| `dns` | Requêtes DNS | `query`, `qtype_name`, `answers` |
| `http` | Requêtes HTTP | `method`, `host`, `uri`, `user_agent`, `status_code` |
| `files` | Fichiers transférés | `filename`, `mime_type`, `md5`, `sha1` |
| `ssl` | Sessions TLS | `server_name` (SNI), `version` |
| `x509` | Certificats | `certificate.subject`, `certificate.issuer` |
| `smb_mapping`, `smb_files`, `dce_rpc` | Partages et activité SMB / RPC | `path`, `share_type`, `name`, `operation` |
| `ntlm`, `kerberos` | Authentification | `username`, `domainname`, `client` |
| `dhcp` | Baux DHCP | `host_name`, `client_addr`, `mac` |
| `weird` | Anomalies protocolaires détectées par Zeek | `name` |

> [!NOTE]
> Les alertes **Suricata** ne sont pas un `_path` : on les filtre avec **`event_type=="alert"`**. Champs : `src_ip`, `dest_ip`, `dest_port`, `alert.signature`, `alert.category`, `alert.severity`.

---

## 4. Requêtes utiles

### Vue d'ensemble

```text
# Répartition des types de logs
count() by _path | sort -r

# Communications uniques (qui parle à qui, sur quel port)
_path=="conn" | cut id.orig_h, id.resp_h, id.resp_p | sort | uniq

# Paires d'hôtes les plus bavardes
_path=="conn" | cut id.orig_h, id.resp_h | sort | uniq -c | sort -r

# Ports de destination les plus utilisés
_path=="conn" | count() by id.resp_p | sort -r count
```

#### Exemple : lire le résultat de `count() by _path | sort -r`

![Répartition des logs Zeek dans Brim](00-Images/brim_count_by_path.png)

PCAP de 24,8 Ko couvrant 5 minutes : petit, mais avec de l'activité variée.

| `_path` | Nombre | Ce que ça indique |
|:--|:-:|:--|
| `conn` | 72 | 72 connexions au total : c'est la base, tous les autres logs en découlent |
| `files` | 41 | **Beaucoup de fichiers transférés** pour 72 connexions : premier endroit à creuser (`_path=="files"` → noms, types MIME, hashs) |
| `http` | 32 | Trafic web **en clair** : les URL, hôtes et User-Agents sont lisibles |
| `dce_rpc` | 19 | Appels **RPC Windows** : machines Windows sur le réseau, et piste possible de mouvement latéral ou d'exécution à distance |
| `dns` | 15 | Domaines résolus : à croiser avec `http` et `ssl` |
| `ssl` | 12 | Sessions **TLS** : contenu chiffré, mais le **SNI** (`server_name`) donne le domaine |
| `x509` | 9 | Certificats vus pendant les sessions TLS : un certificat **auto-signé** est suspect |
| `stats` | 3 | Statistiques internes de Zeek : sans intérêt pour l'enquête |
| `capture_loss` | 1 | Indique si Zeek a perdu des paquets : à vérifier pour savoir si la capture est **fiable** |
| `weird` | 1 | Une **anomalie protocolaire** relevée par Zeek : à regarder, souvent rapide |
| `notice` | 1 | Un événement que **Zeek juge notable** (certificat invalide, scan…) : à lire en priorité |

> [!TIP]
> Ordre de lecture conseillé sur ce résultat : **`notice`** et **`weird`** (1 ligne chacun, lus en quelques secondes), puis les **alertes Suricata**, puis **`files`** et **`http`**. Les gros volumes (`conn`) ne servent qu'à **contextualiser** ce qu'on a trouvé.

> [!NOTE]
> Les alertes Suricata ne sont pas un `_path` Zeek : ce comptage ne permet pas de les voir. Il faut les chercher à part avec `event_type=="alert"`.

### Alertes Suricata

```text
# Signatures déclenchées, les plus fréquentes en premier
event_type=="alert" | cut alert.signature | sort | uniq -c | sort -r

# Par sévérité et catégorie
event_type=="alert" | count() by alert.severity, alert.category | sort count

# Qui déclenche les alertes, vers qui
event_type=="alert" | cut src_ip, dest_ip, dest_port, alert.signature | sort | uniq
```

> [!IMPORTANT]
> Dans Suricata, **`alert.severity`** : **1 = la plus grave**, 3 = la moins grave (l'inverse de l'intuition).

### DNS

```text
# Domaines les plus demandés
_path=="dns" | count() by query | sort -r

# Requêtes vers un domaine suspect
_path=="dns" "evil.xyz" | cut ts, id.orig_h, query, answers
```

### HTTP

```text
# Toutes les requêtes HTTP lisibles
_path=="http" | cut ts, id.orig_h, id.resp_h, id.resp_p, method, host, uri | uniq

# Requêtes vers un domaine, dans l'ordre chronologique
_path=="http" "evil.xyz" | cut ts, host, uri | sort ts

# POST (envoi de données / exfiltration)
_path=="http" method=="POST" | cut ts, host, uri, request_body_len

# User-Agents (un UA inhabituel = outil ou malware)
_path=="http" | cut user_agent | sort | uniq -c
```

### Fichiers

```text
# Fichiers transférés, avec leurs hashs (à passer dans VirusTotal)
_path=="files" filename!=null | cut ts, filename, mime_type, md5, sha1

# Exécutables uniquement
_path=="files" mime_type=="application/x-dosexec"
```

### TLS / C2 chiffré

```text
# Noms de serveurs contactés en HTTPS
_path=="ssl" | cut id.orig_h, id.resp_h, server_name | sort | uniq

# Émetteurs de certificats (auto-signé = suspect)
_path=="x509" | cut certificate.subject, certificate.issuer | uniq
```

### Mouvements latéraux et authentification

```text
# Activité SMB / RPC
_path=="dce_rpc" or _path=="smb_mapping" or _path=="smb_files"

# Partages de fichiers montés
_path=="smb_mapping" share_type=="DISK"

# Comptes utilisés
_path=="ntlm" | cut id.orig_h, username, domainname, hostname
_path=="kerberos" | cut client, service
```

### Identifier les machines

```text
# Nom d'hôte et MAC par adresse IP
_path=="dhcp" | cut client_addr, host_name, mac | uniq
```

---

## 5. Repérer un C2 ou une exfiltration

| Indice | Requête |
|:--|:--|
| **Beaconing** (connexions régulières vers la même IP) | `_path=="conn" \| cut id.orig_h, id.resp_h, id.resp_p \| sort \| uniq -c \| sort -r` |
| **Connexions longues** | `_path=="conn" \| sort -r duration \| head 10` |
| **Gros volumes sortants** (exfiltration) | `_path=="conn" \| put total_bytes := orig_bytes + resp_bytes \| sort -r total_bytes \| cut uid, id, orig_bytes, resp_bytes, total_bytes` |
| **Port inhabituel** | `_path=="conn" id.resp_p==4444` |
| **Exfiltration DNS** (beaucoup de sous-domaines) | `_path=="dns" \| count() by query \| sort -r` |
| **Outils d'attaque** | `_path=="http" \| cut user_agent \| sort \| uniq -c` |

> [!TIP]
> Un **`uid`** relie une connexion à tous ses logs (http, files, ssl…). Clic droit → **Pivot to logs** pour tout voir d'un coup.

---

## 6. La démarche type

| # | Étape | Requête / action |
|:-:|:--|:--|
| 1 | Quels logs sont présents ? | `count() by _path \| sort -r` |
| 2 | Quelles alertes sont levées ? | `event_type=="alert" \| cut alert.signature \| sort \| uniq -c \| sort -r` |
| 3 | Quelle IP interne est concernée, vers quelle IP externe ? | `event_type=="alert" \| cut src_ip, dest_ip, dest_port \| uniq` |
| 4 | Quels domaines sont liés ? | `_path=="dns"` / `_path=="ssl"` sur l'IP |
| 5 | Qu'a-t-elle téléchargé ou envoyé ? | `_path=="http"` / `_path=="files"` |
| 6 | Les fichiers sont-ils connus ? | `md5` / `sha1` dans **VirusTotal** |
| 7 | Confirmer le détail | Bouton **Packets** → **Wireshark** |

> [!WARNING]
> Une IOC trouvée dans un exercice (IP, domaine) se **défange** avant d'être rapportée : `1[.]2[.]3[.]4`, `evil[.]xyz` (CyberChef → *Defang URL / IP Addresses*).

---

> [!TIP]
> **À retenir**
> - Brim = **logs Zeek + alertes Suricata** : on l'ouvre en premier pour savoir où regarder.
> - `_path=="..."` choisit le log, `event_type=="alert"` donne les alertes Suricata.
> - Combo clé : **`cut` + `sort` + `uniq -c` + `sort -r`** pour faire ressortir ce qui est fréquent (ou rare).
> - Le détail d'un échange se lit dans **Wireshark** (bouton **Packets**).
