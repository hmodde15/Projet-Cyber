# Playbook 6 — Force brute Windows / RDP

L'alerte signale une rafale d'**échecs d'authentification** (Event ID **4625**) sur une machine Windows, souvent un serveur RDP exposé. La seule vraie question : **l'attaquant a-t-il fini par réussir ?** Une force brute qui échoue est du bruit Internet ; une force brute suivie d'un **4624** est une **compromission**.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Multiple failed logons », « RDP brute force », « Password spraying detected », « Account lockout » |
| **Sources** | Security **4625**, **4624**, **4740** (verrouillage), **4648** ; Sysmon pour la suite |
| **MITRE ATT&CK** | T1110.001 (force brute), T1110.003 (password spraying), T1133 (services distants exposés) |
| **Gravité par défaut** | Medium ; **Critical** si une connexion réussit |

---

## Étape 1 — Lire l'alerte

| Élément | Question |
|:--|:--|
| **IP source** | Externe (bot Internet) ou **interne** (machine déjà compromise) ? |
| **Machine cible** | Serveur exposé ? Contrôleur de domaine ? |
| **Compte(s)** | Un compte ciblé ou des dizaines ? |
| **Nom de poste source** (`Workstation Name`) | `kali`, `DESKTOP-HACKER`, nom hors convention ? |

---

## Étape 2 — Caractériser l'attaque

```spl
index=* EventCode=4625
| stats count, dc(Account_Name) as comptes, values(Account_Name) as liste by Source_Network_Address, Logon_Type
| sort - count
```

| Profil | Interprétation |
|:--|:--|
| Beaucoup d'échecs, **un seul compte** | **Force brute ciblée** |
| Peu d'échecs par compte, **beaucoup de comptes** | **Password spraying** |
| Comptes inexistants (`admin`, `test`, `guest`) | **Énumération** par un bot |
| Logon Type **3** ou **10** | Réseau ou RDP (avec NLA, les échecs RDP apparaissent souvent en **Type 3**) |

---

## Étape 3 — L'attaque a-t-elle réussi ?

```spl
index=* (EventCode=4625 OR EventCode=4624) Source_Network_Address="<IP>"
| table _time, EventCode, Account_Name, Logon_Type, Logon_ID, Workstation_Name
| sort _time
```

| Séquence | Conclusion |
|:--|:--|
| Uniquement des 4625 | **Échec** de l'attaque |
| Série de 4625 **puis un 4624** même IP, même compte | **Force brute réussie** |
| 4624 **Type 10** depuis cette IP | **Session RDP interactive** ouverte par l'attaquant |
| 4624 Type 3 puis Type 10 | Normal avec NLA : les deux appartiennent à la même connexion RDP |

> [!IMPORTANT]
> Un **4624 juste après une rafale de 4625**, depuis la **même IP**, est le signal décisif : **True Positive**.

---

## Étape 4 — Si l'attaquant est entré : suivre le Logon ID

Le **Logon ID** du 4624 (ex. `0x3A21F`) relie toute l'activité de la session.

```spl
index=* host=<cible> (Logon_ID="<logon_id>" OR SubjectLogonId="<logon_id>")
| table _time, EventCode, Account_Name, Image, CommandLine, TargetUserName
| sort _time
```

| Event ID | Ce qu'il révèle |
|:-:|:--|
| **4688** / Sysmon **1** | Processus lancés : `powershell.exe`, `mimikatz.exe`, outils |
| **4720**, **4732** | Comptes créés, ajout aux administrateurs |
| **7045**, **4698** | Services et tâches planifiées |
| **1102** | Journal effacé |

---

## Étape 5 — Enrichir l'IP et mesurer l'étendue

| Contrôle | Outil |
|:--|:--|
| Réputation | AbuseIPDB (signalements « brute force RDP »), VirusTotal |
| Propriétaire | BGP.Tools : hébergeur, résidentiel, VPN |
| Autres cibles | `index=* EventCode=4625 Source_Network_Address="<IP>" \| stats count by host` |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| **4624 après une rafale de 4625**, même IP | Utilisateur qui s'est trompé quelques fois puis a réussi, IP habituelle |
| IP externe réputée malveillante, compte `Administrator` | Application avec un mot de passe expiré qui réessaie en boucle (compte de service, IP interne connue) |
| Poste source au nom inhabituel | Scanner de vulnérabilités autorisé |

> [!NOTE]
> Une force brute **sans succès** depuis Internet reste à documenter : elle montre un **service exposé** (RDP 3389) qui ne devrait souvent pas l'être.

---

## Les IOC à relever

IP source (défangée), comptes ciblés, nombre d'échecs, heure du **premier échec** et de la **réussite**, Logon ID, nom du poste source, actions réalisées pendant la session.

---

## Escalader

| Situation | Action |
|:--|:--|
| Échecs uniquement, IP externe | Documenter, recommander le **blocage de l'IP** et la fermeture du RDP exposé (VPN, MFA) |
| **Connexion réussie** | **Escalade immédiate** : compte à désactiver, session à couper, machine à analyser |
| IP source **interne** | **Escalade** : la machine source est probablement compromise |

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [9.1 — Logs Windows](../01-Cours/09-Windows_Security_Monitoring/9.1-Windows_Logging_for_SOC.md) | Logon Types, Logon ID, force brute RDP réussie |
| [9.2 — Accès initial](../01-Cours/09-Windows_Security_Monitoring/9.2-Windows_Threat_Detection_1.md) | Serveur RDP exposé, `Administrator : Summer2025` trouvé après ~100 essais |

---

> [!TIP]
> **À retenir**
> - **Un compte, beaucoup d'échecs** = force brute ; **beaucoup de comptes** = password spraying.
> - Le signal décisif : un **4624** après les **4625**, même IP ; **Type 10** = session RDP.
> - Ensuite, tout se suit avec le **Logon ID**.
