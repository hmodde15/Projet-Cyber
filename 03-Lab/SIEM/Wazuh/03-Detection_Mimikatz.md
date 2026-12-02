# Détection de Mimikatz avec Wazuh et Sysmon

## Objectif

Démontrer la détection d'une attaque de **credential dumping** (vol d'identifiants en mémoire) sur un contrôleur de domaine, en reliant une action offensive réelle (Mimikatz) à une alerte Wazuh mappée sur le framework **MITRE ATT&CK**.

| Élément | Valeur |
|:--|:--|
| Technique MITRE | **T1003.001** — OS Credential Dumping: LSASS Memory |
| Outil offensif | Mimikatz 2.2.0 |
| Source de télémétrie | Sysmon |
| SIEM | Wazuh 4.14 |
| Cible | Contrôleur de domaine `ActiveDirectory` (Windows Server 2022) |

---

## 1. Chaîne de détection

```text
Mimikatz (sekurlsa::logonpasswords)
      │
      ▼
Sysmon — Event ID 1 (Process Create) : image mimikatz.exe
      │
      ▼
Agent Wazuh — collecte du canal Microsoft-Windows-Sysmon/Operational
      │
      ▼
Manager Wazuh — règle locale 100110
      │
      ▼
Dashboard — alerte niveau 14, mappée MITRE T1003.001
```

---

## 2. Prérequis : Sysmon

Sysmon génère la télémétrie que les journaux Windows natifs n'offrent pas. L'agent Wazuh est configuré pour lire son canal via ce bloc, déjà présent dans `C:\Program Files (x86)\ossec-agent\ossec.conf` :

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

---

## 3. Règle de détection Wazuh

Ajoutée sur le manager dans `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="sysmon,mimikatz,attack,">
  <rule id="100110" level="14">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName">mimikatz\.exe</field>
    <description>Mimikatz détecté : exécution de l'outil de credential dumping (MITRE T1003.001)</description>
    <mitre>
      <id>T1003.001</id>
    </mitre>
  </rule>
</group>
```

**Choix de conception :** la règle cible le champ `originalFileName` plutôt que `image`. Ce nom est embarqué dans les métadonnées du binaire : renommer `mimikatz.exe` en `calc.exe` ne le change pas. La détection résiste donc au renommage simple du fichier.

Prise en compte de la règle :

```bash
/var/ossec/bin/wazuh-logtest     # Vérifie la syntaxe des règles (Ctrl+C pour sortir)
systemctl restart wazuh-manager  # Recharge le manager avec la nouvelle règle
```

---

## 4. Déclenchement de l'attaque

Sur la cible, Mimikatz est exécuté en administrateur :

```
mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" exit
```

| Commande | Rôle |
|:--|:--|
| `privilege::debug` | Active le privilège de débogage, nécessaire pour lire la mémoire d'un autre processus |
| `sekurlsa::logonpasswords` | Lit la mémoire de `lsass.exe` et extrait les identifiants des sessions ouvertes |
| `exit` | Quitte Mimikatz |

---

## 5. Résultat

L'alerte remonte dans **Threat Hunting** (filtre `rule.id: 100110`) :
- niveau **14** (critique) ;
- description « Mimikatz détecté » ;
- mapping **MITRE ATT&CK T1003.001**.

![Alerte de la règle 100110](00-Images/mimirule.png)

---

## 6. Détection comportementale (Event ID 10)

La règle 100110 détecte **un outil** par son nom. Un attaquant qui recompile ou renomme Mimikatz passe sous le radar. La détection supérieure cible le **comportement** : l'accès à la mémoire de `lsass.exe`, quel que soit le programme qui le réalise. Aucun processus légitime n'a besoin de lire cette mémoire, qui contient les identifiants.

### 6.1 Activer l'Event ID 10 dans Sysmon

Par défaut, une configuration Sysmon minimale ne journalise pas les accès à lsass. On ajoute une règle `ProcessAccess` ciblée, dans `C:\Demo\lsass-access.xml` sur la cible :

```xml
<Sysmon schemaversion="4.90">
  <EventFiltering>
    <RuleGroup name="lsass access" groupRelation="or">
      <ProcessAccess onmatch="include">
        <TargetImage condition="image">lsass.exe</TargetImage>
      </ProcessAccess>
    </RuleGroup>
  </EventFiltering>
</Sysmon>
```

