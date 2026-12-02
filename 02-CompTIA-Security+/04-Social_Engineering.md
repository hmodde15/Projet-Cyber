# Section 04 — Social Engineering

L'**ingénierie sociale** consiste à **manipuler une personne** pour qu'elle révèle une information ou réalise une action qu'elle ne devrait pas : donner ses identifiants, ouvrir une pièce jointe, faire un virement, ouvrir une porte. L'attaquant exploite le **comportement humain** plutôt qu'une faille technique, ce qui en fait le vecteur d'accès initial le plus courant.

---

## 1. Les leviers psychologiques

| Levier | Principe | Exemple |
|:--|:--|:--|
| **Authority** | Se faire passer pour une autorité | « Ici le directeur, faites ce virement » |
| **Urgency** | Empêcher la réflexion | « Votre compte sera fermé dans 1 heure » |
| **Social proof** | « Tout le monde l'a déjà fait » | « Vos collègues ont déjà validé » |
| **Scarcity** | Opportunité rare ou limitée | « Offre réservée aux 10 premiers » |
| **Familiarity / liking** | Créer une relation de confiance | Se présenter comme un collègue sympathique |
| **Fear / intimidation** | Menacer d'une conséquence | « Sinon, sanction disciplinaire » |

---

## 2. La famille du phishing

| Technique | Canal | Cible |
|:--|:--|:--|
| **Phishing** | E-mail ou message | Large, non ciblé |
| **Vishing** | **Voix** (téléphone) | |
| **Smishing** | **SMS** | |
| **Spear phishing** | E-mail | **Ciblé et personnalisé** (nom, poste, projets, fournisseurs) |
| **Whaling** | E-mail | **Dirigeants** (PDG, directeur financier) |
| **BEC** (*Business Email Compromise*) | Messagerie professionnelle compromise ou usurpée | Comptabilité : faux virement, changement de RIB |

### Indices d'un phishing

| Indice | Exemple |
|:--|:--|
| **Generic greeting** | « Cher client » |
| **Spoofed address** | `support@micros0ft.com` |
| **URL mismatch** | Le texte du lien ne correspond pas au domaine réel |
| Urgence, demande inhabituelle | « Changez votre mot de passe immédiatement via ce lien » |
| Fautes, mise en forme étrange | |
| Pièce jointe inattendue | Facture `.zip`, `.html`, document à macros |

**Prévention** : campagnes de **sensibilisation**, **simulations** de phishing autorisées, bouton de **signalement**, vérification des demandes de paiement par un **autre canal**.

---

## 3. Usurpation et tromperie

| Technique | Principe |
|:--|:--|
| **Impersonation** | Se faire passer pour une **personne** (collègue, IT, banque, fournisseur) |
| **Brand impersonation** | Imiter une **marque** connue (faux e-mail Microsoft, faux site bancaire) |
| **Typosquatting** | Domaine proche du vrai pour exploiter les fautes de frappe : `exmaple.com` |
| **Watering hole** | Compromettre un **site fréquenté** par les cibles pour les atteindre indirectement |
| **Pretexting** | Inventer un **scénario crédible** : « nouvel employé qui a perdu son mot de passe » |
| **Baiting** | Appât qui exploite la **curiosité** : clé USB `Salaires_2026.xlsx` laissée sur le parking |
| **Hoax** | Fausse alerte pour provoquer une réaction ou semer la confusion |

---

## 4. Fraudes et escroqueries

| Technique | Principe |
|:--|:--|
| **Fraud** | Tromper volontairement pour obtenir un avantage illégitime |
| **Identity theft** | **Voler** les informations d'identité |
| **Identity fraud** | **Utiliser** frauduleusement ces informations (achats avec une carte volée) |
| **Scam** | Escroquerie : faux support, fausse livraison, arnaque sentimentale, faux investissement |
| **Invoice scam** | Fausse facture, ou facture réelle avec des coordonnées bancaires modifiées |
| **Diversion theft** | Détourner une livraison ou une ressource |

---

## 5. Campagnes d'influence

Une **influence campaign** cherche à orienter les opinions ou les décisions d'un groupe : réseaux sociaux, faux comptes, bots, propagande.

| Notion | Fausse | Intention de tromper |
|:--|:-:|:-:|
| **Misinformation** | Oui | **Non** |
| **Disinformation** | Oui | **Oui** |

---

## 6. Techniques physiques et d'observation

| Technique | Principe | Contre-mesure |
|:--|:--|:--|
| **Shoulder surfing** | Regarder par-dessus l'épaule (mot de passe, PIN, écran) | Filtre de confidentialité, position de l'écran |
| **Dumpster diving** | Fouiller les poubelles (documents, supports) | Broyeur, effacement sécurisé des supports |
| **Eavesdropping** | Écouter ou intercepter une communication | Chiffrement, VPN, discrétion |
| **Tailgating** | Entrer derrière quelqu'un sans autorisation | Sas, tourniquet, vigilance |
| **Piggybacking** | Une personne autorisée laisse entrer quelqu'un | Règle « un badge, une personne » |

---

> [!TIP]
> **À retenir**
> - Phishing : **e-mail**, vishing : **voix**, smishing : **SMS**, spear : **ciblé**, whaling : **dirigeant**, BEC : **fraude au virement**.
> - Pretexting = **scénario**, baiting = **appât**, typosquatting = **faute de frappe**, watering hole = **site fréquenté** compromis.
> - **Misinformation** = faux sans intention, **disinformation** = faux et intentionnel.
> - Leviers : **autorité, urgence, preuve sociale, rareté, sympathie, peur**.
