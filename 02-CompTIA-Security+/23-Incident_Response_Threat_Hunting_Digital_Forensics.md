# Section 23 — Incident Response, Threat Hunting and Digital Forensics

Un **incident de sécurité** est un acte qui viole une politique de sécurité, explicite ou implicite. La **réponse aux incidents** limite ses conséquences et restaure l'activité ; le **threat hunting** cherche activement les menaces que les outils n'ont pas détectées ; l'**investigation numérique** (*forensics*) collecte et préserve des preuves exploitables, y compris devant un tribunal.

---

## 1. Le processus de réponse aux incidents

```text
Preparation ─► Detection ─► Analysis ─► Containment ─► Eradication ─► Recovery ─► Lessons learned
```

| Étape | Objectif |
|:--|:--|
| **Preparation** | Plan, équipes, outils, durcissement, formation **avant** l'incident |
| **Detection** | Repérer qu'un incident se produit |
| **Analysis** | Comprendre l'incident, son **étendue** et sa **gravité** |
| **Containment** | **Limiter** la propagation et l'impact (isoler un poste, désactiver un compte) |
| **Eradication** | **Supprimer** la menace : malware, persistance, comptes créés |
| **Recovery** | **Restaurer** les services dans un état sûr |
| **Lessons learned** | **Retour d'expérience** une fois l'incident clos |

> [!IMPORTANT]
> **Containment** = empêcher l'extension, **eradication** = supprimer la menace, **recovery** = remettre en service.

| Rétablissement | Détail |
|:--|:--|
| Restaurer depuis une sauvegarde **saine** (*known-good*) | Vérifier qu'elle ne contient pas le malware |
| Patcher, corriger la configuration | Fermer la porte d'entrée |
| **Surveiller** après remise en service | Détecter une persistance oubliée |

### Après l'incident

**Root Cause Analysis** (RCA) : trouver la **cause profonde**, pas seulement le symptôme.

| Étape de la RCA |
|:--|
| 1. Définir le périmètre |
| 2. Établir les relations de cause à effet |
| 3. Identifier une solution |
| 4. La mettre en œuvre et suivre son efficacité |

Rechercher aussi les **autres machines** présentant les mêmes caractéristiques que celles compromises.

> [!NOTE]
> Approche **no-blame** : on ne cherche pas un coupable mais des **défaillances systémiques**. Les personnes rapportent alors les faits honnêtement (modèle du NTSB pour les accidents aériens).

L'**After Action Report** (AAR) documente : ce qui s'est passé, les actions menées, les résultats, les lacunes et les améliorations. Acteurs : responsable, experts techniques, support IT, juridique, RH, relations publiques.

---

## 2. Threat hunting

| Approche | Principe |
|:--|:--|
| **Détection classique** | Une **règle** ou un indicateur connu déclenche une alerte |
| **Threat hunting** | L'analyste formule une **hypothèse** et cherche **proactivement** ce qui échappe aux règles |

| Étape | Contenu |
|:-:|:--|
| 1. **Hypothèse** | S'appuyer sur la **threat intelligence** et le **threat modeling** |
| 2. **Profiler** les acteurs | Comment un attaquant entrerait-il ? Quelles techniques ? |
| 3. **Analyser** les données | Journaux, processus, fichiers, changements sur les serveurs, événements |
| 4. **Chercher l'indétecté** | Comportements suspects sans signature connue |

Exemple de boucle : activité suspecte dans le SIEM → recherche des mêmes signes sur les autres hôtes → mode d'exécution identifié → **IOC et TTP** documentés → **nouvelles règles** de détection (SIEM, IPS). Les **advisories et bulletins** des éditeurs et chercheurs alimentent les hypothèses.

---

## 3. Formation et exercices

| Public | Contenu |
|:--|:--|
| **First responders** | Procédures, ré-imager une machine, supprimer un malware, modifier la configuration |
| **Managers / executives** | Arbitrage risques/bénéfices, décisions, communication, relations avec la police et les médias |
| **End users** | Reconnaître et **signaler** un incident |

