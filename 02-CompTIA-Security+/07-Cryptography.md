# Section 07 — Cryptography

La cryptographie protège la **confidentialité** (chiffrement), l'**intégrité** (hachage), l'**authenticité** et la **non-répudiation** (signature numérique). Cette section couvre les algorithmes symétriques et asymétriques, le hachage et la protection des mots de passe, la **PKI** et les certificats, le matériel cryptographique, puis les attaques et l'arrivée de la cryptographie **post-quantique**.

---

## 1. Symétrique et asymétrique

| Critère | **Symétrique** | **Asymétrique** |
|:--|:--|:--|
| Clés | **Une** clé secrète partagée | **Paire** : clé **publique** (diffusée) + clé **privée** (secrète) |
| Vitesse | **Rapide** : grands volumes | **Lente** |
| Problème | **Distribuer** la clé en sécurité | Plus coûteux en calcul |
| Usage | Chiffrement des données | Échange de clés, signatures, authentification |
| Algorithmes | **AES**, DES, 3DES, IDEA, Blowfish, Twofish, RC4, RC5, RC6 | **RSA**, **Diffie-Hellman**, **ECC**, ECDH, ECDHE, ECDSA |

| Opération asymétrique | Clé utilisée par l'émetteur | Clé utilisée par le destinataire |
|:--|:--|:--|
| **Chiffrer** pour Mary | **Publique** de Mary | **Privée** de Mary |
| **Signer** un message | **Privée** de l'émetteur | **Publique** de l'émetteur |

| Algorithme | À savoir |
|:--|:--|
| **AES** | Standard actuel (clés de 128, 192 ou 256 bits) |
| **DES** / **3DES** | Obsolètes (clé DES de 56 bits) |
| **RC4** | Chiffrement par flot **cassé** |
| **RSA** | Rivest, Shamir, Adleman : chiffrement et signature |
| **Diffie-Hellman** | Établit un **secret partagé** sur un canal non sûr, sans le transmettre |
| **ECC** | Courbes elliptiques : même sécurité que RSA avec des **clés plus courtes** (mobiles, IoT) |
| **ECDH / ECDHE** | Échange de clés sur courbe elliptique ; **E** = **éphémère** (*Perfect Forward Secrecy*) |
| **ECDSA** | Signature numérique sur courbe elliptique |

### Le chiffrement hybride

```text
Asymétrique (échange ou protection d'une clé de session) ─► Symétrique (chiffrement rapide des données)
```

C'est le fonctionnement de **TLS** : la lenteur de l'asymétrique ne sert qu'à établir la clé.

| Mode | Principe |
|:--|:--|
| **Stream cipher** | Chiffre un **flot** octet par octet, par **XOR** avec un *keystream* (RC4) |
| **Block cipher** | Chiffre des **blocs** de taille fixe (AES : 128 bits) |

---

## 2. Hachage, HMAC, signature

| Mécanisme | Principe | Apporte |
|:--|:--|:--|
| **Hash** | Fonction **à sens unique** : entrée → empreinte (*digest*) de taille fixe | **Intégrité** |
| **HMAC** | Hash + **clé secrète** partagée (HMAC-SHA256) | Intégrité + **authenticité** |
| **Digital signature** | Hash du message **chiffré avec la clé privée** ; vérifié avec la clé publique | Intégrité + authenticité + **non-répudiation** |

| Algorithme de hachage | État |
|:--|:--|
| **MD5** | **Cassé** (collisions) |
| **SHA-1** | **Déconseillé** (collisions démontrées) |
| **SHA-2** (SHA-224, **256**, 384, 512) | Standard actuel |
| **SHA-3** | Alternative moderne |
| **RIPEMD** | Utilisé notamment dans certaines cryptomonnaies |

**DSS** (*Digital Signature Standard*) : standard fédéral américain de signature numérique.

---

## 3. Mots de passe et attaques

| Attaque | Principe |
|:--|:--|
| **Dictionary** | Teste une **liste** de mots de passe courants |
| **Brute force** | Teste **toutes** les combinaisons |
| **Rainbow tables** | Tables de hash **pré-calculées** |
| **Collision** | Deux entrées différentes donnent le **même hash** |
| **Birthday attack** | Exploite le paradoxe des anniversaires pour trouver une collision plus vite |
| **Pass the hash** | S'authentifier avec le **hash** sans connaître le mot de passe (Windows, NTLM ; outil : **Mimikatz**) |
| **Downgrade** | Forcer l'usage d'une version ou d'un algorithme **plus faible** |

| Protection | Effet |
|:--|:--|
| **Salt** | Valeur aléatoire **unique** ajoutée au mot de passe avant hachage : rend les rainbow tables inutiles |
| **Key stretching** | Rend le calcul **volontairement lent** (bcrypt, PBKDF2, Argon2) |
| **Limitation des échecs** | Verrouillage ou ralentissement après N tentatives |

