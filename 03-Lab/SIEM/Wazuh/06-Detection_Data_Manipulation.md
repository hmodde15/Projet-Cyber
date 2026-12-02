# File Integrity Monitoring (FIM) avec Wazuh

## Objectif

Surveiller en temps réel l'intégrité de fichiers sensibles et détecter toute altération (création, modification, suppression), avec le **détail du changement avant/après**. Ce mécanisme couvre deux scénarios majeurs : la détection de **ransomware** (modifications massives de fichiers) et l'**altération de configuration** (backdoor, détournement de trafic).

| Élément | Valeur |
|:--|:--|
| Technique MITRE | **T1565.001** — Stored Data Manipulation |
| Module | File Integrity Monitoring (syscheck) |
| SIEM | Wazuh 4.14 |
| Cible | Contrôleur de domaine `ActiveDirectory` (Windows Server 2022) |

---

## 1. Principe

Le module FIM calcule une empreinte (hash, taille, permissions, dates) de chaque fichier surveillé et la compare à chaque scan. Toute différence génère une alerte. Activé en **temps réel**, il réagit immédiatement et peut rapporter le **contenu modifié**, ligne par ligne.

| Action sur le fichier | Règle Wazuh native |
|:--|:--|
| Ajout | 554 |
| Modification | 550 |
| Suppression | 553 |

---

## 2. Configuration de la surveillance

Dans le fichier de configuration de l'agent, `C:\Program Files (x86)\ossec-agent\ossec.conf`, à l'intérieur du bloc `<syscheck>` :

```xml
<directories realtime="yes" report_changes="yes" check_all="yes">C:\Demo\FIM-Watch</directories>
```

| Attribut | Rôle |
|:--|:--|
| `realtime="yes"` | Alerte immédiate à chaque changement (au lieu du scan périodique de 12 h) |
| `report_changes="yes"` | Rapporte le contenu **avant/après** (le diff) |
| `check_all="yes"` | Surveille hash, taille, permissions et dates |

Création du dossier surveillé et prise en compte :

```powershell
New-Item -ItemType Directory -Path "C:\Demo\FIM-Watch" -Force
Restart-Service WazuhSvc     # Recharge l'agent avec la nouvelle surveillance
```

---

## 3. Simulation des trois événements

```powershell
# 1. Création du fichier (event "added")
"Configuration initiale" | Out-File C:\Demo\FIM-Watch\config.txt

# 2. Modification (event "modified" avec diff avant/après)
Start-Sleep -Seconds 10
"Configuration modifiee par un attaquant" | Out-File C:\Demo\FIM-Watch\config.txt

# 3. Suppression (event "deleted")
Start-Sleep -Seconds 10
Remove-Item C:\Demo\FIM-Watch\config.txt
```

---

## 4. Observation dans Wazuh

Deux vues :
- Onglet **File Integrity Monitoring** de l'agent → synthèse des changements
- **Threat Hunting**, filtre `rule.groups: syscheck` → événements détaillés

Sur l'événement de modification, le champ `report_changes` affiche le diff :

```
Configuration initiale
Configuration modifiee par un attaquant
```

C'est le livrable clé : l'analyste voit exactement **ce qui a changé**, pas seulement qu'un changement a eu lieu.

---

## 5. Règle de détection mappée ATT&CK

Les règles FIM natives (550, 553, 554) ne portent pas de tag MITRE. On ajoute une règle locale qui s'enchaîne sur la modification et relie le FIM à la technique **T1565.001**, en montant la criticité sur ce dossier sensible.

Dans `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="syscheck,data_manipulation,attack,">
  <rule id="100160" level="12">
    <if_sid>550</if_sid>
    <field name="file">C:\\Demo\\FIM-Watch</field>
    <description>Modification d'un fichier surveillé : altération possible de données/configuration (MITRE T1565.001)</description>
    <mitre>
      <id>T1565.001</id>
    </mitre>
  </rule>
</group>
```

`if_sid 550` = s'enchaîne sur la règle native « fichier modifié », filtrée sur le dossier surveillé.

```bash
/var/ossec/bin/wazuh-logtest     # Valide la syntaxe (Ctrl+C pour sortir)
systemctl restart wazuh-manager  # Recharge le manager
```
![Alerte FIM de modification](00-Images/fim.png)