| Exercice | Principe |
|:--|:--|
| **Tabletop exercise** | Discussion d'un scénario autour d'une table : rôles, décisions, communication |
| **Red team** | Simule l'**attaquant** (Metasploit, Cobalt Strike, Kali Linux) |
| **Blue team** | **Défend** : détecte, analyse, répond |

Scénarios simples (phishing, ransomware) ou complexes (attaque en plusieurs étapes, fuite de données, coordination externe).

---

## 4. L'investigation numérique

| Étape | Objectif |
|:--|:--|
| **Identification** | Sécuriser la scène, éviter la contamination, déterminer le périmètre et les appareils |
| **Collection** | Acquérir les données de façon contrôlée en préservant leur **intégrité** |
| **Analysis** | Rechercher activité suspecte, fichiers cachés, horodatages, actions des utilisateurs |
| **Reporting** | Documenter résultats, méthodes et processus |

### L'ordre de volatilité

On collecte d'abord ce qui **disparaît le plus vite** :

| Ordre | Source |
|:-:|:--|
| 1 | **Registres CPU** et **cache** |
| 2 | **RAM**, table de routage, cache ARP, table des processus, fichiers temporaires et swap |
| 3 | **Disques** (HDD, SSD, clés USB) |
| 4 | Journaux distants et données de supervision |
| 5 | Configuration physique et topologie réseau |
| 6 | **Archives** et sauvegardes |

> [!WARNING]
> **Éteindre** une machine fait perdre la **RAM** : processus, connexions, clés de chiffrement. Certaines clés du registre (`HKLM\HARDWARE`) n'existent qu'en mémoire.

### L'acquisition

| Technique | Principe |
|:--|:--|
| **Disk imaging** | Copie **bit à bit** du support : on travaille sur la **copie**, jamais sur l'original |
| **Memory acquisition** | Capture de la RAM |
| **File carving** | Reconstituer des fichiers à partir de leurs **signatures**, sans le système de fichiers |
| Captures d'écran | Documentent un état visible, ne remplacent pas l'acquisition |

| Outil | Usage |
|:--|:--|
| **FTK** (*Forensic Toolkit*) | Suite d'investigation |
| **EnCase** | Acquisition et analyse |

| Contrainte | Conséquence |
|:--|:--|
| Appareil **BYOD** | L'organisation n'a pas forcément le **droit légal** de l'examiner |
| Données disponibles seulement **allumé** | Collecter avant toute extinction |
| Licences et documentation | À vérifier avant l'acquisition |

### La chaîne de conservation

La **chain of custody** documente **chaque manipulation** d'une preuve : identifiant, date et heure, qui l'a collectée ou transférée, actions réalisées, lieu de stockage, **vérifications d'intégrité** (hash). Sans elle, la preuve peut être **rejetée** en justice.

### Legal hold et eDiscovery

| Notion | Définition |
|:--|:--|
| **Legal hold** | Ordre de **préserver** toutes les données pertinentes pour une procédure : suspendre les suppressions automatiques, copier, isoler, restreindre les accès |
| **eDiscovery** | **Identifier, collecter et produire** les informations électroniques (ESI) dans un cadre juridique |

### Éthique de l'analyste

| Principe | Signification |
|:--|:--|
| **Avoiding bias** | Pas de conclusion préétablie |
| **Repeatable actions** | Actions documentées et **reproductibles** |
| **Preservation of evidence** | Intégrité des preuves |
| **Independence** | Analyste indépendant si risque de conflit d'intérêts |

Le rapport doit indiquer **quand** (*time*), **quoi** (*actions*) et **avec quel résultat** (*results*).

---

> [!TIP]
> **À retenir**
> - **Preparation → detection → analysis → containment → eradication → recovery → lessons learned**.
> - **RCA** = cause profonde, approche **no-blame** ; **AAR** = rapport après action.
> - **Threat hunting** = hypothèse + recherche proactive de ce que les règles ne voient pas.
> - Forensics : **ordre de volatilité** (CPU → RAM → disque → archives), **image disque** bit à bit, **chain of custody**, **legal hold** = préserver, **eDiscovery** = produire.
