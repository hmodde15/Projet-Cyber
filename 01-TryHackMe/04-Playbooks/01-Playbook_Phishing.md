# Playbook 1 — Phishing signalé

Un utilisateur signale un e-mail suspect, ou la passerelle mail lève une alerte. L'objectif est double : **qualifier l'e-mail** (malveillant ou non) et surtout savoir **si quelqu'un a cliqué ou ouvert la pièce jointe**. Un phishing non ouvert est un incident mineur ; un phishing ouvert est un **poste potentiellement compromis**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Suspicious email reported », « Malicious attachment detected », « Phishing URL clicked » |
| **Sources** | E-mail brut (`.eml`), passerelle mail, proxy, Sysmon / EDR du destinataire |
| **MITRE ATT&CK** | T1566.001 (pièce jointe), T1566.002 (lien), T1534 (phishing interne) |
| **Gravité par défaut** | Medium ; **High** si la pièce jointe a été ouverte ou le lien cliqué |

---

## Étape 1 — Récupérer l'e-mail et lire l'alerte

| Question | Où regarder |
|:--|:--|
| Qui a reçu l'e-mail ? Un seul destinataire ou une campagne ? | Passerelle mail : recherche par expéditeur, objet, pièce jointe |
| Quel est son rôle ? | Annuaire : RH, finance et direction sont des cibles privilégiées |
| L'utilisateur a-t-il **cliqué** ou **ouvert** quelque chose ? | Lui demander, puis le **vérifier** dans les logs (étape 5) |

> [!WARNING]
> Ne jamais ouvrir la pièce jointe ni cliquer sur le lien depuis un poste de travail. Récupérer l'e-mail **brut** (`.eml`) et travailler sur une machine d'analyse.

---

## Étape 2 — Analyser les en-têtes

| Champ | Ce qu'on vérifie | Signal de phishing |
|:--|:--|:--|
| `From` / `Return-Path` / `Reply-To` | Cohérence des trois adresses | `Reply-To` vers une autre adresse (souvent gratuite) |
| `Received` (de bas en haut) | Le **trajet réel** et l'**IP d'origine** | Serveur d'envoi sans rapport avec l'entreprise usurpée, relais de mass-mailing |
| `SPF` / `DKIM` / `DMARC` | L'authentification de l'expéditeur | `fail` ou `softfail` |
| Domaine expéditeur | Ressemblance avec un domaine connu | **Typosquatting** : `bpakcaging.xyz` au lieu de `bpackaging.com` |

Outils : Google / Microsoft Message Header Analyzer, Mailheader.org, PhishTool. Détail dans la fiche [Analyse en-tête mail](../02-Notes/03-Cheatsheet_Analyse_en-tête_mail.md).

---

## Étape 3 — Analyser le contenu et les liens

| Signal | Exemple |
|:--|:--|
| **Urgence** ou menace | « Votre compte sera suspendu sous 24 h » |
| **Prétexte crédible** pour la cible | Facture pour la finance, **CV** pour les RH |
| Lien dont le texte et la cible diffèrent | Texte `microsoft.com`, lien vers `micros0ft-login.ru` |
| Domaine racine trompeur | `paypal.com.connexion-securisee.ru` : le vrai domaine est `connexion-securisee.ru` |

| Outil | Usage |
|:--|:--|
| **URLScan.io** | Voir la page **sans l'ouvrir** : capture, domaines contactés |
| **VirusTotal**, **Talos** | Réputation de l'URL et du domaine |
| **WHOIS / RDAP** | Domaine créé il y a quelques jours = très suspect |
| **CyberChef** | Extraire et **défanger** les URL |

---

## Étape 4 — Analyser la pièce jointe

| Étape | Action | Ce qu'on cherche |
|:-:|:--|:--|
| 1 | Calculer le **SHA256** | Empreinte unique |
| 2 | **VirusTotal**, MalwareBazaar | Fichier déjà connu ? Quelle famille ? |
| 3 | Vérifier le **vrai type** (`file`, magic bytes) | Un `.pdf` qui est un `MZ`, un `.cab` qui est une DLL |
| 4 | Repérer les formats à risque | `.docm`, `.doc` à macro, `.lnk`, `.iso`, `.hta`, `.js`, archive **chiffrée** |
| 5 | Si inconnu : **sandbox** | Processus lancés, connexions, fichiers créés |

