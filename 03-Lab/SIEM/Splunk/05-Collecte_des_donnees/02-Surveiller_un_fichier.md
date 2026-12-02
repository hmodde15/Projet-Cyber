# Surveiller un fichier

Premier TP de collecte : Splunk surveille un fichier de test et indexe chaque nouvelle ligne. C'est le mécanisme utilisé pour tous les journaux écrits sur disque.

```text
mon_fichier.log ─► [monitor://] dans inputs.conf ─► nouvelle ligne ─► événement indexé ─► recherche SPL
```

---

## 1. Créer le fichier et la surveillance

```bash
mkdir -p ~/splunk-labs && touch ~/splunk-labs/mon_fichier.log
nano /opt/splunk/etc/apps/SOC/local/inputs.conf
```

```ini
[monitor:///home/hugo/splunk-labs/mon_fichier.log]
disabled   = false
index      = main
sourcetype = tutorial_log
```

| Ligne | Rôle |
|:--|:--|
| `monitor:///home/hugo/...` | Surveille ce fichier en continu (adapter le chemin à l'utilisateur) |
| `index = main` | Index de destination |
| `sourcetype = tutorial_log` | Sourcetype personnalisé pour retrouver ces événements |

```bash
/opt/splunk/bin/splunk restart
```

---

## 2. Générer des événements

```bash
echo "Premier événement"      >> ~/splunk-labs/mon_fichier.log
echo "Connexion utilisateur"  >> ~/splunk-labs/mon_fichier.log
echo "Erreur de connexion"    >> ~/splunk-labs/mon_fichier.log
echo "Fin du test"            >> ~/splunk-labs/mon_fichier.log
```

> [!NOTE]
> Il faut **ajouter** (`>>`) et non écraser (`>`) : Splunk lit les nouvelles lignes à la suite de la dernière position lue.

---

## 3. Vérifier

```spl
index=main sourcetype=tutorial_log
index=main sourcetype=tutorial_log | stats count
index=main sourcetype=tutorial_log Erreur
```

![Événements du fichier de test dans Splunk](00-Images/exo.png)

Toute nouvelle ligne ajoutée apparaît quelques secondes plus tard, **sans redémarrage**.

---

## 4. Dépannage

| Symptôme | Vérification |
|:--|:--|
| Aucun événement | Chemin exact dans la stanza ? Splunk redémarré ? `splunk list monitor` |
| Mauvais index ou sourcetype | Valeurs `index =` et `sourcetype =` de `inputs.conf` |
| `Permission denied` | Le compte qui exécute Splunk doit pouvoir lire le fichier |
| Fichier surveillé, mais rien n'est indexé | Un **`outputs.conf`** redirige les données ailleurs (voir ci-dessous) |

> [!WARNING]
> **Cas rencontré dans le lab** : un `outputs.conf` pointait vers un Indexer injoignable. Le fichier était bien surveillé, mais rien n'était indexé : les données partaient vers la destination de `outputs.conf` et les **files d'attente** se sont saturées. Sur une instance **autonome**, il faut désactiver ce fichier.

```bash
mv /opt/splunk/etc/apps/SOC/local/outputs.conf /opt/splunk/etc/apps/SOC/local/outputs.conf.bak
/opt/splunk/bin/splunk restart
```

---

> [!TIP]
> **À retenir**
> - `[monitor:///chemin]` lit un fichier **en continu** : chaque nouvelle ligne devient un événement.
> - Vérifier avec **`splunk list monitor`** et `index=… sourcetype=…`.
> - Sur une instance autonome, un **`outputs.conf`** oublié empêche l'indexation locale.
