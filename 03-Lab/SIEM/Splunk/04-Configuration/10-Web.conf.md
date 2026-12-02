# web.conf

**`web.conf`** configure **Splunk Web**, l'interface accessible depuis le navigateur : port d'écoute, HTTPS, certificats, délai d'expiration des sessions.

---

## 1. Les paramètres courants

Tous se placent dans la stanza **`[settings]`** :

| Paramètre | Rôle | Défaut |
|:--|:--|:--|
| `httpport` | Port de l'interface | `8000` |
| `enableSplunkWebSSL` | Active **HTTPS** | `false` |
| `serverCert` | Chemin du certificat | Certificat autosigné de Splunk |
| `privKeyPath` | Chemin de la clé privée | |
| `startwebserver` | Démarre l'interface web | `true` |
| `tools.sessions.timeout` | Expiration de session (minutes) | `60` |

---

## 2. Activer HTTPS

```bash
nano /opt/splunk/etc/system/local/web.conf
```

```ini
[settings]
httpport = 8000
enableSplunkWebSSL = true
```

```bash
/opt/splunk/bin/splunk restart
/opt/splunk/bin/splunk btool web list settings --debug
```

L'interface est alors accessible en **`https://<IP>:8000`**. Sans certificat fourni, Splunk utilise un certificat **autosigné** : le navigateur affiche un avertissement.

> [!IMPORTANT]
> Sans HTTPS, les **identifiants** de connexion circulent **en clair**. En production, HTTPS avec un certificat de l'entreprise est obligatoire.

Pour changer le port (par exemple `httpport = 8080`), penser à **ouvrir le nouveau port** dans le pare-feu.

---

> [!TIP]
> **À retenir**
> - `web.conf` → stanza **`[settings]`** : `httpport` (8000), `enableSplunkWebSSL`.
> - Activer **HTTPS** pour ne pas transmettre les identifiants en clair.
