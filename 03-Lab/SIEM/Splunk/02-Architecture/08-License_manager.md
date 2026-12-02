# License Manager

La licence Splunk n'est pas calculée au nombre d'utilisateurs mais au **volume de données indexées par jour**. Le **License Manager** centralise les licences d'une infrastructure : les Indexers lui remontent leur consommation et il vérifie que la limite n'est pas dépassée.

---

## 1. Le calcul de la licence

| Compte dans la licence | Ne compte pas |
|:--|:--|
| Chaque **nouvel événement indexé** (volume brut, avant compression) | Les **recherches** SPL |
| | Les tableaux de bord, alertes et rapports |
| | Les données filtrées **avant** indexation |

| Licence | Volume quotidien | Remarque |
|:--|:--|:--|
| **Enterprise Trial** | 500 Mo/jour | Toutes les fonctions, pendant **60 jours** |
| **Free** | 500 Mo/jour | Pas d'authentification multi-utilisateur, pas d'alertes, pas de recherche distribuée |
| **Enterprise** | Selon le contrat | Licence partagée via le License Manager |

> [!NOTE]
> À la fin des 60 jours d'essai, Splunk Enterprise bascule sur la licence **Free**, qui désactive notamment les **alertes**. Pour un lab SOC qui doit tester des alertes, il faut en tenir compte.

---

## 2. Le dépassement

Un dépassement génère un **avertissement** (*license warning*). Des dépassements répétés sur une période glissante entraînent une **violation**, qui peut bloquer la recherche selon le type de licence. On surveille donc le volume quotidien.

Suivi dans l'interface : **Settings → Licensing**, ou par recherche :

```spl
index=_internal source=*license_usage.log type=Usage
| eval GB=b/1024/1024/1024
| timechart span=1d sum(GB) by idx
```

---

## 3. Réduire la consommation

| Bonne pratique | Effet |
|:--|:--|
| N'indexer que les **données utiles** | Moins de volume |
| **Filtrer** en amont (Heavy Forwarder, `transforms.conf`, `blacklist` dans `inputs.conf`) | Les événements jetés ne comptent pas |
| Éviter les **doublons** de collecte | Pas de double comptage |

---

> [!TIP]
> **À retenir**
> - La licence porte sur le **volume indexé par jour**, pas sur les recherches.
> - Trial = **60 jours**, puis **Free** : 500 Mo/jour, **sans alertes** ni gestion des utilisateurs.
> - Filtrer **avant** l'indexation réduit la consommation.
