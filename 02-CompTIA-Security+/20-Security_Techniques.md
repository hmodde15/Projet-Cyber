# Section 20 — Security Techniques

Cette section rassemble les techniques concrètes de protection d'une entreprise : sécuriser le **Wi-Fi**, centraliser l'authentification (**AAA**, RADIUS, 802.1X), sécuriser les **applications**, contrôler l'accès au réseau (**NAC**), filtrer le **web**, le **DNS** et les **e-mails**, détecter sur les terminaux (**EDR**, **XDR**, **FIM**, **UEBA**) et choisir des **protocoles chiffrés**.

---

## 1. Le Wi-Fi

### Conception

| Notion | Rôle |
|:--|:--|
| **Range / coverage / signal strength** | Portée, zones couvertes, puissance reçue |
| **Emplacement des AP** | Couvrir l'intérieur en limitant la fuite du signal à l'extérieur |
| **ESS** (*Extended Service Set*) | Plusieurs AP sous un même réseau, avec **roaming** |
| **Co-channel interference** | Plusieurs AP sur le **même** canal se partagent le temps d'antenne |
| **Adjacent-channel interference** | Canaux **qui se chevauchent** se perturbent |
| Canaux **1, 6, 11** (2,4 GHz) | Seuls canaux de 20 MHz **sans chevauchement** |
| **Site survey** | Étude pour planifier et valider : couverture, débits, capacité, roaming |
| **Heat map** | Carte visuelle de la puissance du signal |

### Protocoles

| Standard | Évaluation |
|:--|:--|
| **WEP** | **Cassé**, à proscrire |
| **WPA** (TKIP) | **Obsolète** |
| **WPA2** (AES-CCMP) | Répandu, acceptable bien configuré |
| **WPA3** | **À privilégier** |

