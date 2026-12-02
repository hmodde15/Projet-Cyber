# Heavy Forwarder

Le **Heavy Forwarder** (HF) est une instance Splunk complète utilisée comme relais : il **collecte**, **parse**, **filtre** et **transforme** les données avant de les envoyer aux Indexers. Il sert quand il faut contrôler précisément ce qui est indexé. Le laboratoire n'en utilise pas.

---

## 1. Universal vs Heavy Forwarder

| Critère | Universal Forwarder | Heavy Forwarder |
|:--|:--|:--|
| **Poids** | Très léger | Instance Splunk complète |
| **Traitement** | Collecte uniquement | **Parsing**, filtrage, transformation |
| **Installation** | Sur chaque poste ou serveur | Sur un **serveur dédié** |
| **Configuration** | `inputs.conf`, `outputs.conf` | + `props.conf`, `transforms.conf` |

---

## 2. Cas d'usage

| Besoin | Exemple |
|:--|:--|
| **Filtrer** avant indexation | Ne garder que les erreurs, jeter les événements `Information` |
| **Anonymiser** | Masquer des numéros de carte ou des mots de passe |
| **Router** | Envoyer les mêmes données vers plusieurs plateformes ou index |
| **Convertir** | Normaliser des formats de journaux hétérogènes |
| **Collecter via API** | Add-ons cloud qui nécessitent une instance complète |

Filtrer en amont réduit la **bande passante**, le **stockage** et la **consommation de licence**.

```text
Sources ─► Universal Forwarders ─► Heavy Forwarder (filtre, transforme) ─► Indexers ─► Search Head
```

---

> [!TIP]
> **À retenir**
> - Le HF **traite** les données avant l'Indexer : filtrage, anonymisation, routage.
> - Il est plus **gourmand** que le UF et ne se justifie que si ces traitements sont nécessaires.
