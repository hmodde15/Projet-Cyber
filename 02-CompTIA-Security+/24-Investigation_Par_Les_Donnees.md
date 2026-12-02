# Section 24 — Investigating an Incident with Data

Une investigation s'appuie sur des **données** : journaux, flux réseau, captures de paquets, résultats de scans. Cette section présente les sources à exploiter, la centralisation des journaux (**SIEM**, **Syslog**), les **données de flux** et les **métadonnées**, les **tableaux de bord** et rapports, la lecture **contextuelle** d'un scan de vulnérabilités et l'analyse de **captures de paquets**.

---

## 1. Le SIEM et les capteurs

Un **SIEM** collecte, **normalise** et **corrèle** les événements de nombreuses sources, déclenche des alertes et alimente tableaux de bord et rapports.

| Ressource consommée | Pourquoi |
|:--|:--|
| **Processing power** | Normalisation et corrélation de volumes importants |
| **Network bandwidth** | Envoi continu des journaux vers la plateforme |
| **Storage** | Volume des journaux à conserver pendant la durée de rétention |

| Notion liée aux capteurs | Définition |
|:--|:--|
| **Sensor** | Composant qui observe et collecte (réseau, système, application) |
| **Sensitivity** | Trop élevée = **faux positifs** ; trop faible = **faux négatifs** |
| **Trends** | Évolution dans le temps |
| **Alerts** | Notification quand une règle est satisfaite |
| **Correlation** | Rapprocher plusieurs événements pour révéler un comportement invisible isolément |

---

## 2. Les journaux

| Journal | Contenu |
|:--|:--|
| **Network** | Connexions, communications, événements réseau |
| **System** | OS et ses composants |
| **Application** | Événements des applications |
| **Security** | Authentifications, accès, événements de sécurité |
| **Web** | Requêtes vers un serveur web |
| **DNS** | Requêtes et réponses de résolution |
| **Authentication** | Connexions réussies et échouées |
| **Dump files** | Contenu mémoire lors d'un plantage |
| **VoIP / call manager** | Téléphonie IP |

| Outil de centralisation | Rôle |
|:--|:--|
| **Syslog** | **Protocole et format** de transmission des journaux |
| **rsyslog**, **syslog-ng** | Logiciels qui reçoivent, traitent et transfèrent (Linux/Unix) |
| **NXLog** | Agent de collecte **multiplateforme** (Windows, Linux, Unix) |
| **journalctl** | Consulte le journal **systemd-journald** |

---

## 3. Flux réseau et métadonnées

Un **flux** décrit un échange par ses **métadonnées** : qui parle à qui, quand, combien et avec quel protocole (IP, ports, protocole, volume, nombre de paquets, durée).

| Technologie | Principe |
|:--|:--|
| **NetFlow** | Export de données de flux |
| **sFlow** | **Échantillonnage** des paquets et compteurs d'interfaces |
| **IPFIX** | **Standard** d'export de flux IP |

> [!NOTE]
> L'**échantillonnage** (*sampling*) réduit le volume à traiter mais peut faire **manquer** des événements rares.

| Donnée | Contient le contenu ? |
|:--|:-:|
| **Packet capture** | **Oui** |
| **Flow data** | Non : caractéristiques de l'échange |
| **Metadata** | Non : contexte d'une activité |

---

## 4. Tableaux de bord et rapports

Un **dashboard** synthétise visuellement : nombre d'alertes, événements les plus fréquents, hôtes les plus actifs, tendances, gravité (ex. **Splunk**).

Un **rapport automatisé** classe les éléments analysés :

| Classification | Signification |
|:--|:--|
| **Malicious** | Activité malveillante |
| **Suspicious** | Inhabituelle : **à investiguer** |
| **Benign** | Légitime dans ce contexte |

Une classification automatique n'est pas une conclusion définitive : l'analyste valide.

---

## 5. Lire un scan de vulnérabilités

| Étape |
|:--|
| 1. **Confirmer** que chaque vulnérabilité existe réellement |
| 2. **Classer** par criticité : **critical**, **high**, **medium**, **low** |
| 3. **Prioriser** les hôtes les plus critiques |
| 4. **Corriger** (patch) |
| 5. À défaut, **contrôles compensatoires** : restreindre l'accès réseau, désactiver le service, filtrer, surveiller |

> [!IMPORTANT]
> Ne pas se fier **uniquement** au score CVSS : le **contexte** compte. Le service est-il actif et accessible ? Exposé à **Internet** ou interne seulement ? L'exploitation est-elle réaliste ? Quel **impact métier** ?

| Exemple | Portée |
|:--|:--|
| Faille **RDP** | Seulement les machines où RDP est **activé et accessible** |
| Faille **Exchange Server** | Toute la **messagerie** de l'organisation |

| Attaquant | Condition |
|:--|:--|
| **Authenticated** | A besoin d'un **compte valide** (interne ou identifiants volés) |
| **Unauthenticated** | **Aucun compte** nécessaire : bien plus grave |

---

## 6. Les captures de paquets

Une **packet capture** enregistre les paquets d'une interface ou d'un segment pour examiner les communications, repérer les connexions inhabituelles et reconstituer les échanges.

| Handshake TCP normal | SYN scan (semi-ouvert) |
|:--|:--|
| 1. Client → `SYN` | 1. Scanner → `SYN` |
| 2. Serveur → `SYN-ACK` | 2. Serveur → `SYN-ACK` (port ouvert) |
| 3. Client → `ACK` : connexion établie | 3. Scanner → `RST` : **pas de connexion complète** |

Un **SYN scan** révèle l'état des ports sans établir de connexion : c'est un signe de **reconnaissance**, à interpréter selon la source, la fréquence et le contexte.

---

> [!TIP]
> **À retenir**
> - Le SIEM consomme **CPU, bande passante et stockage** ; la **corrélation** révèle ce qu'un événement isolé ne montre pas.
> - **Syslog** = protocole, **rsyslog / syslog-ng / NXLog** = logiciels, **journalctl** = systemd.
> - **NetFlow / sFlow / IPFIX** = métadonnées de flux, pas le contenu ; **packet capture** = contenu complet.
> - Un scan se lit **en contexte** : exposition, service actif, attaquant **authentifié ou non**, impact métier.
