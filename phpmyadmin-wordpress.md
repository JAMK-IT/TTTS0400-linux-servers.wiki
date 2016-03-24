# PhpMyAdmin & Wordpress

[PhpMyAdmin](https://www.phpmyadmin.net/) on webbihallintapaneeli mysql-tietokannoille. Tätä ei välttämättä edes tarvita WP:n kanssa mutta helpottaa kyllä esim tietokantojen importtaamista ja exporttaamista. Tarvitsee LAMP-ympäristön pohjalle.

[Wordpress](https://wordpress.org/) on julkaisujärjestelmä. Erittäin suosittu. Tarvitsee LAMP-ympäristön pohjalle.

_WordPress is used by 59.3% of all the websites whose content management system we know. This is 26.2% of all websites._

## PhpMyAdmin

Katsotaan millasia paketteja löytyy ja asennetaan:

    sudo apt-cache search phpmyadmin

    sudo apt-get install phpmyadmin

Tämän jälkeen mennään apache2 konffeihin, includetaan phpmyadminin generoima apachekonffi ja restartataan palvelu:

    sudo nano /etc/apache2/apache2.conf

    Include /etc/phpmyadmin/apache.conf

    sudo /etc/init.d/apache2 restart

Käytäänpä sitten katsomassa toimiiko phpmyadmin palvelimella: 192.168.sun.ip/phpmyadmin

## Wordpress

Avataan seuraava urli ja tarkistetaan mitä WP vaatii asennetuksi:

https://wordpress.org/about/requirements/

Wordpress vaatii apachen rewrite moduulin enabloiduksi:

    sudo a2enmod rewrite

    sudo /etc/init.d/apache2 restart

Avataan sitten itse asennusohjeet: https://codex.wordpress.org/Installing_WordPress#Detailed_Instructions  
Lataillaan wordpress wgetillä:

    (voi vaatia: sudo apt-get install ca-certificates)

    cd /var/www/html

    wget https://wordpress.org/latest.tar.gz

Sitten puretaan "tar-pallo":

    tar -xzvf latest.tar.gz

Sitten lähdetään tekemään uusi tietokanta Wordpressille. Tämän voisi tehdä helposti PhpMyAdminilla mutta tehdäänpä ihan SQL:llä:

    sudo mysql -p

    CREATE DATABASE databasename;

    GRANT ALL PRIVILEGES ON databasename.* TO "wordpressusername"@"hostname"
    IDENTIFIED BY "password";

    FLUSH PRIVILEGES;

    EXIT

Tämän jälkeen joudumme luomaan WP:lle konffit ja laittamaan sinne tietokannan tiedot.



    