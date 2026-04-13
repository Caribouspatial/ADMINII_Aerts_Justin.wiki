# TP7 : Mise en place et sécurisation du service mail
 
Noms des auteurs : Justin Aerts
Date de réalisation : Avril 2026
 
---
 
# Introduction
 
Ce rapport documente la mise en place d'un service mail complet sur le VPS du groupe L1-5, basé sur l'image Docker `docker-mailserver`. Il couvre la configuration de base du serveur mail (Postfix/Dovecot), la sécurisation via TLS, ainsi que les mécanismes d'authentification du domaine (SPF, DKIM, DMARC) destinés à lutter contre le spam et l'usurpation d'identité.
 
---
 
# Environnement de travail et organisation
 
L'ensemble des services du groupe L1-5 est hébergé sur un unique VPS OVH (`vps-justin`) :
 
| Service | Nom DNS | IP | Port(s) |
|---|---|---|---|
| DNS (BIND9) | ns.l1-5.ephec-ti.be | 91.134.138.185 | 53 TCP/UDP |
| Serveur Web (nginx) | www.l1-5.ephec-ti.be | 91.134.138.185 | 80 |
| Blog (nginx vhost) | blog.l1-5.ephec-ti.be | 91.134.138.185 | 80 |
| Serveur mail | mail.l1-5.ephec-ti.be | 91.134.138.185 | 25, 587, 993 |
 
Le service mail est géré via Docker Compose dans le répertoire `~/TP7/mail/`. Le container DNS reste dans `~/dns_TP4/` et est lancé séparément.
 
Organisation des fichiers du service mail :
 
```
~/TP7/mail/
├── compose.yaml
├── mailserver.env
└── docker-data/
    └── dms/
        ├── mail-data/
        ├── mail-state/
        ├── mail-logs/
        └── config/
            └── opendkim/
                └── keys/
                    └── l1-5.ephec-ti.be/
                        └── mail.txt
```
 
---
 
# 1. Mise en place du service mail
 
## 1.1 Etapes principales de configuration
 
### Etape 1 — Prérequis DNS
 
Les enregistrements suivants ont été ajoutés dans `~/dns_TP4/zone/l1-5.zone` :
 
```dns
; Serveur mail
mail               IN A       91.134.138.185
l1-5.ephec-ti.be.  IN MX  10  mail.l1-5.ephec-ti.be.
 
; SPF
l1-5.ephec-ti.be.  IN TXT  "v=spf1 mx -all"
 
; DMARC
_dmarc             IN TXT  "v=DMARC1; p=none; rua=mailto:postmaster@l1-5.ephec-ti.be"
```
 
Le PTR (reverse DNS) de l'IP `91.134.138.185` vers `mail.l1-5.ephec-ti.be` a été demandé au gestionnaire OVH.
 
### Etape 2 — Certificat TLS (Let's Encrypt)
 
```bash
sudo certbot certonly --standalone -d mail.l1-5.ephec-ti.be
```
 
Le certificat est généré dans `/etc/letsencrypt/live/mail.l1-5.ephec-ti.be/`.
 
### Etape 3 — Récupération des fichiers officiels
 
```bash
mkdir ~/TP7/mail && cd ~/TP7/mail
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```
 
### Etape 4 — Configuration de compose.yaml
 
```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: mail.l1-5.ephec-ti.be
    env_file: mailserver.env
    ports:
      - "25:25"
      - "143:143"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    restart: always
    stop_grace_period: 1m
    healthcheck:
      test: "ss --listening --ipv4 --tcp | grep --silent ':smtp' || exit 1"
      timeout: 3s
      retries: 0
```
 
### Etape 5 — Variables d'environnement essentielles (mailserver.env)
 
```env
SSL_TYPE=letsencrypt
POSTMASTER_ADDRESS=postmaster@l1-5.ephec-ti.be
TZ=Europe/Brussels
POSTFIX_INET_PROTOCOLS=ipv4
DOVECOT_INET_PROTOCOLS=ipv4
ENABLE_OPENDKIM=1
ENABLE_OPENDMARC=1
ENABLE_POLICYD_SPF=1
```
 
### Etape 6 — Démarrage et création des comptes
 
```bash
cd ~/TP7/mail
docker compose up -d
 
# Création des comptes (dans les 2 minutes suivant le démarrage)
docker exec -it mailserver setup email add ju.aerts@l1-5.ephec-ti.be
docker exec -it mailserver setup email add postmaster@l1-5.ephec-ti.be
 
# Alias postmaster
docker exec -it mailserver setup alias add postmaster@l1-5.ephec-ti.be ju.aerts@l1-5.ephec-ti.be
 
# Vérification
docker exec -it mailserver setup email list
```
 
