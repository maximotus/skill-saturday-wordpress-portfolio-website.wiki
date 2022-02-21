# Übersicht

Eigenschaft | Wert
--- | ---
Zusammensetzung | lokaler Server (quasi wie ein Cloud-Server)
Anzahl Verträge | 0 (mit Cloud-Server und Domain wären es dann 2)
Vertragsart | keine
Kosten | 0€
Vorteile | volle Kontrolle, vielseitig nutzbar
Nachteile | unnötig viel Kontrolle, viel manuelle Arbeit, relativ teuer (bei Deployment in die Cloud)
Empfehlung | Nein

# Aufgesetzte WordPress-Instanzen

Max:
* http://raspberrypi.local:3300/ siehe Passwortmanager
* http://raspberrypi.local:3400/ siehe Passwortmanager
* http://raspberrypi.local:3003/ wpdbuser3
* http://raspberrypi.local:3004/ wpdbuser4
* http://raspberrypi.local:3005/ wpdbuser5
* http://raspberrypi.local:3006/ wpdbuser6
* http://raspberrypi.local:3007/ wpdbuser7
* http://raspberrypi.local:3008/ wpdbuser8
* http://raspberrypi.local:3009/ wpdbuser9
* http://raspberrypi.local:3010/ wpdbuser10 - Darius & Martina

Thomas:
* http://thomasraspberry:8001
* http://thomasraspberry:8002
* http://thomasraspberry:8003
* http://thomasraspberry:8004
* http://thomasraspberry:8005
* http://thomasraspberry:8006
* http://thomasraspberry:8007 - Thomas
* http://thomasraspberry:8008 - Vincent

# Anleitung

Diese Anleitung ist ausschließlich für Ubuntu / Debian (Raspberry OS geht auch!) Systeme.

## Installation auf Server

Es müssen alle Programme des WordPress-Stacks installiert werden, diese sind:
* Apache oder Nginx
* MySQL (hier über MariaDB)
* PHP 8.0

Anweisungen:
1. Installiere Nginx:
    ```
    sudo apt-get purge apache 2
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install nginx
    sudo apt-get install nginx-full
    ```
    Falls du den Port ändern möchtest:
    ```
    sudo nano /etc/nginx/sites-enabled/default
    
    listen 42 default_server;
    listen [::]:42 default_server;
    ```
2. Installiere MariaDB:
    ```
    sudo apt install mariadb-server
    sudo apt install mariadb-client
    
    sudo systemctl stop mariadb.service
    sudo systemctl start mariadb.service
    sudo systemctl enable mariadb.service
    
    sudo mysql_secure_installation
    
    sudo mysql -u root -p
    ```
3. Installiere PHP 8.0:
    ```
    sudo apt install apt-transport-https lsb-release ca-certificates wget -y
    sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg 
    sudo sh -c 'echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list'
    sudo apt update
    
    sudo apt install php8.0-fpm php8.0-common php8.0-mysql php8.0-gmp php8.0-curl php8.0-intl php8.0-mbstring php8.0-xmlrpc php8.0-gd php8.0-xml php8.0-cli php8.0-zip
    
    sudo systemctl stop php8.0-fpm
    sudo systemctl start php8.0-fpm
    sudo systemctl enable php8.0-fpm
    ```
4. Konfiguriere PHP 8.0:
    ```
    sudo nano /etc/php/8.0/fpm/php.ini
    
    file_uploads = On
    allow_url_fopen = On
    short_open_tag = On
    memory_limit = 256M
    cgi.fix_pathinfo = 0
    upload_max_filesize = 100M
    max_execution_time = 360
    date.timezone = America/Chicago
    ```
5. Erstelle die Datenbank(en) für WordPress:
    ```
    sudo mysql -u root -p
    CREATE DATABASE <DATABASE-NAME>;
    CREATE USER '<USER-NAME>'@'localhost' IDENTIFIED BY '<PASSWORD>';
    GRANT ALL ON <DATABASE-NAME>.* TO '<USER-NAME>'@'localhost' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    EXIT;
    ```
6. Downloade WordPress:
    ```
    cd /tmp
    wget https://wordpress.org/latest.tar.gz
    tar -xvzf latest.tar.gz
    sudo mv wordpress /var/www/wordpress
    
    sudo chown -R www-data:www-data /var/www/wordpress/
    sudo chmod -R 755 /var/www/wordpress/
    ```
7. Konfiguriere Nginx für WordPress:
    ```
    sudo nano /etc/nginx/sites-available/wordpress.conf
    ```
    Kopiere folgendes in die neue Datei und denk daran, die richtigen Ports einzugeben:
    ```
    server {
        listen <PORT>;
        listen [::]:<PORT>;
        root /var/www/wordpress;
        index  index.php index.html index.htm;
        server_name  example.com www.example.com;
    
        client_max_body_size 100M;
        autoindex off;
        location / {
            try_files $uri $uri/ /index.php?$args;
        }
    
        location ~ \.php$ {
             include snippets/fastcgi-php.conf;
             fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
             fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
             include fastcgi_params;
        }
    }
    ```
    Durch mehrere solcher Dateien, z.B. `wordpress1.conf`, `wordpress2.conf`, ..., `wordpressN.conf`, können ganz einfach mehrere WordPress Instanzen über verschiedene Ports konfiguriert werden. Dafür muss dann selbstverständlich `root /var/www/wordpress1;` usw. angepasst werden.
    Jetzt muss noch der Server-Block für Nginx aktiviert werden:
    ```
    sudo ln -s /etc/nginx/sites-available/wordpress.conf /etc/nginx/sites-enabled/
    sudo systemctl restart nginx.service
    ```

## Weitere Quellen
* https://dev.to/on_stash/configure-nginx-to-host-multiple-subdomains-2g0b
* https://kinsta.com/de/blog/wp-config-php/
* https://linoxide.com/install-multiple-wordpress-nginx-ubuntu/
* https://websiteforstudents.com/how-to-install-wordpress-on-ubuntu-linux-with-nginx/