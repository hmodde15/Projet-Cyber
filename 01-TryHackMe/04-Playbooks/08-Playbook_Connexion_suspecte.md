# Playbook 8 — Connexion suspecte (géolocalisation, VPN, hébergeur)

L'alerte signale une connexion **réussie** d'un utilisateur depuis un lieu ou une infrastructure inhabituelle : pays inattendu, **VPN**, **Tor**, **hébergeur cloud**, ou deux connexions géographiquement impossibles (*impossible travel*). Il n'y a pas d'échec à analyser : le compte **fonctionne**. Il faut savoir si c'est bien l'utilisateur.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Sign-in from unusual location », « Impossible travel », « Login from anonymous IP / VPN », « Login from hosting provider » |
| **Sources** | Logs d'authentification (Microsoft 365 / Entra ID, VPN, 4624), proxy |
| **MITRE ATT&CK** | T1078 (comptes valides), T1133 (services distants externes) |
| **Gravité par défaut** | Medium ; **High** si compte privilégié ou activité suspecte après la connexion |

---

## Étape 1 — Lire l'alerte

| Élément | Question |
|:--|:--|
| **Utilisateur** | Rôle ? Compte privilégié ? En déplacement ou en congé ? |
| **IP source** | Quel pays, quel fournisseur ? |
| **Application** | Messagerie, VPN, console d'administration ? |
| **Heure** | Cohérente avec ses horaires habituels ? |
| **MFA** | Validée ? Refusée ? Plusieurs demandes en rafale (*MFA fatigue*) ? |

---

## Étape 2 — Enrichir l'IP

```text
IP ─► VirusTotal ─► AbuseIPDB ─► ASN (BGP.Tools) ─► Géolocalisation (ipinfo.io) ─► VPN / proxy / Tor (IP2Proxy, Spur)
```

| Type d'infrastructure | Exemple | Cohérence pour un employé |
|:--|:--|:--|
| **FAI résidentiel** du pays habituel | Orange, Free | **Cohérent** |
| **FAI mobile** | Réseau 4G/5G | Cohérent (géolocalisation imprécise) |
| **Hébergeur** | OVH, DigitalOcean, Hetzner | **Suspect** : on se connecte rarement à sa messagerie depuis un serveur |
| **VPN commercial** | NordVPN, ProtonVPN | La géolocalisation **ne prouve plus rien** : à vérifier |
| **Nœud Tor** | | **Très suspect** en contexte professionnel |

> [!WARNING]
> « Même pays, même ville, même navigateur » ne suffit pas à clôturer : une IP de **VPN** peut être géolocalisée n'importe où. Toujours vérifier si l'IP est un VPN, un proxy ou Tor.

---

## Étape 3 — Comparer avec l'historique de l'utilisateur

```spl
index=* user="<utilisateur>" action=success
| stats count, earliest(_time) as premiere, latest(_time) as derniere by src_ip, src_country, app
| convert ctime(premiere) ctime(derniere)
| sort - count
```

| Constat | Interprétation |
|:--|:--|
| IP **jamais vue** pour ce compte | À investiguer |
| Deux pays éloignés en **quelques minutes** | *Impossible travel* : compte probablement partagé ou volé |
| Utilisateur qui utilise **habituellement** ce VPN | Moins suspect |
| Nouvel appareil, nouveau navigateur | À investiguer |

---

## Étape 4 — Qu'a fait le compte après la connexion ?

| Activité suspecte | Exemple |
|:--|:--|
| **Règles de messagerie** créées | Transfert automatique vers une adresse externe, suppression des e-mails de la banque (**BEC**) |
| Téléchargement massif | Fichiers SharePoint / OneDrive |
| Modification de la **MFA** | Ajout d'un nouvel appareil |
| Accès à des ressources inhabituelles | Console d'administration, paie |
| E-mails envoyés en interne | Phishing depuis le compte compromis |

---

## Étape 5 — Confirmer avec l'utilisateur (par un autre canal)

Contacter l'utilisateur **par téléphone ou en personne**, jamais par la messagerie potentiellement compromise : « Vous êtes-vous connecté depuis tel endroit à telle heure ? Utilisez-vous un VPN ? »

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| IP d'**hébergeur** ou **Tor**, utilisateur qui nie la connexion | Utilisateur en déplacement, confirmé par téléphone |
| *Impossible travel* sans VPN d'entreprise | VPN **autorisé** par l'entreprise, utilisé habituellement |
| Règles de transfert ou activité anormale après la connexion | Nouvel appareil déclaré à l'IT |
| MFA validée après une rafale de demandes | |

---

## Les IOC à relever

IP (défangée), ASN et fournisseur, pays, User-Agent / appareil, heure, application, actions réalisées après la connexion.

---

## Escalader

Une connexion non reconnue par l'utilisateur, ou suivie d'une activité suspecte, est un **True Positive** : escalader pour **réinitialiser le mot de passe**, **révoquer les sessions et jetons**, vérifier la **MFA** et les **règles de messagerie**.

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [12.7 — Enrichir une IP](../01-Cours/12-Threat_Intelligence_Tools/12.7-IP_Enrichment_within_the_SOC.md) | Réputation, ASN, géolocalisation |
| [12.9 — VPN et proxies](../01-Cours/12-Threat_Intelligence_Tools/12.9-VPN_Detection.md) | Connexion Microsoft 365 « normale » qui passait en réalité par **NordVPN** |
| [5.2 — Phishing en action](../01-Cours/05-Phishing_Analysis/5.2-Phishing_Emails_in_Action.md) | Le **Business Email Compromise** après un vol d'identifiants |

---

> [!TIP]
> **À retenir**
> - Le compte **fonctionne** : il faut prouver que c'est bien l'utilisateur.
> - **Hébergeur**, **Tor**, **VPN** inattendu ou *impossible travel* = signaux forts.
> - Vérifier ce que le compte a fait **après** la connexion (règles mail, MFA, téléchargements).
> - Confirmer avec l'utilisateur par un **canal hors bande**.
