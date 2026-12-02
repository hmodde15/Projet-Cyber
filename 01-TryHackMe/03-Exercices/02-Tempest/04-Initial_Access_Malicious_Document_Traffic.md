# Tempest — 4. Le trafic réseau du document malveillant

Les logs Sysmon ont révélé que l'attaquant a **récupéré son payload à distance** : on connaît le **domaine et l'IP** contactés par le document, ainsi qu'un **second domaine et une seconde IP** utilisés par le stage 2. On passe maintenant à l'**analyse de la capture réseau** pour voir exactement ce qui a été échangé.

| Infrastructure | Domaine | Rôle |
|:--|:--|:--|
| Livraison du payload | `phishteam.xyz` | Héberge le document et les payloads |
| Serveur de C2 | `resolvecyber.xyz` (`167.71.122.162`) | Reçoit les résultats et envoie les commandes |

---

## 1. Guide d'investigation

| Conseil | Détail |
|:--|:--|
| Utiliser **Brim** et **Wireshark** | Pour analyser `capture.pcapng` |
| Chercher les événements liés aux **domaines et IP collectés** | `phishteam.xyz`, `resolvecyber.xyz` |
| Filtre Brim de départ | `_path=="http" "<domaine malveillant>"` |

---

## 2. Questions

### Question 1 — Quelle est l'URL du payload intégré au document ? (URL complète)

**Méthode** : dans Brim, `_path=="http" "phishteam.xyz"`, puis lire la colonne **`uri`**.

![Requêtes HTTP vers phishteam.xyz dans Brim](00-Images/url.png)

**Réponse** : `http://phishteam.xyz/02dcf07/index.html`

### Question 2 — Quel encodage l'attaquant utilise-t-il sur le canal C2 ?

**Méthode** : examiner le trafic vers l'IP du C2, `167.71.122.162`.

![Trafic vers le serveur C2](00-Images/ip.png)

**Réponse** : `base64`

### Question 3 — Par quel paramètre le binaire C2 renvoie-t-il les résultats des commandes ?

**Méthode** : dans Wireshark, chaque résultat encodé en Base64 est envoyé dans le paramètre **`q=`** de la requête.

**Réponse** : `q`

### Question 4 — Quelle URL le binaire C2 interroge-t-il pour récupérer ses commandes ?

![Requêtes du binaire C2](00-Images/base64c2.png)

**Réponse** : `/9ab62b5`

### Question 5 — Quelle méthode HTTP le binaire utilise-t-il ?

**Réponse** : `GET`

### Question 6 — D'après le User-Agent, dans quel langage le binaire a-t-il été compilé ?

![User-Agent du binaire C2](00-Images/nim.png)

**Réponse** : `Nim`

---

## 3. Le fonctionnement du C2

```text
first.exe ─► GET /9ab62b5 (récupère la commande) ─► exécute ─► GET /…?q=<résultat en Base64> ─► resolvecyber.xyz
```

> [!NOTE]
> Encoder les résultats en **Base64** dans un paramètre d'URL est une technique simple pour faire passer des données dans des requêtes **HTTP GET** d'apparence banale.

---

> [!TIP]
> **À retenir**
> - Brim : `_path=="http" "<domaine>"` puis la colonne **`uri`** pour retrouver les URL contactées.
> - Le C2 fonctionne en **HTTP GET** : `/9ab62b5` pour les commandes, paramètre **`q`** pour les résultats en **Base64**.
> - Le **User-Agent** trahit le langage du malware : **Nim**.
