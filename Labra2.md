# Labra 2

Labratehtävät raportoidaan JAMK:in viralliseen raportointipohjaan (tai vastaavaan siistiin formaattiin). Raportoinnissa tulee käyttää sekä screenshotteja komennoista ja syötteistä että myös ihan kirjoitettua tekstiä. Kuvaile vähän mitä komento tekee, miksi käytät kyseisiä optioita, voisiko asian tehdä toisin jne. Tärkeintä on tuoda ilmi että ymmärtää asian. Kts. esimerkki alhaalta.

Kaikki materiaalit sekä internetlähteet on käytettävissä. Vieruskaverin kanssa keskustelukin on sallittu mutta vastauksien pitää olla yksilöllisiä ja kaikille pitää antaa työrauha. Opettaja voi antaa vinkkejä tarvittaessa jos jää pahasti jumiin tehtävään tai ei ymmärrä tehtävänantoa.

Dokumentti palautetaan Optimaan tunnin päätyttyä. Tehtävä arvioidaan hyväksytty/hylätty, mutta sitä saatetaan katsoa myös kurssin loppuarvosanaa antaessa.

# Tehtävät

Hae ghostilta labra64 tai labra32 image, tee uusi virtuaalikone, use excisting hard drive ja valitse lataamasi image. Laita bridged verkkokortti. Tunnukset wanhakunnon: user/user ja rootin passu: root66 Sudo-oikeudet löytyy.

Vanhojen matskujen lisäksi tarvitsette varmasti esim. Wordpressin dokumentaatioita. Niihin löytyy linkit suoraan matskuista!

**Dokumentoi asennuksien vaiheet hyvin ja testaa toimivuus. Opettajan tulee pystyä olemaan varma dokumentaation luettua että asiat oikeasti toimii!**

## 1. SSH

- Asenna openssh-server
- Ota yhteys virtuaalikoneeseesi Windowsista käyttämällä Putty Tray (tai putty) ssh-ohjelmaa
 - Voit halutessasi tehdä loppulabran vaikka Puttyn läpi. Puttyllä pasteeminen voi olla helpompaa. (huom: Puttyn paste saattaa olla right-click :hankey:)

## 2. LAMP

- Asenna apache2
- Asenna mysql-server
- Asenna php5 ja php5-mysql

## 3. Logit

- Mene selaimella virtuaalikoneen ip:seen ja koita requestaa kissa.php
- Etsi nyt apachen logeista merkintä tästä requestista, mistä kaikkialta merkintä löytyy? (joutunee mennä rootilla)
- Muuta apachen konffeista logitasoksi crit, käy requestaamassa koira.php ja käy katsomassa tuleeko logeihin enää merkintää

## 4. Wordpress

- Asennetaan Wordpress
- Tietokanta SQL:llällä
 - HUOM: vaihda oma dabatasename, username, hostiksi localhost ja oma passu! Tarkkana minkä rivin lopuksi puolipisteet ja minkä jälkeen vain enter. Opettaja voi auttaa tässä jos tulee ongelmia.
- Konfiguraation voi tehdä käsin wp-config-sample:sta tai autoconfiguraatiolla. (mikäli teet autokonfiguraatiolla niin käy tarkistamassa konffit kuitenkin vaikka nanolla!)
- Menkää selaimellanne omaip/wordpress ja asentakaa wp loppuun siihen asti että näette login-screenin