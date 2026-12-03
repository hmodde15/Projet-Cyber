# Warzone 2 — 1. Trojan, DLL déguisée et trafic « non suspect »

Analyste **SOC N1** chez un **MSSP**, on surveille les alertes réseau. Un nouveau cas arrive avec trois catégories d'alertes : **A Network Trojan was detected**, **Potential Corporate Privacy Violation** et **Not Suspicious Traffic**.

**Mission** : inspecter le PCAP, confirmer le vrai positif et retrouver l'infrastructure de l'attaquant, **y compris derrière les alertes classées « non suspectes »**.

| Élément | Détail |
|:--|:--|
| **Capture** | `Zone2.pcap` (64,5 Ko, 46 minutes) |
| **Période** | 3 juin 2020, de 22:47:40 à 23:33:53 |
| **Poste concerné** | `10.6.3.102` |
| **Outils** | **Brim**, **NetworkMiner**, **Wireshark**, VirusTotal, CyberChef, terminal (`file`, `sha256sum`, `7z`) |

---

## 1. Guide d'investigation

| Outil | Utilisation dans la room |
|:--|:--|
| **Brim** | Lister les alertes Suricata, relier IP et domaines via les logs DNS |
| **NetworkMiner** | Retrouver le fichier téléchargé et son URL |
| **Terminal** | Identifier le **vrai type** du fichier et calculer son hash |
| **VirusTotal** | Identifier le payload, les domaines contactés, le DNS passif des IP |
| **CyberChef** | Défanger les IP (*Defang IP Addresses*) et les domaines / URL (*Defang URL*) |

> [!TIP]
> Différence avec Warzone 1 : une partie des réponses se cache derrière des alertes **« Not Suspicious Traffic »**. Une catégorie Suricata rassurante ne dispense pas de vérifier les IP.

---

## 2. Questions

### Question 1 — Quelle est la signature de l'alerte *A Network Trojan was detected* ?

```text
event_type=="alert" | count() by alert.signature, alert.category | sort count
```

![Alertes Suricata par signature et catégorie](00-Images/alerts_signatures.png)

| Signature | Catégorie | Nombre |
|:--|:--|:-:|
| `ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2` | A Network Trojan was detected | 1 |
| `ET INFO EXE - Served Attached HTTP` | Misc activity | 1 |
| `ET POLICY PE EXE or DLL Windows file download HTTP` | Potential Corporate Privacy Violation | 1 |
| `ET HUNTING EXE Base64 Encoded potential malware` | Misc activity | 2 |
| `ET DNS Query to a *.top domain - Likely Hostile` | Potentially Bad Traffic | 2 |
| `ET POLICY OpenSSL Demo CA - Internet Widgits Pty (O)` | Not Suspicious Traffic | 11 |

**Réponse** : `ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2`

> [!NOTE]
> La signature décrit exactement l'attaque : un **exécutable** téléchargé via **MSXMLHTTP** (objet utilisé par les scripts, macros et JavaScript) avec une **extension qui n'est pas `.exe`**.

### Question 2 — Quelle est la signature de l'alerte *Potential Corporate Privacy Violation* ?

Même requête que la question 1.

**Réponse** : `ET POLICY PE EXE or DLL Windows file download HTTP`

### Question 3 — Quelle IP a déclenché ces alertes ? (format défangé)

```text
event_type=="alert" | count() by alert.signature, alert.category, src_ip | sort count
```

![Alertes avec leur IP source](00-Images/alerts_src_ip.png)

Les alertes *Network Trojan*, *Corporate Privacy Violation* et *EXE - Served Attached HTTP* ont toutes pour source **`185.118.164.8`** : c'est le **serveur** qui envoie l'exécutable à la victime `10.6.3.102`.

**Réponse** : `185[.]118[.]164[.]8`

### Question 4 — Quelle est l'URI complète du fichier malveillant téléchargé ? (défangée)

**Méthode** : dans NetworkMiner, onglet **Files**, repérer la ligne dont la source est `185.118.164.8`.

![Le fichier téléchargé dans NetworkMiner](00-Images/networkminer_gap1.png)

| Colonne | Valeur |
|:--|:--|
| Fichier | `gap1.cab`, **311 808 octets**, extension détectée **`exe`** |
| Source host | `185.118.164.8` (`awh93dhkylps5ulnq-be.com`) |
| Destination host | `10.6.3.102` |
| Chemin | `/czwih/fxla.php?l=gap1.cab` |

NetworkMiner signale déjà l'incohérence : le fichier s'appelle `.cab` mais son extension réelle est **`exe`**.

