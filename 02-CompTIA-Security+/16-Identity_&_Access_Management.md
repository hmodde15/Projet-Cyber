# Section 16 — Identity and Access Management

L'**IAM** garantit que les **bonnes personnes** accèdent aux **bonnes ressources**, au **bon moment** et pour les **bonnes raisons**. Les identifiants volés étant l'un des premiers vecteurs d'attaque, cette section est centrale : cycle de vie des comptes, **MFA** et passkeys, attaques sur les mots de passe, **SSO** et fédération, accès privilégiés (**PAM**) et modèles de contrôle d'accès.

---

## 1. Les notions de base

| Notion | Question | Définition |
|:--|:--|:--|
| **Identification** | Qui prétends-tu être ? | L'utilisateur déclare une identité (nom d'utilisateur, e-mail) |
| **Authentication** | Peux-tu le prouver ? | Le système vérifie avec un ou plusieurs facteurs |
| **Authorization** | Que peux-tu faire ? | Les ressources et actions autorisées |
| **Accounting** | Qu'as-tu fait ? | Traçabilité et audit |

| Cycle de vie | Définition |
|:--|:--|
| **Identity proofing** | Vérifier l'identité **réelle** avant de créer le compte |
| **Provisioning** | Créer le compte et attribuer les droits |
| **Deprovisioning** | **Retirer** les accès devenus inutiles (départ, changement de poste) |
| **Attestation** | Vérifier **périodiquement** que les comptes et droits sont justifiés |
| **Interoperability** | Systèmes différents capables d'échanger les identités |

---

## 2. L'authentification multifacteur

La **MFA** exige au moins **deux facteurs de catégories différentes**.

| Facteur | Principe | Exemples |
|:--|:--|:--|
| **Knowledge** | Ce que l'on **sait** | Mot de passe, PIN |
| **Possession** | Ce que l'on **possède** | Clé de sécurité, carte, application d'authentification |
| **Inherence** | Ce que l'on **est** | Empreinte, visage |
| **Behavior** | Ce que l'on **fait** | Dynamique de frappe |
| **Location** | **Où** l'on est | Connexion depuis une zone autorisée |

> [!IMPORTANT]
> Un mot de passe **+** un PIN, c'est **deux fois le même facteur** (connaissance) : ce n'est pas de la MFA. Comportement et localisation servent surtout de **signaux de risque**.

| Méthode sans mot de passe | Niveau de sécurité |
|:--|:--|
| **Passkey** (FIDO2) | **Clé publique** ; validée par le PIN ou la biométrie de l'appareil ; **résiste au phishing** |
| **Jeton matériel** | Clé physique : fort |
| **Biométrie** | Dépend de l'implémentation |
| **OTP** (code à usage unique) | Vulnérable au phishing en temps réel |
| **Magic link** | Dépend de la sécurité de la boîte mail |

---

## 3. Les mots de passe

| Règle | Recommandation |
|:--|:--|
| **Longueur** | Prioritaire : mots de passe **longs** ou **phrases de passe** |
| **Complexité** | Utile, mais ne compense pas un mot de passe court ou prévisible |
| **Réutilisation** | **À proscrire** : une fuite compromet tous les services |
| **Expiration** | Changements forcés sans raison = variantes prévisibles ; changer **en cas de compromission** |
| **Stockage** (côté service) | **Haché**, **salé**, algorithme lent (jamais en clair) |

Un **gestionnaire de mots de passe** génère des mots de passe uniques, les stocke dans un coffre **chiffré** et remplit les formulaires ; le protéger par un mot de passe maître fort et la **MFA**.

| Attaque | Principe | Défense |
|:--|:--|:--|
| **Brute force** | Toutes les combinaisons | Longueur, limitation du débit |
| **Dictionary** | Mots courants et mots de passe connus | Interdire les mots de passe faibles |
| **Password spraying** | **Quelques** mots de passe courants sur **beaucoup** de comptes, pour éviter le verrouillage | Détection des échecs répartis, MFA |
| **Hybrid** | Mots connus + variantes (`Ete2026!`) | Longueur, listes de mots interdits |

Défenses générales : **MFA** (idéalement résistante au phishing), **rate limiting**, délais progressifs, **CAPTCHA**, détection des échecs répétés.

---

## 4. SSO et fédération

Le **SSO** permet de s'authentifier **une fois** pour accéder à plusieurs applications.

