# Analyse de sécurité

**Groupe :** 2TL1
**Composition du groupe :** AERTS JUSTIN
**Date :** 28/08/2026

### Déclaration d'usage de l'IA

J'ai utilisé claude.ai afin d'avoir des commandes exhaustives, et pour faciliter l'interprétation de certaines données brutes, notamment pour les flux de données. 

---

## 1. Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

**Éléments du réseau interne du VPS**

- **Hôte (VPS Debian, `vps-justin`)**, IP publique `91.134.138.185` (interface `ens3`)
- **Réseau Docker :**
  - `mail_default` (bridge, 172.20.0.0/16) contient le conteneur `mailserver` (172.20.0.2/16)
  - `docker0` (bridge par défaut, 172.17.0.0/16) — (inactif)
  - `docker_gwbridge` (172.18.0.0/16) — (inactif)
  - `nginx_default` (172.19.0.0/16) — (inactif)
- **Conteneur actif :** `mailserver`
- **Firewall :** UFW sur l'hôte, policy `deny` en entrée / `allow` en sortie
- **Pare-feu applicatif :** fail2ban (jail `sshd` active)
- **Accès SSH admin :** port `54321/tcp`, authentification symétrique par clé uniquement, root login désactivé

### 1.2. Justification

Les adresses IP des conteneurs sont assignées automatiquement par le système, l'IP de l'hôte est assignée par l'hébergeur.

- Le service mail est isolé dans son propre réseau Docker (`mail_default`, /16), séparé des autres projets (`nginx_default`, `docker0`). Limitant le mouvement latéral en cas de compromission d'un conteneur.
- Le `mailserver` est actuellement actif dans ce réseau : la surface d'attaque interne est donc minimale.
- L'accès administrateur (SSH) est déplacé sur un port non-standard `54321`, comme demandé aux TP, et restreint à l'authentification par clé, ce qui réduit fortement l'exposition aux brute-forces automatisés.
- Les ports publiés sont exclusivement ceux strictement nécessaires au fonctionnement du service mail (25, 587, 465, 143, 993). Le reste des flux internes reste confiné au réseau Docker.

### 2.3. Identification et description des flux

| Source | Destination | Protocole | Port | Sens | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Client SSH (admin) | VPS hôte (91.134.138.185) | SSH (TCP) | 54321/tcp | Entrant | Administration du serveur ; authentification par clé uniquement, port non-standard pour réduire le bruit des scans automatisés |
| Client mail (MUA) | `mailserver` via DNAT (172.20.0.2) | SMTP | 25/tcp | Entrant | Réception d'emails et relais SMTP entre serveurs mail |
| Client mail (MUA) | `mailserver` via DNAT (172.20.0.2) | SMTP Submission (STARTTLS) | 587/tcp | Entrant | Envois d'emails authentifiés par les clients |
| Client mail (MUA) | `mailserver` via DNAT (172.20.0.2) | SMTPS (TLS implicite) | 465/tcp | Entrant | Envois d'emails chiffrés dès l'établissement de la connexion |
| Client mail (MUA) | `mailserver` via DNAT (172.20.0.2) | IMAP (STARTTLS) | 143/tcp | Entrant | Consultation des emails ; chiffrement dépendant du STARTTLS |
| Client mail (MUA) | `mailserver` via DNAT (172.20.0.2) | IMAPS (TLS implicite) | 993/tcp | Entrant | Consultations des emails, chiffrés dès la connexion |
| `mailserver` (172.20.0.2) | Internet (autres MTA, résolution DNS) | SMTP / DNS | 25/tcp, 53/udp | Sortant | Remise des emails sortants et résolution DNS (MX, SPF...) |
| VPS hôte | Serveurs NTP | NTP | 123/udp | Sortant | Synchronisation horloge, critique pour la validité TLS et les logs |
| VPS hôte | Dépôts Debian / Docker Hub | HTTP/HTTPS | 80/tcp, 443/tcp | Sortant | Mises à jour système et téléchargement d'images Docker |

