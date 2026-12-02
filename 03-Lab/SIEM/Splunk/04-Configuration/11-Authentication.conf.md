# authentication.conf

**`authentication.conf`** définit **comment les utilisateurs se connectent** à Splunk : comptes locaux, annuaire **LDAP / Active Directory**, **SAML** (SSO). En entreprise, on branche Splunk sur l'annuaire pour gérer les accès depuis un point central et associer les **groupes AD** aux **rôles Splunk**.

---

## 1. Les méthodes

| Méthode | `authType` | Description |
|:--|:--|:--|
| **Locale** | `Splunk` | Comptes créés dans Splunk (par défaut, utilisé dans le lab) |
| **LDAP / AD** | `LDAP` | Authentification via l'annuaire |
| **SAML** | `SAML` | SSO via un fournisseur d'identité (Entra ID, Okta) |
| **Script** | `Scripted` | Authentification personnalisée |

---

## 2. Exemple : connexion à Active Directory

```bash
nano /opt/splunk/etc/system/local/authentication.conf
```

```ini
[authentication]
authType     = LDAP
authSettings = AD_LAB                       ← nom de la stratégie LDAP

[AD_LAB]
host            = dc01.lab.local
port            = 636
SSLEnabled      = 1
bindDN          = CN=svc-splunk,OU=Services,DC=lab,DC=local
bindDNpassword  = <mot_de_passe>
userBaseDN      = OU=Utilisateurs,DC=lab,DC=local
userNameAttribute = sAMAccountName
groupBaseDN     = OU=Groupes,DC=lab,DC=local
groupMemberAttribute = member
groupNameAttribute   = cn

[roleMap_AD_LAB]
admin = GRP-Splunk-Admins
user  = GRP-SOC-Analystes
```

| Élément | Rôle |
|:--|:--|
| `[authentication]` | Choisit la méthode et la stratégie |
| `[AD_LAB]` | Paramètres de connexion à l'annuaire (serveur, compte de service, OU) |
| `[roleMap_AD_LAB]` | Associe un **rôle Splunk** à un **groupe AD** |

> [!NOTE]
> La configuration se fait plus facilement depuis **Settings → Authentication methods**, qui écrit ce fichier. Le mot de passe `bindDNpassword` est chiffré automatiquement au redémarrage.

---

## 3. Vérifier

```bash
/opt/splunk/bin/splunk btool authentication list --debug
```

> [!WARNING]
> Garder un **compte administrateur local** fonctionnel : si l'annuaire est injoignable, c'est le seul moyen de se reconnecter à Splunk.

---

> [!TIP]
> **À retenir**
> - `authType` choisit la méthode : `Splunk` (local), `LDAP`, `SAML`.
> - Avec LDAP, **`roleMap_<stratégie>`** relie les groupes AD aux rôles Splunk.
> - Utiliser **LDAPS (636)** et un **compte de service** dédié, et conserver un admin local de secours.
