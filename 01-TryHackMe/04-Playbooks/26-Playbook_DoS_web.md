# Playbook 26 — DoS / DDoS web

L'alerte signale un **pic de requêtes** ou une vague d'erreurs **503** sur une application web. Il faut répondre à trois questions : **y a-t-il vraiment une attaque ?** (ou un pic de trafic légitime), **quelle page est visée ?**, **qui attaque ?** (une IP = DoS, des milliers = DDoS). L'enjeu est la **disponibilité** du service.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « HTTP flood », « High rate of 503 errors », « Request rate threshold exceeded », « Slowloris » |
| **Sources** | Access logs, WAF, CDN, pare-feu, métriques serveur (CPU, RAM, connexions) |
| **MITRE ATT&CK** | T1499.002 (épuisement d'un service), T1498 (déni de service réseau) |
| **Gravité par défaut** | **High** si le service est dégradé |

---

## Étape 1 — Confirmer le pic

```spl
index=* sourcetype=access_combined
| timechart span=1m count
```

```spl
index=* sourcetype=access_combined status>=500
| stats count by status, uri_path
| sort - count
```

| Observation | Interprétation |
|:--|:--|
| Une barre énorme sur quelques minutes | **Pic d'attaque** |
| Beaucoup de **503** | Le service est **saturé** : le DoS fonctionne |
| Pic qui coïncide avec une campagne marketing, des soldes | Trafic **légitime** probable |

---

## Étape 2 — Quelle page est visée ?

```spl
index=* sourcetype=access_combined
| stats count by uri_path
| sort - count
```

| Endpoint | Pourquoi il est visé |
|:--|:--|
| `/login` | Vérification de mot de passe et accès à la base |
| `/search` | Requêtes de base de données lourdes |
| `/checkout`, `/register` | Paiement, écritures en base |
| `/api` | Sert toute l'application |
| Paramètres aléatoires ou énormes | Contourner le **cache** (`?r=83746`), forcer le serveur (`limit=999999`) |

---

## Étape 3 — Qui attaque ?

```spl
index=* sourcetype=access_combined uri_path="<page_visée>"
| stats count by clientip, useragent
| sort - count
```

| Profil | Conclusion |
|:--|:--|
| **Une IP** avec des milliers de requêtes | **DoS** : un blocage d'IP peut suffire |
| **Beaucoup d'IP**, chacune quelques centaines de requêtes, pays variés | **DDoS** par **botnet** |
| Même User-Agent (`curl/7.81.0`) sur de nombreuses IP | **Script** déployé sur le botnet |
| Connexions ouvertes très longtemps, peu de données | **Slowloris** |

```spl
index=* status=503
| bin _time span=10m
| stats count by clientip, _time
| where count > 1000
```

> [!NOTE]
> Les seuils (1 000, 100 000…) dépendent du trafic normal du site : comparer avec la **baseline** d'une journée habituelle.

---

## Étape 4 — Mesurer l'impact sur les vrais clients

```spl
index=* status=503 NOT clientip IN (<IP_attaquantes>)
| stats count by clientip
```

Combien de clients légitimes ont reçu des erreurs ? Pendant combien de temps ? Combiner avec les **métriques** (CPU, RAM) et les logs **WAF / CDN** : les logs web ne montrent ni la bande passante ni la charge réelle.

---

## Étape 5 — Chercher une attaque cachée derrière

Un DDoS peut servir de **diversion** : vérifier qu'aucune autre alerte (force brute, injection, web shell) n'a eu lieu pendant le pic.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Volume anormal, endpoint coûteux, User-Agent d'outil, 503 | Pic de trafic **légitime** (soldes, article viral, campagne) |
| Une IP ou un botnet génère l'essentiel du trafic | Robot d'indexation connu (Googlebot) ou outil de test de charge **planifié** |
| Requêtes identiques à la même seconde | Panne applicative sans hausse de trafic (bug, base de données) |

---

## Les IOC à relever

IP sources (ou nombre d'IP et pays), User-Agents, endpoint visé, période, volume par minute, nombre de 503, clients légitimes impactés.

---

## Escalader

**Escalader** dès que le service est **dégradé** : le L2 coordonne avec l'équipe réseau, l'hébergeur ou le CDN (rate limiting, règles WAF, challenge JavaScript / CAPTCHA, blocage géographique). Exemple de conclusion : « DDoS applicatif ciblant `/login.php`, depuis de multiples IP avec un User-Agent `curl` ; pic de 503 entre 14:02 et 14:20 ; clients internes impactés. »

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [8.4 — DoS et DDoS web](../01-Cours/08-Web_Security_Monitoring/8.4-Detecting_Web_DDOS.md) | Méthode Splunk en 7 requêtes, DDoS sur `/login.php` avec `curl` |
| [13.4 — Alerte web](../01-Cours/13-SIEM_Triage_for_SOC/13.4-Web_Application_Logs.md) | Plus de 100 000 requêtes en 10 min depuis une IP, erreurs 503 |

---

> [!TIP]
> **À retenir**
> - Trois questions : **y a-t-il un pic ?**, **quelle page ?**, **qui ?**
> - **Une IP** = DoS ; **beaucoup d'IP** au même rythme = DDoS.
> - Les **503** prouvent l'impact ; comparer avec la **baseline** pour écarter un pic légitime.
> - Un DDoS peut **masquer** une autre attaque : vérifier les autres alertes de la période.
