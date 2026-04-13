#hiérarchie:
-dns_TP4
----named.conf
----Dockerfile
----zone
--------l1-5.zone

vérifier que le répertoire /etc/bind et /etc/bind/zone existe et le créer, sinon échec silencieux:
mkdir -p /etc/bind/zone
#################################################
#commande pour désassocier un conteneur du port 53 (systemd-resolve):
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved

#commande démarage d'un conteneur BIND sur l'image internetsystemsconsortium/bind9:9.18:
docker run -d --name="nom conteneur" -p 53:53/udp -p 53:53/tcp internetsystemsconsortium/bind9:9.18

#commande d'arrêt et de suppression du DNS
docker stop nom-dns && docker rm nom-dns

#commande de redémarage de systemd-resolve
sudo systemctl enable systemd-resolved
sudo systemctl start systemd-resolved

#commande de vérification:
resolvectl status
sudo netstat -nltpu
dig @localhost www.google.com -> à du installé dnsutils
#################################################
#named.conf contenu:

options {
        directory "/var/cache/bind";
        versions "not currently available";
        allow-query { any; };
        allow-query-cache { none; };
        recursion no;
};
zone "l1-5.ephec-ti.be." {
        type master;
        file "/etc/bind/zone/l1-5.zone";
        allow-transfer { none; };
        inline-signing yes;
        dnssec-policy default;
};
#################################################
#config du fichier zone/l1-5.zone

$TTL 86400
@ IN SOA ns.l1-5.ephec-ti.be. admin.l1-5.ephec-ti.be. (
        2026041102 ; Serial incrémenté
        3600
        1800
        604800
        86400 )

@ IN  NS  ns.l1-5.ephec-ti.be.

ns   IN A     91.134.138.185
www  IN A     91.134.138.185
api  IN A     91.134.138.185
blog IN CNAME www.l1-5.ephec-ti.be.
#################################################
#commande lancer un docker sur la config DNS de named.conf:

docker run -d --name=dns_TP4 -p 53:53/udp -p 53:53/tcp --mount type=bind,source=/home/aerts/dns_TP4/named.conf,target=/etc/bind/named.conf --mount type=bind,source=/home/aerts/dns_TP4/zone/l1-5.zone,target=/etc/bind/zone/l1-5.zone internetsystemsconsortium/bind9:9.18

#vérifier
dig @localhost www.google.com -> est refusé c'est normal
dig @localhost www.l1-5.ephec-ti.be -> NOERROR = c'est ok

#################################################
#créer un fichierDockerFile:
 
FROM internetsystemsconsortium/bind9:9.18
RUN mkdir -p /etc/bind/zone
ADD named.conf /etc/bind/named.conf ADD zone/l1-5.zone /etc/bind/zone/l1-5.zone
RUN chown -R bind:bind /etc/bind/
ENTRYPOINT ["/usr/sbin/named"] CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

#Ensuite:
docker build -t dns-l1-5 .
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp dns-l1-5
dig @localhost www.l1-5.ephec-ti.be
#################################################
#Tester que le RR a bien été implanté par la prof 2 réponse:
dig @ns110.ovh.net l1-5.ephec-ti.be

#################################################
#Changer le Dockerfile pour qu'il soit disponible en écriture:

FROM internetsystemsconsortium/bind9:9.18
RUN mkdir -p /etc/bind/zone
RUN mkdir -p /var/cache/bind && chown bind:bind /var/cache/bind
ADD named.conf /etc/bind/named.conf
ADD zone/l1-5.zone /etc/bind/zone/l1-5.zone
RUN chown -R bind:bind /etc/bind/
ENTRYPOINT ["/usr/sbin/named"]
CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]