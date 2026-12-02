# Section 15 — Security Infrastructure

L'infrastructure réseau est la première ligne de défense : elle **filtre**, **détecte**, **authentifie** et **chiffre** les flux. Cette section couvre les ports à connaître, les pare-feu et IDS/IPS, la sécurité des ports de switch (**802.1X**), les **VPN**, **TLS** et **IPsec**, le **SD-WAN** et le **SASE**, puis les principes de conception d'une infrastructure sûre.

---

## 1. Les ports

| Plage | Catégorie |
|:--|:--|
| **0–1023** | Bien connus (*well-known*) |
| 1024–49151 | Enregistrés auprès de l'IANA |
| 49152–65535 | Dynamiques : ports **source** temporaires |

| Port | Protocole | Usage | Version sécurisée |
|:--|:--|:--|:--|
| 20/21 TCP | **FTP** | Transfert de fichiers (21 contrôle, 20 données) | SFTP (22), FTPS |
| **22** TCP | **SSH**, SCP, SFTP | Administration et transfert chiffrés | |
| 23 TCP | **Telnet** | Administration **en clair** : à proscrire | SSH (22) |
| 25 TCP | **SMTP** | Relais de courriels entre serveurs | 465 (TLS), 587 (STARTTLS) |
| **53** TCP/UDP | **DNS** | Résolution de noms (TCP : transferts de zone) | |
| 69 UDP | TFTP | Transfert simple (démarrage réseau) | |
| 80 TCP | **HTTP** | Web en clair | HTTPS (443) |
| 88 TCP/UDP | **Kerberos** | Authentification | |
| 110 TCP | POP3 | Récupération de courriels | POP3S (995) |
| 119 TCP | NNTP | Forums de discussion | |
| 135 TCP | MS RPC | Localisation des services RPC Windows | |
| 137–139 | NetBIOS | Noms et sessions Windows historiques | |
| 143 TCP | IMAP | Gestion des courriels sur le serveur | IMAPS (993) |
| 161 / 162 UDP | **SNMP** | Requêtes de supervision / **traps** | SNMPv3 |
| 389 TCP/UDP | **LDAP** | Annuaire | LDAPS (636) |
| **443** TCP (UDP avec QUIC) | **HTTPS** | Web chiffré | |
| **445** TCP | **SMB** | Partages Windows | |
| 514 UDP | **Syslog** | Journaux en clair | Syslog TLS (6514) |
| 1433 TCP | MS SQL Server | Base de données | |
| 1812 / 1813 UDP | **RADIUS** | Authentification / accounting (anciens : 1645/1646) | |
| **3389** TCP/UDP | **RDP** | Bureau à distance | |

> [!NOTE]
> Un port indique un service **probable**, pas certain : un attaquant peut faire tourner son C2 sur le 443.

---

## 2. Les pare-feu

| Type | Principe |
|:--|:--|
| **Packet filtering** (*stateless*) | Examine les **en-têtes** (IP, ports, protocole) paquet par paquet, sans contexte |
| **Stateful** | Suit l'**état des connexions** : n'accepte que les réponses à des connexions établies |
| **Dynamic packet filtering** | Ouvre temporairement des règles selon les connexions |
| **Application-level proxy** | Termine la connexion et comprend le protocole applicatif |
| **Circuit-level proxy** | Contrôle l'établissement des **sessions**, pas le contenu |
| **Kernel proxy** | Relais au niveau du noyau, selon le produit |
| **NGFW** (*Next-Generation Firewall*) | Stateful + **inspection approfondie** (DPI) + identification des applications + IPS |
| **UTM** (*Unified Threat Management*) | **Tout-en-un** : pare-feu, antivirus, filtrage web, VPN, IPS (risque de point unique de défaillance) |
| **WAF** (*Web Application Firewall*) | Protège les **applications web** (couche 7) : SQLi, XSS ; complète le pare-feu réseau |

| Mode du WAF | Effet |
|:--|:--|
| **Inline** | Sur le chemin du trafic : **peut bloquer** |
| **Out-of-band** | Reçoit une **copie** : analyse et alerte, ne bloque pas directement |

