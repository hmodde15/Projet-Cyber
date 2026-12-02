# Créer son premier index

Mise en pratique du module : création des index **`windows`** et **`linux`** dans l'application **SOC**. Ils recevront les journaux des machines du laboratoire pendant tout le reste du cours.

---

## 1. Déclarer les index

```bash
nano /opt/splunk/etc/apps/SOC/local/indexes.conf
```

```ini
[windows]
homePath   = $SPLUNK_DB/windows/db
coldPath   = $SPLUNK_DB/windows/colddb
thawedPath = $SPLUNK_DB/windows/thaweddb
frozenTimePeriodInSecs = 7776000
maxTotalDataSizeMB     = 500000
maxDataSize            = auto_high_volume
maxHotBuckets          = 10

[linux]
homePath   = $SPLUNK_DB/linux/db
coldPath   = $SPLUNK_DB/linux/colddb
thawedPath = $SPLUNK_DB/linux/thaweddb
frozenTimePeriodInSecs = 7776000
maxTotalDataSizeMB     = 500000
maxDataSize            = auto_high_volume
maxHotBuckets          = 10
```

---

## 2. Appliquer la configuration

Les index sont créés au **redémarrage**, qui relit `indexes.conf`. On redémarre avec le compte qui exécute Splunk (`hugo`), pas en root :

```bash
/opt/splunk/bin/splunk restart
```

> [!NOTE]
> Un index peut aussi être créé sans redémarrage, depuis **Settings → Indexes → New Index** ou avec `splunk add index windows`. Le fichier reste la méthode à privilégier : il est versionnable et reproductible.

---

## 3. Vérifier

```spl
| rest /services/data/indexes
| table title totalEventCount currentDBSizeMB
```

![Les index windows et linux dans la recherche REST](00-Images/create-index.png)

Dans l'interface : **Settings → Indexes**, qui affiche aussi le chemin, la rétention et la taille de chaque index.

![Les index dans Settings → Indexes](00-Images/index-web.png)

Les deux index existent et sont vides : aucune donnée ne leur a encore été envoyée.

---

## 4. En cas de problème

| Symptôme | Cause probable | Vérification |
|:--|:--|:--|
| L'index n'apparaît pas | Fichier mal placé ou Splunk non redémarré | Le fichier est-il dans `apps/SOC/local/` ? |
| Configuration ignorée | Erreur de syntaxe (`[windows` sans crochet fermant, paramètre mal orthographié) | `splunk btool indexes list windows --debug` |
| Erreur au démarrage | Chemin invalide, droits insuffisants | `/opt/splunk/var/log/splunk/splunkd.log` |

```bash
/opt/splunk/bin/splunk btool check                                   # Vérifie la syntaxe de tous les .conf
grep -i "indexes.conf" /opt/splunk/var/log/splunk/splunkd.log        # Erreurs liées aux index
```

---

> [!TIP]
> **À retenir**
> - Les index se déclarent dans **`indexes.conf`** (ici `apps/SOC/local/`) et sont créés au **redémarrage**.
> - Vérification : `| rest /services/data/indexes` ou **Settings → Indexes**.
> - En cas d'échec : **`btool`** pour la syntaxe, **`splunkd.log`** pour les erreurs.
