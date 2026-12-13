---
title: 'My Personal Work — Chapter 7: Server Foundations & Hardening'
description: 'The groundwork before any app went live: LAMP stack, WordPress, MySQL hardening, TLS, and SSH hardening with a non-default port and mosh.'
pubDate: 'Dec 13 2026'
---

Before any of the apps in this series existed, the server itself needed a
foundation: a basic LAMP stack, a locked-down firewall, TLS certificates, and
hardened SSH access. This chapter is the "plumbing" behind everything else.

### LAMP stack + WordPress
```bash
sudo apt update
apt install apache2 -y
systemctl enable apache2
systemctl start apache2

sudo apt install mysql-server -y
sudo mysql_secure_installation

sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-xml \
  php-mbstring php-xmlrpc php-soap php-intl php-zip -y

cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
sudo mv wordpress /var/www/html/
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress
sudo cp /var/www/html/wordpress/wp-config-sample.php /var/www/html/wordpress/wp-config.php
sudo vim /var/www/html/wordpress/wp-config.php

sudo vim /etc/apache2/sites-available/wordpress.conf
sudo a2ensite wordpress.conf
sudo a2dissite 000-default.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Firewall
```bash
sudo ufw allow 'Apache Full'
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

### MySQL hardening
```bash
sudo mysql -u root -p
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
sudo ufw allow 3306/tcp
sudo ufw reload
```

### TLS with Let's Encrypt
```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache
```

### SSH hardening
Moved SSH off the default port and added keep-alive tooling for a flaky
mobile connection:
```bash
sudo vim ~/.ssh/authorized_keys
sudo vim /etc/ssh/sshd_config      # changed Port to 2222
sudo systemctl restart ssh
sudo lsof -iTCP -sTCP:LISTEN -P | grep 2222

ssh -p 2222 janardhana@localhost
sudo apt install mosh
mosh --ssh="ssh -p 2222" janardhana@localhost

ssh -C -o TCPKeepAlive=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=4 \
  -c aes128-ctr -p 2222 janardhana@localhost
echo "alias pi-ssh='ssh -C -o TCPKeepAlive=yes -o ServerAliveInterval=15 \
  -o ServerAliveCountMax=4 -c aes128-ctr -p 2222 janardhana@localhost'" >> ~/.zshrc
```

This groundwork — firewall rules, TLS, and a hardened SSH setup — is what
every later project (Listen Leaf, YourRadar API, the Zuul stack) was able to
build on top of without re-doing the basics each time.
