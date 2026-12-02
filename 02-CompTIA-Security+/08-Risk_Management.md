# Section 08 — Risk Management

La **gestion des risques** consiste à **identifier**, **évaluer** et **traiter** les événements incertains qui peuvent nuire aux objectifs de l'organisation. Elle permet de décider en connaissance de cause où investir, quels risques accepter et lesquels réduire. L'examen attend notamment la maîtrise des **calculs quantitatifs** (SLE, ALE) et des **quatre stratégies** de traitement.

```text
Identifier ─► Évaluer (qualitatif / quantitatif) ─► Traiter (éviter, réduire, transférer, accepter) ─► Surveiller et rendre compte
```

---

## 1. Identifier et évaluer

| Fréquence d'évaluation | Principe |
|:--|:--|
| **Ad hoc** | Ponctuelle, selon un besoin |
| **Recurring** | À intervalle régulier |
| **One-time** | Une seule fois (nouveau projet, nouveau système) |
| **Continuous** | En permanence (surveillance automatisée) |

| Méthode d'identification | Principe |
|:--|:--|
| **Brainstorming** | Réflexion collective |
| **Checklists** | Liste de risques connus |
| **Interviews** | Questionner les personnes qui connaissent le système |
| **Scenario analysis** | Étudier des scénarios et leurs conséquences |

---

## 2. Analyse d'impact métier et indicateurs de reprise

La **BIA** (*Business Impact Analysis*) mesure les conséquences d'une **interruption** sur les processus métier, identifie les fonctions **critiques** et fixe les **priorités de reprise**.

| Indicateur | Question | Exemple |
|:--|:--|:--|
| **RTO** (*Recovery Time Objective*) | Combien de **temps** peut-on rester **indisponible** ? | 4 heures |
| **RPO** (*Recovery Point Objective*) | Combien de **données** (en temps) peut-on **perdre** ? | 1 heure → sauvegarde au moins toutes les heures |
| **MTTR** (*Mean Time To Repair*) | Temps **moyen de réparation** | |
| **MTBF** (*Mean Time Between Failures*) | Temps **moyen entre deux pannes** (fiabilité) | |

> [!TIP]
> **RTO = temps d'arrêt**, **RPO = perte de données**. Un MTBF **élevé** et un MTTR **faible** sont souhaitables.

---

## 3. Le registre des risques

Le **risk register** centralise et suit tous les risques identifiés.

| Champ | Contenu |
|:--|:--|
| **Description** | Le risque |
| **Likelihood** | La probabilité |
| **Impact** | La conséquence |
| **Risk level** | **Impact × probabilité** |
| **Outcome** | Le résultat si le risque se réalise |
| **Cost** | Coût du risque ou de son traitement |
| **Risk owner** | Le **responsable** du risque |

| Notion | Définition |
|:--|:--|
| **Risk threshold** | Niveau à partir duquel une action est requise |
| **Risk appetite** | Niveau **global** de risque que l'organisation accepte pour atteindre ses objectifs |
| **Risk tolerance** | **Écart** acceptable autour de cet appétit |
| **Risk acceptance** | **Décision** d'accepter un risque précis |
| **KRI** (*Key Risk Indicator*) | Indicateur qui signale une **hausse** du risque (incidents, échecs de connexion, vulnérabilités critiques) |

| Appétit pour le risque | Attitude |
|:--|:--|
| **Expansionary** | Accepte plus de risque pour plus de gains |
| **Neutral** | Équilibre risque et rendement |
| **Conservative** | Minimise le risque, quitte à gagner moins |

---

## 4. Analyse qualitative et quantitative

| Analyse | Méthode | Exemple |
|:--|:--|:--|
| **Qualitative** | Catégories (faible, moyen, élevé) | Probabilité élevée × impact élevé = risque **élevé** |
| **Quantitative** | Valeurs **financières** | ALE de 2 500 $ par an |

| Terme | Définition | Formule |
|:--|:--|:--|
| **AV** (*Asset Value*) | Valeur de l'actif | |
| **EF** (*Exposure Factor*) | **Pourcentage** de l'actif perdu lors d'un incident | 0 % à 100 % |
| **SLE** (*Single Loss Expectancy*) | Perte pour **un** incident | **SLE = AV × EF** |
| **ARO** (*Annualized Rate of Occurrence*) | Nombre d'incidents attendus **par an** | 0,5 = une fois tous les deux ans |
| **ALE** (*Annualized Loss Expectancy*) | Perte attendue **par an** | **ALE = SLE × ARO** |

```text
AV = 10 000 $   EF = 50 %   ARO = 0,5
SLE = 10 000 × 0,50 = 5 000 $
ALE = 5 000 × 0,5   = 2 500 $ / an
```

> [!NOTE]
> L'ALE sert à justifier une dépense : une mesure qui coûte **plus que l'ALE** qu'elle évite n'est pas rentable.

---

## 5. Les stratégies de traitement

| Stratégie | Principe | Exemple |
|:--|:--|:--|
| **Avoid** (éviter) | **Supprimer** l'activité qui crée le risque | Abandonner un service non indispensable exposé sur Internet |
| **Mitigate** (réduire) | Mettre des **contrôles** pour baisser la probabilité ou l'impact | MFA, sauvegardes, segmentation |
| **Transfer** (transférer) | **Déplacer** les conséquences financières vers un tiers | **Cyber-assurance**, contrat avec **clause d'indemnisation** |
| **Accept** (accepter) | **Accepter** consciemment le risque | Coût du contrôle supérieur à la perte possible |

> [!IMPORTANT]
> Le **transfert** ne supprime pas le risque : il en déplace le **coût**. L'organisation reste responsable vis-à-vis de ses clients et des régulateurs.

---

## 6. Surveiller et rendre compte

| Notion | Définition |
|:--|:--|
| **Residual risk** | Risque qui **reste** après la mise en place des contrôles |
| **Control risk** | Risque qu'un **contrôle échoue** : mal configuré, contourné, obsolète |
| **Risk monitoring** | Suivre l'évolution des risques et l'efficacité des contrôles |
| **Risk reporting** | Communiquer aux parties prenantes : risques, niveaux, mesures, risques résiduels |

```text
Risque inhérent ─► Contrôles ─► Risque résiduel (à accepter ou à traiter de nouveau)
```

La gestion des risques sert à **décider en connaissance de cause**, **réduire** les risques majeurs, **informer** les parties prenantes et respecter la **conformité**.

---

> [!TIP]
> **À retenir**
> - **SLE = AV × EF**, **ALE = SLE × ARO**.
> - **RTO** = durée d'arrêt acceptable, **RPO** = perte de données acceptable ; **MTTR** = réparation, **MTBF** = entre deux pannes.
> - Stratégies : **avoid** (supprimer), **mitigate** (réduire), **transfer** (assurance), **accept** (accepter).
> - **Appetite** = niveau global accepté, **tolerance** = écart acceptable ; **residual risk** = ce qui reste après les contrôles.
