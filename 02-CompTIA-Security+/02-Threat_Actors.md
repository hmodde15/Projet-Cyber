# Section 02 — Threat Actors

Pour se défendre, il faut savoir **qui** attaque, **pourquoi** et **comment**. Cette section présente les différents **acteurs de la menace**, leurs motivations et leurs moyens, puis les notions de **vecteur**, de **surface d'attaque** et de **TTP**, et enfin les technologies de **déception** (honeypots, honeytokens) qui servent à détecter et ralentir un attaquant.

---

## 1. Caractériser un acteur

Un **threat actor** est une personne, un groupe ou une organisation qui a la **capacité** et/ou l'**intention** de compromettre la sécurité d'un système.

| Notion | Question | Exemples |
|:--|:--|:--|
| **Motivation** | **Pourquoi** ? | Argent, espionnage, vengeance, idéologie, politique, guerre, reconnaissance, chaos, chantage |
| **Intention** | **Quoi** ? | Voler ou exfiltrer des données, détruire, perturber un service, chiffrer, prendre le contrôle |

| Attribut | Description |
|:--|:--|
| **Origine** | **Interne** (employé, admin, prestataire, ancien employé) ou **externe** (cybercriminel, hacktiviste, État) |
| **Ressources** | Compétences, outils, infrastructure, argent, temps, capacité à acheter des exploits ou à recruter |
| **Sophistication** | Développement d'outils propres, exploits avancés, contournement des défenses, persistance, furtivité |

---

## 2. Les types d'acteurs

| Acteur | Sophistication | Motivation principale | Caractéristiques |
|:--|:--|:--|:--|
| **Unskilled attacker** (*script kiddie*) | Faible | Curiosité, reconnaissance, amusement | Utilise des outils et exploits publics sans les comprendre ; **faible sophistication ≠ absence de danger** |
| **Hacktivist** | Variable | Cause politique, sociale, idéologique | Défacement de site, DDoS, doxing, fuite de données |
| **Organized crime** | Élevée | **Argent** | Groupes structurés et spécialisés : ransomware, phishing ciblé, fraude, vente de données, cryptomonnaies, services *as-a-service* |
| **Nation-state** | Très élevée | Espionnage, objectifs stratégiques ou militaires | Ressources quasi illimitées, **zero-days**, **APT**, opérations *false flag* |
| **Insider threat** | Variable | Argent, vengeance, ou **aucune** (erreur) | Dispose d'un **accès légitime** ; peut être malveillant ou simplement négligent |
| **Shadow IT** | | Productivité | Technologie utilisée **sans validation** de l'IT : perte de visibilité et de contrôle |

### Techniques des hacktivistes

| Technique | Description |
|:--|:--|
| **Website defacement** | Modifier un site pour afficher un message |
| **DDoS** | Rendre un service indisponible |
| **Doxing** | Publier des informations personnelles ou sensibles |
| **Data leak** | Voler et publier des données pour faire pression |

### Acteurs étatiques et APT

| Notion | Définition |
|:--|:--|
| **APT** (*Advanced Persistent Threat*) | Capacités **avancées**, présence **prolongée** et **furtive**, opérations **ciblées** |
| **False flag** | Faire passer l'attaque pour l'œuvre d'un autre acteur et brouiller l'**attribution** |
| **Persistance** | Conserver l'accès malgré un redémarrage, une déconnexion ou une remédiation partielle |

| Exemple | Type | Fait marquant |
|:--|:--|:--|
| **FIN7** | Crime organisé | Hôtellerie et commerce : phishing et vol de données de paiement |
| **Carbanak** | Crime organisé | Institutions financières : accès aux systèmes bancaires |
| **Stuxnet** (2010) | Étatique | Ver ciblant des automates industriels **Siemens** : cyberattaque aux **conséquences physiques** |

### Insider threat

