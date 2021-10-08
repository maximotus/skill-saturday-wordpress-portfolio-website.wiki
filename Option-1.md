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

# Anleitungen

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