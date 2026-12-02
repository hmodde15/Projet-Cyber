# Section 17 — Vulnerabilities and Attacks

Une **vulnérabilité** est une faiblesse exploitable qui menace la confidentialité, l'intégrité ou la disponibilité. Elle peut se trouver dans le **matériel** et le firmware, les appareils **Bluetooth** et **mobiles**, le **système d'exploitation** ou le **code** des applications. Cette section passe en revue ces familles et les attaques applicatives classiques : **injection SQL**, **XSS**, **CSRF**, **buffer overflow**, **race conditions**.

| Notion | Définition |
|:--|:--|
| **Vulnerability** | La **faiblesse** |
| **Exploit** | Le **code ou la technique** qui l'exploite |
| **Malware** | Le logiciel malveillant éventuellement déployé |

---

## 1. Matériel et systèmes

Le **firmware** est le logiciel de bas niveau d'un appareil (routeur, thermostat, BIOS) : il doit être mis à jour comme le reste.

| Catégorie | Définition | Risque |
|:--|:--|:--|
| **End of Life** (EOL) | Fin du cycle de vie annoncée par le fabricant | Support réduit puis arrêté |
| **Legacy** | Technologie ancienne toujours en service | Contrôles dépassés |
| **Unsupported** | **Plus aucun correctif** | Failles définitivement ouvertes |
| **Unpatched** | Correctif **disponible mais non appliqué** | Failles **connues** exploitables |
| **Misconfiguration** | Paramètres incorrects | Accès inattendus |

| Mesure | Effet |
|:--|:--|
| **Hardening** | Désactiver l'inutile, configuration sécurisée |
| **Patching** | Appliquer les correctifs |
| **Configuration enforcement** | Imposer et vérifier une configuration de référence |
| **Isolation / segmentation** | Limiter les communications d'un appareil non sécurisable |
| **Decommissioning** | Retirer l'appareil |

---

## 2. Bluetooth

| Attaque | Principe |
|:--|:--|
| **Bluejacking** | Envoi de **messages non sollicités** |
| **Bluesnarfing** | **Vol de données** (contacts, messages) |
| **Bluebugging** | **Prise de contrôle** de fonctions (appels, écoute) |
| **BlueSmack** | **Déni de service** |
| **BlueBorne** | Famille de failles (2017) permettant la compromission **sans appairage** |
| Appairage non sécurisé, *device spoofing*, *on-path* | Connexion sans authentification, imitation d'un appareil, interception |

Bonnes pratiques : désactiver le Bluetooth inutile et la **visibilité**, mettre à jour, n'appairer que des appareils connus.

---

## 3. Mobiles

| Risque | Définition |
|:--|:--|
| **Sideloading** | Installer une application **hors de la boutique officielle** |
| **Rooting** | Obtenir les droits root (**Android**) |
| **Jailbreaking** | Contourner les restrictions (**iOS**) |

Rooting et jailbreaking **désactivent des protections** intégrées. Le **MDM** impose code de verrouillage, chiffrement, applications autorisées et peut bloquer les appareils modifiés.

---

## 4. Zero-day et systèmes d'exploitation

Une **zero-day** est une vulnérabilité exploitée **avant** qu'un correctif n'existe. Elle a une forte valeur sur le marché (criminels, États).

| Sans correctif disponible |
|:--|
| Appliquer les **mesures d'atténuation** de l'éditeur |
| Réduire l'exposition, désactiver la fonction vulnérable |
| **Isoler** les systèmes à risque, renforcer la **surveillance** |

Risques côté OS : systèmes non patchés, mauvaises configurations, et **mises à jour malveillantes** (mécanisme de mise à jour compromis) : les mises à jour doivent être **authentiques et vérifiées**.

---

## 5. Les injections

### Injection SQL

Les données de l'utilisateur sont interprétées **comme du code SQL**.

```sql
SELECT * FROM users WHERE user_id = 'jason' AND password = 'pass1234';
-- Entrée malveillante dans le champ user_id :  ' OR 1=1 --
SELECT * FROM users WHERE user_id = '' OR 1=1 --' AND password = '…';   -- toujours vrai
```

| Défense | Priorité |
|:--|:--|
| **Requêtes paramétrées** (*prepared statements*) | **Défense principale** |
| Pas de concaténation des entrées dans les requêtes | |
| **Moindre privilège** du compte de base de données | |
| Validation des entrées | Complément |
| WAF | Complément, ne remplace pas la correction |

### XML

