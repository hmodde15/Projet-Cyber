# Section 01 — Fundamentals of Security

Cette section pose le vocabulaire de base de la cybersécurité : la différence entre **menace**, **vulnérabilité** et **risque**, les trois piliers **CIA**, le modèle **AAA**, les **catégories et types de contrôles**, le **Zero Trust** et la démarche d'**analyse des écarts** (*gap analysis*). Ces notions reviennent dans toutes les autres sections de l'examen.

---

## 1. Sécurité des SI et sécurité de l'information

| Notion | Ce qu'elle protège |
|:--|:--|
| **Sécurité des systèmes d'information** (SSI) | Les **systèmes** qui stockent, traitent ou transmettent l'information : postes, serveurs, réseau, applications, cloud, systèmes industriels |
| **Sécurité de l'information** (InfoSec) | L'**information elle-même** contre l'accès, la modification, la divulgation, l'interruption ou la destruction non autorisés |

Les deux notions sont très liées et souvent employées l'une pour l'autre.

---

## 2. Menace, vulnérabilité, risque

| Notion | Définition | Exemples |
|:--|:--|:--|
| **Threat** (menace) | Ce qui **peut causer** un dommage : acteur, événement, situation | Attaquant, malware, phishing, DDoS, incendie, erreur humaine, employé malveillant |
| **Vulnerability** (vulnérabilité) | **Faiblesse** exploitable par une menace | Logiciel non patché, mauvaise configuration, mot de passe faible, port exposé, droits excessifs, absence de chiffrement |
| **Risk** (risque) | **Possibilité** qu'une menace exploite une vulnérabilité et provoque un **impact** | Un attaquant exploite un serveur non patché et chiffre les données |

> [!IMPORTANT]
> **Risque ≈ Probabilité × Impact.** Une menace sans vulnérabilité exploitable ne crée pas de risque significatif.

---

## 3. La triade CIA

| Pilier | Objectif | Question | Mesures |
|:--|:--|:--|:--|
| **Confidentiality** | Seules les personnes **autorisées** accèdent à l'information | Qui a le droit de voir ? | Chiffrement, contrôle d'accès, authentification, permissions |
| **Integrity** | Les données restent **exactes** et non modifiées sans autorisation | A-t-elle été modifiée ? | Hash, signature numérique, permissions, journalisation |
| **Availability** | Les systèmes sont **accessibles** quand on en a besoin | Est-ce disponible ? | Sauvegardes, redondance, RAID, haute disponibilité, anti-DDoS |

> [!NOTE]
> L'examen ajoute souvent la **non-répudiation** : l'impossibilité de nier une action (signature numérique, journaux horodatés).

---

## 4. Le modèle AAA

| Élément | Question | Exemples |
|:--|:--|:--|
| **Authentication** | Qui es-tu ? (le prouver) | Mot de passe, certificat, biométrie, MFA, token |
| **Authorization** | Qu'as-tu le droit de faire ? | Lire un dossier mais pas modifier la configuration |
| **Accounting** | Qu'as-tu fait ? | Journaux de connexion, d'accès aux fichiers, de modifications |

| Facteur d'authentification | Exemple |
|:--|:--|
| **Something you know** | Mot de passe, PIN |
| **Something you have** | Téléphone, token, carte à puce |
| **Something you are** | Empreinte digitale, visage |

L'**accounting** produit un **audit trail** : une trace chronologique de **qui** a fait **quoi**, **quand** et **où**. Il sert aux investigations, à la forensic, à la conformité et à la détection. Exemple : l'**Event ID 4624** (connexion réussie) sous Windows ; outils : Syslog, journaux Windows, SIEM.

---

## 5. Les catégories de contrôles (leur nature)

