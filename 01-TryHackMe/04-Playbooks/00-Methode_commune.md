# Playbooks — 0. La méthode commune à toutes les alertes

Un **playbook** répond à une question simple : **« j'ai reçu cette alerte, que dois-je faire, dans quel ordre ? »**. Chaque fiche de ce dossier traite **un type d'alerte** et déroule l'investigation étape par étape, avec les requêtes, les signaux à repérer, les critères de vrai ou faux positif et le moment d'escalader. Toutes s'appuient sur le **cours** et sur les **exercices** déjà réalisés.

Cette fiche rassemble ce qui est **commun à tous les playbooks** : la structure du triage, les réflexes d'enrichissement et le rapport d'escalade.

---

## 1. Le squelette de tout triage

```text
Lire l'alerte ─► Contexte (qui, quoi, où, quand) ─► Événement déclencheur ─► Avant / après ─► Threat Intelligence ─► Étendue ─► Verdict ─► Rapport ─► Escalade ou clôture
```

| Phase | Action | Détail |
|:--|:--|:--|
| **Initial Actions** | **S'assigner** l'alerte, la passer en `In Progress` | Éviter qu'un autre analyste la traite en même temps |
| | **Lire** le nom, la description, les champs | Comprendre ce que la règle détecte **avant** de lancer une requête |
| | **Relever** les indicateurs | Hôte, utilisateur, IP, domaine, hash, processus, ligne de commande |
| **Investigation** | **Contexte** de l'actif et de l'utilisateur | Poste ou serveur ? Utilisateur standard, admin IT, compte de service ? |
| | **Événement déclencheur** | Retrouver le log exact qui a levé l'alerte |
| | **Avant / après** | Que s'est-il passé dans les minutes qui précèdent et qui suivent ? |
| | **Threat Intelligence** | Réputation des IP, domaines, hashs |
| | **Étendue** | D'autres machines ou comptes touchés ? |
| **Final Actions** | **Verdict** | True Positive ou False Positive, **justifié** |
| | **Rapport** | Méthode des **5W** |
| | **Escalade** ou **clôture** | Selon les critères ci-dessous |

> [!IMPORTANT]
> On **lit l'alerte avant de requêter**. Une IP **interne** comme source d'une attaque, un **serveur** au lieu d'un poste, une heure à **3 h du matin** : ces détails changent toute l'analyse.

---

## 2. Les questions de contexte

| Question | Où trouver la réponse | Ce qui doit alerter |
|:--|:--|:--|
| **Quelle machine ?** | Inventaire des actifs, convention de nommage | Un serveur critique, un contrôleur de domaine |
| **Quel utilisateur ?** | Active Directory, annuaire | Un compte admin, un compte de service utilisé de façon interactive, un compte inconnu |
| **Quelle heure ?** | Horodatage de l'alerte (attention au **fuseau**) | Nuit, week-end, jour férié |
| **Quelle IP source ?** | Champs de l'alerte | IP **interne** qui attaque (machine déjà compromise), IP externe vers un service interne |
| **Est-ce isolé ?** | Recherche du même indicateur sur tout le SIEM | Le même hash, la même IP ou la même commande sur plusieurs hôtes |
| **Est-ce attendu ?** | Ticket de changement, équipe IT, scanner autorisé | Personne ne reconnaît l'action |

---

## 3. Le réflexe Threat Intelligence

| Indicateur | Outils | Ce qu'on cherche |
|:--|:--|:--|
| **IP** | VirusTotal, AbuseIPDB, BGP.Tools (ASN), ipinfo.io, IP2Proxy / Spur | Réputation, **hébergeur** (OVH, DigitalOcean…), **VPN / Tor**, pays |
| **Domaine** | VirusTotal, URLhaus, WHOIS / RDAP, URLScan.io | **Date de création** récente, typosquatting, réputation |
| **Hash** | VirusTotal, MalwareBazaar | Détections, **famille de malware**, noms connus |
| **Fichier inconnu** | Sandbox (Any.Run, Hybrid Analysis, Joe Sandbox) | Comportement réel : réseau, fichiers, persistance |
| **URL / IOC à rapporter** | CyberChef (*Defang URL*, *Defang IP Addresses*) | **Défanger** avant de partager : `hxxp://evil[.]com` |