**Réponse** : `awh93dhkylps5ulnq-be[.]com/czwih/fxla[.]php?l=gap1[.]cab`

### Question 5 — Quel est le nom du payload contenu dans le fichier CAB ?

**Méthode** : récupérer le fichier exporté par NetworkMiner, puis l'analyser dans le terminal **sans l'exécuter**.

![Le fichier extrait](00-Images/gap1_desktop.png)

```bash
file gap1.cab
```

![Résultat de file](00-Images/file_gap1.png)

`gap1.cab` **n'est pas une archive CAB** : c'est une **DLL Windows 32 bits** (`PE32 executable (DLL)`). L'extension `.cab` sert à la faire passer pour une archive inoffensive (**masquerading**).

> [!WARNING]
> Piège dans lequel je suis tombé : `7z x gap1.cab` affiche `Can not open the file as [Cab] archive` puis `The file is open as [PE] archive`. 7z présente alors les **sections internes de la DLL** (`.text`, `.rdata`, `.data`, `.rsrc`, `.reloc`) comme des fichiers, alors qu'il n'y a **rien d'autre dedans**. Les métadonnées affichées donnent quand même le nom d'origine : `OriginalFilename: draw.dll`.
>
> Réflexe à retenir : **l'extension ne prouve rien**, toujours vérifier avec `file` (ou les magic bytes : `4D 5A` = `MZ` = exécutable Windows).

On calcule ensuite le hash pour VirusTotal :

```bash
sha256sum gap1.cab
# 3769a84dbe7ba74ad7b0b355a864483d3562888a67806082ff094a56ce73bf7e
```

![Hash SHA-256](00-Images/sha256_gap1.png)

![draw.dll dans VirusTotal](00-Images/vt_draw_dll.png)

