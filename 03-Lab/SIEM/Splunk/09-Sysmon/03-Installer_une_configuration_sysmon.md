# Installer une configuration Sysmon

Une **configuration** dit à Sysmon **quoi enregistrer** et **quoi ignorer**. Plutôt que de l'écrire de zéro, on part d'une configuration communautaire éprouvée, qui filtre déjà le bruit des processus légitimes de Windows.

---

## 1. Choisir une configuration

| Configuration | Caractéristique |
|:--|:--|
| **SwiftOnSecurity** `sysmonconfig-export.xml` | Référence, très commentée, bon point de départ (utilisée dans le lab) |
| **Olaf Hartong** `sysmon-modular` | Modulaire, règles mappées sur **MITRE ATT&CK** |
| **Neo23x0** (fork de SwiftOnSecurity) | Version enrichie et maintenue |

---

## 2. Charger la configuration

Placer le fichier dans `C:\Tools\Sysmon\Config\`, puis dans un **PowerShell administrateur** :

```powershell
cd C:\Tools\Sysmon
.\Sysmon64.exe -c C:\Tools\Sysmon\Config\sysmonconfig-export.xml
```

```text
Loading configuration file...
Configuration updated.
```

![Chargement de la configuration](00-Images/config.png)

La configuration est appliquée **à chaud**, sans redémarrage. Pour la mettre à jour, relancer la même commande avec le nouveau fichier.

---

## 3. Vérifier

```powershell
.\Sysmon64.exe -c          # affiche la configuration chargée
notepad.exe                # génère un Event 1
```

Dans **Sysmon/Operational**, un événement **Process Create** (Event ID 1) doit apparaître pour `notepad.exe`.

---

## 4. Dépannage

| Symptôme | Cause |
|:--|:--|
| Fichier introuvable | Chemin erroné : `dir C:\Tools\Sysmon\Config` |
| Erreur de chargement | XML invalide, ou `schemaversion` plus récent que la version de Sysmon |
| Aucun nouvel événement | Service arrêté (`Get-Service Sysmon64`), ou action exclue par la configuration |

---

> [!TIP]
> **À retenir**
> - Partir d'une configuration communautaire : **SwiftOnSecurity** ou **sysmon-modular**.
> - Charger avec **`Sysmon64.exe -c fichier.xml`** : appliqué à chaud.
> - Tester immédiatement avec une action simple (`notepad.exe` → Event 1).
