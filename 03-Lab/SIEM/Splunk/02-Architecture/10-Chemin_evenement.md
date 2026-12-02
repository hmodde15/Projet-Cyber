# Le chemin d'un événement

Cette fiche suit un événement concret, une **ouverture de session Windows** (Event ID **4624**), depuis sa création sur le poste jusqu'à son affichage dans Splunk. Elle montre comment les composants vus dans ce module travaillent ensemble.

---

## 1. Les dix étapes

| # | Étape | Où | Ce qui se passe |
|:-:|:--|:--|:--|
| 1 | **Création** | Poste Windows | L'utilisateur se connecte ; Windows écrit l'**Event ID 4624** dans le journal Security |
| 2 | **Collecte** | Universal Forwarder | Le UF détecte et lit le nouvel événement, sans le modifier |
| 3 | **Transmission** | Réseau | Envoi à l'Indexer sur **TCP 9997** |
| 4 | **Réception** | Indexer | L'événement entre dans le pipeline de traitement |
| 5 | **Parsing** | Indexer | Délimitation de l'événement, extraction de la **date** |
| 6 | **Métadonnées** | Indexer | `host=PC-WIN11`, `source=WinEventLog:Security`, `sourcetype=WinEventLog:Security`, `index=windows` |
| 7 | **Indexation** | Indexer | Écriture dans l'index `windows` |
| 8 | **Stockage** | Disque | Placé dans un bucket **Hot**, puis Warm, Cold, Frozen avec le temps |
| 9 | **Recherche** | Search Head | L'analyste lance `index=windows EventCode=4624` ; le Search Head interroge l'Indexer |
| 10 | **Affichage** | Interface web | L'analyste consulte l'événement, crée une alerte ou un tableau de bord |

---

## 2. Où chercher en cas de problème

| Symptôme | Étape à vérifier |
|:--|:--|
| Rien n'arrive dans Splunk | 2-3 : le UF tourne-t-il ? Le port **9997** est-il ouvert et en écoute ? |
| Les événements arrivent dans le mauvais index | 6-7 : `index=` dans `inputs.conf`, l'index existe-t-il ? |
| Les dates sont fausses ou les événements mal découpés | 5 : parsing, `props.conf` |
| Les événements sont là mais introuvables | 9 : période de recherche, index autorisés pour le rôle |

---

> [!TIP]
> **À retenir**
> - **Création → collecte → transmission → parsing → métadonnées → indexation → stockage → recherche → affichage**.
> - Connaître ce chemin permet de savoir **où chercher** quand des données manquent.
