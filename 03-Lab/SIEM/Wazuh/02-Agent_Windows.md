# Déploiement d'un agent Wazuh sur le contrôleur de domaine

L'agent Wazuh installé sur le contrôleur de domaine `ActiveDirectory` (Windows Server 2022) remonte ses journaux au manager et inventorie ses logiciels. Le module *Vulnerability Detection* s'en sert pour lister les **CVE** du serveur, ce qui permet de mesurer l'effet des corrections.

## 1. Générer la commande d'installation

Depuis le dashboard Wazuh, ouvrir **Agents management → Summary → Deploy new agent**.

![Menu Deploy new agent](00-Images/wazuh.png)

Renseigner les paramètres de déploiement :

| Paramètre | Valeur |
|:--|:--|
| Système d'exploitation | Windows (MSI 32/64 bits) |
| Adresse du serveur | `192.168.81.157` |
| Nom de l'agent | `ActiveDirectory` |
| Groupe | `default` |

![Paramètres de déploiement](00-Images/settings.png)

## 2. Installer l'agent sur Windows Server

Dans une console **PowerShell lancée en administrateur** :

```powershell
# Télécharge l'installeur de l'agent Wazuh
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.9-1.msi -OutFile $env:tmp\wazuh-agent

# Installe l'agent en mode silencieux et le rattache au manager
msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.81.157' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='ActiveDirectory'

# Démarre le service de l'agent
NET START WazuhSvc
```

> [!WARNING]
> La version de l'agent doit être inférieure ou égale à celle du manager, sinon l'enrôlement est refusé.

## 3. Vérification

L'agent `ActiveDirectory` apparaît comme **Active** dans le dashboard, et le module *Vulnerability Detection* lance automatiquement un premier scan du serveur.

![Agent ActiveDirectory actif](00-Images/agentad.png)

## 4. Résultat du premier scan de vulnérabilités

| Sévérité | Nombre |
|:--|:--|
| Critical | 135 |
| High | 2 917 |
| Medium | 1 155 |
| Low | 19 |

**Analyse :** ce volume est typique d'un Windows Server fraîchement installé et non patché. La majorité des CVE sont corrigées par les mises à jour cumulatives Windows. Les 135 vulnérabilités critiques sont à traiter en priorité, en commençant par celles qui sont exploitables à distance et sans authentification.

## 5. Focus sur les vulnérabilités critiques

En filtrant le module *Vulnerability Detection* sur `vulnerability.severity: Critical` pour l'agent `ActiveDirectory` (ID 002), on obtient une vue ciblée des 135 vulnérabilités les plus graves.

![Vulnérabilités critiques du contrôleur de domaine](00-Images/cve.png)

**Constats :**

| Élément | Observation |
|:--|:--|
| Système | Windows Server 2022 Standard, build `10.0.20348.169` |
| Composant le plus exposé | Le système d'exploitation lui-même (123 CVE) |
| Autre composant | Microsoft Edge (12 CVE) |
| Score CVSS dominant | **9.8**, la quasi-totalité des vulnérabilités |
| Années de publication | Réparties de 2021 à 2026, avec un pic sur les CVE les plus récentes |

**Exemples de CVE remontées :**
- `CVE-2022-26937` : exécution de code à distance dans le service NFS de Windows (CVSS 9.8)
- `CVE-2021-21121`, `CVE-2021-21124`, `CVE-2021-21132` : vulnérabilités du moteur Chromium embarqué dans Edge
- `CVE-2022-33649` : contournement de fonctionnalité de sécurité dans Edge

**Analyse :**
Le build `20348.169` correspond à la version de sortie initiale de Windows Server 2022, qui n'a jamais reçu de mise à jour cumulative. Cela explique à la fois le volume et la gravité des vulnérabilités. Un score de 9.8 signifie en général qu'une faille est **exploitable à distance, sans authentification ni interaction utilisateur** : c'est le pire scénario possible.

Sur un **contrôleur de domaine**, le risque est maximal : sa compromission donne à l'attaquant le contrôle de l'ensemble du domaine Active Directory (comptes, postes, serveurs).