> [!WARNING]
> Une IP de **CDN** (Cloudflare, AWS CloudFront) ou un domaine **légitime** (GitHub, Google Drive, ngrok, controlc) ne prouve **rien** : regarder **quel processus** l'a contacté et **ce qui a été téléchargé**.

---

## 4. Vrai ou faux positif ?

| Verdict | Condition |
|:--|:--|
| **True Positive** | L'activité malveillante est **démontrée** par les logs, la TI ou le contexte |
| **False Positive** | L'activité est **expliquée** et **légitime** : admin identifié, ticket, scanner autorisé, logiciel connu |
| **Doute** | On **escalade** : un faux positif escaladé coûte quelques minutes, un vrai positif clôturé peut coûter l'entreprise |

> [!WARNING]
> On ne clôture **jamais** une alerte par **manque de données**. L'absence de logs n'est pas une preuve d'absence d'attaque : documenter le problème et remonter au L2.

---

## 5. Quand escalader ?

| Situation | Exemple |
|:--|:--|
| **True Positive confirmé** | Malware exécuté, compte compromis, web shell actif |
| **Une action technique est nécessaire** | Isoler une machine, désactiver un compte, bloquer une IP |
| **Impact critique** | Contrôleur de domaine, serveur de production, données sensibles |
| **Activité en cours** | C2 actif, reverse shell, exfiltration, chiffrement |
| **Verdict incertain** | Pas assez d'éléments pour trancher |

| Étape de l'escalade | Action |
|:-:|:--|
| 1 | Finaliser le **rapport** |
| 2 | Laisser l'alerte en `In Progress` et la **réassigner** au L2 |
| 3 | **Notifier** le L2 par le canal prévu (jamais par un canal potentiellement compromis) |
| 4 | Rester **disponible** pour ses questions |

---

## 6. Le rapport : la méthode des 5W

| Question | Contenu |
|:--|:--|
| **Who** | Utilisateur, compte, IP de l'attaquant |
| **What** | L'activité détectée, en une phrase |
| **When** | Date et heure des événements clés (avec le fuseau) |
| **Where** | Machine(s), segment réseau, application |
| **Why** | **La justification du verdict** : les preuves (logs, TI, contexte) |

Modèle de rapport à reprendre dans chaque playbook :

```text
Résumé      : <une phrase : quoi, sur quelle machine, quel verdict>
Contexte    : <alerte, règle, hypothèse de départ>
Analyse     : <étapes suivies, requêtes, constats>
IOC         : <IP, domaines, hashs, fichiers, comptes — défangés>
Verdict     : True Positive / False Positive — <justification>
Actions     : <escalade, recommandations : isoler, bloquer, réinitialiser>
```

---

## 7. Les playbooks

