# Les applications Splunk

Une **application** (app) est un **dossier** qui regroupe tous les fichiers de configuration, recherches, tableaux de bord et scripts d'un même projet. C'est l'unité de base pour organiser, sauvegarder et déployer une configuration Splunk.

---

## 1. Emplacement et structure

Les applications sont dans **`/opt/splunk/etc/apps/`**.

```text
/opt/splunk/etc/apps/SOC/
├── default/              ← configuration livrée
├── local/                ← configuration personnalisée
│   ├── indexes.conf
│   ├── inputs.conf
│   ├── props.conf
│   ├── transforms.conf
│   └── savedsearches.conf
├── metadata/             ← permissions (default.meta, local.meta)
└── default/app.conf      ← nom, version, visibilité de l'app
```

---

## 2. App vs system/local

| Critère | `system/local` | Application |
|:--|:--|:--|
| **Organisation** | Tout mélangé | Un dossier par projet ou par source |
| **Sauvegarde, versionnement** | Difficile | Un dossier à copier ou à mettre dans Git |
| **Déploiement** | Manuel, machine par machine | Distribuable par le **Deployment Server** |
| **Priorité** | La plus forte | Inférieure à `system/local` |

Exemple d'organisation : `SOC` (index, alertes), `Windows` (collecte), `Firewall` (parsing et alertes du pare-feu).

---

## 3. Les types d'applications

| Type | Rôle | Exemple |
|:--|:--|:--|
| **App** | Interface : tableaux de bord, recherches | `search` (Search & Reporting) |
| **Add-on** (TA) | Collecte et **parsing** d'une source, sans interface | `Splunk_TA_windows`, `Splunk_TA_nix` |
| **App personnalisée** | Configuration maison | `SOC` |

| App fournie | Rôle |
|:--|:--|
| `search` | Interface de recherche et tableaux de bord |
| `launcher` | Page d'accueil |
| `learned` | Sourcetypes appris automatiquement |
| `SplunkForwarder` | Configuration du forwarding (désactivée par défaut sur une instance Enterprise) |

---

## 4. Explorer

```bash
ls /opt/splunk/etc/apps
find /opt/splunk/etc/apps/SOC
```

---

> [!TIP]
> **À retenir**
> - Une **application** = un dossier dans `etc/apps/` qui regroupe la configuration d'un projet.
> - Les **add-ons** (TA) apportent la collecte et le parsing d'une source.
> - Préférer une app à `system/local` : plus facile à **versionner** et à **déployer**.
