# LAMP & SFTP

## LAMP

### Yleisesti

LAMP-termillä tarkoitetaan palvelustäkkiä. Tulee sanoista: Linux, Apache, Mysql ja PHP.

**Linux** on alusta minkä päällä Apache, Mysql ja PHP tässä tapauksessa pyörii. Se voi olla myös UNIX tai vaikka Windows (wamp)

**Apache** on http-serveri. Erittäin yleinen verkossa. Vaihtoehtona esim nginx.

**Mysql** on tietokantapalvelin, myös erittäin yleinen verkosssa ja useat palvelut nojaa siihen. Nykyään paljon myös ns. no-sql tietokantoja jotka ei tätä palvelua tarvitse.

**PHP** on ohjelmointikieli jota todella moni palvelimella pyörivä palvelu tarvitsee.

LAMP on siis "pino" teknologiaa joita erittäin iso osa tyypillisistä verkkopalveluista tarvitsee toimiakseen. Siksi LAMP:in asennus sekä konfigurointi on tärkeää osata.

Lisätietoa:
- [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle))
- [Apache](https://httpd.apache.org/)
- [Mysql](http://dev.mysql.com/doc/)
- [PHP](http://php.net/)

### Asennus ja konffaus

**Apache**

Aloitetaan asennus Apachesta. Käytämme uusinta versiota jonka saamme asennettua seuraavalla komennolla.

    sudo apt-get install apache2

Nyt Apache2 on asennettu. Se käynnistyy ja toimii suoraan. Voimme testata sitä heti. Otetaan selville virtuaalikoneen ip-osoite:

    sudo ifconfig eth0

Jos verkkokorttityyppinä on bridged, pystymme katsomaan host-koneemme selaimella toimiiko palvelu:

![](http://i.imgur.com/Od2hMFo.png)

Entäs apachen konffit? Ne löytyvät seuraavasta kansiosta:

    cd /etc/apache2

![](http://i.imgur.com/iyVTJDn.png)

Tutki apachen konffeja tiedostoista itse lukien sekä vaikka täältä: https://www.digitalocean.com/community/tutorials/how-to-configure-the-apache-web-server-on-an-ubuntu-or-debian-vps

**Mysql**

Asennetaan mysql seuraavalla rivillä:

    sudo apt-get install mysql-server php5-mysql

Asennuksen aikana meidän kuuluu antaa mysql:lle root-salasana. Tämän jälkeen mysql pitää aktivoida seuraavalla rivillä:

    sudo mysql_install_db

Ja ajetaan vielä set-up scripti:

    sudo /usr/bin/mysql_secure_installation

Asetuksilla ei niin väliä, niitä voidaan muuttaa konffeista myöhemminkin. Voit laittaa vaikka ensimmäiseen N koska root-salasana jo löytyy ja loppuihin Y.

**PHP**

Then let's install php:

    sudo apt-get install php5

On hyvä tarkistaa apachen konffeista `/etc/apache2/mods-enabled/dir.conf` että index.php on luokiteltu directory indexien joukkoon.

![](http://i.imgur.com/W1B8jze.png)

Testataan vielä php:n toiminta. Mennään kansioon `/var/www/html` ja luodaan tiedosto `sudo nano info.php`, jonka sisään:

    <?php
        phpinfo();
    ?>

Nyt mennään selaimella omaan ip:hen ja laitetaan perään `/info.php`, pitäisi näyttää tältä:

![](http://i.imgur.com/mWEBRYh.png)

## SSH & SFTP

SSH on salattu verkkoprotokolla. https://en.wikipedia.org/wiki/Secure_Shell  
SFTP on SSH-salaukseen perustuva tiedostonsiirtoprotokolla. https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol

Aloitetaan asentamalla openssh-server

    sudo apt-get install openssh-server

Ssh:n konffit löytyvät `/etc/ssh/`

Kokeillaan ottaa toisella koneella yhteys ssh:lla. (toinen vm tai esim Putty Windowsissa)

    ssh user@yourip

Kokeillaan sen jälkeen ottaa yhteyttä sftp:llä (vaikka winscp). Onnistuuko?

Rajoitetaan sitten sftp-käyttäjien pääsy vain yhteiseen sftp-kansioon. Tehdään uusi group sftp käyttäjille, sekä tarvittavat kansiot:

    sudo addgroup sftpusers
    sudo mkdir sftp
    sudo chown root sftp
    sudo chmod go-w

Mennään ssh konffitiedostoon `/etc/ssh/sshd_config` kirjoittamaan alas seuraavat rivit:

    Match Group sftpusers
        ForceCommand internal-sftp
        ChrootDirectory /home/sftp

Restataan palvelu `sudo /etc/init.d/ssh restart`

Tämän jälkeen tehdään vielä yhteinen jakokansio:

    cd sftp
    sudo mkdir share
    sudo chmod share g+rw

Sitten restataan vielä kerran ja kokeillaan päästä palvelimelle esim. WinSCP:llä tai toisella virtuaalikoneella.