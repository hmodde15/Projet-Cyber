# Section 13 — Cyber Resilience and Redundancy

La **cyber-résilience** est la capacité à continuer de fournir les services essentiels **malgré** un incident, et à revenir rapidement à la normale. Elle repose sur la **redondance** (éviter les points de défaillance uniques), la **haute disponibilité**, une **alimentation** fiable, des **sauvegardes** testées et des plans de **continuité** (BCP) et de **reprise** (DRP).

---

## 1. Redondance et haute disponibilité

| Notion | Définition |
|:--|:--|
| **Redundancy** | **Dupliquer** un élément critique pour qu'une panne n'arrête pas le service |
| **High availability** (HA) | Capacité d'un service à rester disponible en **réduisant les interruptions** |
| **Load balancing** | **Répartir la charge** entre plusieurs ressources |
| **Clustering** | Plusieurs nœuds fonctionnent comme **un seul système** : si l'un tombe, les autres prennent le relais |

| Élément redondé | Exemple |
|:--|:--|
| Alimentation | Deux blocs d'alimentation par serveur |
| Réseau | Plusieurs liens et chemins |
| Serveurs | Ferme équilibrée, cluster |
| Fournisseurs | Deux opérateurs, **multi-cloud** (attention aux dépendances communes) |
| Stockage | RAID, réplication |

> [!WARNING]
> La redondance **ne remplace pas une sauvegarde** : une réplication recopie aussi une **suppression** ou une **corruption**.

| Disponibilité | Indisponibilité par an |
|:--|--:|
| 99 % | 3 j 15 h |
| 99,9 % | 8 h 46 min |
| 99,99 % | 52 min 34 s |
| **99,999 %** (« cinq neuf ») | **5 min 15 s** |
| 99,9999 % | 31,5 s |

---

## 2. Le RAID

| Niveau | Fonctionnement | Disques min. | Pannes tolérées |
|:--|:--|:-:|:--|
| **RAID 0** | **Striping** : données réparties, performance | 2 | **Aucune** |
| **RAID 1** | **Mirroring** : copie identique | 2 | 1 |
| **RAID 5** | Striping + **parité** répartie | 3 | 1 |
| **RAID 6** | Striping + **double parité** | 4 | 2 |
| **RAID 10** | **Miroirs** agrégés en **striping** | 4 | 1 par miroir |

> [!IMPORTANT]
> Le **RAID n'est pas une sauvegarde** : il protège d'une panne de disque, pas d'une suppression, d'un ransomware ou d'un sinistre.

---

## 3. La planification de capacité

Le **capacity planning** garantit les ressources nécessaires, aujourd'hui et demain, au meilleur coût.

| Axe | Ce qu'on anticipe |
|:--|:--|
| **People** | Compétences, recrutement, formation |
| **Technology** | Usage actuel des ressources et croissance |
| **Infrastructure** | Espace, électricité, refroidissement, connectivité |
| **Process** | Workflows, automatisation, sous-traitance pour absorber les pics |

---

## 4. L'alimentation électrique

| Perturbation | Description |
|:--|:--|
| **Surge** | **Hausse** de tension prolongée |
| **Spike** | Hausse **très brève** (foudre) |
| **Sag** | **Baisse** temporaire de tension |
| **Undervoltage** (*brownout*) | Tension basse **prolongée** |
| **Full power loss** (*blackout*) | **Coupure** complète |

| Équipement | Rôle |
|:--|:--|
| **Line conditioner** | **Stabilise** la tension |
| **UPS** (onduleur) | Batteries : alimentation de **courte durée** pour tenir ou arrêter proprement |
| **Generator** | Alimentation de **longue durée**, prend le relais de l'UPS |
| **PDU** (*Power Distribution Unit*) | **Distribue** l'électricité vers les équipements d'une baie |

---

## 5. Les sauvegardes

