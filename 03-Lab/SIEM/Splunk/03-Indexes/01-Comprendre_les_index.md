# Comprendre les index

Un **index** est l'espace de stockage dans lequel Splunk range les événements. Tout événement appartient **obligatoirement** à un index. Bien découper ses index influence directement l'**organisation** des données, la **vitesse** des recherches, la **rétention** et les **droits d'accès**.

---

## 1. Pourquoi plusieurs index

Tout mettre dans un seul index rendrait les recherches plus lentes et empêcherait d'adapter la gestion à chaque type de données.

| Avantage | Explication |
|:--|:--|
| **Recherches plus rapides** | `index=windows` ne parcourt que les données Windows |
| **Rétention adaptée** | 1 an pour l'authentification, 30 jours pour un proxy bavard |
| **Droits d'accès** | Un rôle peut voir `windows` sans voir `rh` |
| **Administration claire** | Volume et santé suivis index par index |

| Index | Contenu |
|:--|:--|
| `windows` | Journaux d'événements Windows |
| `linux` | Journaux Linux |
| `sysmon` | Événements Sysmon |
| `firewall` | Logs des pare-feu |
| `proxy` | Journaux proxy |
| `web` | Apache, Nginx, IIS |

---

## 2. Les index fournis par Splunk

| Index | Rôle |
|:--|:--|
| `main` | **Index par défaut** : reçoit les données quand aucun index n'est précisé |
| `_internal` | Journaux internes de Splunk (`splunkd.log`, métriques, licence) |
| `_audit` | Actions des utilisateurs (connexions, recherches) |
| `_introspection` | Performances de la plateforme (CPU, mémoire, disque) |
| `_configtracker` | Historique des modifications de configuration |

> [!NOTE]
> Les index qui commencent par `_` sont **internes** : ils servent à surveiller et diagnostiquer Splunk, pas à stocker les journaux du SI. Ils ne sont pas inclus dans `index=*` par défaut.

---

## 3. Le stockage sur disque

Les index sont stockés dans **`$SPLUNK_DB`**, soit `/opt/splunk/var/lib/splunk` :

```bash
ls /opt/splunk/var/lib/splunk
```

Le nom du dossier vient du paramètre `homePath` de `indexes.conf` et ne correspond pas toujours au nom de l'index :

| Index | Dossier |
|:--|:--|
| `main` | `defaultdb` |
| `_internal` | `_internaldb` |
| `_audit` | `audit` |
| `windows` (créé dans le lab) | `windows` |

---

## 4. Bonnes pratiques

| Pratique | Pourquoi |
|:--|:--|
| Un index par **famille de données** | Organisation et rétention cohérentes |
| Des noms **simples et explicites** | `windows`, `linux`, `firewall` |
| Ne pas tout envoyer dans **`main`** | Impossible ensuite de différencier rétention et droits |
| Toujours préciser `index=` dans les recherches | Splunk ne lit que les données utiles |
| Documenter le rôle de chaque index | Lisibilité pour toute l'équipe |

---

> [!TIP]
> **À retenir**
> - Un **index** est l'espace de stockage des événements ; l'index par défaut est **`main`**.
> - Plusieurs index = recherches plus rapides, **rétention** et **droits** adaptés.
> - Stockage dans **`/opt/splunk/var/lib/splunk`** (`$SPLUNK_DB`).
