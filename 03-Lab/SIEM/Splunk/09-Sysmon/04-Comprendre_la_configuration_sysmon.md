# Comprendre la configuration Sysmon

Une configuration Sysmon est un fichier **XML** qui contient, pour chaque type d'événement, des **règles d'inclusion ou d'exclusion**. Savoir la lire permet de comprendre pourquoi un événement est absent, et de l'adapter (par exemple pour surveiller les accès à `lsass.exe`).

---

## 1. Structure

```xml
<Sysmon schemaversion="4.90">
  <HashAlgorithms>sha256</HashAlgorithms>
  <EventFiltering>
    <ProcessCreate onmatch="exclude"> … </ProcessCreate>
    <NetworkConnect onmatch="include"> … </NetworkConnect>
    <FileCreate onmatch="include"> … </FileCreate>
    <RegistryEvent onmatch="include"> … </RegistryEvent>
  </EventFiltering>
</Sysmon>
```

| Élément | Rôle |
|:--|:--|
| `schemaversion` | Version du format, liée à la version de Sysmon |
| `HashAlgorithms` | Hash calculés (`sha256`, `md5`, `imphash`) |
| `EventFiltering` | Conteneur de toutes les règles |
| `ProcessCreate`, `NetworkConnect`… | Une section par **type d'événement** |

| Section | Event ID |
|:--|:-:|
| `ProcessCreate` | 1 |
| `NetworkConnect` | 3 |
| `ImageLoad` | 7 |
| `ProcessAccess` | 10 |
| `FileCreate` | 11 |
| `RegistryEvent` | 12, 13, 14 |
| `DnsQuery` | 22 |

---

## 2. include et exclude

| `onmatch` | Effet |
|:--|:--|
| `include` | N'enregistrer **que** ce qui correspond aux règles |
| `exclude` | Tout enregistrer **sauf** ce qui correspond |

> [!IMPORTANT]
> Une section `include` **vide** n'enregistre **rien** ; une section `exclude` vide enregistre **tout**. C'est la cause la plus fréquente d'un type d'événement absent.

---

## 3. Les conditions

| Condition | Correspondance |
|:--|:--|
| `is` | Valeur **exacte** (chemin complet pour `Image`) |
| `contains` | Contient |
| `begin with` | Commence par |
| `end with` | Se termine par |
| `image` | Nom de l'exécutable, **avec ou sans chemin** |
| `contains any` / `contains all` | Plusieurs valeurs séparées par `;` |

```xml
<!-- Toutes les exécutions de PowerShell avec un argument encodé -->
<ProcessCreate onmatch="include">
  <Rule groupRelation="and">
    <Image condition="image">powershell.exe</Image>
    <CommandLine condition="contains any">-enc;-EncodedCommand</CommandLine>
  </Rule>
</ProcessCreate>

<!-- Fichiers créés dans les profils utilisateurs -->
<FileCreate onmatch="include">
  <TargetFilename condition="begin with">C:\Users\</TargetFilename>
</FileCreate>
```

| Règle | Logique |
|:--|:--|
| Plusieurs filtres directement dans la section | **OU** |
| Filtres regroupés dans `<Rule groupRelation="and">` | **ET** |

> [!WARNING]
> `<Image condition="is">powershell.exe</Image>` ne correspond **jamais** : le champ `Image` contient le **chemin complet** (`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`). Utiliser `image` ou `end with`.

---

## 4. Lire une configuration

| Question | Où regarder |
|:--|:--|
| Cet Event ID est-il collecté ? | La section existe-t-elle, avec quel `onmatch` ? |
| Pourquoi cet événement manque-t-il ? | Une règle `exclude` le couvre-t-elle ? |
| Que capture la config ? | Les règles `include` et leurs conditions |

---

> [!TIP]
> **À retenir**
> - Une section par type d'événement, avec **`onmatch="include"`** ou **`"exclude"`**.
> - `include` vide = **rien**, `exclude` vide = **tout**.
> - Pour `Image`, utiliser **`image`** ou **`end with`**, pas `is`.