> [!NOTE]
> `condition="image"` compare le nom de fichier final, sans dépendre de la casse ni du chemin complet (plus robuste que `condition="is"`).

Application à Sysmon déjà installé :

```powershell
& "C:\Windows\Sysmon64.exe" -c C:\Demo\lsass-access.xml   # Met à jour la config Sysmon à chaud
```

### 6.2 L'event généré

Après exécution de Mimikatz, Sysmon produit un Event ID 10 :

```
SourceImage:   C:\Demo\mimikatz\x64\mimikatz.exe
TargetImage:   C:\Windows\system32\lsass.exe
GrantedAccess: 0x1010
```

Le champ **`GrantedAccess`** est la clé : c'est le masque de droits demandés sur lsass. Les valeurs `0x1010` et `0x1410` correspondent à de la **lecture mémoire** (`PROCESS_VM_READ`), signature du credential dumping. Le masque varie selon le contexte d'exécution, d'où l'intérêt d'en lister plusieurs dans la règle.

### 6.3 La règle comportementale Wazuh

Dans `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="sysmon,credential_dumping,attack,">

  <!-- Ancrage (niveau 0, silencieux) : tout accès à lsass -->
  <rule id="100120" level="0">
    <if_group>sysmon_event_10</if_group>
    <field name="win.eventdata.targetImage">lsass\.exe$</field>
    <description>Accès à la mémoire de LSASS détecté</description>
  </rule>

  <!-- Alerte (niveau 14) : accès avec un masque de lecture mémoire -->
  <rule id="100121" level="14">
    <if_sid>100120</if_sid>
    <field name="win.eventdata.grantedAccess">0x1410|0x1010|0x143a|0x1438</field>
    <description>Accès suspect à la mémoire de LSASS - credential dumping possible (MITRE T1003.001)</description>
    <mitre>
      <id>T1003.001</id>
    </mitre>
  </rule>

</group>
```

**Chaînage en deux règles :**
- **100120** (niveau 0) capte tout accès à lsass mais reste silencieuse : elle sert d'ancrage et ne pollue pas le dashboard.
- **100121** (niveau 14) ne se déclenche que si, en plus, le masque correspond à une lecture mémoire. C'est le `if_sid` qui enchaîne les deux.

Résultat : on n'alerte que sur les accès qui **lisent réellement la mémoire**, pas sur les nombreux accès légers et légitimes à lsass. C'est ce filtre sur `grantedAccess` qui fait chuter les faux positifs.

```bash
/var/ossec/bin/wazuh-logtest     # Valide la syntaxe (Ctrl+C pour sortir)
systemctl restart wazuh-manager  # Recharge le manager
```

### 6.4 Résultat

Dans Threat Hunting (filtre `rule.id: 100121`), l'alerte remonte en **niveau 14**, mappée **T1003.001**, à chaque exécution de Mimikatz — y compris si le binaire est renommé.

![Alerte de la règle 100121](00-Images/mimirule2.png)
---

## 7. Signature vs comportement

| Approche | Règle | Détecte | Robustesse |
|:--|:--|:--|:--|
| Signature | 100110 | L'outil Mimikatz par son nom (`originalFileName`) | Faible : contournée par recompilation ou renommage |
| Comportement | 100121 | Tout accès en lecture à la mémoire de lsass | Élevée : indépendante de l'outil |

Les deux règles se déclenchent sur une exécution de Mimikatz non modifié, offrant une détection corrélée qui renforce la confiance. Si l'outil est renommé, seule la règle comportementale subsiste : c'est la preuve de sa supériorité.

**Piste d'amélioration :** un attaquant peut demander un masque d'accès différent pour contourner le filtre `grantedAccess`. La parade de niveau supérieur consiste à alerter sur toute ouverture de lsass incluant `PROCESS_VM_READ`, et à exclure les sources légitimes connues (antivirus, EDR) identifiées au préalable. C'est l'équilibre permanent de l'analyste : réduire le bruit sans masquer l'attaque.

---

> [!TIP]
> **À retenir**
> - Règle par **signature** (`originalFileName`) : simple, mais contournée par recompilation.
> - Règle **comportementale** (Sysmon **10** sur `lsass.exe` + `GrantedAccess`) : détecte le vol d'identifiants quel que soit l'outil.
> - Le chaînage **niveau 0 → `if_sid` → niveau 14** réduit les faux positifs.