| Mécanisme | Apport |
|:--|:--|
| **SAE** (*Simultaneous Authentication of Equals*) | WPA3-Personal : résiste aux attaques **par dictionnaire hors ligne** (remplace le PSK) |
| **OWE** / *Enhanced Open* | Chiffre chaque client sur un réseau **ouvert** (sans authentifier l'AP) |
| **GCMP** | AES en mode Galois/Counter : chiffrement + intégrité |
| **PMF** (*Protected Management Frames*) | Protège les trames de gestion contre les **désauthentifications** forgées |

Menaces : **eavesdropping** (écoute), **forging** (trames falsifiées), **tampering** (modification), attaque par **dictionnaire hors ligne** sur un handshake capturé.

---

## 2. AAA, RADIUS, TACACS+, 802.1X

| Fonction AAA | Rôle |
|:--|:--|
| **Authentication** | Vérifier l'identité |
| **Authorization** | Déterminer les droits |
| **Accounting** | Tracer l'activité |

| Protocole | Usage | Transport | Particularité |
|:--|:--|:--|:--|
| **RADIUS** | Accès **réseau** des utilisateurs (Wi-Fi d'entreprise, VPN, 802.1X) | **UDP** | Combine authentification et autorisation |
| **TACACS+** | **Administration** des équipements réseau | **TCP** | **Sépare** les trois fonctions AAA, chiffre tout le paquet |

**EAP** est un **cadre**, pas une méthode : **PEAP** et **EAP-TTLS** créent un tunnel TLS (authentifié par le certificat **serveur**) avant l'authentification interne ; **EAP-FAST** utilise des *Protected Access Credentials*. **802.1X** contrôle l'accès **au port** avant tout accès réseau.

> [!WARNING]
> Un client qui accepte un certificat serveur **sans le vérifier** peut se connecter à un faux point d'accès et livrer ses identifiants.

---

## 3. La sécurité des applications

| Technique | Principe |
|:--|:--|
| **Input validation** | Vérifier type, format, longueur, plage **côté serveur**, le plus tôt possible |
| **Output encoding** | Encoder selon le contexte d'affichage (contre le XSS) |
| **Requêtes paramétrées** | Contre l'injection SQL |
| **Cookies** `Secure`, `HttpOnly`, `SameSite` | HTTPS seulement, pas de JavaScript, limite le CSRF |
| **Code signing** | Prouve l'**auteur** et l'**intégrité** du code (pas son innocuité) |
| **Sandboxing** | Exécuter du code dans un environnement **isolé** |

| Test | Principe |
|:--|:--|
| **SAST** (analyse statique) | Analyse le **code source** sans l'exécuter : défauts détectés tôt |
| **DAST** (analyse dynamique) | Teste l'application **en fonctionnement** |
| **Fuzzing** | Envoie des entrées **aléatoires ou malformées** pour provoquer des plantages |
| **Stress testing** | Charge extrême pour tester la **stabilité** |

---

## 4. Le contrôle d'accès au réseau (NAC)

Le **NAC** vérifie l'**identité** et l'**état de sécurité** d'un appareil (mises à jour, antivirus, configuration) avant de l'admettre ; un appareil non conforme est placé en **quarantaine** ou sur un réseau restreint.

| Agent | Principe |
|:--|:--|
| **Persistent** | Installé durablement sur le poste, remonte la conformité en continu |
| **Non-persistent** (*dissolvable*) | Évaluation **temporaire** (portail captif, composant téléchargé) |

| Critère d'accès | Exemple |
|:--|:--|
| **Time-based** | Accès en heures ouvrées seulement |
| **Location-based** | Selon l'IP ou la géolocalisation |
| **Role-based** | Selon le profil de l'utilisateur ou de l'appareil |
| **Rule-based** | Plusieurs conditions combinées |

---

## 5. Filtrage web, DNS et e-mail

| Filtrage web | Principe |
|:--|:--|
| **Agent-based** | Agent sur le poste, fonctionne aussi hors du réseau |
| **Centralized proxy** | Toutes les requêtes passent par un proxy |
| **URL scanning** | Analyse des adresses |
| **Content categorization** | Blocage par catégorie (jeux, réseaux sociaux) |
| **Block rules** | Domaines, URL, types de fichiers interdits |
| **Reputation** | Selon la réputation du site |

Le **filtrage DNS** bloque les domaines malveillants **au moment de la résolution** ; il est contournable si l'appareil utilise un autre résolveur.

| E-mail | Rôle |
|:--|:--|
| **SPF** | Liste DNS des **serveurs autorisés** à envoyer pour le domaine |
| **DKIM** | **Signature** du message vérifiée avec une clé publique dans le DNS : intégrité et domaine signataire |
| **DMARC** | **Politique** en cas d'échec SPF/DKIM avec **alignement** sur le `From` (`none`, `quarantine`, `reject`) + **rapports** |
| **Email gateway** | Antispam, analyse des pièces jointes et liens, chiffrement, routage (sur site, cloud ou hybride) |

> [!NOTE]
> SPF, DKIM et DMARC empêchent l'**usurpation du domaine**, pas le phishing depuis un domaine **ressemblant** (`paypa1.com`).

---

## 6. Détection sur les terminaux et les comportements

| Outil | Rôle |
|:--|:--|
| **EDR** | Collecte la télémétrie des **terminaux** (processus, registre, mémoire, réseau, fichiers), détecte, **isole** le poste, tue les processus |
| **XDR** | **Corrèle** plusieurs sources : terminaux, e-mails, serveurs, réseau, cloud |
| **FIM** | Compare les fichiers critiques à une **référence saine** et signale les modifications |
| **UBA** | Détecte les écarts au comportement habituel des **utilisateurs** |
| **UEBA** | UBA étendu aux **entités** : appareils, serveurs, comptes de service |

Cycle EDR : collecte → corrélation → détection → alerte → investigation → réponse → rapport. Une anomalie UEBA n'est **pas une preuve** : elle demande une investigation.

---

## 7. Protocoles et ports sécurisés

| Usage | À privilégier | À éviter |
|:--|:--|:--|
| Web | **HTTPS** | HTTP |
| Administration | **SSH** | Telnet |
| Transfert de fichiers | **SFTP** (sur SSH) ou **FTPS** (FTP + TLS) | FTP |
| Lecture du courrier | **IMAPS**, **POP3S** | IMAP, POP3 |
| Envoi du courrier | SMTP + **STARTTLS** ou TLS | SMTP en clair |
| Supervision | **SNMPv3** | SNMPv1 / v2c |

| Transport | Caractéristique |
|:--|:--|
| **TCP** | **Orienté connexion** : fiable, ordonné, contrôle de flux |
| **UDP** | **Sans connexion** : rapide, sans garantie de livraison |

N'ouvrir que les ports **nécessaires**. Changer le port par défaut réduit le bruit des scans mais **ne remplace pas** authentification, chiffrement et mises à jour.

---

> [!TIP]
> **À retenir**
> - Wi-Fi : **WPA3** + **SAE**, canaux **1/6/11**, **PMF** ; WEP et WPA à proscrire.
> - **RADIUS** = UDP, accès réseau ; **TACACS+** = TCP, administration ; **EAP** = cadre (PEAP, TTLS, FAST).
> - **SAST** = code, **DAST** = en exécution, **fuzzing** = entrées aléatoires ; **NAC** = conformité avant accès.
> - **SPF** = serveurs autorisés, **DKIM** = signature, **DMARC** = politique ; **EDR** = terminaux, **XDR** = multi-sources, **UEBA** = comportements.
