# Warzone 1 — 1. Confirmer une alerte réseau

Analyste **SOC N1** chez un **MSSP** (fournisseur de services de sécurité managés), on surveille les alertes réseau. Quelques minutes après le début du service, un premier cas arrive : **Potentially Bad Traffic** et **Malware Command and Control Activity Detected**.

**Mission** : inspecter le PCAP et récupérer les artefacts pour confirmer que l'alerte est un **vrai positif**.

| Élément | Détail |
|:--|:--|
| **Capture** | `Zone1.pcap` (24,8 Ko, 5 minutes) |
| **Période** | 5 octobre 2021, de 22:37:32 à 22:43:17 |
| **Outils** | **Brim**, **NetworkMiner**, **Wireshark**, VirusTotal, CyberChef |

---

## 1. Guide d'investigation

| Outil | Utilisation dans la room |
|:--|:--|
| **Brim** | Lire les **alertes Suricata**, identifier la source et la destination, lister les requêtes HTTP |
| **VirusTotal** | Enrichir les IP : réputation, groupe attribué, fichiers associés |
| **NetworkMiner** | Retrouver les **fichiers téléchargés** et leur serveur d'origine |
| **Wireshark** | Lire le contenu des fichiers MSI pour trouver les **chemins d'installation** |
| **CyberChef** | **Défanger** les IP (*Defang IP Addresses*) |

> [!TIP]
> Méthode : **Brim** pour savoir où regarder, **NetworkMiner** pour les fichiers, **Wireshark** pour le détail. Voir les fiches [Brim](../../02-Notes/08-Cheatsheet_Brim.md) et [NetworkMiner](../../02-Notes/09-Cheatsheet_NetworkMiner.md).

---

## 2. Questions

### Question 1 — Quelle est la signature de l'alerte *Malware Command and Control Activity Detected* ?

**Méthode** : dans Brim, lister les signatures avec leur catégorie et leur nombre d'occurrences.

```text
event_type=="alert" | count() by alert.signature, alert.category | sort -r count
```

![Alertes Suricata dans Brim](00-Images/alerts.png)

| Signature | Catégorie | Nombre |
|:--|:--|:-:|
| `ET MALWARE MirrorBlast CnC Activity M2` | Malware Command and Control Activity Detected | 1 |
| `ET MALWARE MirrorBlast CnC Activity M3` | Malware Command and Control Activity Detected | 27 |
| `ET USER_AGENTS Suspicious User-Agent (REBOL)` | Potentially Bad Traffic | 28 |

**Réponse** : `ET MALWARE MirrorBlast CnC Activity M3`

> [!NOTE]
> Après `uniq -c`, Brim nomme le champ de comptage **`_uniq`** (et non `count`) : `sort -r count` renvoie alors *Sort field count not present in input*. Il faut écrire `sort -r _uniq`, ou utiliser `count() by …` qui crée bien un champ `count`.

### Question 2 — Quelle est l'IP source ? (format défangé)

**Méthode** : même requête en ajoutant `src_ip`.

```text
event_type=="alert" | cut alert.signature, src_ip | sort | uniq -c | sort -r _uniq
```

![IP source des alertes](00-Images/src_ip.png)

Toutes les alertes viennent de **`172.16.1.102`** : une IP **privée**, donc le **poste interne infecté**. On la défange avec CyberChef (*Defang IP Addresses*).