| Catégorie | Principe | Exemples |
|:--|:--|:--|
| **Technical** | Matériel ou logiciel | Pare-feu, EDR, IDS/IPS, chiffrement, MFA, segmentation |
| **Managerial** | Gouvernance, stratégie, gestion des risques | Politiques, analyse de risques, programme de sensibilisation, gestion des fournisseurs |
| **Operational** | Procédures et opérations quotidiennes, réalisées par des personnes | Sauvegardes, revue des comptes, onboarding/offboarding, formation |
| **Physical** | Protection des locaux, équipements et personnes | Badges, caméras, gardiens, salle serveur verrouillée, destruction de documents |

---

## 6. Les types de contrôles (leur rôle)

| Type | Rôle | Moment | Exemples |
|:--|:--|:--|:--|
| **Preventive** | **Empêcher** l'incident | Avant | Pare-feu, MFA, contrôle d'accès, porte verrouillée |
| **Deterrent** | **Dissuader** l'attaquant | Avant | Panneau « site sous vidéosurveillance », bannière légale de connexion |
| **Detective** | **Détecter** l'incident | Pendant / après | IDS, SIEM, journaux, caméra, alertes EDR |
| **Corrective** | **Corriger** et restaurer | Après | Restauration de sauvegarde, suppression d'un malware, réinstallation |
| **Compensating** | **Remplacer** un contrôle impossible à appliquer | | Application sans MFA : segmentation, accès restreint, surveillance renforcée |
| **Directive** | **Imposer** un comportement attendu | | Politique de sécurité, procédure, règles d'usage |

> [!TIP]
> Un même contrôle peut avoir plusieurs types : une **caméra** est à la fois **dissuasive** et **détective**.

---

## 7. Zero Trust

Principe : **« Never trust, always verify »**. Être sur le réseau interne ne donne **aucune confiance implicite** : chaque accès est vérifié.

| Principe | Application |
|:--|:--|
| Vérifier explicitement | Identité, appareil, contexte de chaque connexion |
| **Moindre privilège** | Accès limité au strict nécessaire |
| Segmentation | Ressources isolées, accès accordé ressource par ressource |
| Surveillance continue | Réévaluation régulière des autorisations |

---

## 8. Gap analysis et POA&M

La **gap analysis** compare l'**état actuel** à l'**état souhaité** pour identifier les **écarts** et planifier leur correction.

| Étape | Action |
|:-:|:--|
| 1 | **Définir le périmètre** : réseau, processus, conformité, postes |
| 2 | **Collecter** l'état actuel : configurations, procédures, outils, résultats d'audit |
| 3 | **Analyser les écarts** : état actuel ↔ état souhaité |
| 4 | **Planifier** : actions, priorités, responsables, ressources, délais |

| Type | Écarts recherchés | Exemples |
|:--|:--|:--|
| **Technical gap analysis** | Capacités techniques | Pas d'EDR, pas de MFA, systèmes non patchés, logs insuffisants |
| **Business gap analysis** | Processus et capacités métier | Gestion des fournisseurs défaillante, processus d'approbation insuffisant |

Le **POA&M** (*Plan of Action and Milestones*) transforme les écarts en **actions suivies** :

| Problème | Risque | Action | Priorité | Responsable | Échéance |
|:--|:--|:--|:--|:--|:--|
| Serveurs non patchés | Exploitation d'une vulnérabilité | Déployer les correctifs | Haute | Équipe système | 30 jours |
| Pas de MFA | Compromission de comptes | Déployer la MFA | Haute | Équipe sécurité | 60 jours |
| Logs insuffisants | Détection difficile | Centraliser dans un SIEM | Moyenne | SOC | 90 jours |

---

> [!TIP]
> **À retenir**
> - **Threat** = ce qui peut nuire, **Vulnerability** = la faiblesse, **Risk** = probabilité × impact.
> - **CIA** : confidentialité, intégrité, disponibilité ; **AAA** : qui es-tu, que peux-tu faire, qu'as-tu fait.
> - Catégories : **Technical, Managerial, Operational, Physical** ; types : **Preventive, Deterrent, Detective, Corrective, Compensating, Directive**.
> - **Gap analysis** : état actuel → écarts → état souhaité ; **POA&M** : écarts → actions datées et suivies.
