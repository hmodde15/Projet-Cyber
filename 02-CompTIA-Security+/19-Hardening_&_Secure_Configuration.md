# Section 19 — Hardening

Le **durcissement** (*hardening*) consiste à configurer un système pour **réduire sa surface d'attaque** tout en conservant les fonctions nécessaires. Il passe par la suppression de l'inutile, des **images de référence**, le contrôle des applications, une **gestion des correctifs** rigoureuse, les **GPO** sous Windows, **SELinux / AppArmor** sous Linux et le **chiffrement** des données.

---

## 1. Les principes

| Mesure | Contenu |
|:--|:--|
| **Changer les configurations par défaut** | Mots de passe par défaut, ports, protocoles et services inutiles |
| **Least functionality** | Ne garder que les applications, services et fonctions **indispensables** |
| **Secure baseline image** | Installation **standardisée** : OS + applications essentielles + paramètres de sécurité |
| **Désactiver les services inutiles** | Un service en écoute est une porte d'entrée potentielle |

| Contrôle des applications | Principe | Bilan |
|:--|:--|:--|
| **Allowlisting** | **Seules** les applications approuvées s'exécutent | **Plus sûr**, mais demande de la gestion |
| **Blocklisting** | Les applications listées sont **interdites**, le reste passe | Plus simple, mais laisse passer l'inconnu |

---

## 2. Les systèmes de confiance

Un **Trusted Operating System** (TOS) applique des politiques de sécurité strictes, souvent avec le **MAC**.

| Exemple | Description |
|:--|:--|
| **SELinux** | MAC intégré à Red Hat et CentOS |
| **Trusted Solaris** | Solaris durci, contrôle d'accès multiniveau |
| **INTEGRITY-178B** | OS embarqué pour l'aéronautique et la défense |
| **Microkernel** | Noyau minimal : moins de code privilégié |

Les **Common Criteria** évaluent la sécurité d'un produit avec des niveaux **EAL1** (le plus bas) à **EAL7** (le plus élevé). **EAL4** = conçu, testé et revu **méthodiquement**. Un EAL élevé indique une évaluation plus rigoureuse, **pas** une absence de vulnérabilités.

---

## 3. Les correctifs

| Terme | Définition |
|:--|:--|
| **Patch** | Corrige un défaut, souvent une vulnérabilité |
| **Hotfix** | Correctif **ciblé et urgent** |
| **Update** | Terme général : correctifs, corrections de bugs, nouvelles fonctions |
| **Service pack** | **Lot** de correctifs et améliorations |
| **Firmware update** | Mise à jour du logiciel d'un équipement |

| Étape du patch management | Contenu |
|:--|:--|
| **Planning** | Inventaire, veille des éditeurs, criticité, priorités, fenêtres de maintenance |
| **Testing** | Compatibilité et effets de bord dans un environnement représentatif |
| **Implementation** | Déploiement **par vagues**, avec retour arrière possible |
| **Auditing** | Vérifier l'installation, les échecs, documenter les exceptions |

Bonnes pratiques : un **responsable** de la veille, **automatiser** le déploiement, inclure le **cloud** et le **firmware**, prioriser selon la **criticité**, une procédure **d'urgence** pour les correctifs critiques, conserver les **journaux**. Objectif : réduire la **fenêtre d'exposition** sans provoquer de régression.

---

## 4. Windows : stratégies de groupe

Une **GPO** applique des paramètres à des utilisateurs ou ordinateurs, de façon centralisée dans un domaine Active Directory. Éditeur local : **`gpedit.msc`** (selon l'édition de Windows).

| Paramètre | Exemple |
|:--|:--|
| **Password policy** | Longueur minimale, historique |
| **Account lockout** | Verrouillage après N échecs |
| **User rights**, **audit** | Droits et journalisation |
| **Software restriction** / AppLocker | Applications autorisées |

| Notion | Définition |
|:--|:--|
| **Security template** | Ensemble de paramètres appliqués de façon cohérente |
| **Secure baseline** | Configuration de référence approuvée |
| **Baselining** | Mesurer les **écarts** par rapport à la référence |

---

## 5. Linux : SELinux et AppArmor

| Modèle | Principe |
|:--|:--|
| **MAC** | Le **système** impose une politique centrale ; même root est contraint |
| **DAC** | Le **propriétaire** décide (permissions Unix classiques) |

**SELinux** ajoute un MAC aux permissions Unix. Chaque processus et fichier porte un **contexte** :

```text
utilisateur:rôle:type:niveau        ex. system_u:object_r:httpd_sys_content_t:s0
```

| Élément | Rôle |
|:--|:--|
| Utilisateur SELinux | Identité SELinux (`unconfined_u`, `user_u`, `sysadm_u`), distincte du compte Linux |
| Rôle | Domaines accessibles (`object_r` pour les fichiers) |
| **Type** | Étiquette centrale du **type enforcement** |
| Niveau | Sensibilité (politiques multiniveaux) |

| Mode | Comportement |
|:--|:--|
| **Enforcing** | **Bloque** et journalise les violations |
| **Permissive** | **Journalise** sans bloquer : diagnostic |
| **Disabled** | Aucune protection |

```bash
getenforce              # mode actuel
sestatus                # état détaillé
setenforce 0            # passer en permissive (temporaire)
ls -Z /var/www/html     # contexte des fichiers
```

| Politique | Portée |
|:--|:--|
| **Targeted** | Confine certains **services** (par défaut) |
| **Strict** / MLS | Confine plus largement |

> [!WARNING]
> Face à un blocage SELinux, analyser les journaux (`/var/log/audit/audit.log`) et corriger le contexte plutôt que de **désactiver** SELinux.

**AppArmor** (Debian, Ubuntu, SUSE) est un autre MAC, basé sur des **profils par programme** (chemins autorisés), plus simple que les étiquettes de SELinux.

---

## 6. Le chiffrement selon la portée

| Portée | Ce qui est chiffré | Exemples |
|:--|:--|:--|
| **Full disk** | Tout le disque | BitLocker, FileVault, LUKS |
| **Partition** | Une partition | LUKS |
| **Volume** | Un conteneur | VeraCrypt |
| **File** | Un fichier | GnuPG (`gpg`) |
| **Database** | Fichiers de base et journaux | **TDE** de SQL Server |
| **Record** | Champs précis | Chiffrement applicatif d'un numéro de carte |

> [!NOTE]
> Le chiffrement de disque protège un appareil **éteint ou volé** ; une fois la session ouverte, les données sont lisibles. Le chiffrement de fichier ou de champ protège plus finement.

---

## 7. Maintenir la baseline

```text
Définir (paramètres + exceptions) ─► Déployer (GPO, IaC) ─► Surveiller les dérives ─► Mettre à jour la référence
```

Dans le cloud, des outils comme **AWS Config** évaluent les ressources par rapport à des règles et détectent les écarts. Une baseline évolue avec les correctifs, l'architecture et les exigences.

---

> [!TIP]
> **À retenir**
> - Hardening : changer les **défauts**, **least functionality**, image de référence, **allowlisting** (plus sûr que blocklisting).
> - Patch management : **planifier → tester → déployer → vérifier** ; hotfix = urgent, service pack = lot.
> - **GPO** pour Windows (`gpedit.msc`) ; **SELinux** enforcing / permissive / disabled, **AppArmor** par profils.
> - Chiffrement : **disque**, partition, volume, **fichier**, **base (TDE)**, enregistrement ; **EAL1 à EAL7**.
