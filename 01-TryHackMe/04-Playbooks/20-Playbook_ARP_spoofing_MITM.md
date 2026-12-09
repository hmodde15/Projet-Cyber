# Playbook 20 — ARP spoofing / Man-in-the-Middle

L'alerte signale une anomalie **ARP** (deux adresses MAC pour une même IP, rafale de *gratuitous ARP*, MAC de la passerelle qui change) ou un symptôme de **MITM** (certificat TLS invalide, passage de HTTPS à HTTP, réponse DNS inattendue). Si l'attaque est réelle, un attaquant **intercepte le trafic** du réseau local et peut voler des identifiants.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Duplicate IP / ARP spoofing detected », « Gateway MAC changed », « Gratuitous ARP flood », « TLS certificate mismatch » |
| **Sources** | IDS, switchs (DAI, port security), PCAP, DHCP, logs DNS, proxy |
| **MITRE ATT&CK** | T1557.002 (ARP cache poisoning), T1557 (Adversary-in-the-Middle), T1040 (sniffing) |
| **Gravité par défaut** | **High** |

---

## Étape 1 — Confirmer l'ARP spoofing

| Objectif | Filtre Wireshark |
|:--|:--|
| Tout le trafic ARP | `arp` |
| Conflit détecté par Wireshark | `arp.duplicate-address-detected` |
| Réponses ARP (souvent **sans requête**) | `arp.opcode == 2` |
| Gratuitous ARP | `arp.isgratuitous` |
| Réponses concernant la **passerelle** | `arp.opcode == 2 && arp.src.proto_ipv4 == <IP_passerelle>` |

| Indicateur | Ce qui est anormal |
|:--|:--|
| **Deux MAC** pour l'IP de la passerelle | La preuve principale |
| Beaucoup de réponses ARP **non sollicitées** | Empoisonnement continu des caches |
| **MAC inconnue** (fabricant inattendu, ex. carte d'une VM Kali) | Machine de l'attaquant |
| Volume ARP anormal | Rafales répétées |

---

## Étape 2 — Identifier la machine de l'attaquant

| Élément | Méthode |
|:--|:--|
| MAC usurpatrice | Celle qui revendique l'IP de la passerelle sans être la vraie |
| IP réelle de cette MAC | Ses propres paquets ARP / DHCP |
| Nom d'hôte | `dhcp.option.hostname`, NetBIOS (`nbns`), table du switch |
| Port physique | Table MAC du switch : sur quelle prise est-elle branchée ? |

---

## Étape 3 — Qu'a pu intercepter l'attaquant ?

Le trafic des victimes passe désormais **par la MAC de l'attaquant**. Dans le PCAP :

| Ce qu'on cherche | Filtre |
|:--|:--|
| Trafic des victimes relayé par la MAC suspecte | `eth.addr == <MAC_attaquant>` |
| Identifiants **en clair** | `http.request.method == "POST"`, `ftp`, `http.authorization`, `pop`, `imap` |
| **DNS spoofing** | `dns` : réponses vers une IP différente de la référence habituelle, serveur DNS inattendu |
| **SSL stripping** | Site normalement en HTTPS qui passe en **HTTP**, redirection vers `http://` |

```text
ARP spoofing ─► DNS spoofing ─► SSL stripping ─► Vol d'identifiants
```

---

## Étape 4 — Identifier les victimes

Lister les IP dont le trafic est passé par la MAC de l'attaquant, et les comptes dont les identifiants ont circulé en clair pendant l'attaque.

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Deux MAC pour l'IP de la passerelle, MAC inconnue | **Basculement** (*failover*) d'une passerelle redondante (VRRP / HSRP) |
| Gratuitous ARP répétés depuis un poste utilisateur | Conflit d'IP accidentel (IP fixe en doublon) |
| Identifiants interceptés, DNS ou TLS anormaux | Changement de carte réseau ou de matériel documenté |

---

## Les IOC à relever

MAC et IP de l'attaquant, nom d'hôte, port physique, IP de la passerelle usurpée, victimes, période, identifiants potentiellement exposés.

---

## Escalader

**Escalade** : déconnecter la machine de l'attaquant (port du switch), **réinitialiser** les identifiants exposés, vider les caches ARP. Recommander **Dynamic ARP Inspection**, le **chiffrement** systématique (HTTPS, HSTS) et la segmentation.

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [6.5 — ARP poisoning](../01-Cours/06-Network_Traffic_Analysis/6.5-ARP_Poisoning_MITM.md) | Signes de l'empoisonnement dans Wireshark |
| [7.4 — Détecter un MITM](../01-Cours/07-Network_Security_Monitoring/7.4-Man_in_the_Middle_Detection.md) | Chaîne ARP → DNS spoofing → SSL stripping |

---

> [!TIP]
> **À retenir**
> - Preuve principale : **plusieurs MAC pour l'IP de la passerelle**.
> - Suivre la MAC suspecte : `eth.addr == <MAC>` montre tout ce qu'elle a intercepté.
> - Un MITM sert à **voler des identifiants** : identifier les comptes exposés.