Un **nonce** (*number used once*) est une valeur utilisée **une seule fois** dans un protocole, pour empêcher le rejeu.

---

## 4. La PKI et les certificats

La **PKI** (*Public Key Infrastructure*) regroupe le matériel, les logiciels, les politiques, les procédures et les personnes qui gèrent les **clés** et les **certificats**.

| Élément | Rôle |
|:--|:--|
| **Certificat numérique** | Document signé qui lie une **clé publique** à une **identité** (format X.509) |
| **CA** (*Certificate Authority*) | **Émet et signe** les certificats |
| **RA** (*Registration Authority*) | **Vérifie l'identité** du demandeur et transmet à la CA |
| **CSR** (*Certificate Signing Request*) | **Demande** de certificat : clé publique, organisation, domaine, pays |
| **Root of trust** | **Racine** de la chaîne de confiance (CA racines préinstallées dans les navigateurs) |
| **CRL** (*Certificate Revocation List*) | **Liste** des certificats révoqués, publiée par la CA |
| **OCSP** | Vérification **en temps réel** du statut d'un certificat |
| **OCSP stapling** | Le **serveur** joint lui-même la preuve OCSP récente : plus rapide et plus discret |
| **Public key pinning** | Associer un service à une clé attendue pour détecter une substitution |
| **Key escrow** | **Copie** d'une clé conservée par un tiers de confiance pour récupération |
| **Key Recovery Agent** | Compte habilité à **récupérer** une clé perdue |

```text
Root CA ─► CA intermédiaire ─► Certificat du serveur
```

| Type de certificat | Description |
|:--|:--|
| **Wildcard** | Couvre tous les sous-domaines d'un niveau : `*.example.com` |
| **SAN** (*Subject Alternative Name*) | Liste plusieurs **noms** ou **IP** dans un même certificat |
| **Single-sided** | Seul le serveur présente un certificat (HTTPS classique) |
| **Dual-sided** | Les **deux** parties s'authentifient (**mTLS**) |
| **Self-signed** | Signé par son propre créateur : pas de confiance externe |
| **Third-party** | Signé par une CA reconnue |

---

## 5. Le matériel cryptographique

| Matériel | Rôle |
|:--|:--|
| **TPM** (*Trusted Platform Module*) | Puce sur la **carte mère** : stocke des clés, démarrage sécurisé, BitLocker |
| **HSM** (*Hardware Security Module*) | Équipement **dédié** et haute performance pour générer, stocker et utiliser des clés (CA, banques) |
| **KMS** (*Key Management System*) | Gère le **cycle de vie** des clés : création, stockage, rotation, révocation, destruction |
| **Secure enclave** | Zone **isolée** du processeur pour les opérations sensibles |

---

## 6. Masquer l'information

| Technique | Principe |
|:--|:--|
| **Encryption** | Rend le contenu **illisible** |
| **Steganography** | **Cache l'existence** du message (données dans une image) |
| **Obfuscation** | Rend le code ou l'information difficile à comprendre |
| **Tokenization** | Remplace la donnée par un **jeton** |
| **Masking** | Masque une partie : `**** **** **** 3456` |

---

## 7. Blockchain

Registre **partagé** et **difficile à modifier** : chaque bloc contient le **hash du bloc précédent**, ce qui rend toute modification détectable.

| Notion | Description |
|:--|:--|
| **Public ledger** | Registre consultable selon les règles du réseau |
| **Smart contract** | Programme exécuté automatiquement sur la blockchain |
| **Permissioned blockchain** | Participation réservée à des membres autorisés |

---

## 8. Quantique et post-quantique

Un ordinateur quantique (unité : le **qubit**) pourrait casser **RSA** et **ECC**. La **cryptographie post-quantique** (PQC) développe des algorithmes résistants, standardisés par le NIST :

| Algorithme | Usage |
|:--|:--|
| **CRYSTALS-Kyber** (ML-KEM) | Échange de clés |
| **CRYSTALS-Dilithium** (ML-DSA) | Signature |
| **FALCON** | Signature |
| **SPHINCS+** (SLH-DSA) | Signature |

---

> [!TIP]
> **À retenir**
> - **Symétrique** = 1 clé, rapide (AES) ; **asymétrique** = paire de clés, lent (RSA, ECC) ; **hybride** = asymétrique pour la clé, symétrique pour les données.
> - Chiffrer pour quelqu'un : **sa clé publique** ; signer : **ma clé privée**.
> - **Hash** = intégrité, **HMAC** = + authenticité, **signature** = + non-répudiation ; **salt** contre les rainbow tables, **key stretching** contre la force brute.
> - PKI : **CA** signe, **RA** vérifie, **CSR** demande, **CRL / OCSP** révocation ; **TPM** = puce, **HSM** = équipement dédié.
