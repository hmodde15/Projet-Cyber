# Playbook 25 — Web shell

L'alerte signale un probable **web shell** : un fichier exécutable (`.php`, `.aspx`, `.jsp`) dans un dossier d'upload, des requêtes avec un paramètre `cmd=` ou `exec=`, ou le serveur web qui **exécute des commandes système**. Un web shell actif transforme le site en **console d'administration pour l'attaquant** : c'est une compromission serveur.

| Élément | Valeur |
|:--|:--|
| **Exemples d'alertes** | « Possible web shell access », « PHP file uploaded to /uploads », « Web server spawned shell », « cmd parameter in URL » |
| **Sources** | Access logs, logs WAF, auditd (`creat`, `execve` par `www-data`), PCAP, fichiers du serveur |
| **MITRE ATT&CK** | T1505.003 (web shell), T1190 (exploitation d'application exposée) |
| **Gravité par défaut** | **Critical** |

---

## Étape 1 — Repérer le fichier et ses appels

```spl
index=* status=200 uri_path IN ("*.php", "*.phtml", "*.asp", "*.aspx", "*.jsp")
  (uri_path="*/uploads/*" OR uri_path="*/files/*" OR uri_path="*/images/*" OR uri_query="*cmd=*" OR uri_query="*exec=*")
| stats count, values(clientip) as ip, values(useragent) as ua, values(uri_query) as params by uri_path
| sort - count
```

| Indicateur | Pourquoi c'est suspect |
|:--|:--|
| `.php` dans `/uploads`, `/files`, `/images` | Ces dossiers devraient contenir des **images** |
| Paramètres `cmd=`, `exec=`, `c=` | Commandes envoyées au shell |
| Valeurs **encodées** | `c=d2hvYW1p` = `whoami` en Base64 |
| Nom étrange | `shell.php`, `cmd.php`, `awebshell.php`, `505.php`, `x9k2.php`, double extension `image.jpg.php` |
| User-Agent non navigateur, referrer vide | `curl`, `python-requests`, accès direct |
| Méthode `PUT` en 201 | Fichier créé directement sur le serveur |

---

## Étape 2 — Reconstituer la séquence d'attaque

```spl
index=* clientip=<IP>
| table _time, method, uri, status, bytes, useragent
| sort _time
```

| Phase | Ce qu'on voit |
|:--|:--|
| **Reconnaissance** | GET en **404** à la recherche d'un formulaire d'upload ; première réponse **200** |
| **Upload** | `POST /upload` en 200 avec `filename=shell.php` |
| **Utilisation** | `GET /uploads/shell.php?cmd=whoami`, puis `cmd=ls`, `cmd=cat /etc/passwd` |
| **Post-exploitation** | `cmd=wget …linpeas.sh`, `cmd=tar czf …`, `cmd=curl -X POST … -F file=@…` |

Décoder chaque commande avec CyberChef (**URL Decode**, **From Base64**) : la liste des commandes raconte ce que l'attaquant a fait.

---

## Étape 3 — Confirmer sur le serveur

| Logs web | auditd | Conclusion |
|:--|:--|:--|
| `POST /upload` | `syscall=creat`, `name=/…/uploads/shell.php`, `uid=33 (www-data)` | **Upload confirmé** |
| `GET shell.php?cmd=ls` | `syscall=execve`, `exe=/bin/ls`, `uid=33` | **Web shell utilisé** |

```bash
find /var/www -type f -name "*.php" -newerct "<date_début>"
grep -RE "eval\(|shell_exec|system\(|passthru|base64_decode" /var/www
```

> [!IMPORTANT]
> Aucun site normal n'exécute du code reçu dans un paramètre d'URL : `eval(base64_decode($_GET['cmd']))` dans un fichier = **web shell confirmé**.

---

## Étape 4 — Mesurer l'impact

| Question | Méthode |
|:--|:--|
| Quels fichiers ont été lus ou volés ? | Commandes `cat`, `tar`, `curl -F` dans les logs |
| Des outils ont-ils été téléchargés ? | `wget`, `curl` (ex. `linpeas.sh`) → playbook [22](22-Playbook_Elevation_privileges_Linux.md) |
| Un reverse shell a-t-il été ouvert ? | Playbook [21](21-Playbook_Reverse_shell_Linux.md) |
| D'autres web shells existent-ils ? | Les attaquants déposent souvent **plusieurs copies** : chercher tous les fichiers récents |

---

## Vrai ou faux positif ?

| True Positive si… | False Positive si… |
|:--|:--|
| Fichier exécutable dans un dossier d'upload, appelé plusieurs fois avec `cmd=` | Script d'administration légitime protégé, connu de l'équipe web |
| `www-data` exécute des commandes système (auditd) | Fichier PHP normal de l'application, sans paramètre de commande |
| Fonctions `eval`, `shell_exec` sur une entrée utilisateur | |

---

## Les IOC à relever

Chemin et **hash** du web shell, IP et User-Agent de l'attaquant, requête d'upload, liste des commandes exécutées (décodées), fichiers téléchargés ou exfiltrés.

---

## Escalader

**Escalade immédiate, priorité critique** : le serveur est compromis. Ne **pas** supprimer le fichier avant l'avis du L2 / de l'IR (preuve). Recommander : interdire l'exécution de code dans `/uploads`, restreindre les extensions, WAF.

---

## Vu dans le cours

| Cours | Ce qu'on y a vu |
|:--|:--|
| [8.3 — Web shells](../01-Cours/08-Web_Security_Monitoring/8.3-Detecting_Web_Shells.md) | Recon → upload → `awebshell.php?cmd=…` → `wget linpeas.sh` ; corrélation logs web + auditd |
| [13.4 — Alerte web](../01-Cours/13-SIEM_Triage_for_SOC/13.4-Web_Application_Logs.md) | `505.php` appelé plusieurs fois en 200 |

---

> [!TIP]
> **À retenir**
> - Signes : **`.php` dans `/uploads`**, paramètre **`cmd=`**, User-Agent **curl / python**, appels répétés en **200**.
> - La preuve se fait par **corrélation** : logs web + auditd (`creat`, `execve` par `www-data`).
> - Décoder toutes les commandes : elles racontent **ce que l'attaquant a fait**.
