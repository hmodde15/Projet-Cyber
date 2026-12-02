# Réception TCP et UDP

Au-delà de Syslog, Splunk peut recevoir **n'importe quel flux texte** envoyé sur un port TCP ou UDP : une application, un script ou un équipement qui pousse ses journaux sur le réseau.

---

## 1. Les types d'entrées

| Stanza | Usage |
|:--|:--|
| `monitor://` | Surveiller un fichier ou un dossier en continu |
| `batch://` | Importer des fichiers **une fois** (puis les supprimer) |
| `script://` | Indexer la sortie d'un script exécuté à intervalle régulier |
| `tcp://` | Recevoir un flux texte en **TCP** |
| `udp://` | Recevoir un flux texte en **UDP** |
| `splunktcp://` | Recevoir des **forwarders** Splunk |

---

## 2. TP : recevoir en UDP et en TCP

Créer l'index `reseau`, puis dans `inputs.conf` :

```ini
[udp://1514]
index      = reseau
sourcetype = udp_demo

[tcp://1515]
index      = reseau
sourcetype = tcp_demo
```

```bash
/opt/splunk/bin/splunk restart
echo "Bonjour Splunk" | nc -u -w1 localhost 1514     # UDP
echo "Connexion TCP"  | nc -w1 localhost 1515        # TCP
```

```spl
index=reseau
| stats count by sourcetype
```

---

## 3. UDP ou TCP

| Critère | UDP | TCP |
|:--|:--|:--|
| **Vitesse** | Rapide | Un peu plus lent |
| **Accusé de réception** | Non | Oui |
| **Perte possible** | Oui (réseau chargé, Splunk redémarré) | Non |
| **Usage** | Syslog historique, gros volumes tolérant la perte | Journaux de sécurité, données à ne pas perdre |

| Besoin | Méthode |
|:--|:--|
| Fichier local | `monitor://` |
| Machine sur laquelle on peut installer un agent | **Universal Forwarder** |
| Équipement qui ne fait que de l'envoi réseau | `udp://` / `tcp://`, ou mieux un **rsyslog** intermédiaire |

---

> [!TIP]
> **À retenir**
> - `[tcp://port]` et `[udp://port]` reçoivent des flux texte ; **`splunktcp://`** est réservé aux forwarders.
> - **TCP** pour ne rien perdre, **UDP** quand la vitesse prime.
> - Tester avec **`nc`** et `index=… | stats count by sourcetype`.
