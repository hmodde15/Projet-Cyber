# Warzone 2 — 2. Conclusion : DLL déguisée et infrastructure cachée

L'alerte est un **vrai positif**. Le poste **`10.6.3.102`** a téléchargé depuis **`185.118.164.8`** un fichier `gap1.cab` qui est en réalité une **DLL malveillante** (`draw.dll`, 58/71 sur VirusTotal). Le poste communique ensuite régulièrement avec plusieurs domaines malveillants. Une partie de cette infrastructure n'apparaissait que derrière des alertes classées **« Not Suspicious Traffic »**.

```text
Script (MSXMLHTTP) ─► gap1.cab = draw.dll ─► Beaconing a-zcorner / knockoutlights ─► Domaines .top / .xyz sur DigitalOcean
```

---

## 1. La chronologie

| # | Phase | Ce qui s'est passé |
|:-:|:--|:--|
| 1 | **Livraison** | Un script télécharge `gap1.cab` via **MSXMLHTTP** depuis `awh93dhkylps5ulnq-be.com` (`185.118.164.8`), avec un User-Agent incohérent (IE 7 sur Windows 10) |
| 2 | **Évasion** | Le fichier porte une extension `.cab` mais c'est une **DLL** PE32 : Suricata le détecte (*non-exe extension*) |
| 3 | **Exécution** | `draw.dll` intègre des techniques d'anti-analyse (détection de débogueur, longues pauses, WMI) |
| 4 | **Command & Control** | Requêtes régulières vers **`a-zcorner.com`** et **`knockoutlights.com`** (`/rpc.aspx?…`) pendant toute la capture |
| 5 | **Infrastructure secondaire** | Résolutions vers `safebanktest.top`, `tocsicambar.xyz`, `ulcertification.xyz` (`64.225.65.166`) et `2partscow.top` (`142.93.211.176`), serveurs avec un **certificat OpenSSL par défaut** |

---

## 2. Les indicateurs de compromission

| Type | Valeur |
|:--|:--|
| **Poste infecté** | `10[.]6[.]3[.]102` |
| **Serveur de livraison** | `185[.]118[.]164[.]8` / `awh93dhkylps5ulnq-be[.]com` |
| **URL du payload** | `hxxp://awh93dhkylps5ulnq-be[.]com/czwih/fxla[.]php?l=gap1[.]cab` |
| **Payload** | `gap1.cab` = `draw.dll` |
| **SHA-256** | `3769a84dbe7ba74ad7b0b355a864483d3562888a67806082ff094a56ce73bf7e` |
| **C2** | `a-zcorner[.]com`, `knockoutlights[.]com` |
| **Infrastructure « Not Suspicious »** | `64[.]225[.]65[.]166` (`safebanktest[.]top`, `tocsicambar[.]xyz`, `ulcertification[.]xyz`), `142[.]93[.]211[.]176` (`2partscow[.]top`) |
| **User-Agent** | `Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/8.0; .NET4.0C; .NET4.0E)` |
| **Signatures Suricata** | `ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2`, `ET POLICY PE EXE or DLL Windows file download HTTP`, `ET POLICY OpenSSL Demo CA - Internet Widgits Pty (O)` |

---

## 3. Les techniques MITRE ATT&CK

| Phase | Technique | Identifiant |
|:--|:--|:--|
| Exécution / livraison | Transfert d'outils depuis l'extérieur | T1105 |
| Évasion | Masquerading : extension trompeuse | T1036.008 |
| Évasion | Détection d'environnement d'analyse | T1497 |
| Exécution | WMI | T1047 |
| C2 | Protocole web | T1071.001 |

---

## 4. Recommandations

| Mesure | Objectif |
|:--|:--|
| **Isoler** `10.6.3.102` | Couper le C2 |
| Bloquer les IP et domaines des IOC, **y compris ceux classés « Not Suspicious »** | Couper toute l'infrastructure |
| Rechercher le hash SHA-256 et les domaines sur le reste du parc | Détecter d'autres postes touchés |
| Identifier le script à l'origine du téléchargement (macro, JS, HTA) | Trouver le vecteur initial |
| Bloquer les téléchargements d'exécutables dont l'extension ne correspond pas au contenu | Empêcher ce type de livraison |
| Revoir la priorité de la signature *OpenSSL Demo CA* sur les flux **sortants** vers Internet | Ne plus ignorer ce signal faible |

---

> [!TIP]
> **À retenir**
> - Le **vrai type** d'un fichier se vérifie avec `file`, jamais avec son extension.
> - Les catégories Suricata orientent l'analyse, mais une alerte « non suspecte » vers une IP externe mérite toujours un passage par VirusTotal.
> - Pour relier IP et domaines : **réponses DNS** du PCAP + **DNS passif** de VirusTotal.
