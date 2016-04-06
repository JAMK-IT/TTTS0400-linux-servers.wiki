# Labra 2

Hae ghostilta labra64 tai labra32 image, tee uusi virtuaalikone, use excisting hard drive ja valitse lataamasi image. Laita bridged verkkokortti. Tunnukset wanhakunnon: user/user

# 1. SSH

- Asenna openssh-server
- Ota yhteys virtuaalikoneeseesi Windowsista käyttämällä Putty Tray (tai putty) ssh-ohjelmaa
 - Voit halutessasi tehdä loppulabran vaikka Puttyn läpi. Puttyllä voit pastea helposti rivejä (huom: Puttyn paste saattaa olla right-click :hankey:)

# 2. LAMP

- Asenna apache2
- Asenna mysql-server
- Asenna php5 ja php5-mysql

# 3. Logit

- Mene selaimella virtuaalikoneen ip:seen ja koita requestaa kissa.php
- Etsi nyt logeista merkintä tästä requestista, mistä kaikkialta merkintä löytyy?
- Muuta apachen konffeista logitasoksi crit, käy uusiksi requestaamassa kissa.php ja käy katsomassa tuleeko logeihin enää merkintää

# 4. Wordpress

- Asennetaan WP
- Tietokanta SQL:llällä
- Katotaa pyöriikö