| Rôle | Description |
|:--|:--|
| **IdP** (*Identity Provider*) | **Authentifie** l'utilisateur et émet une assertion ou un jeton (Entra ID, Okta) |
| **SP** (*Service Provider*) | **Application** qui fait confiance à l'IdP et applique ses propres règles d'accès |

| Avantages | Risque |
|:--|:--|
| Expérience utilisateur, moins de mots de passe, moins de tickets, politique cohérente | L'IdP devient **critique** : un compte compromis ouvre **tout** → MFA obligatoire |

| Protocole | Rôle |
|:--|:--|
| **LDAP** | Accès à un **annuaire** (pas un SSO web) |
| **OAuth 2.0** | **Autorisation** : accès délégué et limité à une ressource (« autoriser cette app à lire mon agenda ») |
| **OpenID Connect** (OIDC) | **Authentification** au-dessus d'OAuth 2.0 (« se connecter avec Google ») |
| **SAML** | Assertions d'authentification en **XML** entre IdP et SP (SSO d'entreprise) |

La **fédération** permet à plusieurs domaines d'identité de se faire confiance :

```text
Utilisateur ─► Service (SP) ─► redirection vers l'IdP ─► authentification ─► assertion / jeton ─► SP vérifie émetteur, signature, validité ─► autorisation selon ses règles
```

---

## 5. Les accès privilégiés (PAM)

Le **PAM** contrôle et surveille les comptes à **hauts privilèges** : administrateurs, comptes de service, comptes d'urgence.

| Mécanisme | Principe |
|:--|:--|
| **Just-in-time** (JIT) | Privilèges accordés **au moment** du besoin et **pour une durée limitée** |
| **Password vaulting** | Identifiants privilégiés dans un **coffre** audité, avec **rotation** |
| **Temporal accounts** | Comptes **temporaires** désactivés automatiquement |
| Élévation contrôlée | Approbation ou justification requise |
| **Session recording** | Enregistrement des actions sensibles |

---

## 6. Les modèles de contrôle d'accès

| Modèle | Qui décide | Exemple |
|:--|:--|:--|
| **MAC** (*Mandatory*) | Politique **centrale** + **étiquettes** de classification | Militaire : Secret, Top Secret |
| **DAC** (*Discretionary*) | Le **propriétaire** de la ressource | Partage d'un fichier par son créateur |
| **RBAC** (*Role-Based*) | Le **rôle** / la fonction | Groupe « Comptabilité » |
| **Rule-Based** | Des **règles** globales | Accès interdit hors des heures de bureau |
| **ABAC** (*Attribute-Based*) | Des **attributs** du sujet, de la ressource, de l'action, du contexte | Manager + appareil géré + en France |

| Principe | Définition |
|:--|:--|
| **Least privilege** | Seulement les droits nécessaires |
| **Permission creep** | **Accumulation** de droits au fil des changements de poste, sans retrait des anciens |

Contre le *permission creep* : revues de droits périodiques, contrôle à chaque changement de fonction, attestation, rôles documentés, retrait automatisé.

---

## 7. Les comptes

| Type | Usage |
|:--|:--|
| **Administrateur** | Uniquement pour les tâches d'administration |
| **Standard** | Usage quotidien |
| **Local** | Défini sur la machine, sans annuaire central |
| **Compte Microsoft** | Identité en ligne Microsoft |

L'**UAC** (*User Account Control*) de Windows demande une **confirmation** ou une **élévation** pour les actions administratives. Bonne pratique : travailler avec un compte **standard** et ne jamais valider une demande UAC inattendue.

Vérifier les permissions d'un fichier : **clic droit → Propriétés → Sécurité**. Les droits effectifs dépendent aussi des **groupes** et de l'**héritage** NTFS.

---

> [!TIP]
> **À retenir**
> - **Identification** → **authentification** → **autorisation** → **accounting** ; provisioning / deprovisioning, attestation.
> - MFA = **catégories différentes** ; **passkey** = clé publique, résiste au phishing ; **spraying** = peu de mots de passe sur beaucoup de comptes.
> - **OAuth** = autorisation, **OIDC** = authentification au-dessus d'OAuth, **SAML** = assertions XML ; IdP authentifie, SP consomme.
> - **MAC** = étiquettes, **DAC** = propriétaire, **RBAC** = rôle, **ABAC** = attributs ; **PAM** + **JIT** pour les privilèges.
