#init le swarm
docker swarm init
docker swarm join-token manager

#ouvrir les port suivant:
sudo ufw allow 2377/tcp  
sudo ufw allow 7946/tcp   
sudo ufw allow 7946/udp   
sudo ufw allow 4789/udp

#se joindre à un swarm comme manager ou worker:
docker swarm join --token SWMTKN-1-34c9pebeuibyzzzu96qmtegb39pvlzmrnvoopzkclfq34sublw-cp0exzt77lpbegfg5m1bdilsb 91.134.138.194:2377

#créer une image docker et la push
mdp docker: 5a9!!3yZa-nUcb:
docker build -t caribouspatial/admin-web-tp8:0.1 .
docker login -u caribouspatial
docker push caribouspatial/admin-web-tp8:0.1 .

#déployer un service docker:

docker service create --name web -p 8080:80 --replicas 2 caribouspatial/admin-web-tp8:0.1