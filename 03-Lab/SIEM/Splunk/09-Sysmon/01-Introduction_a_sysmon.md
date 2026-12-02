# Introduction à Sysmon

**Sysmon** (*System Monitor*) est un outil gratuit de la suite **Sysinternals** de Microsoft. Installé comme service et driver, il enregistre une **télémétrie détaillée** que les journaux Windows natifs ne fournissent pas : ligne de commande complète et **hash** des processus, **connexions réseau** par processus, **requêtes DNS**, modifications du **registre**, injection de code. C'est l'une des sources les plus utilisées en SOC et en threat hunting.

---

## 1. Ce que Sysmon apporte

| Besoin SOC | Journaux natifs | Avec Sysmon |
|:--|:--|:--|
| Ligne de commande d'un processus | 4688, si l'option est activée | **Event 1**, toujours, avec le **hash** et le **parent** |
| Quel processus contacte quelle IP | Non | **Event 3** |
| Quel processus résout quel domaine | Non | **Event 22** |
| Fichiers créés | Seulement avec un audit ciblé, très bavard | **Event 11** |
| Persistance dans le registre | Seulement avec un audit ciblé | **Events 12, 13, 14** |
| Injection, accès à `lsass.exe` | Non | **Events 8, 10** |

Exemple : `powershell.exe -enc <base64>` est visible en clair dans l'**Event 1**, avec le processus parent (par exemple `WINWORD.EXE`) qui trahit une macro malveillante.

---

## 2. Fonctionnement

```text
Activité Windows ─► Sysmon (driver + service) ─► Microsoft-Windows-Sysmon/Operational ─► Universal Forwarder ─► Splunk
```

Journal : **Observateur d'événements → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

> [!IMPORTANT]
> Sysmon **sans configuration** enregistre peu de choses, et avec une configuration trop large il **noie** les analystes. Une **configuration XML** adaptée est indispensable (fiches 03 et 04).

---

## 3. Les événements principaux

| Event ID | Événement |
|:-:|:--|
| **1** | Création de processus |
| **3** | Connexion réseau |
| 5 | Fin de processus |
| 7 | Chargement d'une DLL |
| 8 | CreateRemoteThread (injection) |
| 10 | Accès à un processus (`lsass.exe`) |
| **11** | Création de fichier |
| **12 / 13 / 14** | Registre : création ou suppression / valeur modifiée / renommage |
| **22** | Requête DNS |

Chaque événement correspond à des techniques **MITRE ATT&CK** : Event 1 pour l'exécution (T1059), Event 13 pour la persistance par clé Run (T1547.001), Event 10 pour le vol d'identifiants (T1003.001).

---

> [!TIP]
> **À retenir**
> - Sysmon ajoute la télémétrie qui manque à Windows : **processus + hash + parent**, **réseau**, **DNS**, **registre**.
> - Journal : **`Microsoft-Windows-Sysmon/Operational`**.
> - Sa valeur dépend entièrement de sa **configuration XML**.
