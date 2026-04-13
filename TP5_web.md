# TP5 — Configuration du service web public
**Groupe l1-5 —Aerts Justin**
 
---
 
# Mise en place de l'environnement de travail
 
## Infrastructure — VPS et services
 
L'ensemble des services du groupe L1-5 est hébergé sur un seul VPS OVH :
 
| Service | Nom DNS | IP | Port(s) |
|---|---|---|---|
| DNS (BIND9) | ns.l1-5.ephec-ti.be | 91.134.138.185 | 53 TCP/UDP |
| Serveur Web (nginx) | www.l1-5.ephec-ti.be | 91.134.138.185 | 80 |
| Blog (nginx vhost) | blog.l1-5.ephec-ti.be | 91.134.138.185 | 80 |
| PHP-FPM | interne Docker | 172.19.0.x | 9000 |
| MariaDB | db (compose) | 172.19.0.x | 3306 |
 
## Organisation des fichiers
 
Sur le VPS, les fichiers sont organisés sous `~/TP5/` :
 
```
~/TP5/
├── web/
│   ├── Dockerfile          (nginx)
│   └── nginx.conf
├── php/
│   └── Dockerfile          (php-fpm)
├── html/
│   ├── www/
│   │   ├── index.html
│   │   └── products.php
│   └── blog/
│       └── index.html
├── woodytoys.sql
└── docker-compose.yaml
```

 
Le container DNS est géré séparément sous `~/dns_TP4/` car il a été mis en place lors du TP précédent.
 
---
 
# 1. Configuration de base d'un serveur web
 
## 1.1 Configuration de base — Premier site (www)
 
Le serveur nginx est configuré via un Dockerfile personnalisé et un fichier `nginx.conf` monté dans le container. Le bloc `server` définit le virtual host `www.l1-5.ephec-ti.be` :
 
```nginx
events {}
 
http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;
 
    server {
        listen      80;
        server_name www.l1-5.ephec-ti.be;
        index       index.html;
        root        /var/www/html/www/;
 
        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```
 
Le Dockerfile nginx copie cette configuration et expose le port 80 :
 
```dockerfile
FROM nginx:latest
COPY nginx.conf /etc/nginx/nginx.conf
RUN mkdir -p /var/www/html/www /var/www/html/blog
EXPOSE 80
```
 
## 1.2 Virtual Hosting — Second site (blog)
 
Un second virtual host est défini dans le même `nginx.conf`, avec un `server_name` différent pointant vers un répertoire HTML distinct :
 
```nginx
    server {
        listen      80;
        server_name blog.l1-5.ephec-ti.be;
        index       index.html;
        root        /var/www/html/blog/;
    }
```
 
Dans la zone DNS, un enregistrement CNAME fait pointer `blog` vers `www` :
 
```dns
blog  IN CNAME  www.l1-5.ephec-ti.be.
```
 
nginx distingue les deux sites grâce au champ `Host` de la requête HTTP. Bien que les deux noms DNS pointent vers la même IP, nginx sert le bon contenu selon le `server_name`.
 
## 1.3 Configuration des logs
 
Un format de log personnalisé est défini dans le contexte `http`, incluant le champ `$host` qui permet d'identifier le virtual host concerné par chaque requête :
 
```nginx
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                               '"$request" $body_bytes_sent';
access_log /dev/stdout log_per_virtualhost;
```
 
Les logs sont redirigés vers `stdout` du container, ce qui permet à Docker de les collecter via `docker logs -f tp5-web-1`.
 
Exemple de sortie des logs avec le format personnalisé :
 
```
[www.l1-5.ephec-ti.be] 91.134.138.185 [11/Apr/2026:13:32:51 +0000] 200 "GET / HTTP/1.1" 306
[blog.l1-5.ephec-ti.be] 91.134.138.185 [11/Apr/2026:13:34:44 +0000] 200 "GET / HTTP/1.1" 278
```
 
Le champ `[host]` permet de distinguer clairement les requêtes destinées à `www` de celles destinées à `blog`.
 
## 1.4 Validation du service web de base
 
| Commande | Résultat attendu | Résultat obtenu |
|---|---|---|
| `curl http://www.l1-5.ephec-ti.be` | Page d'accueil Groupe L1-5 |
| `curl http://blog.l1-5.ephec-ti.be` | Page Blog WoodyToys |
| `dig CNAME blog.l1-5.ephec-ti.be` | CNAME → www.l1-5.ephec-ti.be |
| `ping -c 3 www.l1-5.ephec-ti.be` | Réponse de 91.134.138.185 |
| `docker logs -f tp5-web-1` | Champ [host] visible dans les logs |
  
---
 
# 2. Site web dynamique
 
## 2.1 Architecture
 
Le site dynamique repose sur trois composants communiquant entre eux via le réseau interne Docker :
 
| Container | Rôle | Image | Port interne |
|---|---|---|---|
| tp5-web-1 | Serveur web nginx | nginx:latest (custom) | 80 |
| tp5-php-1 | Interpréteur PHP-FPM | php:8.3-fpm (custom) | 9000 |
| tp5-db-1 | Base de données MariaDB | mariadb:latest | 3306 |
 