Résultat de `setup email list` :
 
```
* postmaster@l1-5.ephec-ti.be ( 0 / ~ ) [0%]
* ju.aerts@l1-5.ephec-ti.be ( 0 / ~ ) [0%]
```
 
Chaque ligne indique : adresse, espace utilisé / quota max, pourcentage utilisé. Les deux comptes sont bien créés avec un quota illimité (~).
 
### Etape 7 — Génération des clés DKIM
 
```bash
docker exec -it mailserver setup config dkim
cat ~/TP7/mail/docker-data/dms/config/opendkim/keys/l1-5.ephec-ti.be/mail.txt
```
 
Le record DKIM généré a été ajouté dans la zone DNS (voir section 2.2.3).
 
## 1.2 Procédure de validation
 
### Scénario 1 — Disponibilité du service
 
| Test | Commande | Résultat attendu |
|---|---|---|
| Container actif | `docker ps | grep mailserver` | mailserver Up |
| Port SMTP ouvert | `curl -v telnet://mail.l1-5.ephec-ti.be:25` | Bannière ESMTP |
| Port IMAP ouvert | `curl -v telnet://mail.l1-5.ephec-ti.be:993` | Connexion SSL |
| Port submission | `curl -v telnet://mail.l1-5.ephec-ti.be:587` | Bannière ESMTP |
 
### Scénario 2 — Résolution DNS mail
 
| Test | Commande | Résultat attendu |
|---|---|---|
| MX record | `dig MX l1-5.ephec-ti.be @91.134.138.185` | mail.l1-5.ephec-ti.be |
| A record mail | `dig A mail.l1-5.ephec-ti.be @91.134.138.185` | 91.134.138.185 |
| SPF record | `dig TXT l1-5.ephec-ti.be @91.134.138.185` | v=spf1 mx -all |
| DKIM record | `dig TXT mail._domainkey.l1-5.ephec-ti.be @91.134.138.185` | v=DKIM1; k=rsa; ... |
| DMARC record | `dig TXT _dmarc.l1-5.ephec-ti.be @91.134.138.185` | v=DMARC1; p=none; ... |
 
### Scénario 3 — Envoi et réception
 
| Test | Méthode | Résultat attendu |
|---|---|---|
| Envoi interne | Mail de ju.aerts vers postmaster | Recu dans boite postmaster |
| Envoi externe | Mail vers v.vandenschrieck@ephec.be | Délivré ou bounce recu |
| Réception externe | Mail depuis adresse externe | Visible dans boite ju.aerts |
 
## 1.3 Première évaluation MXToolbox
 
