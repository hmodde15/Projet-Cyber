# Section 14 — Cloud, Virtualization and Architecture

Les architectures modernes mélangent **sur site**, **cloud**, **machines virtuelles**, **conteneurs**, **serverless** et **infrastructure as code**, auxquels s'ajoutent les objets connectés et les systèmes industriels. Chaque modèle déplace les responsabilités et apporte ses propres risques. Cette section présente ces architectures et la façon de les sécuriser.

---

## 1. Sur site et cloud

| Critère | **On-premises** | **Cloud** |
|:--|:--|:--|
| Infrastructure | Gérée par l'organisation, dans ses locaux | Fournie par un prestataire, à la demande |
| Coût | Investissement matériel (CAPEX) | Paiement à l'usage (OPEX) ; attention aux frais de transfert |
| Scalability / responsiveness | Lente : achat de matériel | **Rapide** et flexible |
| Déploiement | Installation physique | Rapide |
| Patchs | L'organisation patche tout | Le fournisseur patche **ses** couches |
| Énergie, compute | À prévoir soi-même | Gérés par le fournisseur |
| Risque | Assumé par l'organisation | **Partiellement transféré** : la responsabilité des données reste au client |

| Notion | Définition |
|:--|:--|
| **Availability** | Accéder au service quand on en a besoin |
| **Resilience** | Récupérer après une panne et continuer |
| **Responsiveness** | S'adapter vite à la demande |
| **Scalability** | Absorber une hausse de charge |

### Modèles de service et responsabilité partagée

