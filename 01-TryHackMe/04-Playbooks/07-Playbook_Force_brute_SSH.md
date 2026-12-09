# Playbook 7 — Force brute SSH (Linux)

L'alerte signale de nombreux échecs de connexion **SSH** sur un serveur Linux. Comme sous Windows, la question centrale est : **une connexion a-t-elle réussi ?** Et si oui, **qu'a fait l'attaquant ensuite** (élévation, persistance, outils) ?

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Brute Force Activity Detection », « Multiple SSH failed logins », « Unusual SSH login » |
| **Sources** | `/var/log/auth.log` (Debian/Ubuntu), `/var/log/secure` (Red Hat), auditd, historique Bash |
| **MITRE ATT&CK** | T1110.001 (force brute), T1021.004 (SSH), T1078 (comptes valides) |
| **Gravité par défaut** | Medium ; **Critical** si `Accepted password` |

---

## Étape 1 — Lire l'alerte avant de requêter

| Élément | Question |
|:--|:--|
| **IP source** | Publique (bot Internet) ou **privée** (`10.x`, `172.16-31.x`, `192.168.x`) ? Une IP interne signifie qu'**une autre machine est peut-être déjà compromise** |
| **Serveur** | Quel rôle ? Consulter l'inventaire des actifs |
| **Heure** | Heures de bureau ou nuit ? |

---

## Étape 2 — Récupérer les authentifications de l'IP

| Message | Signification |
|:--|:--|
| `Invalid user <nom>` | Le compte **n'existe pas** : **énumération** |
| `Failed password for <compte>` | Compte existant, **mauvais mot de passe** |
| `Accepted password for <compte>` | **Connexion réussie** |
| `Accepted publickey for <compte>` | Connexion par **clé** (clé volée ou ajoutée ?) |

```spl
index=* source="*auth.log" "<IP>" ("Invalid user" OR "Failed password" OR "Accepted")
| sort + _time
```

En ligne de commande :

```bash
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr   # échecs par IP
grep "Accepted" /var/log/auth.log                                                           # réussites
```

---

## Étape 3 — Compter par compte, puis chercher la réussite

```spl
index=* source="*auth.log" "<IP>" ("Failed password" OR "Accepted password")
| rex "(?:for (?:invalid user )?)(?<user>\S+) from"
| rex "(?<result>Failed|Accepted) password"
| stats count by user, result
```

| Résultat | Conclusion |
|:--|:--|
| Quelques essais sur `admin`, `test`, `guest` | Bot d'énumération |
| **Des centaines** d'échecs sur **un compte** | **Force brute ciblée** |
| Ces échecs **puis** `Accepted password` | **Force brute réussie** : True Positive |

---

## Étape 4 — Si l'attaquant est entré : qu'a-t-il fait ?

C'est **la question la plus importante** pour le L2. Le L1 peut déjà dégrossir.

| Question | Commande / requête |
|:--|:--|
| Est-il passé **root** ? | `index=* source="*auth.log" ("sudo:" OR "su:") \| table _time, _raw` |
| Quelles **commandes** ? | auditd : `ausearch -i -ua <uid>` ; `~/.bash_history` du compte |
| A-t-il **téléchargé** quelque chose ? | `ausearch -i -x wget`, `ausearch -i -x curl`, recherche de `curl … \| sh` |
| A-t-il **persisté** ? | Cron, systemd, `useradd`, `authorized_keys` : playbook [23](23-Playbook_Persistance_Linux.md) |
| A-t-il **rebondi** ailleurs ? | Connexions SSH sortantes, `nc -zv`, `nmap` |

| Commande observée | Interprétation |
|:--|:--|
| `cat /etc/shadow`, `find / -name id_rsa`, `grep pass` | Recherche d'identifiants |
| `wget … -O /tmp/x; chmod +x /tmp/x` | **Téléchargement d'outil** |
| `nohup ./x &` | Lancement en **arrière-plan** (cryptominer, botnet) |
| `crontab -e`, `@reboot` | **Persistance** |

---

## Étape 5 — Enrichir et mesurer l'étendue

| Contrôle | Outil |
|:--|:--|
| Réputation de l'IP | AbuseIPDB (« SSH brute force »), VirusTotal |
| Autres serveurs ciblés | `index=* source="*auth.log" "<IP>" \| stats count by host` |
| Même compte ailleurs | `index=* "Accepted" "<compte>" \| stats count by host, src_ip` |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Rafale de `Failed` **puis** `Accepted` depuis la même IP | Admin qui se trompe de mot de passe puis réussit, depuis son IP habituelle |
| Comptes inexistants testés en masse | Outil d'automatisation (Ansible) mal configuré, identifié par l'IT |
| Activité post-connexion suspecte (`wget`, `/tmp`, cron) | Connexion par clé d'un compte de déploiement connu |

---

## Les IOC à relever

IP source, comptes visés, nombre de tentatives, heure de la **réussite**, commandes exécutées, fichiers téléchargés, éléments de persistance.

---

## Escalader

| Situation | Action |
|:--|:--|
| Échecs uniquement | Documenter, recommander le blocage de l'IP, **fail2ban**, authentification **par clé** uniquement |
| `Accepted password` | **Escalade immédiate** : changer le mot de passe, couper la session, analyser le serveur |
| IP source interne | **Escalade** : investiguer la machine source |

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [13.5 — Alerte d'accès initial](../01-Cours/13-SIEM_Triage_for_SOC/13.5-Initial_Access_Alert.md) | **503** tentatives sur `john.smith` puis `Accepted` depuis une IP **interne** |
| [10.5 — Malware Dota3](../01-Cours/10-Linux_Security_Monitoring/10.5-Case_Study_Dota3_Malware.md) | Force brute SSH suivie du dépôt d'un malware en arrière-plan |

---

> [!TIP]
> **À retenir**
> - `Invalid user` = énumération ; `Failed password` = mauvais mot de passe ; `Accepted` = accès obtenu.
> - Beaucoup d'échecs sur **un compte** puis **Accepted** = **True Positive**.
> - Une IP source **interne** change tout : une autre machine est compromise.
> - Après la connexion : **sudo / su**, téléchargements, **persistance**.