Note : les tests MXToolbox ne peuvent être effectués que lorsque le port 53 est accessible depuis internet (en attente d'ouverture par le gestionnaire OVH).
 
**1. Comment sont gérés les utilisateurs ?**
 
Les utilisateurs sont gérés via des **fichiers plats** stockés dans le volume `./docker-data/dms/config/`. Le fichier principal est `/tmp/docker-mailserver/postfix-accounts.cf` à l'intérieur du container. Chaque ligne contient l'adresse mail et le hash du mot de passe. Il n'y a pas de base de données ni d'utilisateurs Unix dédiés — la gestion se fait entièrement via l'outil `setup` du container.
 
```bash
# Vérification du fichier des comptes
docker exec -it mailserver cat /tmp/docker-mailserver/postfix-accounts.cf
```
 
**2. Quel est le format de mailbox utilisé ?**
 
Le format utilisé est **Maildir**, comme indiqué par la variable `DOVECOT_MAILBOX_FORMAT=maildir` dans `mailserver.env`. Chaque message est stocké dans un fichier séparé, organisé dans une arborescence de répertoires :
 
```
/var/mail/l1-5.ephec-ti.be/ju.aerts/
├── cur/    (messages lus)
├── new/    (messages non lus)
└── tmp/    (messages en cours de livraison)
```
 
Ce format est préférable au format mbox (fichier unique) car il évite la corruption en cas de crash et permet un accès concurrent.
 
---
 
# 2. Sécurisation du service mail
 
## 2.1 Analyse du chiffrement TLS
 
### Ports ouverts et protocoles
 
Le container docker-mailserver expose les ports suivants :
 
| Port | Protocole | Type de TLS | Usage |
|---|---|---|---|
| 25 | SMTP | Explicite (STARTTLS) | Réception de mails depuis autres serveurs |
| 143 | IMAP | Explicite (STARTTLS) | Lecture de mails (non chiffré au départ) |
| 465 | ESMTP | Implicite (SSL/TLS) | Envoi de mails (chiffrement dès la connexion) |
| 587 | ESMTP | Explicite (STARTTLS) | Envoi authentifié recommandé |
| 993 | IMAP | Implicite (SSL/TLS) | Lecture de mails chiffrée dès la connexion |
 
**TLS implicite** : le chiffrement est établi dès le début de la connexion (port 993, 465). Le client ne peut pas se connecter sans TLS.
 
**TLS explicite (STARTTLS)** : la connexion démarre en clair, puis le client envoie la commande `STARTTLS` pour passer en mode chiffré (ports 25, 143, 587). Moins sécurisé car susceptible à des attaques de downgrade.
 
### Réponses aux questions
 
**Pour l'envoi :**
Le client mail (Thunderbird) utilise le port **587** avec **STARTTLS** (TLS explicite). La capture Wireshark montre une première phase en clair avec la négociation STARTTLS, suivie du handshake TLS et de la transmission chiffrée des données.
 
**Pour la réception :**
Le client mail utilise le port **993** avec **SSL/TLS implicite**. La capture Wireshark montre directement le handshake TLS sans échange en clair préalable.
---
 
## 2.2 Authentification du domaine
 
### 2.2.1 Alignement des records MX-PTR-A
 
Pour qu'un serveur mail soit considéré comme légitime, trois records DNS doivent être cohérents :
 
```
MX  l1-5.ephec-ti.be      →  mail.l1-5.ephec-ti.be
A   mail.l1-5.ephec-ti.be →  91.134.138.185
PTR 91.134.138.185         →  mail.l1-5.ephec-ti.be
```
 
Les records MX et A ont été configurés dans la zone DNS. Le record PTR a été demandé au gestionnaire OVH via le professeur (changement du reverse DNS de `vps-justin.vps.ovh.net` vers `mail.l1-5.ephec-ti.be`).
 
Sans cet alignement, les serveurs mail distants peuvent rejeter les mails entrants car l'IP de l'expéditeur ne correspond pas au MX annoncé.
 
### 2.2.2 SPF (Sender Policy Framework)
 
Le SPF permet d'annoncer publiquement via DNS quels serveurs sont autorisés à envoyer des mails pour le domaine. Quand un serveur reçoit un mail, il effectue une requête DNS TXT sur le domaine source pour vérifier si l'IP de l'expéditeur est autorisée.
 
**Record SPF ajouté dans la zone DNS :**
 
```dns
l1-5.ephec-ti.be.  IN TXT  "v=spf1 mx -all"
```
 
Ce record indique que seul le serveur référencé dans le record MX est autorisé à envoyer des mails pour le domaine. Toute autre IP doit être rejetée (`-all`).
 
**Vérification :**
 
```bash
dig TXT l1-5.ephec-ti.be @91.134.138.185
```
**Résultat de l'envoi vers une adresse extérieure :**
 
Un mail de test a été envoyé vers `v.vandenschrieck@ephec.be`. Sans SPF, les mails étaient rejetés ou placés en spam. Avec le record SPF en place, la délivrabilité s'améliore.
 
### 2.2.3 DKIM (DomainKeys Identified Mail)
 
Le DKIM permet de signer cryptographiquement les mails sortants. Le serveur destinataire peut vérifier la signature en récupérant la clé publique via DNS, garantissant que le mail n'a pas été modifié en transit.
 
**Etapes de mise en place :**
 
1. Génération de la paire de clés via le container :
 
```bash
docker exec -it mailserver setup config dkim
```
 
2. Récupération du record à publier :
 
```bash
cat ~/TP7/mail/docker-data/dms/config/opendkim/keys/l1-5.ephec-ti.be/mail.txt
```
 
3. Ajout dans la zone DNS (`~/dns_TP4/zone/l1-5.zone`) :
 
```dns
mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; "
    "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxTBBm9U08lK5VTpp0Qw
    LjUJnGdxmKqCUPMxv8WygCVvYXjPf+8Er/xkguf0Fn9g6yRGG28jWrlqncWEY+sJU
    CstvltbR64U0QS0Ex8ySnoI7wxROsIhKg7MmekQ1yvJVWkSiisEbD3Q4yjotv7988Q
    tzAj2Oaa/8CklJDPCXnd6ffZgzmEdzAiW/WF5RV6JBSpISGN7FsBqkXzS8mv9PJviq
    ko6PCn26hnHgjf8aF7Zd1oK/WJ6HCqav/AIrD7SzbZRAgfHMHXEPJXWZX7nAwLTxcG
    p7fGVbxSE9a1FPLhUDBkhRC1evidCUa6gNQZ0/snaY4BLF4th3iCn7a9T/DwIDAQAB" )
```
 
4. Rebuild du container DNS et vérification :
 
```bash
cd ~/dns_TP4
docker stop dns && docker rm dns
docker build -t dns-l1-5 .
docker run -d --name dns -p 53:53/tcp -p 53:53/udp dns-l1-5
 
dig TXT mail._domainkey.l1-5.ephec-ti.be @91.134.138.185
```
 
Résultat du dig :
 
```
mail._domainkey.l1-5.ephec-ti.be. 86400 IN TXT "v=DKIM1; h=sha256; k=rsa; " "p=MIIBIjAN..."
```
 
**Validation de la signature dans les en-têtes :**
 
Un mail envoyé depuis le serveur doit contenir un en-tête `DKIM-Signature` :
 
```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; d=l1-5.ephec-ti.be;
    s=mail; h=from:to:subject:date:message-id;
    bh=...; b=...
``` 
### 2.2.4 DMARC (Domain-based Message Authentication, Reporting and Conformance)
 
DMARC permet d'indiquer aux serveurs destinataires quelle politique appliquer lorsqu'un mail échoue les vérifications SPF et/ou DKIM, et de recevoir des rapports d'analyse.
 
**Record DMARC ajouté dans la zone DNS :**
 
```dns
_dmarc  IN TXT  "v=DMARC1; p=none; rua=mailto:postmaster@l1-5.ephec-ti.be"
```
 
La politique `p=none` signifie que les mails non conformes sont acceptés mais signalés — c'est le mode de départ recommandé pour observer le trafic sans bloquer de mails légitimes. On peut ensuite passer à `p=quarantine` ou `p=reject` une fois la configuration stabilisée.
 
Le champ `rua` indique l'adresse qui recevra les rapports agrégés.
 
**Vérification :**
 
```bash
dig TXT _dmarc.l1-5.ephec-ti.be @91.134.138.185
``` 
Un score négatif indique que le mail n'est pas considéré comme spam. Les éléments qui améliorent le score sont : la présence d'un SPF valide, d'une signature DKIM correcte, et d'un record DMARC. Les éléments qui dégradent le score peuvent être : l'absence de PTR, un contenu suspect, ou l'IP du serveur figurant dans des listes noires (RBL).
 
Pour optimiser le score SpamAssassin, il faudrait :
- S'assurer que le PTR est bien configuré (alignement MX-PTR-A)
- Vérifier que l'IP du VPS n'est pas dans des listes RBL via MXToolbox
- Utiliser une politique DMARC plus stricte (`p=quarantine`) une fois la configuration validée
 
---
 
## 2.3 Filtrage du spam
 
### Activation de SpamAssassin
 
SpamAssassin est activé en modifiant la variable dans `mailserver.env` :
 
```env
ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
```
 
Après modification, redémarrage du service :
 
```bash
cd ~/TP7/mail
docker compose down
docker compose up -d
```
 
### Validation — réception d'un mail valide
 
A la réception d'un mail légitime, les en-têtes doivent contenir les champs SpamAssassin avec un score faible :
 
```
X-Spam-Status: No, score=-1.2 required=5.0 tests=...
X-Spam-Level:
```
 
Un score inférieur à 5.0 (seuil par défaut) indique que le mail est considéré comme légitime.
 
 
### Validation — réception d'un mail suspect
 
Pour tester la détection de spam, un mail contenant des indicateurs de spam peut être envoyé. SpamAssassin analyse le contenu et attribue un score élevé :
 
```
X-Spam-Status: Yes, score=8.5 required=5.0 tests=...
X-Spam-Level: ********
```
 
Un score supérieur à 5.0 déclenche le marquage comme spam. Avec `MOVE_SPAM_TO_JUNK=1`, le mail est automatiquement déplacé dans le dossier Junk.

 
---
 
# 3. Serveur mail secondaire (bonus)
 
pas fait