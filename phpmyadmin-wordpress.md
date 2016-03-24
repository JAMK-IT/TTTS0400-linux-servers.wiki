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

    sudo apt-get install ca-certificates

    cd /var/www/html

    wget https://wordpress.org/latest.tar.gz

    tar -xzvf latest.tar.gz

    sudo mysql -p

    myslirivit

    käsin wpconfiggi koska ei skulaa muuten
