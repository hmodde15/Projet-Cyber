# Section 09 — Third-Party and Supply Chain Risk

Une organisation dépend de nombreux **tiers** : fabricants de matériel, éditeurs de logiciels, prestataires, infogérants. Chacun peut devenir une porte d'entrée : une mise à jour logicielle piégée ou un prestataire compromis donne accès à tous ses clients. Cette section explique comment **choisir**, **évaluer**, **encadrer par contrat** et **surveiller** ces tiers.

---

## 1. Les acteurs de la chaîne

| Acteur | Rôle |
|:--|:--|
| **Hardware manufacturer** | Fabrique le matériel (risque de composant piégé ou contrefait) |
| **Software developer** | Édite les logiciels (risque de mise à jour compromise, de dépendance vulnérable) |
| **Service provider** | Fournit un service (cloud, télécom) |
| **MSP** (*Managed Service Provider*) | **Gère** une partie de l'IT : souvent des accès **privilégiés** chez ses clients |
| **Vendor** | Fournit des biens ou services à l'organisation |
| **Supplier** | Participe à la production ou à la livraison de produits ou composants |

> [!IMPORTANT]
> Le risque ne s'arrête pas au fournisseur direct : ses propres **sous-traitants** font aussi partie de la chaîne.

```text
Organisation ─► Vendor ─► Supplier ─► Sous-traitant ─► …
```

Pour un **MSP**, on évalue la sécurité des données, la confidentialité, ses protocoles de cybersécurité et sa capacité à **réagir à une compromission**.

---

## 2. Choisir et évaluer un fournisseur

| Méthode | Principe |
|:--|:--|
| **Due diligence** | Évaluation **approfondie** : stabilité financière, historique, références clients, pratiques réelles sur le terrain |
| **Vendor questionnaire** | Questionnaire détaillé sur les opérations, la sécurité et la conformité |
| **Vendor assessment** | Évaluation de la **sécurité**, de la **fiabilité** et de la **performance** |
| **Contract review** | Vérification des clauses du contrat |
| **Penetration testing** | Test d'intrusion du système ou service fourni |
| **Right-to-audit clause** | Clause qui donne le **droit d'auditer** le fournisseur |
| **Internal audit** | Évaluation menée par l'organisation elle-même |
| **Independent assessment** | Évaluation par un **tiers indépendant** |
| **Supply chain analysis** | Examen de **tous les maillons** de la chaîne |

> [!WARNING]
> Un **conflit d'intérêts** (relation personnelle ou financière avec un fournisseur) peut fausser la sélection : il doit être déclaré et écarté.

---

## 3. Les contrats

| Contrat | Contenu |
|:--|:--|
| **SLA** (*Service Level Agreement*) | **Niveaux de service** : disponibilité, délais de réponse, performance, pénalités |
| **MSA** (*Master Service Agreement*) | **Cadre général** de la relation, valable pour plusieurs prestations |
| **SOW** (*Statement of Work*) | **Travail précis** à réaliser : livrables, délais, jalons |
| **NDA** (*Non-Disclosure Agreement*) | **Confidentialité** des informations échangées |
| **MOA** (*Memorandum of Agreement*) | Accord formalisant des **engagements** et responsabilités |
| **MOU** (*Memorandum of Understanding*) | **Intention commune**, moins contraignant que le MOA |
| **BPA** (*Business Partnership Agreement*) | Conditions d'un **partenariat** commercial (répartition des gains, responsabilités) |

> [!TIP]
> Ordre classique : un **MSA** fixe le cadre, puis un **SOW** par projet, encadré par un **SLA** et un **NDA**.

---

## 4. Le cycle de gestion des tiers

```text
Sélection ─► Due diligence ─► Évaluation ─► Contrat ─► Surveillance continue ─► Réévaluation périodique ─► Reporting
```

Le risque fournisseur se surveille **pendant toute la relation**, pas seulement à la signature.

---

> [!TIP]
> **À retenir**
> - Le risque **supply chain** inclut les fournisseurs **et** leurs sous-traitants ; les **MSP** ont souvent des accès privilégiés.
> - Évaluation : **due diligence**, **questionnaires**, **right to audit**, **independent assessment**, **pentest**.
> - **SLA** = niveaux de service, **MSA** = cadre, **SOW** = travail précis, **NDA** = confidentialité, **MOU** = intention, **MOA** = engagements, **BPA** = partenariat.
