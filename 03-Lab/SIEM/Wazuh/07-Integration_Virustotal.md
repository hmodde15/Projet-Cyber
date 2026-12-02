# Threat Intelligence : Wazuh + VirusTotal

## Objectif

Enrichir automatiquement la détection d'intégrité (FIM) avec du renseignement sur les menaces : à chaque nouveau fichier détecté, son hash est vérifié contre **VirusTotal**. Si le fichier est un malware connu, une alerte immédiate remonte avec le verdict des moteurs antivirus. L'analyste n'a plus à vérifier chaque hash à la main.

| Élément | Valeur |
|:--|:--|
| Source de détection | File Integrity Monitoring (syscheck) |
| Source d'enrichissement | API VirusTotal |
| SIEM | Wazuh 4.14 |
| Cible | Contrôleur de domaine `ActiveDirectory` (Windows Server 2022) |

---

## 1. Principe

```text
FIM détecte un nouveau fichier (calcul du hash SHA256)
      │
      ▼
Manager Wazuh — intégration VirusTotal
      │
      ▼
API VirusTotal — le hash est-il connu comme malveillant ?
      │
      ▼
Dashboard — alerte avec le verdict (nombre de moteurs antivirus positifs)
```

L'enrichissement se déclenche sur les alertes du groupe `syscheck` : chaque fois que le FIM signale un fichier, son hash part vers VirusTotal.

---

## 2. Prérequis : clé API VirusTotal

Compte gratuit sur virustotal.com → profil → **API Key**. La version gratuite suffit pour un lab (4 requêtes/minute, 500/jour).

> [!WARNING]
> La clé API est un secret. Ne jamais la placer dans une capture d'écran ni dans un commit Git.

---

## 3. Configuration de l'intégration

Côté **manager** (serveur Debian), dans `/var/ossec/etc/ossec.conf`, bloc à ajouter dans `<ossec_config>` :

```xml
<integration>
  <name>virustotal</name>
  <api_key>TA_CLE_API_VIRUSTOTAL</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

| Paramètre | Rôle |
|:--|:--|
| `<group>syscheck</group>` | Déclenche l'intégration sur les alertes FIM |
| `<alert_format>json</alert_format>` | Format requis pour le fonctionnement de l'intégration |

Le dossier surveillé doit calculer le hash (`check_all="yes"`), déjà en place sur `C:\Demo\FIM-Watch`.

Prise en compte :

```bash
systemctl restart wazuh-manager
```

> [!NOTE]
> C'est le **manager** qui interroge VirusTotal : il doit pouvoir joindre `virustotal.com`. L'agent (le DC) n'a besoin d'aucun accès Internet.

---

## 4. Test avec le fichier EICAR

**Ne jamais utiliser de vrai malware.** EICAR est un fichier de test antivirus officiel, inoffensif, mais reconnu comme malveillant par tous les antivirus et par VirusTotal.

Exclusion Defender temporaire (sinon le fichier est supprimé à la création) :

```powershell
Add-MpPreference -ExclusionPath "C:\Demo\FIM-Watch"     # À RETIRER après la démo
```

Création du fichier de test dans le dossier surveillé :

```powershell
$eicar = 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'
Set-Content -Path C:\Demo\FIM-Watch\eicar.txt -Value $eicar -Encoding ascii
```

---

## 5. Résultat

Dans Threat Hunting, filtre `rule.groups: virustotal`. L'alerte affiche le verdict VirusTotal : nombre de moteurs antivirus détectant le fichier, et lien vers le rapport complet.

| Règle native | Signification |
|:--|:--|
| 87101 | Erreur VirusTotal (clé API invalide, quota dépassé, pas de réponse) |
| 87105 | Fichier malveillant détecté par VirusTotal (verdict positif, N moteurs) |

![Alerte VirusTotal sur EICAR](00-Images/virustotal.png)

---

## 6. Limite de l'approche

VirusTotal ne reconnaît que les malwares **déjà connus**, par leur hash. Un malware sur-mesure, ou un fichier modifié d'un seul octet, aura un hash différent et passera inaperçu.

C'est pourquoi l'enrichissement Threat Intelligence **complète** la détection comportementale (accès à lsass, corrélation de brute-force), il ne la remplace pas :
- **TI (VirusTotal)** : rapide et fiable sur le connu, aveugle sur l'inconnu.
- **Comportemental** : détecte l'inconnu par l'action, au prix de plus de faux positifs.

Une détection solide combine les deux.

---

## 7. Nettoyage

```powershell
Remove-MpPreference -ExclusionPath "C:\Demo\FIM-Watch"   # Rétablit la protection Defender
```

---

> [!TIP]
> **À retenir**
> - Le **manager** envoie le hash de chaque fichier détecté par le FIM à **VirusTotal** ; règle **87105** = fichier malveillant.
> - Tester avec **EICAR**, jamais avec un vrai malware, et retirer l'exclusion Defender ensuite.
> - La Threat Intelligence ne voit que le **connu** : elle complète la détection comportementale.