| Notion | Définition |
|:--|:--|
| **DMZ** (*screened subnet*) | Zone qui héberge les services **exposés** (web, relais mail, DNS public), séparée du réseau interne |
| **Dual-homed host** | Machine avec **deux interfaces** réseau (pas synonyme de DMZ) |
| **ACL** | Liste **ordonnée** de règles (protocole, IP, ports, action) ; première règle qui correspond appliquée |

Bonnes pratiques des ACL : n'autoriser que le **nécessaire**, vérifier l'**ordre**, terminer par un **refus implicite**, journaliser les refus importants, tester et documenter.

---

## 3. IDS et IPS

| Système | Action |
|:--|:--|
| **IDS** | **Détecte** et alerte |
| **IPS** | Détecte et **bloque** (placé *inline*) |

| Type | Emplacement | Exemple |
|:--|:--|:--|
| **NIDS** | Segment réseau | Détecter un scan de ports |
| **HIDS** | Sur l'**hôte** | Modification de fichiers système |
| **WIDS** | Environnement **Wi-Fi** | Point d'accès pirate |

| Détection | Principe | Limite |
|:--|:--|:--|
| **Signature** (*pattern matching*) | Motifs d'attaques **connues** | Rate les attaques **inconnues** |
| **Anomaly / behavior** | Écart par rapport à une **baseline** | **Faux positifs** quand l'usage légitime change |

> [!NOTE]
> Un NIDS ne voit que le trafic qui passe par son capteur, et pas le contenu **chiffré**.

---

## 4. Équipements spécialisés

| Équipement | Rôle |
|:--|:--|
| **Load balancer** | Répartit les requêtes entre serveurs, contrôle leur santé |
| **Proxy** | Intermédiaire client ↔ serveur : filtrage, cache, authentification |
| **Sensors** | Collectent les données réseau pour la détection |
| **Jump server** (bastion) | Point d'accès **unique et contrôlé** vers les zones sensibles : MFA, comptes nominatifs, journalisation |

---

## 5. Sécurité des ports de switch

| Mécanisme | Principe |
|:--|:--|
| **Port security** | Limite les **adresses MAC** autorisées sur un port |
| **Table CAM** | Associe MAC ↔ port pour commuter les trames |
| **Sticky MAC** | Le switch **mémorise** les MAC apprises comme autorisées |

Une adresse MAC s'**usurpe** facilement : la port security ne remplace pas une vraie authentification.

### 802.1X

| Rôle | Élément |
|:--|:--|
| **Supplicant** | Le **client** qui demande l'accès |
| **Authenticator** | Le **switch** ou point d'accès qui contrôle le port |
| **Authentication server** | Vérifie les identifiants (souvent **RADIUS**) |

| Méthode EAP | Principe | Statut |
|:--|:--|:--|
| **EAP-TLS** | **Certificats** client **et** serveur | **La plus robuste** |
| **PEAP** | Tunnel TLS puis authentification par mot de passe | Courant en entreprise |
| **EAP-TTLS** | Tunnel TLS puis méthode interne | |
| **EAP-FAST** | Tunnel protégé (Cisco) | |
| EAP-MD5 | Défi-réponse MD5, sans authentification mutuelle | **À éviter** |
| LEAP | Ancienne méthode Cisco | **Obsolète** |

| Protocole AAA | Transport | Usage | Chiffrement |
|:--|:--|:--|:--|
| **RADIUS** | **UDP** 1812/1813 | Accès **réseau** (Wi-Fi, VPN, 802.1X) | Mot de passe seulement |
| **TACACS+** | **TCP 49** | Administration des **équipements** réseau | **Tout le paquet** ; sépare authentification, autorisation et accounting |

---

## 6. Sécuriser les communications

### VPN

| Type | Description |
|:--|:--|
| **Site-to-site** | Relie deux **réseaux** via des passerelles |
| **Client-to-site** (*remote access*) | Relie un **utilisateur** distant |
| **Clientless** | Accès via le **navigateur** à des applications précises |

| Mode | Principe | Avantages | Inconvénients |
|:--|:--|:--|:--|
| **Full tunnel** | **Tout** le trafic passe par le VPN | Filtrage et supervision centralisés | Charge et latence |
| **Split tunnel** | Seul le trafic **vers l'entreprise** passe par le VPN | Performance | Le trafic Internet échappe aux contrôles |

### TLS, DTLS, IPsec

