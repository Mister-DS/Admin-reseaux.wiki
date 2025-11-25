# SNMP

**Author** : Nathan Colson, Simon Dierickx and Arnaud Vandermeulen

**Date** : 24/11/2025


***

## Introduction 

The objective is to deploy a LibreNMS monitoring solution for a Proxmox infrastructure and demonstrate a deep understanding of SNMP protocols. This involves producing a step-by-step guide for beginners that synthesizes key concepts like OIDs, MIBs, and traffic analysis.


## Installation 
For the first step, is to install LibreNMS on our VM. Go on this website to have the doc [LibreNMS ](https://docs.librenms.org/Installation/Install-LibreNMS/)

On a voulu se connecter en ssh, cependant, il était pas installé. On a donc du repasser en root pour pouvoir ajouter le user de notre vm dans le groupe sudo via la commande `usermod -aG sudo <username>`. Cependant dans le root on avait un soucis on ne pouvais pas faire `sudo apt update`. On a du modifier les fichiers de configuration via cette commande `sudo nano /etc/apt/sources.list`. Dedans, il suffit de mettre en commentaire la ligne (`deb cdrom:[Debian GNU/Linux ...`) et de rajouter ces lignes dans le fichier : 

`deb http://deb.debian.org/debian trixie main contrib non-free-firmware
deb http://deb.debian.org/debian trixie-updates main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware`

Enregistrer et quitter

Une fois ça fait, on a du reboot la vm, puis une fois connecté, on a du installer ssh afin de pouvoir se connecter via les commandes 

`apt update
apt install openssh-server -y
systemctl start ssh
systemctl enable ssh
systemctl status ssh`


Une fois la commande faite, nous nous somme connecté en ssh au serveur en trouver l'ip en tapant `ip a` et en prenant l'ip de l'interface 18, et en tapant `ssh nom_utilisateur@ip_de_la_vm` et finir par entrer le mot de passe. 

Une fois dessus, on a du installer LibreNMS via cette commande 

`apt install acl ca-certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-command-runner python3-dotenv python3-pip python3-psutil python3-pymysql python3-redis python3-setuptools python3-systemd rrdtool snmp snmpd unzip wget whois`

2. étape suivante, est d'ajouter un utilisateur libreNMS via la commande : `useradd librenms -d /opt/librenms -M -r -s "$(which bash)"`
3. Installer LibreNMS : 

`cd /opt
git clone https://github.com/librenms/librenms.git`

4. Il faut ajouter les permissions avec ces commandes : 

`chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/`

5. Installer les dépendances PHP via cette commande : `sudo su - librenms`

6. Ensuite on a essayer de run le composer wrapper via ces commandes : 

`./scripts/composer_wrapper.php install --no-dev
exit`

Mais il est probable que ça ne fonctionne pas à cause du proxy, et il faut donc l'installer manuellement via ça : 

`wget https://getcomposer.org/composer-stable.phar
mv composer-stable.phar /usr/bin/composer
chmod +x /usr/bin/composer`

 
### Partie Time zone : 
On a configurer la partie pour la time zone. Elle garantit que l'heure des alertes et des graphiques correspond exactement à l'heure réelle des incidents pour permettre un dépannage efficace. Et pour ça, on a exécuté les commandes : 

`vi /etc/php/8.4/fpm/php.ini
vi /etc/php/8.4/cli/php.ini`

et configurer le système comme ceci : 

`timedatectl set-timezone Etc/UTC`


### Maria DB : 

On a mis en place Maria DB, pour commencer voici les commandes : 

`vi /etc/mysql/mariadb.conf.d/50-server.cnf`

ajouter : 

`innodb_file_per_table=1
lower_case_table_names=0`

restart maria db : 

`systemctl enable mariadb
systemctl restart mariadb`

start client : 

`mysql -u root`

créer votre première table : 

`CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit`

### Configuration PHP-FPM

1. `cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
vi /etc/php/8.4/fpm/pool.d/librenms.conf`

2. changer www en librenms 

`[librenms]`

3. changer le user et le group en librenms : 
`user = librenms
group = librenms`

4. changer pour un chemin unique 

`listen = /run/php-fpm-librenms.sock`

### Configuruer le serveur web 

1. Conteneur nginx : 

`vi /etc/nginx/sites-enabled/librenms.vhost`

2. ajouter la config suivante dans le server-name : 

`server {
 listen      80;
 server_name librenms.example.com;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}`

3. Supprimer et relancer : 

`rm /etc/nginx/sites-enabled/default
systemctl reload nginx
systemctl restart php8.4-fpm`

### SELinux
il n'est pas activé de base donc il faut l'activer nous même 

### Ajouter dans le firewall
Il n'est également pas autorisé sur le firewall, il faut donc l'activé.


ajouté les 2 hyperviseurs dans le dashboard via le bouton + 

<img width="1916" height="923" alt="image" src="https://github.com/user-attachments/assets/16d5b706-90fd-44d9-b250-31e65d1081b5" />




<img width="1598" height="740" alt="image" src="https://github.com/user-attachments/assets/431e8122-c825-45a9-a075-68096809a7cc" />

<img width="1663" height="942" alt="image" src="https://github.com/user-attachments/assets/9e221e4c-5136-414c-b676-e5fd0fb21d4a" />


Ensuite il fallait ajouter les 2 hyp, en cliquant sur add devices et en ajoutant leurs ip `10.22.0.253` et `10.22.0.252` 

Seul problème on a du modifier 1 fichier sur chaque hyp pour pouvoir faire la connexion avec libreNMS 

Voici le rappel rapide des étapes à faire sur hyps2202 :

    Connecte-toi dessus (SSH ou Console).

    Installe le service :

`apt install snmpd -y`

Configure le fichier :
```
nano /etc/snmp/snmpd.conf

    Change agentAddress pour écouter partout (udp:161,udp6:[::1]:161).

    Change rocommunity pour mettre public (sans restrictions).
``` 
Redémarre le service :

`systemctl restart snmpd`


<img width="1919" height="345" alt="image" src="https://github.com/user-attachments/assets/75e236d0-2dd6-441e-9ba6-d881c85dee4d" />