| Modèle | Le fournisseur gère | Le client gère |
|:--|:--|:--|
| **IaaS** (ex. VM cloud) | Physique, réseau, virtualisation | **OS**, middleware, applications, données, identités |
| **PaaS** (ex. plateforme d'application) | + OS, middleware, runtime | Applications, **données**, identités |
| **SaaS** (ex. Microsoft 365) | Presque tout | **Données**, **identités**, configuration des accès |

La **responsibility matrix** précise cette répartition. Quel que soit le modèle, le client reste responsable de ses **données**, de ses **identités** et de ses **configurations**.

| Modèle de déploiement | Description |
|:--|:--|
| **Public** | Infrastructure mutualisée entre clients |
| **Private** | Dédiée à une organisation |
| **Community** | Partagée par des organisations aux besoins communs |
| **Hybrid** | Combinaison sur site, privé et public : sécurité des données, conformité, **interopérabilité**, coût à évaluer |

### Risques du cloud

| Risque | Mesures |
|:--|:--|
| Serveurs physiques **partagés** (isolation insuffisante) | Recommandations du fournisseur, surveillance |
| Environnement virtuel mal sécurisé | Modèles de VM durcis, patchs, accès admin limités |
| Gestion des accès faible | **MFA**, moindre privilège, revue des droits |
| Mesures obsolètes | Patchs, veille sur les menaces |
| **Single point of failure** | Redondance sans dépendance commune |
| Authentification ou chiffrement faibles | MFA, chiffrement fort, gestion des clés |
| **Data remnants** (données résiduelles) | Procédures de suppression, vérification de l'effacement |

---

## 2. Virtualisation

| Hyperviseur | Fonctionnement | Exemples |
|:--|:--|:--|
| **Type 1** (*bare metal*) | Directement **sur le matériel** | VMware ESXi, Hyper-V, Xen |
| **Type 2** (*hosted*) | Au-dessus d'un **OS hôte** | VirtualBox, VMware Workstation |

| Risque | Description |
|:--|:--|
| **VM escape** | Sortir de l'isolation d'une VM pour atteindre l'**hôte** ou d'autres VM |
| **Privilege escalation** | Obtenir des privilèges supérieurs |
| **Live migration** | Déplacement d'une VM entre hôtes : le flux doit être protégé |
| **Resource reuse** | Mémoire ou stockage réutilisés sans nettoyage : données résiduelles |
| **VM sprawl** | Prolifération de VM **oubliées** et non patchées |

Sécuriser : patcher l'hyperviseur et les VM, authentification forte, limiter les échanges VM ↔ hôte, désactiver les fonctions inutiles, surveiller.

---

## 3. Conteneurs, serverless, microservices

| Architecture | Principe | Avantages | Points d'attention |
|:--|:--|:--|:--|
| **Containers** | Application isolée, **partage le noyau** de l'hôte | Léger, rapide, portable, reproductible | Sécuriser images, secrets, permissions, hôte |
| **Serverless** | Le fournisseur gère l'infrastructure ; on déploie des **fonctions** | Mise à l'échelle automatique, paiement à l'usage | **Vendor lock-in** |
| **Microservices** | Application découpée en **petits services** reliés par API | Évolutivité, déploiement indépendant, panne contenue | Complexité, cohérence des données, latence, **surface d'API** |
| **Monolithe** | Application d'un seul bloc | Simple | Tout redéployer à chaque changement |

| Outil | Rôle |
|:--|:--|
| **Docker** | Créer et exécuter des conteneurs |
| **Kubernetes** | **Orchestrer** les conteneurs |
| **OpenShift** | Plateforme Kubernetes de Red Hat |

---

## 4. Infrastructure réseau

| Séparation | Principe |
|:--|:--|
| **Air gap** (physique) | Aucune connexion avec les autres réseaux ; reste vulnérable aux supports amovibles et aux accès physiques (Stuxnet) |
| **Logical separation** | **VLAN**, sous-réseaux, règles de pare-feu |

| Plan du **SDN** (*Software-Defined Networking*) | Rôle |
|:--|:--|
| **Data plane** | **Transfère** les paquets |
| **Control plane** | **Décide** du routage (contrôleur centralisé) |
| **Application plane** | Applications qui expriment les besoins au contrôleur |

---

## 5. Infrastructure as Code

L'**IaC** décrit l'infrastructure dans des **fichiers** (YAML, JSON, **HCL** pour Terraform) versionnés, relus et testés.

| Notion | Définition |
|:--|:--|
| **Idempotence** | Rejouer l'opération donne **toujours le même état** final |
| **Snowflake system** | Système configuré à la main, **unique**, impossible à reproduire : ce que l'IaC évite |

| Avantages | Risques |
|:--|:--|
| Rapidité, cohérence, scalabilité, auditabilité, conformité | Une erreur se **propage partout**, **secrets** dans le code, droits sur le dépôt |

---

## 6. Centralisé ou décentralisé

| Architecture | Avantages | Risques |
|:--|:--|:--|
| **Centralized** | Contrôle, cohérence, gestion uniforme | Point de défaillance unique possible, cible attractive |
| **Decentralized** | Résilience, évolutivité, répartition | Gestion complexe, politiques difficiles à uniformiser |

---

## 7. IoT, systèmes industriels et embarqués

| Notion | Définition |
|:--|:--|
| **IoT** | Objets connectés : **hubs**, **smart devices**, **wearables**, **sensors** |
| **ICS** | Systèmes de contrôle **industriels** |
| **DCS** | Contrôle industriel **distribué** sur plusieurs contrôleurs |
| **PLC** | **Automate** programmable qui pilote une machine |
| **SCADA** | **Supervision** et acquisition de données sur des sites dispersés (électricité, eau, pipelines) |
| **Embedded system** | Système informatique **intégré** à un équipement |
| **RTOS** | Système d'exploitation **temps réel** (contraintes de délai) |

| Risques | Mesures |
|:--|:--|
| Mots de passe par défaut, services exposés, firmware non mis à jour, **impossibilité de patcher** | Changer les identifiants, désactiver les services inutiles, **segmenter** (séparer IT et OT), filtrer, surveiller |
| Équipements industriels sensibles aux interruptions | Patchs **planifiés et testés** |
| Composant ancien non corrigeable | **Wrapper** (couche de contrôle autour), **contrôle du firmware**, isolation, remplacement |

---

> [!TIP]
> **À retenir**
> - **IaaS** : le client gère l'OS ; **PaaS** : l'application ; **SaaS** : seulement données et accès. Les **données** restent toujours au client.
> - Hyperviseur **type 1** = sur le matériel, **type 2** = sur un OS ; **VM escape** = sortir de la VM.
> - Conteneurs = partagent le **noyau** ; serverless = **vendor lock-in** ; IaC = **idempotence**, évite les **snowflakes**.
> - SDN : **data plane** transfère, **control plane** décide ; **SCADA / PLC / ICS** : segmenter et patcher avec prudence.
