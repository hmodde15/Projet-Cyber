# Playbook 19 — Scan réseau

L'IDS ou le pare-feu signale un **scan de ports** : une IP qui touche de nombreux ports ou de nombreuses machines. Attaquants et défenseurs scannent avec les **mêmes outils** : il faut d'abord savoir **d'où vient le scan**. Un scan **externe** est du bruit courant ; un scan **interne** signifie souvent qu'une machine est **déjà compromise**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Port scan detected », « ET SCAN Nmap », « Horizontal scan on port 445 », « ICMP sweep » |
| **Sources** | IDS (Snort / Suricata), pare-feu, NetFlow, Zeek `conn`, PCAP |
| **MITRE ATT&CK** | T1595 (scan actif, *Reconnaissance*), T1046 (découverte de services réseau, *Discovery*) |
| **Gravité par défaut** | Low si externe ; **High** si interne et non autorisé |

---

## Étape 1 — Externe ou interne ?

| | Scan externe | Scan interne |
|:--|:--|:--|
| **IP source** | Publique | **Privée** |
| **Tactique** | **Reconnaissance** : l'attaquant cherche à entrer | **Discovery** : l'attaquant est **peut-être déjà dedans** |
| **Gravité** | Courante | **Beaucoup plus grave** |

> [!IMPORTANT]
> Avant tout, vérifier que la source **n'est pas un scanner autorisé** (Nessus, Qualys, outil de l'équipe sécurité, supervision). Consulter l'**allowlist** et les plannings de scan.

---

## Étape 2 — Caractériser le scan

```spl
index=* src_ip=<IP>
| stats dc(dest_port) as ports, dc(dest_ip) as hotes, count, values(action) as actions by src_ip
```

| Type | Profil | Exemple |
|:--|:--|:--|
| **Vertical** | Beaucoup de **ports**, **une** machine | `→ 10.0.0.10:21, 22, 80, 443, 445…` |
| **Horizontal** | **Un** port, beaucoup de **machines** | `→ 10.0.0.1-254:445` (recherche de SMB, ver) |
| **Mixte** | Beaucoup de ports et de machines | Cartographie complète |
| **Ping sweep** | ICMP Echo vers une plage | Recherche des hôtes actifs |

| Filtre Wireshark | Type de scan |
|:--|:--|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size <= 1024` | **SYN scan** (`nmap -sS`) |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size > 1024` | **TCP Connect** (`nmap -sT`) |
| `icmp.type == 3 && icmp.code == 3` | **UDP scan** : ports fermés (*Port Unreachable*) |
| `icmp.type == 8` | **Ping sweep** |

---

## Étape 3 — Le scan a-t-il trouvé quelque chose ?

| Question | Méthode |
|:--|:--|
| Quels ports ont **répondu** ? | SYN/ACK renvoyés (`tcp.flags.syn == 1 && tcp.flags.ack == 1`), action `allowed` au pare-feu |
| Y a-t-il eu une **suite** ? | Connexions complètes, tentatives d'authentification (4625, `Failed password`), requêtes web vers les services trouvés |
| Les ports visés sont-ils **sensibles** ? | SMB 445, RDP 3389, SSH 22, WinRM 5985, bases de données |

---

## Étape 4 — Scan interne : enquêter sur la machine source

| Étape | Action |
|:-:|:--|
| 1 | Identifier la machine (inventaire, DHCP, nom d'hôte) |
| 2 | Chercher le **processus** qui scanne : Sysmon 1 / 3 (`nmap.exe`, `powershell`, binaire inconnu), auditd (`nmap`, `nc -zv`) |
| 3 | Chercher **comment** la machine a été compromise : alertes récentes, phishing, connexions suspectes |
| 4 | Vérifier si d'autres machines ont été **atteintes** ensuite (playbook [15](15-Playbook_Mouvement_lateral.md)) |

---

## Étape 5 — Enrichir (scan externe)

AbuseIPDB et VirusTotal (scanner connu ? botnet ?), ASN (hébergeur, Shodan / Censys sont des scanners **légitimes** de recherche), récurrence de l'IP.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Scan **interne** depuis un poste utilisateur | Scanner de vulnérabilités **autorisé** et planifié |
| Scan externe **suivi** d'une exploitation ou d'une force brute | Scanner de recherche connu (Shodan, Censys), sans suite |
| Ports sensibles ciblés, scan lent pour passer inaperçu | Outil de supervision réseau identifié |

---

## Les IOC à relever

IP source, plage et ports ciblés, type de scan, période, ports trouvés ouverts, suite observée, processus responsable (scan interne).

---

## Escalader

| Situation | Action |
|:--|:--|
| Scan externe sans suite | Documenter, recommander le blocage de l'IP ; clôturer si aucun service sensible n'est exposé |
| Scan externe **suivi d'une attaque** | Escalader avec la chronologie |
| Scan **interne** non autorisé | **Escalade immédiate** : la machine source est probablement compromise |

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [6.4 — Scans Nmap](../01-Cours/06-Network_Traffic_Analysis/6.4-Nmap_Scan_Analysis.md) | Flags TCP et signatures des scans `-sT`, `-sS`, `-sU` |
| [7.2 — Découverte réseau](../01-Cours/07-Network_Security_Monitoring/7.2-Network_Discovery_Detection.md) | Scan externe = Reconnaissance, scan interne = Discovery |

---

> [!TIP]
> **À retenir**
> - Première question : **externe ou interne** ? Puis : **scanner autorisé** ?
> - **Vertical** = une machine, beaucoup de ports ; **horizontal** = un port, beaucoup de machines.
> - Un scan **interne** non autorisé = machine source **probablement compromise** : escalade.
