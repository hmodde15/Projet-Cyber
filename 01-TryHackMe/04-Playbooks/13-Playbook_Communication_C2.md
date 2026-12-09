# Playbook 13 — Communication C2 (Command & Control)

L'IDS, le proxy ou l'EDR signale qu'une machine interne **communique avec un serveur de commande** : signature « Malware CnC », domaine réputé malveillant, connexions **régulières** (*beaconing*) vers la même IP. Si c'est confirmé, la machine est **pilotée à distance** par l'attaquant : c'est une alerte prioritaire.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « ET MALWARE … CnC Activity », « Suspicious User-Agent », « Beaconing detected », « Connection to known malicious domain » |
| **Sources** | IDS (Suricata / Snort), Zeek, PCAP, proxy, DNS, Sysmon **3** (réseau) et **22** (DNS) |
| **MITRE ATT&CK** | T1071.001 (protocole web), T1071.004 (DNS), T1132 (encodage), T1090 (proxy / tunnel) |
| **Gravité par défaut** | **High** à **Critical** |

---

## Étape 1 — Lire l'alerte et identifier les deux extrémités

```text
event_type=="alert" | count() by alert.signature, alert.category, src_ip, dest_ip | sort -r count
```

| Champ | Ce qu'on en tire |
|:--|:--|
| IP **interne** | La machine **infectée** |
| IP / domaine **externe** | Le **serveur C2** |
| Signature | Souvent le **nom de la famille** de malware (MirrorBlast, Cobalt Strike…) |
| Catégorie | *Malware Command and Control Activity Detected*, *A Network Trojan was detected* |

> [!IMPORTANT]
> Une alerte classée **« Not Suspicious Traffic »** peut cacher une partie de l'infrastructure : un **certificat TLS OpenSSL par défaut** (*Internet Widgits Pty*) sur un serveur Internet est typique d'un C2 monté à la va-vite.

---

## Étape 2 — Caractériser la communication

| Outil | Requête |
|:--|:--|
| **Brim / Zeek** | `_path=="conn" id.orig_h==<victime> \| count() by id.resp_h, id.resp_p \| sort -r count` |
| **Brim / Zeek** | `_path=="http" id.resp_h==<C2> \| cut ts, host, uri, user_agent \| sort ts` |
| **Brim / Zeek** | `_path=="ssl" \| cut id.orig_h, id.resp_h, server_name` (SNI en HTTPS) |
| **Wireshark** | `ip.addr == <C2>`, puis **Statistics → I/O Graphs** pour voir la régularité |
| **Splunk (Sysmon 3)** | `index=* EventCode=3 DestinationIp=<C2> \| timechart span=1m count` |

| Signal de C2 | Exemple |
|:--|:--|
| Connexions **régulières** | Toutes les 10 s, 1 min, 6 à 12 min |
| **Même URI** répétée avec un paramètre encodé | `/m?x=dXVpZD1m…` (Base64 → `uuid=…`) |
| **User-Agent** inhabituel ou incohérent | `REBOL View 2.7.8.3.1`, `Nim httpclient`, IE 7 sur Windows 10 |
| **Port** inhabituel | 4444, 8080, 1337 |
| Domaine **récent**, `.top`, `.xyz`, nom aléatoire | `fidufagios.com`, `d0d0abee1d18255e.com` |
| **Tunnel** légitime détourné | `*.ngrok.io` |

---

## Étape 3 — Décoder ce qui transite

| Indice | Méthode |
|:--|:--|
| Paramètre d'URL en Base64 | CyberChef **From Base64** : identifiant de victime, résultat de commande |
| GET vers le C2 | Le malware **reçoit** une commande |
| POST vers le C2 | Le malware **envoie** des données |
| Contenu HTTP en clair | Wireshark **Follow → HTTP Stream** |

---

## Étape 4 — Trouver le processus responsable (côté poste)

```spl
index=* host=<victime> (EventCode=3 DestinationIp=<C2>) OR (EventCode=22 QueryName="*<domaine>*")
| stats count, values(DestinationPort) as ports by Image, ProcessId
```

Puis remonter l'Event **1** du processus : chemin, hash, parent. Un `powershell.exe`, un exécutable dans `Temp`, `ProgramData` ou `Public` qui parle à Internet de façon régulière = **C2 actif**.

---

## Étape 5 — Enrichir et relier l'infrastructure

| Indicateur | Outil | Ce qu'on cherche |
|:--|:--|:--|
| IP du C2 | VirusTotal (**Community**), AbuseIPDB, ASN | Groupe attribué (ex. **TA505**), hébergeur |
| Domaine | VirusTotal, WHOIS | Date de création, famille de malware |
| IP sans détection | VirusTotal → **Relations → Passive DNS** | Autres domaines malveillants hébergés sur la même IP |
| Hash du malware | VirusTotal → **Contacted Domains** | Autres domaines à rechercher dans les logs |

```text
_path=="dns" ("<IP1>" in answers or "<IP2>" in answers) | cut ts, id.orig_h, query, answers | sort query
```

---

## Étape 6 — Mesurer l'étendue

| Question | Recherche |
|:--|:--|
| D'autres machines parlent-elles au C2 ? | `index=* (dest_ip=<C2> OR query="*<domaine>*") \| stats count by src_ip` |
| Depuis quand ? | Première et dernière occurrence : `stats min(_time) max(_time)` |
| Des données sont-elles sorties ? | Volumes et POST : playbook [18](18-Playbook_Exfiltration.md) |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Signature malware + IP / domaine **détectés** en TI | Agent légitime qui contacte régulièrement son éditeur (antivirus, mise à jour, télémétrie) |
| Beaconing régulier depuis un processus suspect | Domaine d'un CDN ou d'un service SaaS de l'entreprise |
| User-Agent de malware, paramètres encodés | Signature trop générique, processus légitime identifié |

---

## Les IOC à relever

Machine infectée, IP et domaines du C2 (défangés), ports, URI et User-Agent, intervalle de beaconing, processus responsable et son hash, famille de malware et groupe attribué.

---

## Escalader

Un C2 confirmé est un **True Positive critique** : escalade immédiate pour **isoler** la machine et **bloquer** l'infrastructure. Préciser si d'autres machines communiquent avec le même C2.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Warzone 1](../03-Exercices/06-Warzone1/01-Warzone1.md) | **MirrorBlast** (TA505) : User-Agent **REBOL**, beaconing vers `fidufagios.com` avec paramètre Base64 |
| [Warzone 2](../03-Exercices/07-Warzone2/01-Warzone2.md) | Beaconing toutes les 6 à 12 min ; infrastructure cachée derrière des alertes « Not Suspicious » |
| [Tempest](../03-Exercices/02-Tempest/04-Initial_Access_Malicious_Document_Traffic.md) | C2 en HTTP GET, résultats en **Base64** dans le paramètre `q`, User-Agent **Nim** |
| [PS Eclipse](../03-Exercices/09-PS_Eclipse/01-PS_Eclipse.md) | C2 via un sous-domaine **ngrok**, vu en Sysmon **22** |

---

> [!TIP]
> **À retenir**
> - C2 = connexions **régulières**, vers la **même destination**, depuis le **même processus**.
> - Le **User-Agent** et les **paramètres encodés** trahissent souvent le malware.
> - Relier l'infrastructure : **DNS passif** de l'IP et **Contacted Domains** du hash.
> - Une catégorie « Not Suspicious » ne dispense pas de vérifier une IP externe.
