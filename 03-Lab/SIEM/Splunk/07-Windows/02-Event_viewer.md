# L'Observateur d'événements (Event Viewer)

L'**Observateur d'événements** est l'outil graphique de Windows pour consulter les journaux. Même avec un SIEM, il reste indispensable : vérifier qu'un événement est bien **généré** sur la machine avant de chercher pourquoi il n'arrive pas dans Splunk, ou investiguer sur une machine non supervisée.

---

## 1. L'ouvrir

| Méthode | Action |
|:--|:--|
| Menu Démarrer | Rechercher « Observateur d'événements » / « Event Viewer » |
| Exécuter | `Win + R` → **`eventvwr.msc`** |
| PowerShell | `eventvwr.msc` |

---

## 2. L'interface

| Zone | Contenu |
|:--|:--|
| **Gauche** : arborescence | Custom Views, **Windows Logs**, Applications and Services Logs, Subscriptions |
| **Centre** : événements | Liste du journal sélectionné, puis détail de l'événement |
| **Droite** : actions | Filtrer, rechercher, exporter, effacer |

### Les champs d'un événement

| Champ | Contenu |
|:--|:--|
| Log Name | Journal (`Security`) |
| Source | Provider |
| Event ID | Identifiant |
| Level / Keywords | Gravité / Audit Success, Audit Failure |
| User, Computer | Compte et machine |
| Logged | Date et heure |
| Task Category | Catégorie (Logon, Process Creation…) |

| Onglet | Affichage |
|:--|:--|
| **General** | Message lisible |
| **Details** | Vue **Friendly** ou **XML** : tous les champs, tels que Splunk les reçoit |

---

## 3. Les actions utiles

| Action | Usage |
|:--|:--|
| **Filter Current Log…** | Filtrer par Event ID, niveau, période, utilisateur |
| **Find…** | Recherche de texte |
| **Refresh** (`F5`) | Afficher les nouveaux événements |
| **Save All Events As…** | Exporter en `.evtx` (preuve, analyse hors ligne) |
| **Clear Log…** | Effacer le journal |

> [!WARNING]
> Effacer le journal Security génère l'**Event ID 1102**. C'est une technique classique d'attaquant pour couvrir ses traces : en SOC, cet événement doit déclencher une alerte.

---

> [!TIP]
> **À retenir**
> - **`eventvwr.msc`** ; les journaux principaux sont dans **Windows Logs**.
> - L'onglet **Details → XML** montre tous les champs de l'événement.
> - Premier réflexe en cas de donnée manquante : **l'événement existe-t-il sur la machine ?**
