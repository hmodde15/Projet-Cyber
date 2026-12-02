# Détection d'élévation de privilèges sur Active Directory avec Wazuh

## Objectif

Détecter l'ajout d'un compte à un groupe d'administration, technique classique de **persistence** et d'**élévation de privilèges** utilisée après la compromission initiale d'une machine. La détection s'appuie sur les **journaux de sécurité Windows natifs**, sans dépendre de Sysmon.

| Élément | Valeur |
|:--|:--|
| Technique MITRE | **T1098** — Account Manipulation |
| Source de télémétrie | Journaux de sécurité Windows (Event Log) |
| SIEM | Wazuh 4.14 |
| Cible | Contrôleur de domaine `ActiveDirectory` (Windows Server 2022) |

---

## 1. Principe

Après avoir compromis une machine, un attaquant cherche à **conserver son accès** et à **monter en privilèges**. L'une des actions les plus courantes est d'ajouter un compte qu'il contrôle à un groupe d'administration. Windows journalise nativement ces actions ; il suffit de les qualifier et de les prioriser.

| Event ID | Portée | Groupe concerné | Criticité |
|:--|:--|:--|:--|
| **4720** | — | Création d'un compte utilisateur | Moyenne |
| **4732** | Groupe **local** | Administrateurs (de la machine) | Élevée |
| **4728** | Groupe **global** de domaine | Admins du domaine, Admins de l'entreprise | **Critique** |

Un groupe de domaine comme « Admins du domaine » est un groupe **global** : son ajout génère l'Event **4728**, pas 4732. C'est la distinction clé entre un admin local et un admin de domaine.

---

## 2. Prérequis : collecte des journaux Security

L'agent Wazuh collecte déjà le canal Security via `ossec.conf`. Il faut vérifier que les Event IDs 4720, 4728 et 4732 ne sont **pas** exclus par la requête de filtrage :

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
  <query>Event/System[EventID != 5145 and EventID != 5156 ...]</query>
</localfile>
```

La liste d'exclusion par défaut ne contient pas 4720/4728/4732 : ces events remontent donc sans modification.

---

## 3. Simulation de l'attaque

### 3.1 Ajout à un groupe d'administration local

```cmd
net user hacker P@ssw0rd123 /add
net localgroup Administrateurs hacker /add
```

### 3.2 Ajout à un groupe d'administration du domaine (le plus critique)

```cmd
net user hacker P@ssw0rd123 /add /domain
net group "Admins du domaine" hacker /add /domain
```

> [!NOTE]
> Le nom du groupe dépend de la langue de l'AD : « Admins du domaine » (FR) ou « Domain Admins » (EN).

---

## 4. Règles de détection Wazuh

Ajoutées dans `/var/ossec/etc/rules/local_rules.xml`.

### 4.1 Ajout à un groupe Administrateurs local

```xml
<group name="windows,account_manipulation,attack,">
  <rule id="100140" level="13">
    <if_group>windows_security</if_group>
    <field name="win.system.eventID">^4732$</field>
    <field name="win.eventdata.targetUserName">Administrateurs|Administrators</field>
    <description>Ajout d'un compte au groupe Administrateurs local : élévation de privilèges possible (MITRE T1098)</description>
    <mitre>
      <id>T1098</id>
    </mitre>
  </rule>
</group>
```

### 4.2 Ajout à un groupe d'administration du domaine

```xml
<group name="windows,account_manipulation,attack,">
  <rule id="100141" level="15">
    <if_group>windows_security</if_group>
    <field name="win.system.eventID">^4728$</field>
    <field name="win.eventdata.targetUserName">Admins du domaine|Domain Admins|Enterprise Admins|Administrateurs de l..entreprise</field>
    <description>Ajout d'un compte à un groupe d'administration du domaine : compromission AD critique (MITRE T1098)</description>
    <mitre>
      <id>T1098</id>
    </mitre>
  </rule>
</group>
```

Prise en compte des règles :

```bash
/var/ossec/bin/wazuh-logtest     # Valide la syntaxe (Ctrl+C pour sortir)
systemctl restart wazuh-manager  # Recharge le manager
```

---

## 5. Choix de conception

**Gradation par criticité de l'actif.** Les deux règles ne portent pas le même niveau :

| Règle | Action détectée | Niveau |
|:--|:--|:--|
| 100140 | Ajout à Administrateurs **local** | 13 |
| 100141 | Ajout à Admins **du domaine** | **15** |

L'ajout à « Admins du domaine » donne le contrôle de l'ensemble de l'annuaire : c'est l'un des événements les plus graves d'un AD. Il mérite le niveau maximal (15) et doit sortir du lot pour déclencher une réponse immédiate. Toutes les alertes ne se valent pas, et cette hiérarchie est le cœur du travail d'analyste.

**Portabilité linguistique.** Les règles couvrent les noms de groupes en français **et** en anglais (`Administrateurs|Administrators`, `Admins du domaine|Domain Admins`). La règle reste valable si l'environnement change de langue.

**Détection native, sans Sysmon.** Cette approche s'appuie sur les journaux de sécurité Windows, présents sur toute machine. C'est un réflexe important : tous les parcs n'ont pas Sysmon déployé, et savoir exploiter les logs natifs élargit le champ de détection.

> [!NOTE]
> Sur un event 4728/4732, le champ `targetUserName` contient le **nom du groupe** (et non du compte ajouté) : c'est la convention Windows pour ces événements.

---

## 6. Résultat

Dans Threat Hunting (filtre `rule.id: 100141`), l'alerte remonte en **niveau 15**, mappée **T1098**, à chaque ajout à un groupe d'administration du domaine.

![Alerte d'ajout aux Admins du domaine](00-Images/domain.png)

---

> [!TIP]
> **À retenir**
> - **4732** = ajout à un groupe **local**, **4728** = ajout à un groupe **global** (Admins du domaine).
> - Graduer la criticité selon l'actif : **13** pour un admin local, **15** pour un admin du domaine.
> - Couvrir les noms de groupes en **français et en anglais**.