nginx ne peut pas exécuter du PHP directement. Il délègue les requêtes `*.php` au container php-fpm via le protocole **FastCGI**. PHP-FPM se connecte ensuite à MariaDB pour récupérer les données :
 
```
Navigateur → nginx (port 80)
                 └── *.php → FastCGI → php-fpm (port 9000)
                                            └── mysqli → MariaDB (port 3306)
```
 
## 2.2 Dockerfile PHP
 
Le Dockerfile du container PHP installe l'extension `mysqli` nécessaire pour se connecter à MariaDB :
 
```dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
```
 
## 2.3 Script PHP — products.php
 
Le script `products.php` se connecte à MariaDB (référencée par son nom de service Docker `db`) et affiche le catalogue WoodyToys :
 
```php
<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = 'db';          // nom du service dans docker-compose
$connect = mysqli_connect($dbhost, $dbuser, $dbpass)
    or die("Impossible de se connecter à '$dbhost'");
mysqli_select_db($connect, $dbname)
    or die("Base de données '$dbname' introuvable");
$result = mysqli_query($connect,
    "SELECT id, product_name, product_price FROM products");
?>
```
 
L'utilisation du nom de service `db` (plutôt qu'une adresse IP) est rendue possible par la résolution DNS interne de Docker Compose.
 
## 2.4 Base de données — woodytoys.sql
 
Le fichier `woodytoys.sql` initialise la base de données au premier démarrage du container MariaDB :
 
```sql
USE woodytoys;
CREATE TABLE products (
    id mediumint(8) unsigned NOT NULL auto_increment,
    product_name varchar(255) default NULL,
    product_price varchar(255) default NULL,
    PRIMARY KEY (id)
) AUTO_INCREMENT=1;
 
INSERT INTO products (product_name, product_price) VALUES
    ("Set de 100 cubes multicolores", "50"),
    ("Yoyo", "10"),
    ("Circuit de billes", "75"),
    ("Arc à flèches", "20"),
    ("Maison de poupées", "150");
```
 
## 2.5 Docker Compose
 
Le fichier `docker-compose.yaml` orchestre les trois containers, gère leurs dépendances et leurs volumes :
 
```yaml
services:
  web:
    build: ./web
    ports:
      - "80:80"
    volumes:
      - ./html:/var/www/html
    depends_on:
      - php
      - db
 
  php:
    build: ./php
    volumes:
      - ./html/www:/var/www/html/www
 
  db:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
```
 
Points clés du Compose :
 
- Les services se trouvent sur le même réseau Docker interne (`tp5_default`) et se référencent par leur nom de service.
- `depends_on` garantit que `db` et `php` démarrent avant `web`.
- Le fichier `woodytoys.sql` est placé dans `docker-entrypoint-initdb.d/` pour être exécuté automatiquement au premier démarrage de MariaDB.
- Les volumes montés permettent de modifier les fichiers HTML sans reconstruire l'image.
 
## 2.6 Procédure de validation
 
### Scénario 1 — Disponibilité du service web
 
| Test | Commande | Résultat attendu |
|---|---|---|
| Site www accessible | `curl http://www.l1-5.ephec-ti.be` | Page d'accueil HTML |
| Site blog accessible | `curl http://blog.l1-5.ephec-ti.be` | Page blog HTML |
| Containers actifs | `docker compose ps` | web, php, db Up |
 
### Scénario 2 — Connexion PHP → MariaDB
 
| Test | Commande | Résultat attendu |
|---|---|---|
| Page catalogue accessible | `curl http://www.l1-5.ephec-ti.be/products.php` | Tableau HTML avec 5 produits |
| Pas d'erreur PHP | `docker logs tp5-php-1` | Aucune erreur mysqli |
| DB répond | `docker exec tp5-db-1 mysql -uroot -pmypass -e 'SELECT * FROM woodytoys.products'` | 5 lignes retournées |
 
### Scénario 3 — Logs avec identification du virtual host
 
| Test | Commande | Résultat attendu |
|---|---|---|
| Format log personnalisé | `docker logs -f tp5-web-1` | Champ [host] présent dans chaque ligne |
| Distinction www/blog | Requêtes sur les deux sites | `[www.*]` et `[blog.*]` dans les logs |
 
## 2.7 Résultats de validation
 
| Scénario | Observation |
|---|---|
| Site www | Page d'accueil Groupe L1-5 retournée |
| Site blog | Page Blog WoodyToys retournée |
| Catalogue PHP/DB | 5 produits WoodyToys affichés |
| Logs virtual host | Champ [host] distingue www et blog |
| Docker Compose | 3 containers Up sur tp5_default |

## 2.8 Commandes de déploiement
 
```bash
# Démarrer le container DNS (depuis ~/dns_TP4)
docker run -d --name dns -p 53:53/tcp -p 53:53/udp dns-l1-5
 
# Déployer le service web (depuis ~/TP5)
docker compose up -d --build
 
# Vérifier les logs nginx
docker logs -f tp5-web-1
 
# Tests d'accès
curl http://www.l1-5.ephec-ti.be
curl http://www.l1-5.ephec-ti.be/products.php
curl http://blog.l1-5.ephec-ti.be
```