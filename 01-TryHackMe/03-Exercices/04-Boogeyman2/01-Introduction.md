# Boogeyman 2 — 1. Introduction

Après la première attaque, **Quick Logistics LLC** a renforcé ses défenses. Mais le groupe **Boogeyman** revient avec des **tactiques, techniques et procédures** (TTP) nouvelles et améliorées. Cette fois, l'investigation repose principalement sur l'**analyse d'un dump mémoire**.

| Évolution | Boogeyman 1 | Boogeyman 2 |
|:--|:--|:--|
| **Cible** | Finance | **Ressources humaines** |
| **Leurre** | Relance de facture | **Candidature** (faux CV) |
| **Pièce jointe** | Archive chiffrée + LNK | **Document Word avec macro** |
| **Source d'analyse principale** | Logs PowerShell + PCAP | **Dump mémoire** |

---

## 1. Les artefacts

Ils se trouvent dans `/home/ubuntu/Desktop/Artefacts`.

| Artefact | Contenu |
|:--|:--|
| `Resume - Application for Junior IT Analyst Role.eml` | L'**e-mail de phishing** |
| `WKSTN-2961.raw` | Le **dump mémoire** du poste de la victime |

---

## 2. Les outils

### Volatility 3

**Volatility** est un framework open source qui extrait des artefacts depuis un dump de **mémoire vive** (RAM).

```bash
vol -f memorydump.raw <plugin>    # lancer un plugin
vol -f memorydump.raw -h          # lister les plugins disponibles
```

| Plugin | Ce qu'il affiche |
|:--|:--|
| `windows.pstree` | L'**arbre des processus** (PID et PPID) |
| `windows.cmdline` | La **ligne de commande** de chaque processus (`--pid` pour cibler) |
| `windows.netscan` | Les **connexions réseau** |
| `windows.filescan` | Les **fichiers** présents en mémoire |

> [!NOTE]
> Volatility peut mettre quelques minutes à parser le dump. Référence des plugins : [documentation Volatility 3](https://volatility3.readthedocs.io/en/latest/volatility3.plugins.html).

### Olevba

**Olevba**, de la suite [oletools](https://github.com/decalage2/oletools), analyse et extrait les **macros VBA** des documents Office.

```bash
olevba document.doc
```

### strings

Pour chercher du texte brut dans le dump mémoire :

```bash
strings WKSTN-2961.raw | grep -i "mot-clé"
```

---

> [!TIP]
> **À retenir**
> - Boogeyman revient avec une **macro Office** et cible les **RH** avec un faux CV.
> - L'analyse repose sur la **mémoire** : **Volatility 3** (`pstree`, `cmdline`, `netscan`) et `strings`.
> - **Olevba** extrait les macros VBA d'un document.
