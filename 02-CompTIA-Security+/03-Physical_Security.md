# Section 03 — Physical Security

La meilleure sécurité logique ne sert à rien si un attaquant peut entrer dans la salle serveur. La **sécurité physique** protège les personnes, les bâtiments, les équipements et les supports contre l'**intrusion**, le **vol**, le **sabotage**, le **vandalisme** et les **sinistres**. Elle repose sur plusieurs couches complémentaires : périmètre, entrée, zones sensibles, surveillance.

---

## 1. La défense en profondeur physique

```text
Clôture ─► Bornes ─► Agent de sécurité ─► Badge ─► Sas ─► Biométrie ─► Salle serveur
              (surveillés en permanence par CCTV, alarmes et journaux d'accès)
```

Si une couche est contournée, les suivantes continuent de protéger la ressource.

| Contrôle | Rôle |
|:--|:--|
| **Fence** (clôture) | **Première barrière** : délimite le périmètre, ralentit l'intrusion, canalise les entrées |
| **Bollards** (bornes) | Protègent contre les **véhicules** (bélier, collision) |
| **Security guards** | **Dissuader**, **identifier** (badges, visiteurs), **surveiller**, **intervenir** |
| **Access badge** | Identifie, vérifie les droits, autorise ou refuse, **journalise** l'accès |
| **Access control vestibule** (*mantrap*) | **Sas** à deux portes qui ne s'ouvrent jamais ensemble : une personne à la fois |
| **CCTV** (*Closed-Circuit Television*) | Surveillance en temps réel, enregistrement, identification, dissuasion |
| Capteurs et alarmes | Détection de mouvement, d'ouverture, de bris |

---

## 2. Attaques contre la surveillance et protections

| Attaque | Description |
|:--|:--|
| **Visual obstruction** | Masquer le champ d'une caméra |
| **Blinding** | Éblouir une caméra (lumière intense, infrarouge) |
| **Acoustic interference** | Perturber les capteurs sonores |
| **Electromagnetic interference** | Perturber l'électronique ou les communications |
| **Physical damage** | Casser caméra, capteur, câble, enregistreur |
| **Power disruption** | Couper l'alimentation |
| **Environmental manipulation** | Modifier les conditions (chaleur, fumée) pour tromper les capteurs |

| Protection | Effet |
|:--|:--|
| **Tamper alarm** | Détecte la **manipulation** d'un équipement |
| **UPS / alimentation de secours** | Maintient le système en cas de coupure |
| **Redondance** | Plusieurs caméras ou capteurs couvrent la même zone |
| **Protection des câbles** | Gaines, conduits, câbles enterrés |
| **Chiffrement** | Protège les flux entre équipements |

---

## 3. Tailgating et piggybacking

| Technique | Description |
|:--|:--|
| **Tailgating** | Entrer **derrière** une personne autorisée **sans qu'elle le sache ou l'accepte** |
| **Piggybacking** | Une personne autorisée **laisse entrer volontairement** quelqu'un |

Contre-mesures : **sas**, tourniquets, agents de sécurité, sensibilisation (« un badge = une personne »).

---

## 4. Les serrures

| Type | Principe |
|:--|:--|
| **Padlock** | Cadenas amovible |
| **Pin-and-tumbler** | Serrure mécanique classique à goupilles (crochetable) |
| **Numeric / combination / cipher lock** | Code ou combinaison |
| **Wireless lock** | Serrure électronique commandée sans fil |
| **Biometric lock** | Empreinte, visage, iris |
| **Electronic access control system** | Badges, codes, biométrie, mobile ; **journalise** chaque accès |

---

## 5. Les badges

| Technologie | Description |
|:--|:--|
| **RFID** (*Radio Frequency Identification*) | Identification par **ondes radio** ; famille de technologies la plus large |
| **NFC** (*Near Field Communication*) | Sans fil à **très courte portée** (quelques cm), dérivé de la RFID : smartphones, paiement, badges |
| **Magnetic stripe** | Bande magnétique, technologie ancienne et facile à copier |

**Badge cloning** : copier les données d'un badge pour obtenir un accès. La facilité dépend de la technologie : les badges sans chiffrement se copient facilement, ceux avec mécanismes cryptographiques beaucoup moins.

| Protection contre le clonage |
|:--|
| Badges à technologie **chiffrée** |
| **MFA** physique : badge + code PIN ou biométrie |
| **Révocation rapide** des badges perdus |
| Vidéosurveillance et détection d'accès inhabituels |

---

## 6. La biométrie

| Mesure | Signification | Conséquence |
|:--|:--|:--|
| **FAR** (*False Acceptance Rate*) | Une personne **non autorisée** est **acceptée** | **Risque de sécurité** |
| **FRR** (*False Rejection Rate*) | Une personne **autorisée** est **refusée** | **Gêne pour les utilisateurs** |
| **EER / CER** (*Equal / Crossover Error Rate*) | Point où **FAR = FRR** | Plus il est **bas**, meilleur est le système |

| Réglage du seuil | Effet |
|:--|:--|
| Plus **permissif** | FAR **augmente** (moins sûr) |
| Plus **strict** | FRR **augmente** (moins pratique) |

---

## 7. Exemple : protéger une salle serveur

| Zone | Contrôles |
|:--|:--|
| Extérieur | Clôture, bornes, éclairage, CCTV |
| Entrée du bâtiment | Agent de sécurité, badge, registre des visiteurs |
| Salle serveur | **Sas** + **serrure biométrique** |
| Supervision | Tamper alarms, UPS, caméras redondantes, **journaux d'accès** (qui, quand, quelle porte, résultat) |

---

> [!TIP]
> **À retenir**
> - Couches : **fence → bollards → guards → badge → vestibule → biometrics**, surveillées par **CCTV** et journalisées.
> - **Tailgating** = entrer sans autorisation derrière quelqu'un ; **piggybacking** = quelqu'un vous laisse entrer.
> - Biométrie : **FAR** = mauvaise personne acceptée (sécurité), **FRR** = bonne personne refusée (usage), **CER** = FAR = FRR, plus bas = meilleur.
> - **RFID** = radio, **NFC** = très courte portée ; le **badge cloning** se contre par chiffrement et MFA.