VirusTotal identifie le fichier sous le nom **`draw.dll`** : **58/71** détections, avec les comportements `calls-wmi`, `detect-debug-environment`, `spreader`, `long-sleeps`, `checks-user-input` (techniques d'**anti-analyse** et de propagation).

**Réponse** : `draw.dll`

### Question 6 — Quel est le User-Agent associé à ce trafic ?

```text
_path=="http" id.resp_h==185.118.164.8 | cut user_agent, id.orig_h, id.resp_h
```

![User-Agent du téléchargement](00-Images/user_agent.png)

Le User-Agent annonce **Internet Explorer 7** (`MSIE 7.0`) sur **Windows 10** : une combinaison incohérente, typique d'un téléchargement fait par un **script** (MSXMLHTTP) et non par un vrai navigateur.

**Réponse** : `Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/8.0; .NET4.0C; .NET4.0E)`

### Question 7 — Quels autres domaines du trafic sont signalés comme malveillants par VirusTotal ? (défangés, ordre alphabétique)

**Méthode** : dans VirusTotal, fiche de `draw.dll` → onglet **Relations** → **Contacted Domains**, puis vérifier lesquels apparaissent dans le PCAP.

![Domaines contactés par draw.dll](00-Images/vt_relations.png)

| Domaine (VirusTotal) | Détections | Présent dans le PCAP ? |
|:--|:-:|:-:|
| `a-zcorner.com` | 7/92 | **Oui** |
| `knockoutlights.com` | 10/92 | **Oui** |
| `d0d0abee1d18255e.com`, `d0d0f3d189430.com`, `organicgreensfl.com` | 3 à 5/92 | Requêtes DNS seulement |

On confirme dans Brim que la victime contacte régulièrement les deux domaines :

```text
_path=="dns" query=="a-zcorner.com" | cut ts, id.orig_h, id.resp_h, query
_path=="dns" query=="knockoutlights.com" | cut ts, id.orig_h, id.resp_h, query
```

![Requêtes DNS vers a-zcorner.com](00-Images/dns_a-zcorner.png)

![Requêtes DNS vers knockoutlights.com](00-Images/dns_knockoutlights.png)

Les requêtes reviennent **toutes les 6 à 12 minutes** pendant toute la capture : c'est du **beaconing** vers le C2. VirusTotal confirme que `draw.dll` appelle `knockoutlights.com/rpc.aspx?…`.

![Défangage des domaines](00-Images/defang_domains.png)

**Réponse** : `a-zcorner[.]com,knockoutlights[.]com`

### Question 8 — Quelles IP sont signalées *Not Suspicious Traffic* ? (ordre numérique, défangées)

```text
event_type=="alert" | alerts := union(alert.category) by src_ip, dest_ip
```

![Catégories d'alertes par couple d'IP](00-Images/alerts_by_ip.png)

| src_ip | dest_ip | Catégories |
|:--|:--|:--|
| `185.118.164.8` | `10.6.3.102` | Misc activity, A Network Trojan was detected, Potential Corporate Privacy Violation |
| `176.119.156.128` | `10.6.3.102` | Misc activity |
| `10.6.3.102` | `10.6.3.1` | Potentially Bad Traffic (requêtes DNS `.top`) |
| **`64.225.65.166`** | `10.6.3.102` | **Not Suspicious Traffic** |
| **`142.93.211.176`** | `10.6.3.102` | **Not Suspicious Traffic** |

![Défangage des IP](00-Images/defang_ips.png)

**Réponse** : `64[.]225[.]65[.]166,142[.]93[.]211[.]176`

> [!IMPORTANT]
> La signature `ET POLICY OpenSSL Demo CA - Internet Widgits Pty` signale un **certificat TLS par défaut d'OpenSSL** (*Internet Widgits Pty Ltd* est la valeur par défaut). Suricata la classe « non suspecte », mais un serveur Internet qui présente ce certificat a été monté **à la va-vite** : c'est très fréquent sur l'infrastructure C2. Les deux IP sont d'ailleurs hébergées chez **DigitalOcean**.

### Question 9 — Première IP *Not Suspicious* : quels domaines malveillants associés à cette IP apparaissent dans le trafic ? (ordre alphabétique, défangés)

**Méthode** : VirusTotal → `64.225.65.166` → **Relations** → **Passive DNS Replication** (les domaines qui ont pointé vers cette IP), puis recouper avec les requêtes DNS du PCAP.

![DNS passif de 64.225.65.166](00-Images/vt_64_225_65_166.png)

L'IP elle-même a **0/92** détection, mais plusieurs domaines qui pointaient dessus en **juin 2020** sont signalés : `safebanktest.top` (13/92), `tocsicambar.xyz` (10/92), `ulcertification.xyz` (1/92).

Pour savoir lesquels apparaissent **dans le PCAP**, on part des IP et on cherche les domaines dont la réponse DNS les contient :

```text
_path=="dns" (64.225.65.166 or 142.93.211.176) | cut ts, id.orig_h, id.resp_h, query, answers | sort query
```

![Domaines résolus vers les deux IP](00-Images/dns_answers.png)

| Domaine | Réponse DNS |
|:--|:--|
| `2partscow.top` | `142.93.211.176` |
| `safebanktest.top` | `64.225.65.166` |
| `tocsicambar.xyz` | `64.225.65.166` |
| `ulcertification.xyz` | `64.225.65.166` (5 fois) |

![Défangage des domaines de 64.225.65.166](00-Images/defang_domains_64.png)

**Réponse** : `safebanktest[.]top,tocsicambar[.]xyz,ulcertification[.]xyz`

### Question 10 — Seconde IP *Not Suspicious* : quel domaine lui est associé dans le trafic ? (défangé)

**Méthode** : même requête que la question 9 ; une seule ligne renvoie `142.93.211.176`.

![Défangage de 2partscow.top](00-Images/defang_2partscow.png)

**Réponse** : `2partscow[.]top`

> [!NOTE]
> **Construction de la requête des questions 9 et 10.** J'avais l'idée de la démarche : partir des **IP** pour retrouver les **domaines** dans les réponses DNS. La requête était un peu compliquée à écrire, alors je l'ai construite avec l'aide de l'IA. Les points qui me bloquaient :
> - Le champ **`answers`** est une **liste** (une requête DNS peut renvoyer plusieurs IP) : on ne peut pas écrire `answers == …`. Il faut soit `"64.225.65.166" in answers`, soit une recherche en texte libre comme ci-dessus.
> - Les IP doivent être écrites **en clair** dans la requête : le défang (`[.]`) sert uniquement au rapport.
> - Les parenthèses autour du `or` évitent que `_path=="dns"` ne s'applique qu'à la première IP.

---

> [!TIP]
> **À retenir**
> - **L'extension ne prouve rien** : `gap1.cab` est une DLL (`draw.dll`). Toujours vérifier avec `file`.
> - Une alerte **« Not Suspicious Traffic »** peut cacher l'infrastructure de l'attaquant : un certificat OpenSSL par défaut sur Internet est un signal faible à vérifier.
> - Pour relier une IP à ses domaines : les **réponses DNS** du PCAP (`answers`) et le **DNS passif** de VirusTotal.