| Format | Pourquoi il est dangereux |
|:--|:--|
| **Archive chiffrée** (`.zip` + mot de passe dans l'e-mail) | Empêche l'analyse antivirus de la passerelle |
| **Document Office à macro** | `AutoOpen()` lance du code à l'ouverture |
| **LNK** | Raccourci dont la cible est un `powershell.exe -c …` |
| **ISO / IMG** | Contourne le **Mark-of-the-Web** |
| **Double extension** | `facture.pdf.exe` : Windows masque `.exe` |

---

## Étape 5 — Quelqu'un a-t-il ouvert ou cliqué ?

C'est **la question qui décide de la gravité**.

```spl
index=* host=<poste_destinataire> EventCode=11 TargetFilename IN ("*\\Downloads\\*", "*\\Temp\\*")
| table _time, Image, TargetFilename
| sort _time
```

```spl
index=* host=<poste_destinataire> EventCode=1 ParentImage IN ("*winword.exe", "*excel.exe", "*outlook.exe", "*explorer.exe")
| table _time, User, ParentImage, Image, CommandLine
| sort _time
```

| Constat | Conclusion |
|:--|:--|
| Pièce jointe **non** enregistrée, aucun processus suspect | E-mail reçu mais **pas ouvert** |
| Fichier enregistré puis `winword.exe → powershell.exe` ou `explorer.exe → powershell.exe` | **Ouvert et exécuté** : passer au [playbook 2](02-Playbook_Execution_piece_jointe.md) |
| Requête DNS ou proxy vers le domaine du lien | **Lien cliqué** : vérifier si des identifiants ont été saisis |

---

## Étape 6 — Mesurer l'étendue

| Question | Recherche |
|:--|:--|
| Qui d'autre a reçu l'e-mail ? | Passerelle : même expéditeur, même objet, même hash |
| Qui d'autre a contacté le domaine ? | Proxy / DNS : `index=* "<domaine>" \| stats count by src_ip` |
| Le hash est-il présent ailleurs ? | EDR, Sysmon `Hashes="*<sha256>*"` |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| SPF/DKIM en échec et domaine **typosquatté** | Expéditeur légitime authentifié (SPF/DKIM/DMARC `pass`) |
| Lien ou pièce jointe **détectés** par la TI ou la sandbox | Newsletter, notification réelle d'un fournisseur connu |
| `Reply-To` détourné, demande de virement ou d'identifiants | E-mail interne attendu et confirmé par l'expéditeur |

---

## Les IOC à relever

| Type | Exemple |
|:--|:--|
| Expéditeur, `Reply-To`, IP d'envoi | `agriffin@bpakcaging[.]xyz` |
| Objet de l'e-mail | Pour la recherche de campagne |
| URL et domaines | **Défangés** |
| Nom et **SHA256** de la pièce jointe | |
| Destinataires | Liste des personnes à prévenir |

---

## Escalader

| Situation | Action |
|:--|:--|
| E-mail malveillant, **non ouvert** | Supprimer l'e-mail des boîtes, bloquer l'expéditeur et le domaine, prévenir les destinataires |
| Pièce jointe **ouverte** ou lien **cliqué** | **Escalader** au L2 : poste potentiellement compromis |
| Identifiants **saisis** sur une fausse page | **Escalader** : réinitialiser le mot de passe, révoquer les sessions, vérifier la MFA |
| Campagne visant de nombreux utilisateurs | **Escalader** et prévenir l'ensemble des destinataires |

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Boogeyman 1](../03-Exercices/03-Boogeyman1/01-Email_Analysis.md) | Domaine typosquatté `bpakcaging.xyz`, relais Elastic Email, **archive chiffrée** contenant un **LNK** |
| [Boogeyman 2](../03-Exercices/04-Boogeyman2/02-Spear_Phishing_Human_Ressources.md) | Faux **CV** envoyé aux RH avec une **macro** `AutoOpen()` |
| [Boogeyman 3](../03-Exercices/05-Boogeyman3/01-Boogeyman3.md) | E-mail depuis une **boîte interne compromise**, pièce jointe **ISO** contenant un faux PDF (HTA) |

---

> [!TIP]
> **À retenir**
> - Méthode : **en-têtes → liens → pièce jointe → quelqu'un a-t-il ouvert ? → étendue**.
> - SPF/DKIM en échec, **typosquatting**, `Reply-To` détourné, archive chiffrée, LNK ou ISO : signaux forts.
> - La gravité dépend de l'**ouverture** : on le vérifie dans Sysmon (**11** puis **1**), pas seulement en demandant à l'utilisateur.
