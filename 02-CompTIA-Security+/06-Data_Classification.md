# Section 06 — Data Protection

Toutes les données n'ont pas la même valeur : un catalogue public et une base de dossiers médicaux ne se protègent pas de la même façon. Cette section explique comment **classer** les données, qui en est **responsable**, comment les protéger selon leur **état** (au repos, en transit, en cours d'utilisation), quelles données sont **réglementées**, et comment le **DLP** empêche les fuites.

---

## 1. La classification

Elle range les données selon leur **valeur** et leur **sensibilité** pour leur appliquer un niveau de protection adapté.

| Secteur privé (du moins au plus sensible) | Secteur public / militaire |
|:--|:--|
| **Public** | **Unclassified** |
| **Sensitive** | **Sensitive but Unclassified** |
| **Private** | **Confidential** |
| **Confidential** | **Secret** |
| **Critical** | **Top Secret** |

Le **cycle de vie** des données est défini par la politique de l'entreprise et par les lois du pays :

```text
Collect ─► Retain (durée définie) ─► Dispose (suppression ou destruction)
```

---

## 2. Les rôles

| Rôle | Responsabilité |
|:--|:--|
| **Data owner** | **Responsable métier** des données : décide de leur classification et des accès (souvent un dirigeant, pas l'IT) |
| **Data controller** | Détermine **pourquoi** et **comment** les données personnelles sont traitées (RGPD) |
| **Data processor** | Traite les données **pour le compte** du controller (ex. prestataire) |
| **Data custodian** | Gestion **technique** au quotidien : stockage, sauvegardes, contrôles d'accès (souvent l'IT) |
| **Data steward** | **Qualité** des données, métadonnées et gouvernance |
| **Data Privacy Officer** (DPO) | Conformité en matière de **vie privée** |

---

## 3. Les états de la donnée

| État | Définition | Protections |
|:--|:--|:--|
| **At rest** | **Stockée** | Chiffrement du disque complet (FDE), de partition, de volume, de fichier, de base, d'enregistrement |
| **In transit** | **En circulation** sur le réseau | **TLS**, **VPN**, **IPsec** |
| **In use** | **En cours de traitement** en mémoire | Contrôles d'accès, sécurité applicative, **secure enclaves** (Intel SGX) |

---

## 4. Les types de données

| Type | Définition | Exemples |
|:--|:--|:--|
| **Regulated data** | Encadrées par une loi ou une norme | **RGPD** (UE), **HIPAA** (santé, US), **PCI DSS** (cartes bancaires) |
| **PII** (*Personally Identifiable Information*) | Permet d'**identifier une personne** | Nom, adresse, numéro de sécurité sociale, e-mail |
| **PHI** (*Protected Health Information*) | Information de **santé** liée à une personne | Dossier médical, facturation de soins |
| **Trade secrets** | Secrets commerciaux | Recette, algorithme, procédé |
| **Intellectual property** | Propriété intellectuelle | Brevets, code source |
| Financières, juridiques | | Comptes, contrats, litiges |
| **Human / non-human readable** | Lisibles directement ou non | Document texte / fichier binaire, code-barres |

**Data sovereignty** : les données sont soumises aux **lois du pays** où elles sont stockées ou traitées. Il faut connaître l'emplacement des datacenters, des traitements et les transferts internationaux ; certains pays (Chine, Russie) imposent le stockage local de certaines données.

---

## 5. Les techniques de protection

| Technique | Principe | Exemple |
|:--|:--|:--|
| **Encryption** | Illisible sans la clé : **confidentialité** | Chiffrement AES d'un disque |
| **Hashing** | Empreinte à sens unique : **intégrité** | SHA-256 d'un fichier |
| **Masking** | Masquer une partie de la donnée | `**** **** **** 9010` |
| **Tokenization** | Remplacer la donnée par un **jeton** sans valeur, la correspondance étant stockée à part | Paiement par carte |
| **Obfuscation** | Rendre difficile à comprendre | Code obscurci |
| **Segmentation** | Séparer systèmes et données | Réseau dédié aux données sensibles |
| **Permission restrictions** | Accès selon le besoin | Moindre privilège |
| **Geographic restrictions** | Accès ou traitement limité selon le lieu | Données hébergées uniquement dans l'UE |

---

## 6. Le DLP

Le **Data Loss Prevention** surveille les données et **bloque, avertit ou alerte** en cas de tentative de fuite (numéros de carte, PII, documents classifiés).

| Type | Emplacement | État protégé |
|:--|:--|:--|
| **Endpoint DLP** | Agent sur le poste | **In use** (copie USB, impression, presse-papiers) |
| **Network DLP** | Équipement en sortie de réseau | **In transit** |
| **Storage DLP** | Serveurs de fichiers, stockage | **At rest** |
| **Cloud DLP** | Service SaaS | Données dans le cloud (e-mail, stockage) |

Exemple : dans Google Workspace, une règle DLP détecte un numéro de carte dans une pièce jointe Gmail et **bloque** l'envoi, **avertit** l'utilisateur ou **alerte** l'administrateur.

---

> [!TIP]
> **À retenir**
> - **Data owner** = responsable métier, **custodian** = gestion technique, **controller** décide, **processor** exécute.
> - **At rest** → chiffrement du stockage, **in transit** → TLS/VPN/IPsec, **in use** → enclaves, contrôles d'accès.
> - **PII** = identité, **PHI** = santé ; **data sovereignty** = lois du pays de stockage.
> - **Masking** cache une partie, **tokenization** remplace par un jeton, **hashing** = intégrité, **encryption** = confidentialité.