**Flux ouverts au niveau du firewall mais non utilisés (surface d'attaque inutile identifiée) :**

| Port(s) UFW ouvert(s) | Raison initiale de l'ouverture | Constat | Action recommandée |
| :--- | :--- | :--- | :--- |
| 2377/tcp+udp, 7946/tcp+udp, 4789/udp | Docker Swarm | Swarm confirmé **inactif** (`docker info`) | Fermer ces règles UFW |
| 3000/tcp+udp | Ancien TP (application web) | Aucun service n'écoute sur ce port | Le fermer si aucun projet actif ne l'utilise |
| 80/tcp+udp | nginx (reverse proxy prévu) | Conteneur `nginx-web-1` arrêté (*Exited*) | Le fermer temporairement, documenter comme « à rouvrir si nginx redéployé » |
| 53/udp | DNS (bind9, TP4) | Conteneurs DNS (`dns_TP4`, `troubleshoot-dns`) tous arrêtés | Le fermer si le DNS n'est pas censé tourner en continu |


### 2.4. Analyse des Flux

**Flux nécessaires :**
- SSH (54321) : seul point d'administration du serveur ; sécurisé (clé uniquement, root désactivé, `fail2ban` actif sur la jail `sshd`).
- Les 5 ports mail (25/587/465/143/993) : strictement nécessaires au fonctionnement du service mail, tous redirigés via DNAT vers le conteneur unique `mailserver`, sans exposition directe du réseau Docker interne (172.20.0.0/16).

**Flux restreints / à moindre privilège:**
- 6 règles UFW (2377, 7946, 4789, 3000, 80, 53) ne correspondent à aucun service actif, mais utilisés dans certains docker ou protocoles des TP.
- Les règles UFW « ALLOW OUT » explicites (80, 443, 53, 123) sont redondantes avec la policy par défaut déjà `allow` en sortant : si une restriction du trafic sortant est souhaitée, il faudrait passer la policy par défaut à `deny` puis autoriser explicitement ces flux, il s'agit d'une erreur que j'ai commise lors des TP, suite au reboot intégral de mon VPS.

**Intégrité et confidentialité :**
- 465/993 (TLS implicite) et 587/143 (STARTTLS) couvrent le chiffrement du trafic mail.
- SSH : authentification par clé uniquement (`PasswordAuthentication no`), root désactivé (`PermitRootLogin no`), protection forte contre le brute-force, confirmée par des logs SSH propres (`journalctl -u sshd` sans échec sur 30 jours) et `fail2ban` à 0 bannissement actif.

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

- **Actif 1 : Serveur mail (`mailserver`, docker-mailserver)** hébergement des emails de l'entreprise (SMTP/IMAP), disponibilité et confidentialité critiques pour l'activité.
- **Actif 2 : Accès administrateur SSH** point d'entrée unique pour la gestion du serveur. Sa compromission donnerait un contrôle total de l'infrastructure.
- **Actif 3 : Volumes Docker (données persistantes)** contiennent les données réelles du service mail (boîtes aux lettres, configuration). Leur perte ou fuite impacterait directement les utilisateurs.
- **Actif 4 : VPS hôte** infrastructure physique, cette partie est sous l'entière responsabilité de l'hébergeur.

### 3.2. Analyse de risques

| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Firewall | Règles UFW ouvertes sans service actif derrière (Swarm 2377/7946/4789, 3000, 80, 53) | Scan et exploitation d'un port inutilement exposé | Moyenne | Moyen | Moyen | Fermer les règles UFW correspondant à des services inactifs |
| 2 | Paquets Docker (docker-ce, containerd.io, buildx, compose) | Version non à jour (mises à jour disponibles via `apt list --upgradable`) | Exploitation d'une vulnérabilité connue et corrigée dans une version plus récente | Moyenne | Fort | Elevé | Mise à jour régulière (`apt upgrade`), envisager `unattended-upgrades` |
| 3 | Volumes Docker | ~190 volumes orphelins accumulés (noms hash anonymes, non nettoyés après les TP) | Fuite ou oubli de données sensibles laissées dans des volumes non documentés | Faible | Moyen | Moyen | `docker volume prune`, convention de nommage des volumes, nettoyage périodique |
| 4 | Conteneurs hors service (nginx-web-1, troubleshoot-dns, dns_TP4, mon-api, dind) | Conteneurs arrêtés mais toujours présents (images potentiellement obsolètes/vulnérables) | Redémarrage accidentel d'un service obsolète et vulnérable | Faible | Moyen | Faible | Suppression des conteneurs et images inutilisés (`docker container prune`, `docker image prune`) |
| 5 | Accès SSH | Aucune (déjà sécurisé : clé uniquement, root désactivé, port non-standard) | Brute-force / Accès non autorisé | Faible | Fort | Faible | Maintenir la configuration actuelle + `fail2ban` |
| 6 | Service mail (`mailserver`) | Chiffrement STARTTLS potentiellement non forcé sur 143/25 | Interception de trafic en clair (sniffing) | Moyenne | Fort | Elevé | Forcer STARTTLS/TLS obligatoire dans la configuration docker-mailserver |
| 7 | VPS hôte | Pas d'accès physique/matériel (hébergeur tiers, accès réservé au professeur) | Sinistre matériel (panne disque, incendie datacenter, etc.) | Faible | Fort | Moyen | Backups réguliers hors du VPS (stratégie applicative, cf. section 5) |


### 3.3. Choix des contre-mesures et risques résiduels

- Essentiellement de la prévention et maintenance du système comme des mises à jour régulières, notamment en matière de protocole de cryptage et de sécurité. Couper les docker compromis. 

---

## 4. Monitoring et maintenance

Éléments déjà en place ou identifiés à partir de la collecte :

- **fail2ban** : déjà installé et actif sur la jail `sshd` (4 échecs totaux historiques, 0 IP actuellement bannie).
- **Logs système** : gérés via `journald` (Debian 12) — ex. `journalctl -u sshd`, `journalctl -u fail2ban`, mais pas de système de log centralisé entre les docker et le système.
- **Historique des connexions** : consultable via `last -a` (accès distant clé et traçabilité des connexions par IP).
---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

Aucun

### 5.2. Plan de Reprise après Sinistre (DRP)

Il n'y a actuellement aucun moyen de backup sur le VPS.

**Nota bene:** le VPS étant loué chez un hébergeur externe (accès physique/matériel réservé aux professeurs), l'administrateur ne peut pas garantir seul la reprise après un sinistre matériel. C'est un risque résiduel accepté.