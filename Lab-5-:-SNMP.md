# SNMP

**Author**: Nathan Colson, Simon Dierickx and Arnaud Vandermeulen

**Date**: 24/11/2025


***

## Introduction 

The objective is to deploy a LibreNMS monitoring solution for a Proxmox infrastructure and demonstrate a deep understanding of SNMP protocols. This involves producing a step-by-step guide for beginners that synthesizes key concepts like OIDs, MIBs, and traffic analysis.


## Installation 
For the first step, we need to install LibreNMS on our VM. Go to this website to access the documentation [[LibreNMS](https://docs.librenms.org/Installation/Install-LibreNMS/)](https://docs.librenms.org/Installation/Install-LibreNMS/)

We wanted to connect via SSH, however, it wasn't installed. So we had to switch back to root to be able to add our VM user to the sudo group using the command `usermod -aG sudo <username>`. However, in root we had an issue where we couldn't run `sudo apt update`. We had to modify the configuration files using this command `sudo nano /etc/apt/sources.list`. Inside, you just need to comment out the line (`deb cdrom:[Debian GNU/Linux ...`) and add these lines to the file:

`deb http://deb.debian.org/debian trixie main contrib non-free-firmware
deb http://deb.debian.org/debian trixie-updates main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware`

Save and exit

Once that was done, we had to reboot the VM, then once connected, we had to install SSH to be able to connect using the commands:

`apt update
apt install openssh-server -y
systemctl start ssh
systemctl enable ssh
systemctl status ssh`


Once the command was executed, we connected via SSH to the server by finding the IP by typing `ip a` and taking the IP of interface 18, and typing `ssh username@vm_ip` and finally entering the password.

Once there, we had to install LibreNMS using this command:

`apt install acl ca-certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-command-runner python3-dotenv python3-pip python3-psutil python3-pymysql python3-redis python3-setuptools python3-systemd rrdtool snmp snmpd unzip wget whois`

2. Next step is to add a LibreNMS user using the command: `useradd librenms -d /opt/librenms -M -r -s "$(which bash)"`
3. Install LibreNMS:

`cd /opt
git clone https://github.com/librenms/librenms.git`

4. You need to add the permissions with these commands:

`chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/`

5. Install PHP dependencies using this command: `sudo su - librenms`

6. Then we tried to run the composer wrapper using these commands:

`./scripts/composer_wrapper.php install --no-dev
exit`

But it's likely that it won't work because of the proxy, so you need to install it manually using this:

`wget https://getcomposer.org/composer-stable.phar
mv composer-stable.phar /usr/bin/composer
chmod +x /usr/bin/composer`

 
### Time zone section:
We configured the time zone section. It ensures that the time of alerts and graphs corresponds exactly to the actual time of incidents to allow for effective troubleshooting. To do this, we executed the commands:

`vi /etc/php/8.4/fpm/php.ini
vi /etc/php/8.4/cli/php.ini`

and configured the system like this:

`timedatectl set-timezone Etc/UTC`


### MariaDB:

We set up MariaDB. To start, here are the commands:

`vi /etc/mysql/mariadb.conf.d/50-server.cnf`

add:

`innodb_file_per_table=1
lower_case_table_names=0`

restart MariaDB:

`systemctl enable mariadb
systemctl restart mariadb`

start client:

`mysql -u root`

create your first table:

`CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit`

### PHP-FPM Configuration

1. `cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
vi /etc/php/8.4/fpm/pool.d/librenms.conf`

2. change www to librenms

`[librenms]`

3. change the user and group to librenms:
`user = librenms
group = librenms`

4. change to a unique path

`listen = /run/php-fpm-librenms.sock`

### Configure the web server

1. Nginx container:

`vi /etc/nginx/sites-enabled/librenms.vhost`

2. add the following config in the server-name:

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

3. Delete and restart:

`rm /etc/nginx/sites-enabled/default
systemctl reload nginx
systemctl restart php8.4-fpm`

### SELinux
it's not enabled by default so we need to enable it ourselves

### Add to the firewall
It's also not allowed in the firewall, so we need to enable it.


added the 2 hypervisors to the dashboard using the + button

<img width="1916" height="923" alt="image" src="https://github.com/user-attachments/assets/16d5b706-90fd-44d9-b250-31e65d1081b5" />




<img width="1598" height="740" alt="image" src="https://github.com/user-attachments/assets/431e8122-c825-45a9-a075-68096809a7cc" />

<img width="1663" height="942" alt="image" src="https://github.com/user-attachments/assets/9e221e4c-5136-414c-b676-e5fd0fb21d4a" />


Then we had to add the 2 hypervisors by clicking on add devices and adding their IPs `10.22.0.253` and `10.22.0.252`

Only problem was that we had to modify 1 file on each hypervisor to be able to make the connection with LibreNMS

Here's a quick reminder of the steps to do on hyps2202:

    Connect to it (SSH or Console).

    Install the service:

`apt install snmpd -y`

Configure the file:
```
nano /etc/snmp/snmpd.conf

    Change agentAddress to listen everywhere (udp:161,udp6:[::1]:161).

    Change rocommunity to set public (without restrictions).
```
Restart the service:

`systemctl restart snmpd`


<img width="1919" height="345" alt="image" src="https://github.com/user-attachments/assets/75e236d0-2dd6-441e-9ba6-d881c85dee4d" />