| Type | Exemples |
|:--|:--|
| **Malveillant** | Vol de données, sabotage, fuite, abus de privilèges |
| **Négligent / accidentel** | Clic sur un phishing, mauvais destinataire, clé USB non autorisée, identifiants divulgués |

### Shadow IT

| Exemples | Risques |
|:--|:--|
| SaaS non approuvé, cloud personnel, clé USB, extension de navigateur, transfert de fichiers non autorisé | Fuite de données, non-conformité, absence de journaux, malware, incident difficile à traiter |

---

## 3. Vecteur, surface d'attaque, TTP

| Notion | Définition | Exemples |
|:--|:--|:--|
| **Threat vector** | Le **chemin** utilisé pour atteindre la cible | E-mail, pièce jointe, lien, site web, SMS, appel, Wi-Fi, USB, vulnérabilité, identifiants volés |
| **Attack surface** | L'**ensemble des points** exploitables | Serveurs, postes, applications, API, ports, comptes, services exposés, IoT, mobiles, cloud |

Réduire la surface d'attaque : supprimer logiciels, services, ports, protocoles et comptes **inutiles**, limiter les **privilèges**, **segmenter**, **patcher**.

| TTP | Niveau | Exemple |
|:--|:--|:--|
| **Tactics** | L'**objectif** | Accès initial, persistance, élévation de privilèges, exfiltration |
| **Techniques** | La **méthode** | Phishing, exécution PowerShell, credential dumping |
| **Procedures** | La **mise en œuvre concrète** propre à un acteur | Tel groupe envoie tel document piégé puis lance tel outil |

Les TTP structurent la Threat Intelligence et le framework **MITRE ATT&CK**.

> [!NOTE]
> **BlueSmack** : attaque par **déni de service** contre un appareil **Bluetooth**, par envoi massif de paquets.

---

## 4. Les technologies de déception

Elles visent à **tromper**, **détecter**, **ralentir** et **observer** l'attaquant avec de fausses ressources : aucun usage légitime n'existe, donc **toute interaction est suspecte**.

| Leurre | Description | Exemple |
|:--|:--|:--|
| **Honeypot** | **Un** système leurre surveillé | Faux serveur SSH exposé |
| **Honeynet** | **Réseau** de leurres (serveurs, postes, bases) | Environnement complet simulé |
| **Honeyfile** | **Faux fichier** attractif | `passwords.xlsx` qui déclenche une alerte à l'ouverture |
| **Honeytoken** | **Fausse donnée** dont l'usage est détecté | Faux compte, fausse clé API, fausse adresse e-mail |

| Objectif | Effet |
|:--|:--|
| **Detect** | Repérer l'attaquant |
| **Deceive** | Le tromper |
| **Delay** | Ralentir sa progression |
| **Disrupt** | Perturber son opération |
| **Observe** | Étudier ses techniques |

---

## 5. Exemple global

| Notion | Valeur |
|:--|:--|
| Threat actor | Groupe cybercriminel |
| Motivation / intention | Argent / voler les données et déployer un ransomware |
| Vulnerability | Serveur web non patché |
| Threat vector | Service web exposé sur Internet |
| Attack surface | Serveur, application web, port exposé |
| TTP | Exploitation → élévation de privilèges → mouvement latéral → exfiltration → ransomware |
| Contrôles | Patch management, pare-feu, EDR, segmentation, SIEM, sauvegardes |
| Déception | Honeypot interne pour détecter le mouvement latéral |

---

> [!TIP]
> **À retenir**
> - **Motivation** = pourquoi, **intention** = quoi ; acteurs : unskilled, hacktivist, organized crime, nation-state (**APT**), insider, shadow IT.
> - **Vector** = par où, **attack surface** = tout ce qui est exploitable, **TTP** = tactique (objectif), technique (méthode), procédure (mise en œuvre).
> - Déception : **honeypot** (un leurre), **honeynet** (réseau), **honeyfile** (fichier), **honeytoken** (donnée).