**Remédiation :**
1. Appliquer la dernière mise à jour cumulative Windows Server 2022 via Windows Update ou WSUS.
2. Mettre à jour Microsoft Edge, ou le désinstaller s'il n'est pas utilisé : un navigateur n'a rien à faire sur un DC.
3. Désactiver les rôles et services inutiles (NFS par exemple) pour réduire la surface d'attaque.
4. Relancer un scan Wazuh pour mesurer l'écart avant / après.

## 6. Remédiation n°1 : application des mises à jour Windows

Après application des mises à jour cumulatives via Windows Update, le serveur est passé du build `10.0.20348.169` (version de sortie initiale) au build `10.0.20348.5622`. Un nouveau scan Wazuh a été lancé pour mesurer l'impact.

![Vulnérabilités après mise à jour Windows](00-Images/apresmaj.png)

**Comparaison avant / après :**

| Sévérité | Avant | Après | Réduction |
|:--|:--|:--|:--|
| Critical | 135 | 60 | **-56 %** |
| High | 2 917 | 803 | **-72 %** |
| Medium | 1 155 | 388 | **-66 %** |
| Low | 19 | 9 | **-53 %** |
| **Total** | **4 226** | **1 260** | **-70 %** |

**Répartition des vulnérabilités restantes :**

| Composant | Nombre |
|:--|:--|
| Windows Server 2022 | 963 |
| Microsoft Edge | 289 |
| VMware Tools | 8 |

**Analyse :**
La mise à jour de l'OS élimine 70 % des vulnérabilités. Celles qui restent s'expliquent par :
- **Microsoft Edge**, qui se met à jour indépendamment de Windows Update et n'a pas été patché ;
- **VMware Tools**, dont la version est obsolète ;
- les CVE de l'OS publiées après le dernier correctif appliqué, ou dont la correction nécessite une action manuelle (activation de clés de registre, par exemple).

**Prochaines actions :**
1. Mettre à jour ou désinstaller Edge, qui n'a pas sa place sur un contrôleur de domaine.
2. Mettre à jour VMware Tools depuis l'hyperviseur.
3. Relancer un scan et documenter le résultat final.

## 7. Remédiation n°2 : suppression de Microsoft Edge

Un contrôleur de domaine ne doit pas servir à naviguer. Plutôt que de maintenir Edge à jour, on le supprime pour réduire la surface d'attaque.

```powershell
# Récupère le chemin de l'installeur Edge
$edge = (Get-ChildItem "C:\Program Files (x86)\Microsoft\Edge\Application\*\Installer\setup.exe").FullName

# Désinstalle Edge pour tous les utilisateurs
& $edge --uninstall --system-level --verbose-logging --force-uninstall
                                    
# Blocage de la réinstallation par les mises à jour Windows :
New-Item -Path "HKLM:\SOFTWARE\Microsoft\EdgeUpdate" -Force | Out-Null

# Bloque la réinstallation automatique                                       
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\EdgeUpdate" -Name "DoNotUpdateToEdgeWithChromium" -Value 1 -Type DWord

```

Rafraîchissement de l'inventaire Wazuh :

```powershell
# Relance l'inventaire : Edge disparaît des paquets, ses CVE aussi
Restart-Service WazuhSvc
```

![Vulnérabilités après suppression de Edge](00-Images/edge.png)

| Sévérité | Initial | Après MAJ Windows | Après suppression Edge | Réduction totale |
|:--|:--|:--|:--|:--|
| Critical | 135 | 60 | 48 | **-64 %** |
| High | 2 917 | 803 | 663 | **-77 %** |
| Medium | 1 155 | 388 | 259 | **-78 %** |
| Low | 19 | 9 | 1 | **-95 %** |
| **Total** | **4 226** | **1 260** | **971** | **-77 %** |

Edge a disparu de l'inventaire avec ses 289 vulnérabilités, dont les 5 CVE critiques priorisées (y compris CVE-2022-4135, exploitée activement). Il ne reste que l'OS (963) et VMware Tools (8).

---

> [!TIP]
> **À retenir**
> - L'agent se déploie en une commande générée par le dashboard ; sa version doit être **≤ à celle du manager**.
> - Le module *Vulnerability Detection* donne une mesure objective : **4 226 → 971 vulnérabilités** (-77 %) après mises à jour et suppression d'Edge.
> - Sur un contrôleur de domaine : **patcher**, et **supprimer** tout logiciel inutile (navigateur).