| Protocole | Principe |
|:--|:--|
| **TLS** | Chiffrement, intégrité, authentification au-dessus de **TCP** (HTTPS = HTTP + TLS) |
| **DTLS** | Équivalent de TLS pour **UDP** |
| **IPsec** | Protège les paquets **IP** : confidentialité, intégrité, authentification, anti-rejeu |

| IPsec | Description |
|:--|:--|
| **IKE** | Négocie les **SA** (*Security Associations*) : phase 1 = canal sécurisé, phase 2 = SA de données (IKEv2 : IKE_SA_INIT, IKE_AUTH) |
| **AH** | Intégrité + authentification, **sans chiffrement** ; incompatible avec le NAT |
| **ESP** | **Chiffrement** + intégrité + authentification |
| **Transport mode** | Protège la **charge utile**, en-tête IP d'origine visible : hôte à hôte |
| **Tunnel mode** | **Encapsule** tout le paquet dans un nouveau : site à site |

> [!NOTE]
> L'encapsulation VPN ajoute des en-têtes : avec une **MTU** de 1500 octets, la place pour les données diminue, ce qui peut entraîner **fragmentation** et problèmes de connexion.

---

## 7. SD-WAN et SASE

| Technologie | Principe |
|:--|:--|
| **SD-WAN** | Gestion **logicielle** du WAN : combine plusieurs liens (Internet, 4G/5G, **MPLS**) et choisit le meilleur chemin |
| **MPLS** | Acheminement par **labels** dans le réseau d'un opérateur : qualité prévisible, **pas de chiffrement** natif |
| **SASE** | Réseau **et** sécurité fournis depuis le **cloud** : SD-WAN + FWaaS + **ZTNA** + **SWG** + **CASB** + DLP |
| **ZTNA** | Accès par application selon l'**identité** et le **contexte**, au lieu d'un accès réseau large |
| **CASB** | Contrôle l'usage des services **cloud** (visibilité, DLP, shadow IT) |
| **SWG** | Passerelle web : filtrage des sites et du contenu |

---

## 8. Concevoir une infrastructure sûre

| Principe | Application |
|:--|:--|
| **Zones de sécurité** | Internet, DMZ, interne, données sensibles, administration : flux limités entre zones |
| **Surface d'attaque** | Inventorier services exposés, comptes, interfaces d'admin, connexions externes |
| **Connectivité** | Filaire, Wi-Fi, cellulaire, satellite : contraintes propres à chacune |

| Placement | Comportement |
|:--|:--|
| **Active** | Participe au transfert (switch, routeur) |
| **Passive** | Reçoit une **copie** (TAP, port miroir) : observe sans bloquer |
| **Inline** | Sur le chemin : **peut bloquer** |

| Mode de panne | Effet | Priorité |
|:--|:--|:--|
| **Fail-open** | Le trafic **passe** | **Disponibilité** |
| **Fail-closed** | Le trafic est **bloqué** | **Sécurité** |

| Principe de contrôle | Définition |
|:--|:--|
| **Least privilege** | Droits nécessaires, pour la durée nécessaire |
| **Defense in depth** | Plusieurs couches complémentaires |
| **Open design** | La sécurité ne repose pas sur le **secret de la conception**, seulement sur celui des clés |

Mise en place des contrôles : état actuel → **gap analysis** → objectifs mesurables → **benchmarking** → **coût / bénéfice** → parties prenantes → supervision et ajustement.

---

> [!TIP]
> **À retenir**
> - Ports clés : **22** SSH, **23** Telnet, **25** SMTP, **53** DNS, **80/443** HTTP(S), **389/636** LDAP(S), **445** SMB, **3389** RDP, **1812** RADIUS.
> - **IDS** détecte, **IPS** bloque ; **NGFW** = stateful + DPI + applications ; **WAF** = applications web.
> - 802.1X : **supplicant**, **authenticator**, **serveur** ; **EAP-TLS** = certificats des deux côtés ; **RADIUS** UDP (réseau), **TACACS+** TCP 49 (admin).
> - IPsec : **AH** sans chiffrement, **ESP** chiffre ; **tunnel** = paquet entier, **transport** = charge utile ; **fail-open** = disponibilité, **fail-closed** = sécurité.
