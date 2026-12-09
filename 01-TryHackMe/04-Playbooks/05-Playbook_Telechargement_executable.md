# Playbook 5 — Téléchargement d'un exécutable (Ingress Tool Transfer)

L'IDS ou le proxy signale qu'un **exécutable** a été téléchargé, souvent avec une **extension trompeuse**, ou un EDR voit un outil système télécharger un fichier. Après l'accès initial, l'attaquant **ramène ses outils** (RAT, Mimikatz, ransomware) : c'est un point de détection clé.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension », « ET POLICY PE EXE or DLL Windows file download HTTP », « EXE - Served Attached HTTP » |
| **Sources** | IDS (Suricata / Snort), proxy, Zeek (`http`, `files`), PCAP, Sysmon **1 / 3 / 11** |
| **MITRE ATT&CK** | T1105 (Ingress Tool Transfer), T1036 (masquerading) |
| **Gravité par défaut** | **High** |

---

## Étape 1 — Lire l'alerte réseau

```text
event_type=="alert" | count() by alert.signature, alert.category, src_ip, dest_ip | sort -r count
```

| Champ | Ce qu'on en tire |
|:--|:--|
| `src_ip` | Pour un téléchargement : le **serveur** qui envoie le fichier |
| `dest_ip` | La **victime** interne |
| Signature | *non-exe extension* = le fichier **ment sur son type** |

> [!NOTE]
> Dans une alerte de téléchargement, la **source** est le serveur et la **destination** la victime. Dans les logs de connexion (`conn`, `id.orig_h`), c'est l'inverse : la victime **ouvre** la connexion.

---

## Étape 2 — Retrouver l'URL et le fichier

| Outil | Méthode |
|:--|:--|
| **Brim / Zeek** | `_path=="http" id.resp_h==<IP_serveur> \| cut ts, id.orig_h, host, uri, user_agent` |
| **Brim / Zeek** | `_path=="files" \| cut ts, filename, mime_type, md5, sha1` |
| **NetworkMiner** | Onglet **Files** : *Source host* = serveur, *Destination host* = victime |
| **Wireshark** | `http.request.uri matches "\\.(exe\|dll\|msi\|ps1\|hta\|cab)"`, puis **File → Export Objects → HTTP** |
| **Proxy / SIEM** | `index=proxy dest="<domaine>" \| table _time, src_ip, url, user_agent, bytes_in` |

| User-Agent | Interprétation |
|:--|:--|
| `Windows Installer` | Téléchargement d'un **MSI** |
| `Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0…)` | Navigateur incohérent : un **script** (MSXMLHTTP) |
| `curl`, `Wget`, `python-requests`, `PowerShell` | Outil en ligne de commande |
| `REBOL View`, User-Agent inconnu | **Malware** |

---

## Étape 3 — Vérifier le vrai type du fichier

```bash
file fichier.cab          # PE32 executable (DLL) au lieu d'une archive
xxd fichier.cab | head -1 # 4D 5A = "MZ" : exécutable Windows
sha256sum fichier.cab     # hash pour VirusTotal
```

| Magic bytes | Type réel |
|:--|:--|
| `4D 5A` (`MZ`) | Exécutable Windows (EXE, DLL) |
| `D0 CF 11 E0` | Document OLE : ancien Office, **MSI** |
| `50 4B 03 04` (`PK`) | ZIP, Office moderne |

> [!WARNING]
> Les fichiers extraits d'un PCAP sont **réels** : les manipuler dans une **VM d'analyse**, ne **jamais** les exécuter.

---

## Étape 4 — Le fichier a-t-il été exécuté ?

```spl
index=* host=<victime> (EventCode=11 OR EventCode=1) "<nom_du_fichier>"
| table _time, EventCode, Image, ParentImage, TargetFilename, CommandLine
| sort _time
```

| Constat | Conclusion |
|:--|:--|
| Fichier créé (11) mais jamais exécuté (1) | Téléchargé, **pas encore lancé** : bloquer et supprimer |
| Fichier exécuté (1), connexions sortantes (3) | **Infection** : playbook [13](13-Playbook_Communication_C2.md) |
| MSI installé | Lire son contenu : chemins `C:\…` et custom actions (Wireshark, recherche de `C:\`) |

---

## Étape 5 — Enrichir

| Indicateur | Outils |
|:--|:--|
| Hash | VirusTotal (onglets **Details → Names**, **Relations**, **Behavior**) |
| Domaine / IP de livraison | VirusTotal, AbuseIPDB, URLhaus, **DNS passif** |
| Domaines contactés par le fichier | VirusTotal → **Relations → Contacted Domains**, puis recherche dans les logs |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Extension trompeuse (`.cab`, `.png`, `.php?l=…`) pour un PE | Mise à jour d'un éditeur connu, signée, depuis son domaine officiel |
| Hash ou domaine malveillant | Téléchargement par l'IT d'un outil approuvé |
| Téléchargé par un script, un LOLBin ou un User-Agent incohérent | Navigateur réel de l'utilisateur vers un site connu |

---

## Les IOC à relever

URL complète (défangée), domaine et IP du serveur, nom et **hash** du fichier, User-Agent, chemin sur le disque, victime.

---

## Escalader

Exécutable malveillant **téléchargé et exécuté** : escalade immédiate. Téléchargé **sans exécution** : documenter, faire supprimer le fichier, bloquer l'URL, et escalader si l'origine du téléchargement (script, macro) reste inconnue.

---

## Vu dans les exercices

| Exercice | Ce qu'on y a vu |
|:--|:--|
| [Warzone 1](../03-Exercices/06-Warzone1/01-Warzone1.md) | Deux **MSI** téléchargés (`Windows Installer`), chemins d'installation lus dans Wireshark |
| [Warzone 2](../03-Exercices/07-Warzone2/01-Warzone2.md) | `gap1.cab` qui est en réalité une **DLL** (`draw.dll`), User-Agent IE 7 sur Windows 10 |
| [Boogeyman 2](../03-Exercices/04-Boogeyman2/02-Spear_Phishing_Human_Ressources.md) | `update.png` qui est un **JavaScript** |

---

> [!TIP]
> **À retenir**
> - Signature *non-exe extension* = un exécutable qui **ment sur son extension**.
> - Retrouver l'URL (Zeek `http`, NetworkMiner **Files**), vérifier le **vrai type** avec `file`, calculer le **hash**.
> - La gravité dépend de l'**exécution** : vérifier Sysmon **11 → 1 → 3**.
