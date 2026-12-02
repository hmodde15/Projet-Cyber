# Cheatsheet — NetworkMiner (forensic réseau par machine)

**NetworkMiner** est un outil de **forensic réseau** (NFAT) pour Windows qui analyse un PCAP **par machine** plutôt que par paquet. Il reconstitue automatiquement les **hôtes** (OS, nom, MAC, ports), les **fichiers** et **images** transférés, les **identifiants** en clair et les **sessions**. C'est l'outil le plus rapide pour répondre à « qui est cette machine » et « qu'a-t-elle échangé », et pour **extraire des fichiers** sans manipulation.

> [!NOTE]
> NetworkMiner est **passif** : il ne génère aucun trafic. Il peut aussi capturer en direct (droits administrateur requis), mais en SOC on l'utilise surtout sur des **PCAP**.

---

## 1. Quand l'utiliser

| Outil | Vue | Question à laquelle il répond |
|:--|:--|:--|
| **Brim** | Logs Zeek + alertes Suricata | « Qu'est-ce qui cloche dans ce PCAP ? » |
| **NetworkMiner** | Par machine, fichiers extraits | « Qui est cette machine, qu'a-t-elle échangé ? » |
| **Wireshark** | Paquet par paquet | « Que s'est-il passé exactement dans cet échange ? » |

| Atout de NetworkMiner | Limite |
|:--|:--|
| Vue **par hôte** immédiate (OS, nom, MAC) | Peu adapté aux **très gros PCAP** |
| **Extraction automatique** des fichiers et images | Pas de filtres avancés comme Wireshark |
| Récupère les **identifiants** et hashs | Pas d'alertes de détection (pas d'IDS) |
| Aucune requête à écrire | Version gratuite limitée par rapport à la version Pro |

---

## 2. Charger un PCAP

| Action | Résultat |
|:--|:--|
| **File → Open** ou glisser-déposer | Charge un `.pcap` / `.pcapng` |
| **Case Panel** (à droite) | Liste des PCAP chargés : on peut en **combiner plusieurs** |
| Clic droit dans le Case Panel → **Show Metadata** | Infos sur le PCAP (taille, nombre de paquets, période) |
| **Tools → Delete Captured Data** | Vide l'analyse pour repartir de zéro |

> [!WARNING]
> Les fichiers extraits sont **réellement écrits sur le disque** dans le dossier `AssembledFiles` de NetworkMiner. Si le PCAP contient un malware, il se retrouve sur la machine : à faire **uniquement dans une VM d'analyse**, et **ne jamais exécuter** ce qui est extrait.

---

## 3. Les onglets

| Onglet | Ce qu'il contient | Usage SOC |
|:--|:--|:--|
| **Hosts** | Chaque machine vue dans la capture | Identifier victime et attaquant |
| **Sessions** | Les connexions TCP (client, serveur, ports, heure de début) | Voir qui a initié quoi |
| **DNS** | Requêtes et réponses DNS | Domaines contactés |
| **Files** | Fichiers reconstitués depuis le trafic | Récupérer un payload, son **hash** |
| **Images** | Aperçu des images transférées | Repérer un contenu visuel (phishing, capture d'écran) |
| **Messages** | E-mails, chats (SMTP, POP3, IMAP…) | Lire un mail de phishing |
| **Credentials** | Identifiants et hashs capturés | Comptes compromis |
| **Parameters** | Paramètres extraits (HTTP, DHCP, formulaires…) | Données envoyées par la victime |
| **Keywords** | Recherche de mots-clés dans les paquets | Chercher un IOC précis |
| **Anomalies** | Comportements anormaux détectés | Pistes à vérifier |
| **Frames** (selon version) | Liste des trames | Retrouver le numéro de paquet |

### Onglet Hosts : ce qu'on trouve par machine

| Information | Intérêt |
|:--|:--|
| **IP** et **MAC** | Identifier la machine |
| **NIC Vendor** | Fabricant de la carte réseau (déduit de la MAC) |
| **Hostname** | Nom de la machine (DHCP, NetBIOS, HTTP…) |
| **OS** | Système déduit par **fingerprinting** passif (TTL, options TCP) |
| **TTL** | Indice sur l'OS (64 ≈ Linux, 128 ≈ Windows) et sur la distance |
| **Open ports** | Services exposés |
| **Sent / Received** | Volume de paquets et d'octets |
| **Incoming / Outgoing sessions** | Avec qui la machine a parlé |
| **Host details** | User-Agent, domaine, utilisateur… |

> [!TIP]
> Trier l'onglet **Hosts** par **Received** ou **Sent** fait ressortir les machines les plus actives. Une machine interne qui **envoie** beaucoup vers l'extérieur peut signaler une exfiltration.

### Onglet Files

| Colonne | Intérêt |
|:--|:--|
| **Filename** / **Extension** | Nom du fichier (attention : l'extension peut mentir) |
| **Size** | Taille du fichier |
| **Source host** / **S. port** | D'où vient le fichier (le serveur) |
| **Destination host** | Qui l'a reçu (la victime) |
| **Protocol** | HTTP, SMB, FTP, TFTP… |
| **Timestamp** | Heure du transfert |
| Clic droit → **Calculate MD5 / SHA1 / SHA256** | Hash à passer dans **VirusTotal** |
| Clic droit → **Open folder** | Accès au fichier extrait |

### Onglet Credentials

| Ce qu'on peut y trouver | Exemple |
|:--|:--|
| Identifiants **en clair** | FTP, HTTP Basic, POP3, IMAP, Telnet |
| Hashs **NTLM** / **NetNTLMv2** | Authentification SMB / HTTP |
| Tickets **Kerberos** | Authentification Active Directory |
| **Cookies** HTTP | Sessions web |

> [!NOTE]
> L'onglet **Keywords** ne s'applique qu'aux PCAP chargés **après** l'ajout du mot-clé : ajouter le mot-clé, puis **recharger** le PCAP.

---

## 4. La démarche type

| # | Étape | Où regarder |
|:-:|:--|:--|
| 1 | Combien de machines, lesquelles sont internes ? | **Hosts** |
| 2 | Qui est la victime (nom, OS, MAC) ? | **Hosts** → détails de l'IP |
| 3 | Quels domaines a-t-elle demandés ? | **DNS** |
| 4 | Avec quels serveurs a-t-elle ouvert des sessions ? | **Sessions** |
| 5 | Qu'a-t-elle téléchargé ? | **Files** → hash → **VirusTotal** |
| 6 | Des identifiants ont-ils fuité ? | **Credentials** |
| 7 | Des e-mails ou données de formulaire ? | **Messages**, **Parameters** |
| 8 | Confirmer le détail d'un échange | **Wireshark** |

---

> [!TIP]
> **À retenir**
> - NetworkMiner = vue **par machine** : OS, hostname, MAC, ports, sans écrire une seule requête.
> - **Files** : extraction automatique des fichiers + calcul des hashs, mais **toujours dans une VM**.
> - **Credentials** : identifiants en clair et hashs NTLM / Kerberos.
> - Brim pour trouver **où regarder**, NetworkMiner pour **qui** et **quoi**, Wireshark pour **le détail**.
