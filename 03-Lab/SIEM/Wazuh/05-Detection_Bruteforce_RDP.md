# Détection de brute-force RDP avec Wazuh

## Objectif

Détecter une attaque par **force brute** sur l'accès RDP du contrôleur de domaine : de multiples tentatives d'authentification échouées en peu de temps, signe d'un attaquant cherchant à deviner un mot de passe. La détection s'appuie sur la **corrélation temporelle** des échecs, pas sur l'échec isolé.

| Élément | Valeur |
|:--|:--|
| Technique MITRE | **T1110** — Brute Force (Credential Access) |
| Source de télémétrie | Journaux de sécurité Windows (Event ID 4625) |
| Outil offensif | Hydra |
| SIEM | Wazuh 4.14 |
| Cible | Contrôleur de domaine `ActiveDirectory` (Windows Server 2022) |

---

## 1. Principe

Chaque échec de connexion génère un **Event ID 4625** (Échec d'ouverture de session) dans les journaux Security du contrôleur de domaine. Un échec isolé est banal ; c'est leur **répétition rapprochée** qui caractérise une attaque. Wazuh corrèle nativement ces événements via la règle **60204** (« Multiple Windows Logon Failures »), déjà mappée T1110.

```text
Hydra (tentatives répétées)
      │
      ▼
Windows — Event ID 4625 (échec d'authentification) × N
      │
      ▼
Agent Wazuh — collecte du canal Security
      │
      ▼
Manager — règle native 60204 (corrélation des échecs)
      │
      ▼
Règle locale 100150 — surclassement pour actif critique
      │
      ▼
Dashboard — alerte niveau 14, IP source affichée, MITRE T1110
```

---

## 2. Simulation de l'attaque (Hydra)

Depuis une machine d'attaque sur le même réseau.

Vérification de la connectivité RDP :

```bash
nmap -p 3389 192.168.81.149     # Confirme que le port RDP est ouvert et joignable
```

Lancement du brute-force :

```bash
# Génère une wordlist courte pour la démo
echo -e "azerty\n123456\npassword\nAdmin123\nP@ssw0rd\nMotdepasse1" > pass.txt

# Brute-force du compte Administrateur sur le RDP de la cible
hydra -l Administrateur -P pass.txt rdp://192.168.81.149 -t 1 -V
```

> [!NOTE]
> `-t 1` limite à une tentative simultanée : le protocole RDP supporte mal le parallélisme.

---

## 3. Vérification des événements côté cible

```powershell
Get-WinEvent -FilterHashtable @{LogName="Security"; ID=4625} -MaxEvents 5 | Format-List TimeCreated, Message
```

Chaque échec contient notamment :

| Champ | Valeur observée |
|:--|:--|
| `eventID` | 4625 |
| `targetUserName` | Administrateur |
| `ipAddress` | IP source de l'attaquant |
| `status` / `subStatus` | `0xC000006D` / `0xC000006A` (utilisateur inconnu ou mot de passe incorrect) |
| `authenticationPackageName` | NTLM |

---

## 4. Règle de détection Wazuh

La règle native **60204** détecte déjà la corrélation et mappe T1110. On ajoute une règle locale qui **s'enchaîne dessus** pour surclasser la criticité (la cible est un contrôleur de domaine) et faire ressortir l'IP source.

Dans `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="windows,authentication_failures,attack,">
  <rule id="100150" level="14">
    <if_sid>60204</if_sid>
    <field name="win.eventdata.ipAddress">\.+</field>
    <description>Brute-force RDP sur le contrôleur de domaine depuis $(win.eventdata.ipAddress) (MITRE T1110)</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

Prise en compte :

```bash
/var/ossec/bin/wazuh-logtest     # Valide la syntaxe (Ctrl+C pour sortir)
systemctl restart wazuh-manager  # Recharge le manager
```

---

## 5. Résultat

Dans Threat Hunting (filtre `rule.id: 100150`), l'alerte remonte en **niveau 14**, mappée **T1110**, avec l'IP source de l'attaquant directement dans la description.

![Alerte de brute force RDP](00-Images/bruteforce.png)

---

> [!TIP]
> **À retenir**
> - Un échec isolé (**4625**) est banal ; c'est la **répétition rapprochée** qui signe un brute force.
> - S'appuyer sur la règle native **60204** et la **surclasser** avec `if_sid` pour un actif critique.
> - Afficher l'**IP source** dans la description avec `$(win.eventdata.ipAddress)`.
