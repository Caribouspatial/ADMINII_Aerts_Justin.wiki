ssh debian@91.134.138.185

sudo apt update && sudo apt upgrade
sudo adduser aerts
sudo mkdir -p /home/aerts/.ssh
sudo touch /home/aerts/.ssh/authorized_keys
sudo chown -R aerts:aerts /home/aerts/.ssh
sudo chmod 700 /home/aerts/.ssh
sudo chmod 600 /home/aerts/.ssh/authorized_keys 
sudo usermod -aG sudo aerts
sudo usermod -aG docker aerts
groups aerts
sudo nano /home/aerts/.ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHiMV6cjIac18u2UVQoR+tzEeOGBZBwsaj7iTzphXZp6 user@Lenovo-JNJ
#######################
#Assure-toi que dans/etc/ssh/sshd_config :

Port 54321
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication yes        # encore actif pour tester
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
ClientAliveInterval 120          #évite la déconnexion pour inactivité au bout de 6 min (120sec*3)
ClientAliveCountMax 3

sudo systemctl restart sshd
########################
sudo nano /lib/systemd/system/ssh.socket

[Socket]
ListenStream=54321
Accept=no
########################
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh
sudo systemctl restart sshd
########################
sudo apt install fail2ban

sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
# A mettre sous [Default]
bantime  = 1h
maxretry = 3
enabled = false
# A mettre sous [sshd]
nabled = true
port = 54321
filter = sshd
########################
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
######################## problème fail2ban avec IPV6
sudo nano /etc/ssh/sshd_config
PasswordAuthentication no
########################
sudo sshd -t
sudo systemctl restart sshd
########################
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 54321/tcp
# Autoriser les réponses aux connexions initiées par le VPS
# (trafic établi et lié, TCP et UDP)
sudo ufw allow in on eth0 proto tcp to any port 54321
sudo ufw allow related,established
# DNS en sortie (UDP port 53, nécessaire pour la résolution de noms)
sudo ufw allow out 53/udp
sudo ufw allow in 53/udp
# NTP en sortie (UDP port 123, nécessaire pour la synchronisation de l'heure)
sudo ufw allow out 123/udp
# HTTP/HTTPS en sortie (mises à jour, apt, curl, etc.)
sudo ufw allow out 80/tcp
sudo ufw allow out 443/tcp
sudo ufw enable
sudo ufw status verbose