![Défangage de l'IP source](00-Images/defang_src.png)

**Réponse** : `172[.]16[.]1[.]102`

### Question 3 — Quelle est l'IP de destination de l'alerte ? (format défangé)

**Méthode** : lister les destinations contactées par le poste, puis vérifier vers quel réseau pointent les alertes.

```text
_path=="conn" id.orig_h==172.16.1.102 | count() by id.resp_h, id.resp_p | sort -r count
```

![Destinations du poste infecté](00-Images/destinations.png)

```text
event_type=="alert" | alerts := union(alert.category) by network_of(dest_ip)
```

![Alertes regroupées par sous-réseau de destination](00-Images/alerts_by_subnet.png)

`169.239.128.11:80` arrive en tête avec **28 connexions** (autant que d'alertes REBOL), et c'est le seul réseau de destination des alertes (`169.239.0.0/16`).

![Défangage de l'IP de destination](00-Images/defang_dst.png)

**Réponse** : `169[.]239[.]128[.]11`

### Question 4 — Dans VirusTotal, onglet *Community*, quel groupe est attribué à cette IP ?

**Méthode** : rechercher `169.239.128.11` dans VirusTotal (**12/92** détections, AS 61138 Zappie Host LLC, Afrique du Sud), puis ouvrir **Community** → *Contained in Graphs*.

![Onglet Community de 169.239.128.11](00-Images/vt_community.png)

Les graphes de la communauté s'intitulent *MirrorBlast TA505*, *TA505 Campaign*…

**Réponse** : `TA505`

### Question 5 — Quelle est la famille de malware ?

**Méthode** : le nom apparaît dans les signatures Suricata et dans les graphes VirusTotal. Malpedia confirme : **MirrorBlast** est un cheval de Troie attribué à **TA505**.

![Fiche MirrorBlast sur Malpedia](00-Images/mirrorblast.png)

**Réponse** : `MirrorBlast`

### Question 6 — Dans VirusTotal, quel est le type de fichier majoritaire dans *Communicating Files* ?

**Méthode** : onglet **Relations** → **Communicating Files**, puis lire la colonne **Type**.

![Communicating Files dans VirusTotal](00-Images/vt_communicating_files.png)

**Réponse** : `Windows Installer`

> [!WARNING]
> Les résultats de VirusTotal **évoluent** avec le temps : de nouveaux fichiers s'ajoutent, et la répartition visible aujourd'hui n'est plus forcément celle attendue par la room.

### Question 7 — Quel est le User-Agent du trafic vers l'IP signalée ?

```text
_path=="http" | cut user_agent | sort | uniq -c
```

![User-Agents du trafic HTTP](00-Images/user_agent.png)

| User-Agent | Nombre | Interprétation |
|:--|:-:|:--|
| `REBOL View 2.7.8.3.1` | 28 | Interpréteur **REBOL** utilisé par le malware pour joindre le C2 |
| `Windows Installer` | 2 | Téléchargement des **deux MSI** |
| `Mozilla/4.0 …` / `Mozilla/5.0 …` | 1 + 1 | Navigation et redirection initiales |

**Réponse** : `REBOL View 2.7.8.3.1`

### Question 8 — Deux autres IP sont liées à l'attaque : lesquelles ? (défangées, ordre numérique)

**Méthode** : retracer les requêtes HTTP du poste dans l'ordre chronologique.

```text
_path=="http" | cut ts, id.orig_h, id.resp_h, id.resp_p, method, host, uri
```

![Requêtes HTTP dans l'ordre chronologique](00-Images/http_requests.png)

| Heure | Destination | URI | Rôle |
|:--|:--|:--|:--|
| 22:37:32 | `feedproxy.google.com` | `/~r/x1i/~3/L_o0vlHoK84` | Redirection initiale |
| 22:38:10 | `185.10.68.235` | `/` | **Téléchargement du MSI n° 1** |
| 22:38:11 | `185.183.96.147` | `/?data=<domaine>:<poste>:<utilisateur>` | Envoi d'informations sur la victime |
| 22:38:12 | `192.36.27.92` | `/10opd3r_load.msi` | **Téléchargement du MSI n° 2** |
| 22:43:03 → | `fidufagios.com` (`169.239.128.11`) | `/r?x=`, `/p?x=`, `/m?x=` | **Beaconing C2** |

Les trois IP sont signalées par VirusTotal :

| IP | Détections | Pays / AS |
|:--|:-:|:--|
| `185.10.68.235` | 8/92 | Islande, AS 200651 FlokiNET |
| `185.183.96.147` | 10/92 | Pays-Bas |
| `192.36.27.92` | 4/92 | Danemark, AS 9009 M247 |

![VirusTotal 185.10.68.235](00-Images/vt_185_10_68_235.png)

![VirusTotal 192.36.27.92](00-Images/vt_192_36_27_92.png)

![VirusTotal 185.183.96.147](00-Images/vt_185_183_96_147.png)

Les deux IP attendues sont celles qui **livrent des fichiers** (User-Agent `Windows Installer`).

**Réponse** : `185[.]10[.]68[.]235,192[.]36[.]27[.]92`

### Question 9 — Quels sont les noms des fichiers téléchargés ? (dans l'ordre des IP précédentes)

**Méthode** : dans NetworkMiner, onglet **Files**, repérer les deux IP dans la colonne **Source host**.

![Fichiers téléchargés dans NetworkMiner](00-Images/networkminer_files.png)

| Source host | Fichier | Taille | Destination host |
|:--|:--|:-:|:--|
| `185.10.68.235` | `filter.msi` | 188 Ko | `172.16.1.102` |
| `192.36.27.92` | `10opd3r_load.msi` | 561 Ko | `172.16.1.102` |

> [!NOTE]
> Dans l'onglet **Files**, le sens est celui du **fichier** : la **source** est le serveur qui l'envoie, la **destination** est la victime qui le télécharge. C'est l'inverse de `id.orig_h` dans Brim, qui désigne celui qui **ouvre** la connexion.

**Réponse** : `filter.msi,10opd3r_load.msi`

### Question 10 — Fichier n° 1 : quel répertoire et quels deux fichiers y sont déposés ?

**Méthode** : dans Wireshark, isoler le flux du serveur vers la victime, puis chercher la chaîne `C:\` dans les octets du paquet (*Edit → Find Packet*, type *String*, dans *Packet bytes*).

```text
ip.src == 185.10.68.235 && ip.dst == 172.16.1.102
```

![Recherche de C:\ dans le flux de filter.msi](00-Images/wireshark_filter_msi.png)

On peut aussi faire **Follow → TCP Stream** (flux n° 14) et chercher `C:\` dans la fenêtre : la table **CustomAction** du MSI contient le chemin.

![Follow TCP Stream de filter.msi](00-Images/stream14_filter_msi.png)

![Chemins extraits](00-Images/arab_paths.png)

La custom action `Action1_arab.exe` exécute `C:\ProgramData\001\arab.bin`, et le composant installe `arab.exe` dans le même dossier.

**Réponse** : `C:\ProgramData\001\arab.bin,C:\ProgramData\001\arab.exe`

### Question 11 — Fichier n° 2 : quel répertoire et quels deux fichiers y sont déposés ?

**Méthode** : même démarche sur le flux de `192.36.27.92` (**Follow TCP Stream**, flux n° 17), recherche de `C:\`.

![Follow TCP Stream de 10opd3r_load.msi](00-Images/stream17_10opd3r_load.png)

Le MSI se fait passer pour **Google Chrome** (`ProductName Google`, `Google_Chrome.cab`) et contient :

| Élément | Valeur |
|:--|:--|
| Interpréteur | `rebol-view-278-3-1.exe` |
| Script | `exemple.rb` |
| Commande | `rebol-view-278-3-1.exe -w -i -s C:\ProgramData\Local\Google\exemple.rb` |
| Persistance | Clé `Software\Microsoft\Windows\CurrentVersion\Run`, valeur **`GoogleChromeC`** |

**Réponse** : `C:\ProgramData\Local\Google\rebol-view-278-3-1.exe,C:\ProgramData\Local\Google\exemple.rb`

---

> [!TIP]
> **À retenir**
> - Les **alertes Suricata** dans Brim donnent la source, la destination et la famille de malware en une requête.
> - Le **User-Agent** `REBOL View` trahit le C2 : MirrorBlast utilise l'interpréteur **REBOL** pour exécuter son script.
> - **NetworkMiner** liste les fichiers téléchargés ; **Wireshark** (recherche de `C:\`) révèle ce que les **MSI** installent et où.
