# Playbook 24 — Attaque web (force brute, injection SQL, injection de commandes)

Le WAF, l'IDS ou le SIEM signale une attaque contre une **application web** : rafale de `POST /login`, motifs d'**injection SQL** (`' OR 1=1`, `UNION SELECT`), **injection de commandes** (`;whoami`), outils d'attaque (`sqlmap`, `WPScan`, `ffuf`). Ces attaques sont bruyantes et fréquentes : il faut savoir si l'une d'elles **a réussi**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Web brute force on /wp-login.php », « SQL Injection Detected (OWASP CRS 942100) », « Command injection attempt », « Scanner User-Agent » |
| **Sources** | Access logs (Apache, Nginx, IIS), logs WAF, IDS, PCAP ; auditd sur le serveur |
| **MITRE ATT&CK** | T1190 (exploitation d'application exposée), T1110 (force brute), T1595.003 (fuzzing de répertoires) |
| **Gravité par défaut** | Medium ; **High** si l'exploitation a réussi |

---

## Étape 1 — Identifier l'IP et la phase de l'attaque

```spl
index=* sourcetype=access_combined
| stats count, dc(uri_path) as pages, values(status) as codes, values(useragent) as ua by clientip
| sort - count
```

| Phase | Ce qu'on voit dans les logs |
|:--|:--|
| **Reconnaissance** | Beaucoup de **404**, URL comme `/admin`, `/backup.zip`, `/wp-admin`, `/phpmyadmin` |
| **Force brute** | Rafale de `POST /login` en **401** ou **200** répétitifs |
| **Compromission** | **302** (redirection vers `/account`) après une série d'échecs |
| **Injection SQL** | `' OR '1'='1`, `UNION SELECT`, `--` dans les paramètres, erreurs **500** |
| **Injection de commandes** | `;`, `&&`, `\|` suivis de `whoami`, `id`, `cat /etc/passwd`, `curl … \| bash` |
| **Exfiltration** | Réponses volumineuses sur `/export`, `/download` |

| User-Agent | Outil |
|:--|:--|
| `sqlmap/…` | Injection SQL automatisée |
| `WPScan` | Audit et force brute WordPress |
| `FFUF`, `gobuster`, `dirbuster` | Fuzzing de répertoires |
| `Hydra`, `python-requests`, `curl` | Scripts de force brute |

---

## Étape 2 — Force brute : a-t-elle réussi ?

```spl
index=* method=POST uri_path IN ("/login*", "/wp-login.php")
| bin _time span=5m
| stats count, values(status) as status, values(useragent) as ua by clientip, _time
| where count > 25
```

| Séquence | Conclusion |
|:--|:--|
| `POST /login 401` × N | Échecs |
| … puis `POST /login 302` → `GET /account 200` | **Mot de passe trouvé** : compte compromis |
| Réponses de **taille différente** dans une rafale | La « bonne » réponse se distingue souvent par sa taille |

> [!NOTE]
> Les access logs ne montrent **pas le contenu** des POST (identifiants testés). Dans un PCAP en HTTP : `http.request.method == "POST"` puis **Follow → HTTP Stream** pour lire le couple qui a fonctionné.

---

## Étape 3 — Injection : décoder et mesurer le succès

| Étape | Méthode |
|:-:|:--|
| 1 | Décoder le paramètre : CyberChef **URL Decode** (`%27+OR+%271%27%3D%271` → `' OR '1'='1`) |
| 2 | Regarder le **code** de réponse : 200 avec une grosse taille = données renvoyées ; 500 = erreur SQL (la faille existe probablement) |
| 3 | Dans un PCAP : lire la **réponse** du serveur (`http && frame contains "OR"`) pour voir ce qui a été volé |
| 4 | Injection de commandes : chercher sur le serveur l'exécution réelle (`ausearch -i -x whoami`, parent = application web) |

```spl
index=* sourcetype=access_combined (uri_query="*UNION*" OR uri_query="*OR%201=1*" OR uri_query="*%27*" OR uri_query="*;whoami*" OR uri_query="*%3B*")
| table _time, clientip, method, uri, status, bytes, useragent
| sort _time
```

---

## Étape 4 — Que s'est-il passé après le succès ?

| Suite possible | Playbook |
|:--|:--|
| Upload d'un web shell | [25](25-Playbook_Web_shell.md) |
| Reverse shell depuis l'application | [21](21-Playbook_Reverse_shell_Linux.md) |
| Accès admin, export de données | [18](18-Playbook_Exfiltration.md) |

---

## Étape 5 — Enrichir l'IP

AbuseIPDB, VirusTotal, ASN ; vérifier si l'IP est un **VPN / Tor** ; chercher d'autres sites ou API ciblés par la même IP.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| **302** après une rafale de 401, ou données renvoyées par une injection | Attaque **bloquée** par le WAF (`Action: BLOCK`) sans succès ultérieur : à documenter, gravité réduite |
| Commandes système exécutées par l'application (auditd) | Scanner de vulnérabilités **autorisé** |
| Outil d'attaque + payloads + réponses 200 volumineuses | Utilisateur légitime qui a oublié son mot de passe (quelques essais) |

---

## Les IOC à relever

IP et User-Agent, URL et paramètres ciblés (payload décodé), codes et tailles de réponse, compte compromis, données exposées, chronologie des phases.

---

## Escalader

| Situation | Action |
|:--|:--|
| Attaque **bloquée**, aucune réussite | Documenter, recommander le blocage de l'IP ou du pays, le rate limiting |
| **Compte compromis** (302 après force brute) | **Escalade** : réinitialiser le mot de passe, révoquer les sessions, MFA |
| **Injection réussie** (données ou commandes) | **Escalade immédiate** : application vulnérable à corriger, données potentiellement volées |

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [8.2 — Attaques web](../01-Cours/08-Web_Security_Monitoring/8.2-Detecting_Web_Attacks.md) | FFUF, force brute sur `/login.php` (302), `sqlmap` et payload `%' OR '1'='1` |
| [13.4 — Alerte web](../01-Cours/13-SIEM_Triage_for_SOC/13.4-Web_Application_Logs.md) | `WPScan` : 160 POST sur `/wp-login.php` en 5 minutes |
| [10.4 — Accès initial Linux](../01-Cours/10-Linux_Security_Monitoring/10.4-Linux_Threat_Detection_1_2.md) | `GET /ping?host=;whoami` remonté jusqu'à l'application avec auditd |

---

> [!TIP]
> **À retenir**
> - Séquence type : **404 (recon) → 401 (force brute) → 302 (succès) → injection**.
> - Décoder les payloads (**URL Decode**) et juger le succès sur le **code** et la **taille** des réponses.
> - Les logs montrent **qu'une requête a eu lieu** ; le **PCAP** et **auditd** montrent **ce qu'elle a produit**.