| Emplacement / état | Définition |
|:--|:--|
| **Onsite** | Sur le site principal : restauration rapide |
| **Offsite** | Sur un **autre site** : protège d'un sinistre local |
| **Offline** | **Déconnectée** du réseau : protège des **ransomwares** |

> [!NOTE]
> **Offsite** décrit l'**emplacement**, **offline** l'**état de connexion**. La règle **3-2-1** : 3 copies, sur 2 supports différents, dont 1 hors site.

| Type de sauvegarde | Contenu | Restauration |
|:--|:--|:--|
| **Full** | Tout | La plus simple |
| **Incremental** | Changements depuis la **dernière sauvegarde** (quelle qu'elle soit) | Full + **toutes** les incrémentales |
| **Differential** | Changements depuis la **dernière complète** | Full + **la dernière** différentielle |

| Technique | Principe | Limite |
|:--|:--|:--|
| **Snapshot** | État d'un système à un **instant donné** | Dépend souvent du stockage d'origine : pas une sauvegarde indépendante |
| **Replication** | Copie en **temps réel** ou quasi réel | Recopie aussi les erreurs et les suppressions |
| **Journaling** | Enregistre chaque **modification** | Gérer la taille, la rétention et la protection du journal |

| Bonne pratique | Pourquoi |
|:--|:--|
| Fréquence alignée sur le **RPO** | RPO de 4 h → sauvegarde au moins toutes les 4 h |
| **Chiffrer** les sauvegardes (au repos et en transit) et protéger les clés | Une sauvegarde volée est une fuite |
| **Tester les restaurations** | Une sauvegarde jamais restaurée n'est pas fiable |

**Restauration** : choisir la bonne sauvegarde → restaurer → **valider l'intégrité** → tester → documenter → informer les parties concernées.

---

## 6. Continuité et reprise

| Plan | Objectif | Exemples |
|:--|:--|:--|
| **BCP** (*Business Continuity Plan*) | **Maintenir** les fonctions métier essentielles **pendant** la perturbation | Télétravail si le site est inaccessible, autre prestataire de paiement |
| **DRP** (*Disaster Recovery Plan*) | **Restaurer** les systèmes et l'infrastructure **après** un sinistre | Restauration depuis les sauvegardes, bascule vers un site de secours |

Le DRP fait partie du dispositif global de continuité.

| Site de secours | Prêt à l'emploi | Coût |
|:--|:--|:--|
| **Hot site** | Équipé et à jour : bascule en **minutes / heures** | Élevé |
| **Warm site** | Équipé partiellement : **heures / jours** | Moyen |
| **Cold site** | Locaux et énergie seulement : **jours / semaines** | Faible |

| Test du plan | Principe |
|:--|:--|
| **Tabletop exercise** | Discussion d'un scénario autour d'une table |
| **Simulation** | Mise en situation sans toucher la production |
| **Parallel processing** | Le site de secours traite en parallèle de la production |
| **Failover** | Bascule réelle vers le secours |

### Gouvernance des plans

| Élément | Rôle |
|:--|:--|
| **Senior management** | Sponsorise : priorités et ressources |
| **Business continuity committee** | Représentants de **tous** les services |
| **Scope** | Périmètre défini pour éviter le **scope creep** |
| Risk appetite / tolerance | Niveau de risque accepté |
| Organisation | Par fonction métier, système, site ou scénario |

---

> [!TIP]
> **À retenir**
> - **RAID 0** = performance sans tolérance, **1** = miroir, **5** = parité (1 panne), **6** = double parité (2 pannes), **10** = miroir + striping ; le RAID **n'est pas une sauvegarde**.
> - **Surge / spike** = surtension, **sag** = baisse brève, **undervoltage** = baisse prolongée ; **UPS** court terme, **générateur** long terme.
> - **Offsite** = autre lieu, **offline** = déconnecté ; **incrémentale** = depuis la dernière sauvegarde, **différentielle** = depuis la dernière complète.
> - **BCP** = continuer l'activité, **DRP** = restaurer l'IT ; sites **hot / warm / cold**.
