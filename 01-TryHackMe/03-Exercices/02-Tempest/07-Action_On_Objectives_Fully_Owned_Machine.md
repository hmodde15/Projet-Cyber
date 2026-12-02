# Tempest — 7. Machine entièrement compromise

L'attaquant est maintenant **administrateur** de la machine. Il reste à identifier **toutes ses techniques de persistance**. Les exécutions inhabituelles de cette phase sont liées au binaire C2 obtenu lors de l'escalade : `final.exe`.

---

## 1. Guide d'investigation

| Conseil | Détail |
|:--|:--|
| Lister les requêtes HTTP du nouveau C2 | `_path=="http" "<domaine>" id.resp_p==<port> \| cut ts, host, id.resp_p, uri \| sort ts` |
| Tenir compte du contexte **SYSTEM** | Les exécutions malveillantes se fondent désormais dans **`NT AUTHORITY\SYSTEM`** |
| Examiner **tous les enfants** de `final.exe` | Ils correspondent aux actions de l'attaquant |

---

## 2. Questions

### Question 1 — Quels comptes l'attaquant a-t-il créés ? (ordre alphabétique, séparés par une virgule)

**Méthode** : filtrer les journaux Windows sur l'**Event ID 4720** (création de compte).

![Événements 4720 de création de comptes](00-Images/createuser.png)

**Réponse** : `shion,shuna`

### Question 2 — Quelle option manquait aux premières commandes, qui ont échoué ?

**Méthode** : on voit deux tentatives de création du même compte ; seule la seconde contient l'option **`/add`**.

![Commandes net user avec et sans /add](00-Images/add.png)

**Réponse** : `/add`

### Question 3 — Quel Event ID indique la création réussie d'un compte ?

**Réponse** : `4720`

### Question 4 — Quelle commande a ajouté un compte aux administrateurs locaux ?

![Ajout de shion aux administrateurs](00-Images/localgroup.png)

**Réponse** : `net localgroup administrators /add shion`

### Question 5 — Quel Event ID indique l'ajout réussi à un groupe local sensible ?

**Méthode** : la commande a été exécutée le **2022-06-20 à 17:27:41** d'après Sysmon ; dans les journaux Windows au même instant, on trouve l'événement correspondant.

**Réponse** : `4732`

### Question 6 — Quelle commande a établi un accès administratif persistant ?

![Création du service TempestUpdate2](00-Images/tempest.png)

**Réponse** :

```bat
C:\Windows\system32\sc.exe \\TEMPEST create TempestUpdate2 binpath= C:\ProgramData\final.exe start= auto
```

| Élément | Rôle |
|:--|:--|
| `sc.exe \\TEMPEST create TempestUpdate2` | Crée un **service** au nom trompeur |
| `binpath= C:\ProgramData\final.exe` | Le service lance le **binaire C2** |
| `start= auto` | Démarrage **automatique** avec Windows, en **SYSTEM** |

---

## 3. Les persistances installées

| Technique | Trace |
|:--|:--|
| Comptes **`shion`** et **`shuna`** | Event ID **4720** |
| **`shion`** ajouté aux administrateurs | Event ID **4732** |
| Service **`TempestUpdate2`** → `C:\ProgramData\final.exe` | `sc.exe create` (Event ID **7045** dans le journal System) |

---

> [!TIP]
> **À retenir**
> - Une fois SYSTEM, l'attaquant **multiplie les persistances** : comptes, groupe administrateurs, service.
> - Event IDs clés : **4720** (création de compte), **4732** (ajout à un groupe local).
> - Corréler **Sysmon** (la commande) et les **journaux Windows** (le résultat) grâce à l'**horodatage**.
