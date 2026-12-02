# Comprendre la configuration de Splunk

Tout le comportement de Splunk (index, collecte, parsing, envoi, interface) est défini dans des **fichiers texte `.conf`**. L'interface web ne fait qu'écrire dans ces fichiers. Savoir où ils se trouvent et comment ils sont lus est indispensable pour administrer la plateforme et résoudre les problèmes.

---

## 1. Les principaux fichiers

| Fichier | Rôle | Fiche |
|:--|:--|:--|
| `indexes.conf` | Index, stockage, rétention | 03-Indexes |
| `inputs.conf` | **Quoi** collecter | 04 |
| `props.conf` | **Comment** interpréter les données (sourcetype) | 05 |
| `transforms.conf` | **Transformations** (masquage, routage, filtrage) | 06 |
| `outputs.conf` | **Où** envoyer les données | 07 |
| `server.conf` | Paramètres généraux de l'instance | 09 |
| `web.conf` | Interface web (port, HTTPS) | 10 |
| `authentication.conf` | Méthode d'authentification (locale, LDAP, SAML) | 11 |

---

## 2. L'arborescence

Tout est sous **`$SPLUNK_HOME/etc`**, soit `/opt/splunk/etc` :

```text
/opt/splunk/etc/
├── system/
│   ├── default/     ← fourni par Splunk : ne jamais modifier
│   └── local/       ← personnalisations globales
├── apps/
│   ├── search/
│   ├── launcher/
│   └── SOC/
│       ├── default/
│       └── local/   ← personnalisations de l'application
└── users/           ← objets propres à chaque utilisateur
```

| Dossier | Contenu | Modifiable |
|:--|:--|:-:|
| `default/` | Valeurs **livrées** (par Splunk ou par le développeur de l'app) | Non |
| `local/` | Valeurs **personnalisées**, prioritaires sur `default/` | Oui |

> [!IMPORTANT]
> Les fichiers de `default/` sont **écrasés** lors des mises à jour. Toute modification se fait dans un dossier **`local/`**.

---

## 3. La syntaxe

```ini
# Commentaire
[windows]                                  ← stanza : ce à quoi s'appliquent les paramètres
homePath = $SPLUNK_DB/windows/db           ← paramètre = valeur
coldPath = $SPLUNK_DB/windows/colddb
maxHotBuckets = 10
```

| Élément | Rôle |
|:--|:--|
| **Stanza** `[...]` | Le bloc : un index, une source, un sourcetype |
| **Paramètre** `clé = valeur` | Un réglage du bloc |
| `[default]` | Valeurs appliquées à toutes les stanzas du fichier |

---

## 4. Appliquer une modification

La plupart des modifications de `.conf` demandent un **redémarrage** :

```bash
/opt/splunk/bin/splunk restart
/opt/splunk/bin/splunk btool check          # vérifie la syntaxe de tous les fichiers
```

---

> [!TIP]
> **À retenir**
> - La configuration vit dans **`/opt/splunk/etc`**, en fichiers **`.conf`** : stanza `[...]` + `clé = valeur`.
> - **`default/`** = livré, jamais modifié ; **`local/`** = personnalisations.
> - Après une modification : **redémarrer** et vérifier avec **`btool`**.
