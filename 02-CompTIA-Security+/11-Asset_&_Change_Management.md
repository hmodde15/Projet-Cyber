# Section 11 — Asset and Change Management

On ne protège bien que ce que l'on connaît. La **gestion des actifs** suit chaque équipement depuis son **achat** jusqu'à sa **destruction sécurisée**. La **gestion des changements** encadre toute modification de l'infrastructure pour éviter qu'une mise à jour mal préparée ne provoque une panne ou une faille. Ce sont deux processus clés de la sécurité opérationnelle.

---

## 1. L'acquisition

| Notion | Définition |
|:--|:--|
| **Acquisition** | **Obtenir** un bien ou un service |
| **Procurement** | **Tout le processus** : besoin, demande, validation, choix du fournisseur, achat, réception, suivi |
| **ITPR** (*IT Procurement Request*) | Demande formelle d'achat informatique |

| Mode d'achat | Principe |
|:--|:--|
| **Corporate credit card** | Carte d'entreprise pour les employés autorisés |
| **Individual purchase** | L'employé achète puis se fait **rembourser** |
| **Purchase order** (PO) | **Bon de commande** formel |

Le **processus d'approbation** vérifie le besoin réel, le budget, le respect des règles et un **niveau de risque acceptable** (produit sûr, fournisseur fiable).

---

## 2. Les appareils mobiles

| Modèle | Propriétaire | Principe | Liberté | Contrôle |
|:--|:--|:--|:--|:--|
| **BYOD** (*Bring Your Own Device*) | Employé | Appareil **personnel** utilisé pour le travail | Très élevée | Faible |
| **CYOD** (*Choose Your Own Device*) | Organisation | Choix dans une **liste approuvée** | Élevée | Élevé |
| **COPE** (*Corporate-Owned, Personally Enabled*) | Organisation | Appareil fourni, **usage personnel autorisé** | Moyenne | **Très élevé** |

Le **MDM** (*Mobile Device Management*) gère les appareils de façon centralisée : politiques, applications, configuration, chiffrement, conformité, **verrouillage et effacement à distance**.

---

## 3. La gestion des actifs

| Étape | Contenu |
|:--|:--|
| **Assignment / accountability** | Chaque actif a un **responsable** |
| **Classification** | Par fonction, valeur, criticité, sensibilité |
| **Monitoring / tracking** | **Inventaire** : identifiant, modèle, numéro de série, emplacement, utilisateur, état, date d'achat |
| **Enumeration** | Recenser et compter les actifs (inventaire, acquisition, retrait) |

Un inventaire à jour permet de détecter les **appareils non autorisés**, de déployer les **mises à jour** et de repérer les **vulnérabilités**.

---

## 4. La fin de vie

| Notion | Définition |
|:--|:--|
| **Decommissioning** | **Retirer** un actif de la production |
| **Disposal** | **Éliminer** l'actif |
| **Sanitization** | Rendre les données **irrécupérables** avant l'élimination (référence : **NIST SP 800-88**) |

| Méthode | Principe | Remarque |
|:--|:--|:--|
| **Overwriting / secure erase** | Écraser ou effacer de façon sécurisée | Réutilisation possible du support |
| **Cryptographic erase** | Détruire la **clé** de chiffrement : les données deviennent illisibles | **Très rapide**, idéal pour les SSD chiffrés |
| **Degaussing** | Champ magnétique puissant | Supports **magnétiques** uniquement (disques durs, bandes), **inefficace sur SSD** |
| **Destruction physique** | Broyage, pulvérisation, fusion, incinération | Le plus sûr |
| **Certification** | **Preuve** documentée de la destruction ou de l'effacement | Exigée pour la conformité |

**Rétention des données** : définir **quoi** conserver, **combien de temps** (certaines lois imposent des durées pour les données financières, médicales, juridiques), **où** et **comment supprimer**. Plus on garde de données, plus il faut en protéger.

---

## 5. La gestion des changements

Toute modification peut affecter la **disponibilité**, la **sécurité** et les **utilisateurs**. La gestion des changements l'introduit de manière **contrôlée**.

| Acteur | Rôle |
|:--|:--|
| **CAB** (*Change Advisory Board*) | Comité qui **évalue et approuve** les changements : impact, risques, dépendances, plan de retour arrière |
| **Change owner** | **Responsable** du changement : demande, coordination, suivi, documentation |
| **Stakeholders** | Parties concernées : **techniques** (admins, réseau, sécurité), **métier** (direction, finance), **utilisateurs finaux** |

```text
Préparation ─► Vision ─► Analyse d'impact ─► Tests ─► Approbation (CAB) ─► Fenêtre de maintenance ─► Mise en œuvre ─► Vérification ─► Documentation
                                                                                                          └─ échec ─► Backout plan
```

| Élément | Définition |
|:--|:--|
| **Impact analysis** | Conséquences si le changement échoue : effets immédiats, à long terme, dépendances, services touchés |
| **Maintenance window** | Période **planifiée** pour limiter l'impact (un changement urgent peut avoir lieu en dehors) |
| **Backout plan** | Plan pour **revenir à l'état précédent** en cas d'échec |
| **Testing** | Valider avant la production |
| **SOP** (*Standard Operating Procedure*) | Procédure **standardisée** étape par étape |

---

## 6. Les implications techniques

| Point | À vérifier |
|:--|:--|
| **Allow list / deny list** | Le changement ne bloque-t-il pas un élément nécessaire ? |
| **Restricted activities** | Des activités interdites sont-elles concernées ? |
| **Downtime** | Durée, utilisateurs touchés, conséquences métier |
| **Redémarrages** de services et d'applications | Indisponibilité, perte de données en transit |
| **Legacy applications** | Applications anciennes très sensibles aux changements |
| **Dependencies** | Base de données, API, authentification, réseau, services externes |

---

## 7. Documenter

Chaque changement doit indiquer **quoi**, **quand**, **pourquoi**, **par qui** et **avec quel résultat**. Le **version control** conserve l'historique des configurations et permet de revenir en arrière. Après un changement : mettre à jour la documentation, les **schémas**, les politiques et procédures, les tickets et demandes de changement.

---

> [!TIP]
> **À retenir**
> - **BYOD** = liberté maximale, **COPE** = contrôle maximal, **CYOD** = compromis ; **MDM** = gestion centralisée.
> - Fin de vie : **sanitization** (NIST SP 800-88), **cryptographic erase** (rapide), **degaussing** (magnétique seulement), **destruction**, **certification**.
> - Changement : **CAB** approuve, **change owner** pilote, **impact analysis**, **maintenance window**, **backout plan**, documentation.
