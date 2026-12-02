# L'audit Windows

Windows ne journalise que ce que sa **stratégie d'audit** lui demande. Si l'audit *Process Creation* est désactivé, aucun **4688** n'est créé, et le forwarder n'a rien à envoyer. Configurer l'audit est donc la **première étape** de toute supervision Windows : un SIEM ne voit que ce que la source produit.

```text
Action ─► Audit activé ? ─ oui ─► Événement créé ─► collecté par Splunk
                         └ non ─► Aucun événement : angle mort
```

---

## 1. Où configurer

| Outil | Portée |
|:--|:--|
| **`secpol.msc`** | Machine locale (lab) |
| **GPO** (`gpmc.msc`) | Ensemble du domaine (production) |
| **`auditpol`** | Ligne de commande, vérification |

**Paramètres de sécurité → Configuration avancée de la stratégie d'audit → Stratégies d'audit système**

![Stratégie d'audit avancée dans secpol.msc](00-Images/sec.png)

> [!NOTE]
> Utiliser la stratégie d'audit **avancée** (sous-catégories) plutôt que la stratégie d'audit de base : elle est plus fine et la remplace.

---

## 2. Les catégories

| Catégorie | Événements produits |
|:--|:--|
| **Connexion de compte** (Account Logon) | Validation des identifiants : 4776, 4768, 4771 |
| **Ouvrir/fermer la session** (Logon/Logoff) | 4624, 4625, 4634, 4648 |
| **Gestion du compte** (Account Management) | 4720, 4726, 4738, 4732 |
| **Suivi détaillé** (Detailed Tracking) | **4688** (création de processus) |
| **Changement de stratégie** (Policy Change) | Modification de l'audit, des droits |
| **Utilisation de privilège** (Privilege Use) | Usage de privilèges sensibles |
| **Système** (System) | Démarrage, changement d'heure, 1102 |
| **Accès à l'objet** (Object Access) | Fichiers, registre, partages : très volumineux |
| **Accès DS** (DS Access) | Objets Active Directory (sur les DC) |

**Success** journalise les actions réussies (connexion valide), **Failure** les échecs (mauvais mot de passe). Les deux sont utiles en SOC.

---

## 3. Configuration du laboratoire

| Catégorie | Success | Failure |
|:--|:-:|:-:|
| Connexion de compte | Oui | Oui |
| Gestion du compte | Oui | Oui |
| Suivi détaillé | Oui | Oui |
| Ouvrir/fermer la session | Oui | Oui |
| Changement de stratégie | Oui | Oui |
| Système | Oui | Oui |
| Utilisation de privilège | Oui | Non |

![Configuration de l'audit du laboratoire](00-Images/sec2.png)

```powershell
gpupdate /force
auditpol /get /category:*
```

![Vérification avec auditpol](00-Images/audit.png)

> [!NOTE]
> **Accès à l'objet** et **Accès DS** ne sont pas activés : ils génèrent un volume très important et demandent un ciblage précis (SACL sur des fichiers ou objets AD).

---

## 4. Enrichir le 4688 avec la ligne de commande

Par défaut, le 4688 indique le processus créé **sans ses arguments**. Pour voir `powershell.exe -enc …` :

**Modèles d'administration → Système → Audit de création de processus → Inclure la ligne de commande dans les événements de création de processus : Activé**

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

Le champ **`CommandLine`** (`Process Command Line`) apparaît alors dans le 4688.

---

> [!TIP]
> **À retenir**
> - **Pas d'audit = pas d'événement** : configurer l'audit avant de superviser.
> - Stratégie d'audit **avancée** dans `secpol.msc` ou par **GPO** ; vérifier avec **`auditpol /get /category:*`**.
> - Activer l'**inclusion de la ligne de commande** pour rendre le 4688 vraiment utile.
