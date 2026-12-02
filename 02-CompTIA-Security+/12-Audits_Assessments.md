# Section 12 — Audits and Assessments

Une organisation doit **vérifier** régulièrement que ses contrôles existent, fonctionnent et respectent les exigences. Plusieurs démarches répondent à des questions différentes : l'**audit** contrôle la conformité, l'**assessment** évalue les risques, le **pentest** prouve qu'une faille est exploitable, et l'**attestation** fournit une confirmation formelle. Elles peuvent être menées en **interne** ou par un **tiers**.

| Démarche | Question | Exemple sur les accès |
|:--|:--|:--|
| **Audit** | Les contrôles respectent-ils les exigences ? | Les droits sont-ils approuvés et retirés à temps ? |
| **Assessment** | Quels sont les risques et vulnérabilités ? | Quelles faiblesses dans la gestion des accès ? |
| **Examination** | Inspection approfondie de l'infrastructure, des politiques, des contrôles | |
| **Pentest** | La faille est-elle **réellement exploitable** ? | Peut-on obtenir un accès non autorisé ? |
| **Attestation** | Peut-on **confirmer formellement** le résultat ? | Lettre attestant que le test a été réalisé |

---

## 1. En interne

| Démarche | Description |
|:--|:--|
| **Internal audit** | Évaluation systématique des **contrôles internes** et de la **conformité** |
| **Audit committee** | Comité qui **supervise** l'audit et la conformité |
| **Internal assessment** | Analyse interne des risques : **threat modeling**, scans de vulnérabilités, tests manuels, impact, recommandations |
| **Self-assessment** | L'organisation **s'évalue elle-même** au regard d'un standard (ex. checklist cyber du MCIT) |

| Étape d'un audit des accès |
|:--|
| 1. Examiner les **politiques** et procédures |
| 2. Examiner les **droits** attribués |
| 3. Vérifier les **approbations** et la **révocation** rapide |
| 4. **Tester** l'efficacité des contrôles |
| 5. **Documenter** et recommander des améliorations |

---

## 2. En externe

| Démarche | Description |
|:--|:--|
| **External audit** | Évaluation par une **entité externe**, souvent exigée par une réglementation |
| **External assessment** | **Regard indépendant** sur la posture de risque : gouvernance, risques, conformité |
| **Independent third-party audit** | Auditeur sans intérêt dans l'organisation : **validation indépendante**, confiance des clients et régulateurs |

| Réglementation | Domaine |
|:--|:--|
| **RGPD / GDPR** | Données personnelles (UE) |
| **HIPAA** | Santé (US) |
| **PCI DSS** | Cartes de paiement |
| **SOX** (*Sarbanes-Oxley*) | Comptes financiers des sociétés cotées (US) |
| **GLBA** | Données financières des clients (US) |

---

## 3. Le test d'intrusion

Un **pentest** est une **simulation contrôlée** d'attaque, dans un **périmètre** et un **cadre autorisés**, pour prouver l'exploitabilité, identifier les chemins d'attaque et mesurer l'efficacité des défenses.

| Type | Description |
|:--|:--|
| **Physical pentest** | Teste la sécurité **physique** : accès, procédures, vigilance du personnel |
| **Offensive** | Reproduit un **attaquant** : jusqu'où peut-il aller ? |
| **Defensive** | Mesure la capacité à **détecter et répondre** |
| **Integrated** | Combine les deux |

| Équipe | Rôle |
|:--|:--|
| **Red team** | **Attaque** |
| **Blue team** | **Défend** : détection et réponse |
| **Purple team** | **Collaboration** red + blue pour améliorer la détection |

| Connaissance de la cible | Principe |
|:--|:--|
| **Known environment** (*white box*) | Toutes les informations fournies |
| **Partially known** (*grey box*) | Informations partielles |
| **Unknown environment** (*black box*) | Aucune information : proche d'un attaquant externe |

| Reconnaissance | Principe | Exemples |
|:--|:--|:--|
| **Passive** | **Sans interaction** directe avec la cible | OSINT, DNS publics, moteurs de recherche, documents publics |
| **Active** | **Interaction directe** | Scans de ports, identification des services |

---

## 4. Les attestations

| Type | Ce qui est confirmé |
|:--|:--|
| **Attestation of findings** | Exactitude des résultats d'une évaluation |
| **Letter of attestation** | Preuve qu'une activité (pentest) a été réalisée : portée, période, conclusions |
| **Software attestation** | Le logiciel n'a pas été **altéré** |
| **Hardware attestation** | Le matériel correspond à l'état attendu |
| **System attestation** | La **posture de sécurité** d'un système est conforme (configuration, composants) |

---

> [!TIP]
> **À retenir**
> - **Audit** = conformité des contrôles, **assessment** = risques et vulnérabilités, **pentest** = exploitabilité, **attestation** = confirmation formelle.
> - **Externe** = regard indépendant, souvent requis par **RGPD, HIPAA, PCI DSS, SOX**.
> - Reconnaissance **passive** (OSINT) vs **active** (scans) ; environnement **known / partially known / unknown**.
> - **Red** attaque, **blue** défend, **purple** fait collaborer les deux.