### Accès initial et exécution

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 1 | [Phishing signalé](01-Playbook_Phishing.md) | E-mail suspect signalé par un utilisateur ou par la passerelle mail |
| 2 | [Exécution d'une pièce jointe](02-Playbook_Execution_piece_jointe.md) | Office qui lance un processus, LNK, double extension |
| 3 | [PowerShell suspect](03-Playbook_PowerShell_suspect.md) | `-EncodedCommand`, `IEX`, `DownloadString`, `-W Hidden` |
| 4 | [LOLBin](04-Playbook_LOLBin.md) | `certutil`, `mshta`, `rundll32`, `wmic` détournés |
| 5 | [Téléchargement d'un exécutable](05-Playbook_Telechargement_executable.md) | IDS « EXE download », Ingress Tool Transfer |

### Authentification et comptes

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 6 | [Force brute Windows / RDP](06-Playbook_Force_brute_Windows.md) | Rafale de 4625, password spraying |
| 7 | [Force brute SSH](07-Playbook_Force_brute_SSH.md) | Rafale de `Failed password` sur un serveur Linux |
| 8 | [Connexion suspecte](08-Playbook_Connexion_suspecte.md) | Géolocalisation inhabituelle, VPN, hébergeur, impossible travel |
| 9 | [Compte créé ou ajouté aux admins](09-Playbook_Compte_suspect.md) | 4720, 4732, 4728, 4724 |

### Persistance, découverte et post-exploitation (Windows)

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 10 | [Tâche planifiée ou service suspect](10-Playbook_Tache_planifiee_service.md) | 4698, 7045, `schtasks /create`, `sc create` |
| 11 | [Clé Run ou dossier Startup](11-Playbook_Cle_Run_Startup.md) | Sysmon 13 sur une clé Run, Sysmon 11 dans Startup |
| 12 | [Reconnaissance sur un poste](12-Playbook_Reconnaissance_poste.md) | `whoami`, `net user`, `ipconfig` en rafale |
| 13 | [Communication C2](13-Playbook_Communication_C2.md) | IDS « Malware CnC », beaconing, domaine suspect |
| 14 | [Vol d'identifiants](14-Playbook_Vol_identifiants.md) | Accès à LSASS, Mimikatz, DCSync |
| 15 | [Mouvement latéral](15-Playbook_Mouvement_lateral.md) | WinRM, PsExec, RDP interne, Pass-the-Hash |
| 16 | [Désactivation des défenses](16-Playbook_Desactivation_defenses.md) | Defender désactivé, journal effacé (1102) |
| 17 | [Ransomware](17-Playbook_Ransomware.md) | Fichiers renommés en masse, note de rançon |

### Réseau

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 18 | [Exfiltration de données](18-Playbook_Exfiltration.md) | Gros volume sortant, tunneling DNS / ICMP |
| 19 | [Scan réseau](19-Playbook_Scan_reseau.md) | Scan de ports externe ou interne |
| 20 | [ARP spoofing / MITM](20-Playbook_ARP_spoofing_MITM.md) | Deux MAC pour une IP, gratuitous ARP |

### Linux

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 21 | [Reverse shell](21-Playbook_Reverse_shell_Linux.md) | `/dev/tcp`, `socat`, `nc -e`, shell lancé par un service web |
| 22 | [Élévation de privilèges](22-Playbook_Elevation_privileges_Linux.md) | Exploit dans `/tmp`, SUID, passage en root |
| 23 | [Persistance Linux](23-Playbook_Persistance_Linux.md) | Cron, systemd, compte backdoor, clé SSH |

### Web

| # | Playbook | Alerte typique |
|:-:|:--|:--|
| 24 | [Attaque web](24-Playbook_Attaque_web.md) | Force brute de login, injection SQL, injection de commandes |
| 25 | [Web shell](25-Playbook_Web_shell.md) | `.php` dans `/uploads`, paramètre `cmd=` |
| 26 | [DoS / DDoS web](26-Playbook_DoS_web.md) | Pic de requêtes, erreurs 503 |

> [!NOTE]
> Les requêtes sont écrites pour **Splunk** et **Wireshark**, comme dans le cours. Les noms d'index et de champs (`index=…`, `EventCode`, `Image`…) varient selon l'environnement : vérifier d'abord les champs disponibles. Voir les fiches [Splunk](../02-Notes/10-Cheatsheet_Splunk.md), [Wireshark](../02-Notes/02-Cheatsheet_Wireshark.md), [Windows Sysmon](../02-Notes/04-Cheatsheet_Windows_Sysmon.md) et [Linux Logs](../02-Notes/05-Cheatsheet_Linux_Logs.md).

---

> [!TIP]
> **À retenir**
> - **Lire l'alerte** et le **contexte** avant toute requête.
> - Toujours regarder **avant et après** l'événement déclencheur, puis l'**étendue**.
> - Un verdict se **justifie** (le *Why* des 5W) ; en cas de doute, **on escalade**.
> - On **défange** les IOC avant de les partager, et on ne clôture **jamais** par manque de logs.