---

## 6. Cas d'usage réels

| Scénario | Signature FIM |
|:--|:--|
| **Ransomware** | Modification simultanée de centaines de fichiers → pic massif d'alertes syscheck |
| **Altération de configuration** | Modification d'un fichier sensible (`hosts`, conf serveur) pour créer une backdoor ou détourner du trafic |
| **Intégrité système** | Surveillance de binaires ou de clés de registre critiques contre une substitution malveillante |


---

## 7. Fichiers et répertoires Windows à surveiller en priorité

Le FIM n'a d'intérêt que ciblé sur ce qui compte : surveiller tout le disque noie l'analyste sous le bruit. Voici les emplacements prioritaires sur un serveur Windows / contrôleur de domaine, par ordre d'importance.

### Fichiers système critiques

| Emplacement | Pourquoi le surveiller | Technique associée |
|:--|:--|:--|
| `C:\Windows\System32\drivers\etc\hosts` | Un attaquant y redirige un domaine vers une IP malveillante (détournement DNS local) | T1565.001 / T1071 |
| `C:\Windows\System32\drivers\etc\` | Fichiers `lmhosts`, `networks`, `protocol` : même logique de détournement réseau | T1565.001 |
| `C:\Windows\System32\` (binaires) | Substitution d'un exécutable système légitime par une version piégée | T1036 / T1554 |
| `C:\Windows\System32\config\` | Ruches de registre (SAM, SYSTEM, SECURITY) : accès ou copie = vol d'identifiants | T1003.002 |
| `C:\Windows\Tasks\` et `C:\Windows\System32\Tasks\` | Tâches planifiées : vecteur de persistance très courant | T1053.005 |

### Zones de persistance (démarrage automatique)

| Emplacement | Pourquoi le surveiller | Technique associée |
|:--|:--|:--|
| `%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup` | Dossier de démarrage : tout fichier ajouté s'exécute à l'ouverture de session | T1547.001 |
| `%AppData%\Microsoft\Windows\Start Menu\Programs\Startup` | Idem, par utilisateur | T1547.001 |
| Clés de registre `Run` / `RunOnce` | Persistance par registre (voir ci-dessous) | T1547.001 |

### Répertoires applicatifs et web

| Emplacement | Pourquoi le surveiller | Technique associée |
|:--|:--|:--|
| `C:\inetpub\wwwroot\` (si IIS) | Dépôt d'un webshell : fichier `.aspx`/`.php` malveillant ajouté | T1505.003 |
| Répertoires de scripts d'ouverture de session (GPO, SYSVOL) | `\\domaine\SYSVOL\...\scripts` : modification d'un script exécuté par tous les postes | T1484 |
| Dossiers de configuration applicative | Altération de la conf d'un service pour le détourner | T1565.001 |

### Registre Windows (via `<windows_registry>`)

Le FIM Wazuh surveille aussi le registre, principal vecteur de persistance Windows. Clés prioritaires :

| Clé | Pourquoi |
|:--|:--|
| `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` et `RunOnce` | Programmes lancés au démarrage |
| `HKLM\System\CurrentControlSet\Services` | Création d'un service malveillant |
| `HKLM\...\Winlogon` | Détournement du processus d'ouverture de session (Userinit, Shell) |

> [!NOTE]
> La configuration Wazuh par défaut surveille déjà une bonne partie de ces clés de registre (visible dans le bloc `<syscheck>` de `ossec.conf`). Vérifier leur présence avant d'en ajouter.

### Principe de priorisation

Ne pas surveiller en `realtime` des dossiers à forte activité légitime (profils utilisateurs complets, `Temp`, logs applicatifs) : le volume d'alertes rend la détection inexploitable. Cibler les emplacements **rarement modifiés en fonctionnement normal** — c'est justement leur stabilité qui rend toute modification suspecte.

---

> [!TIP]
> **À retenir**
> - `realtime="yes"` + `report_changes="yes"` : alerte immédiate **avec le diff** avant/après.
> - Règles natives : **554** (ajout), **550** (modification), **553** (suppression), à mapper sur MITRE avec une règle locale.
> - Surveiller ce qui est **rarement modifié** (hosts, Startup, Tasks, clés Run) pour éviter le bruit.