| Attaque | Principe |
|:--|:--|
| **XML injection** | Insérer des structures inattendues dans un document XML |
| **XXE** (*XML External Entity*) | Abuser des **entités externes** pour lire des fichiers locaux ou atteindre des systèmes internes |
| **XML bomb** (*billion laughs*) | Expansion massive d'entités : **épuisement** mémoire et CPU |

Défense : **désactiver les entités externes**, bibliothèques à jour, limiter taille et complexité des documents.

---

## 6. XSS, sessions et CSRF

### Cross-Site Scripting (XSS)

Un **script** de l'attaquant s'exécute dans le **navigateur de la victime**, dans le contexte du site vulnérable (vol de session, actions en son nom, redirection).

| Type | Principe |
|:--|:--|
| **Reflected** (non persistant) | Le script est dans la **requête** (lien piégé) et renvoyé dans la réponse |
| **Stored** (persistant) | Le script est **enregistré** (commentaire) et servi à tous les visiteurs |
| **DOM-based** | Le code JavaScript **côté client** manipule une donnée non fiable (`document.location`, `document.write()`) |

Défense : **encodage des sorties** selon le contexte, **CSP** (*Content Security Policy*), éviter les fonctions DOM dangereuses, validation.

### Sessions

| Attaque | Principe |
|:--|:--|
| **Session hijacking** | Voler un **identifiant de session** valide |
| **Session prediction** | **Deviner** un jeton peu aléatoire |

| Protection | Effet |
|:--|:--|
| Jetons longs et **aléatoires** | Impossibles à deviner |
| **HTTPS** | Pas d'interception |
| Cookie **`Secure`** | Envoyé seulement en HTTPS |
| Cookie **`HttpOnly`** | **Inaccessible au JavaScript** (limite le vol par XSS) |
| Cookie **`SameSite`** | Limite l'envoi depuis d'autres sites (CSRF) |
| Renouveler l'identifiant après connexion, l'invalider à la déconnexion | Empêche la fixation et la réutilisation |

### Cross-Site Request Forgery (CSRF / XSRF)

Le navigateur d'un utilisateur **déjà connecté** envoie, à son insu, une requête vers le site (un virement déclenché depuis une page piégée).

Défense : **jeton anti-CSRF** unique par formulaire, cookie **`SameSite`**, vérification de l'origine, réauthentification pour les actions sensibles, pas de **GET** qui modifie des données.

| | XSS | CSRF |
|:--|:--|:--|
| Exploite | La confiance de l'**utilisateur** envers le site | La confiance du **site** envers le navigateur |
| Exécute | Un **script** chez la victime | Une **requête** au nom de la victime |

---

## 7. Buffer overflow

Le programme écrit **plus de données** qu'un tampon ne peut en contenir et écrase la mémoire voisine : plantage, ou **exécution de code** si l'adresse de retour de la **pile** (*stack*) est écrasée.

| Protection | Principe |
|:--|:--|
| **ASLR** (*Address Space Layout Randomization*) | **Randomise** les adresses mémoire : l'exploitation devient difficile (ne corrige pas le bug) |
| **DEP / NX** | Interdit l'exécution de code dans les zones de données |
| **Stack canaries** | Détectent l'écrasement de la pile |
| Contrôle des limites, langages sûrs en mémoire (Rust) | Suppriment la cause |

---

## 8. Race conditions

Le résultat dépend de l'**ordre** ou du **moment** d'exécution de traitements concurrents.

| Notion | Définition |
|:--|:--|
| **TOC** (*Time of Check*) | Moment de la **vérification** |
| **TOU** (*Time of Use*) | Moment de l'**utilisation** |
| **TOCTOU** | L'attaquant modifie la ressource **entre** la vérification et l'utilisation |
| **Dirty COW** (2016) | Race condition dans le *Copy-on-Write* de Linux : **élévation de privilèges** |

| Mécanisme | Rôle | Risque |
|:--|:--|:--|
| **Lock / mutex** | Un seul thread à la fois dans la section critique | |
| **Deadlock** | | Processus qui s'attendent **mutuellement** et se bloquent |

---

> [!TIP]
> **À retenir**
> - **EOL / unsupported** = plus de correctifs, **unpatched** = correctif non appliqué ; **zero-day** = pas encore de correctif.
> - Bluetooth : **bluejacking** = messages, **bluesnarfing** = vol de données, **bluebugging** = contrôle.
> - **SQLi** → requêtes **paramétrées** ; **XXE** → désactiver les entités externes ; **XSS** → encodage + CSP ; **CSRF** → jeton anti-CSRF + `SameSite`.
> - **Buffer overflow** → ASLR, DEP ; **TOCTOU** = fenêtre entre vérification et utilisation.
