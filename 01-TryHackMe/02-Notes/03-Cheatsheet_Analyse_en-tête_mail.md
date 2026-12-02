# Cheatsheet — Analyse d'un en-tête d'e-mail

Un e-mail est composé d'**en-têtes** (métadonnées techniques) et d'un **corps** (le contenu). Les en-têtes racontent le **trajet réel** du message, serveur par serveur, et contiennent les résultats des contrôles d'authentification. C'est la première source à exploiter en investigation de **phishing**.

> [!IMPORTANT]
> Chaque serveur ajoute ses lignes **en haut** : les champs du haut sont les plus **récents**. On lit donc de **bas en haut** pour suivre la chronologie.

---

## 1. Les champs d'identité (falsifiables)

Ils sont déclarés par l'expéditeur : un attaquant y met ce qu'il veut. On les **vérifie**, on ne les croit pas.

| Champ | Ce qu'il indique | Point de vigilance |
|:--|:--|:--|
| `From` | L'expéditeur affiché | **Usurpable** : le nom affiché peut cacher une autre adresse |
| `To` | Le destinataire | Parfois vide ou générique (envoi en masse) |
| `Reply-To` | L'adresse de réponse | **Signal fort** s'il diffère du `From` |
| `Return-Path` | L'adresse des retours (bounces) | Révèle souvent le **vrai domaine** d'envoi |
| `Subject` | L'objet | Urgence, facture, mot de passe : leviers classiques |
| `Date` | La date déclarée | Peut être incohérente avec les `Received` |
| `Message-ID` | L'identifiant unique du message | Son domaine (après le `@`) devrait correspondre au `From` |

> [!TIP]
> Premier réflexe : comparer **`From`**, **`Reply-To`** et **`Return-Path`**. Des domaines différents rendent le message suspect.

---

## 2. Les champs `Received` (le trajet réel)

| Position | Ce qu'elle indique |
|:--|:--|
| `Received` le plus **bas** | Le **point de départ** : l'**IP source d'origine**, le meilleur IOC |
| `Received` le plus **haut** | Le dernier serveur avant la boîte du destinataire |

```text
Received: from mail.attaquant.com (mail.attaquant.com [203.0.113.5])
          by mx.quicklogistics.com with ESMTP id abc123
          for <maxine@quicklogistics.com>; Wed, 18 Nov 2025 10:00:00
```

| Élément | Sens |
|:--|:--|
| `from mail.attaquant.com` | Le nom **annoncé** par le serveur émetteur |
| `[203.0.113.5]` | L'**IP réelle**, constatée par le serveur récepteur |
| `by mx.quicklogistics.com` | Le serveur qui a reçu le message |

> [!NOTE]
> **`X-Originating-IP`**, quand il existe, donne directement l'IP de la machine qui a composé le message. Comme tout champ `X-`, il peut être ajouté ou falsifié : on le **recoupe** avec le `Received` le plus bas.

---

## 3. Les champs d'authentification (la preuve)

Ils sont regroupés dans **`Authentication-Results`** et sont bien plus difficiles à falsifier que le `From`.

| Mécanisme | Ce qu'il vérifie | Résultats |
|:--|:--|:--|
| **SPF** | L'IP d'envoi est-elle autorisée pour ce domaine ? | `pass`, `fail`, `softfail` |
| **DKIM** | La signature cryptographique : le message a-t-il été modifié ? | `pass`, `fail` |
| **DMARC** | SPF et DKIM **alignés** sur le domaine du `From` | `pass`, `fail` |

```text
Authentication-Results: mx.quicklogistics.com;
    spf=fail (sender IP is 203.0.113.5) smtp.mailfrom=attaquant.com;
    dkim=fail; dmarc=fail
```

`spf=fail`, `dkim=fail` et `dmarc=fail` sur un message « interne » ou « partenaire » : forte suspicion d'**usurpation**.

> [!WARNING]
> Un **SPF `pass`** ne signifie pas que le message est sûr, seulement que l'IP est autorisée pour **ce** domaine. Un attaquant qui envoie depuis son propre domaine obtient un `pass` légitime : `pass` + domaine étrange reste suspect.

---

## 4. Les champs MIME (le contenu et les pièces jointes)

Un message avec pièce jointe est découpé en **parties**, chacune avec ses propres en-têtes.

| Champ | Ce qu'il indique |
|:--|:--|
| `MIME-Version` | Version du standard MIME (presque toujours `1.0`) |
| `Content-Type` | Le type du contenu : `text/html`, `application/pdf`, `application/zip`… |
| `Content-Disposition` | `inline` (affiché) ou **`attachment`**, avec le **nom du fichier** |
| `Content-Transfer-Encoding` | L'encodage de transport, très souvent **`base64`** |

```text
Content-Type: application/zip; name="CV_candidat.zip"
Content-Disposition: attachment; filename="CV_candidat.zip"
Content-Transfer-Encoding: base64

UEsDBBQAAAAIA... (le fichier, encodé en Base64)
```

> [!TIP]
> Vérifier que l'**extension** du fichier correspond au **`Content-Type`** : une incohérence est un indice de dissimulation.

---

## 5. La méthode

| # | Étape | Ce qu'on cherche |
|:-:|:--|:--|
| 1 | Comparer `From`, `Reply-To`, `Return-Path` | Des domaines incohérents |
| 2 | Lire les `Received` de bas en haut | L'**IP source d'origine** |
| 3 | Lire `Authentication-Results` | Les résultats SPF, DKIM, DMARC |
| 4 | Extraire les IOC | IP, domaine, liens, pièces jointes |
| 5 | Enrichir | AbuseIPDB, VirusTotal, URLScan |

---

## 6. Les outils

| Outil | Usage |
|:--|:--|
| **Thunderbird** | Ouvrir le `.eml`, puis *Affichage → Source du message* pour les en-têtes bruts |
| **Google Messageheader**, **MXToolbox** | Analyse automatique des en-têtes en ligne |
| `olevba` | Extraire les macros d'une pièce jointe Office |
| `file` | Identifier le type réel d'un fichier |

```bash
# Les en-têtes (début du fichier)
head -n 40 dump.eml

# Les champs d'identité
grep -iE "^(From|To|Reply-To|Return-Path|Subject|Date):" dump.eml

# Le trajet
grep -i "^Received:" dump.eml

# Reconstruire une pièce jointe (Base64 copié dans un fichier)
base64 -d payload_b64.txt > piece_jointe.ext
```

---

> [!TIP]
> **À retenir**
> - Les champs d'identité sont **falsifiables** ; `Received` et `Authentication-Results` sont la **preuve**.
> - L'IP du **`Received` le plus bas** est le meilleur IOC.
> - Un **SPF `pass`** ne garantit rien si le domaine lui-même est malveillant.
