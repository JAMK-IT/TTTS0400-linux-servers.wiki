# PhpMyAdmin & Wordpress


## PhpMyAdmin

    sudo apt-cache search phpmyadmin

    sudo apt-get install phpmyadmin

    sudo nano /etc/apache2/apache2.conf

    sudo /etc/init.d/apache2 restart

goto yourip/phpmyadmin

## Wordpress

https://wordpress.org/about/requirements/

    sudo a2enmod rewrite

    sudo /etc/init.d/apache2 restart

https://codex.wordpress.org/Installing_WordPress#Detailed_Instructions

    sudo apt-get install ca-certificates (jos ei jo ole)

    cd /var/www/html

    wget https://wordpress.org/latest.tar.gz

    tar -xzvf latest.tar.gz

Sit mysliä

    sudo mysql -p

    CREATE DATABASE databasename;

    GRANT ALL PRIVILEGES ON databasename.* TO "wordpressusername"@"hostname"
    IDENTIFIED BY "password";

    FLUSH PRIVILEGES;

    EXIT

käsin wpconfiggi koska ei skulaa muuten



    