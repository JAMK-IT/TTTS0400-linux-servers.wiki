# Labratehtävät 1

## Ohjeet

Labratehtävät raportoidaan JAMK:in viralliseen raportointipohjaan (löytyykö?). Raportoinnissa tulee käyttää sekä screenshotteja komennoista ja syötteistä että myös ihan kirjoitettua tekstiä. Kuvaile vähän mitä komento tekee, miksi käytät kyseisiä optioita, voisiko asian tehdä toisin jne. Tärkeintä on tuoda ilmi että ymmärtää asian. Kts. esimerkki alhaalta.

Labranetin Ghost-palvelimelta (\\ghost\TEMP\TempNelipa) löytyy puhtaat debian-imaget sekä 64- että 32-bittiselle asennukselle. Sudo on esiasennettu ja konffattu käyttäjälle. Sisältää käyttäjän 'user' jonka salasanakin on 'user'. Rootin salasana on 'root66' jos sitä tarvitsee.

Kaikki materiaalit sekä internetlähteet on käytettävissä. Vieruskaverin kanssa keskustelukin on sallittu mutta kaikille pitää antaa työrauha. Opettaja voi antaa vinkkejä tarvittaessa jos jää pahasti jumiin tehtävään tai ei ymmärrä tehtävänantoa.

Dokumentti palautetaan Optimaan tunnin päätyttyä. Tehtävä arvioidaan hyväksytty/hylätty, mutta sitä saatetaan katsoa myös kurssin loppuarvosanaa antaessa; sitä varten lopussa on myös ei-pakollisia bonustehtäviä.

## Labratehtävät

Tehtäväsarjoille 1.-3. voi asentaa vaan geneerisen virtuaalikoneen.

### 1. Users & groups

- Lisää uudet käyttäjät 'jari', 'jari2' ja 'jari3'
 - Aseta heille salasanat
 - Miten/mistä löydät tietoa luomistasi käyttäjistä?
- Luo group nimeltä 'grouppi' ja lisää 'jari' kyseiseen grouppiin
- Lukitse käyttäjän 'jari2' lukitsemalla salasana, sekä aseta 'jari3' salasana vanhentuneeksi
 - Kokeile kirjautua näillä tunnuksilla ja palaa sitten takaisin user-tunnukselle, millä komennolla pääset näkemään kirjautumisyritykset?
- Mitä tekee komento 'chage -E' ja miten sitä käytetään?

### 2. Packet management (repositories, wget, dkpg)

- Selvitä mistä löytyy repositoriolista-tiedosto ja mitä se pitää sisällään
- Etsi apt:llä pakettia nimeltä 'cowsay'. Mitä paketteja löytyy?
 - Asenna se, testaa ja poista se
- Lataa nyt cowsay wgetillä: http://ftp.fi.debian.org/debian/pool/main/c/cowsay/cowsay_3.03+dfsg1-10_all.deb
- Asenna se dpkg:ta käyttäen
 - Testaa toimiiko ja poista paketti dpkg:llä
- Mitä tekee `dpkg -l` ja `dpkg -p`?

### 3. Services, runlevels

- Selvitä miten Debianin ajotasot eroaa toisistaan
- Tutki mitä palveluita löytyy ajotasolta 1.
- Asenna 'ssh', selvitä mikä on alin ajotaso millä se pyörii ja mikä on sen käynnistysprioriteetti

### 4. Networking, routing, NAT

Asenna 2 virtuaalikonetta ja nimeä ne VR ja VM. Anna VR:lle 2 verkkokorttia joista toinen bridged ja toinen internal. VM:lle yksi joka on internal. Esimerkkiä voit katsoa [täältä.](https://github.com/JAMK-IT/TTTS0400-linux-servers/wiki/network-exercise)

Konfiguroi koneet seuraavasti:

**VR:**  
ETH0: ip dhcp:llä  
ETH1: staattinen ip: 10.0.0.1, netmask: 255.255.255.0  

**VM:**  
ETH0: staattinen ip: 10.0.0.2, netmask: 255.255.255.0, gateway: 10.0.0.1

- Pingaile VM:llä VR:n ETH1 interfacea
- Konfiguroi routing päälle VR:ään
 - Pingaile VM:llä kumpaakin VR:n porttia ja tutki syötteitä
- Konfiguroi NAT päälle VR:ään
 - Kokeile pingata ulkoverkkoon VM:ltä, 8.8.8.8

### 5. Bonus-tehtäviä

- Selvitä aiemmin asennetun sshd prosessin prioriteetti ja vaihda sen nice-arvoksi 10
- 



## Esimerkkivastaus

**Selvitä mitä tekee komento 'chmod -R 755'**:

![](http://i.imgur.com/ii0g3vC.png)  
![](http://i.imgur.com/TZxCSbz.png)

Chmod-komennolla hallitaan kansion lukuoikeuksia (permissions). -R optio tekee käskystä rekursiivisen eli kaikki ala-kansiot saa samat oikeudet. 755 määrittää omistajalle luku, kirjoitus ja ajo-oikeudet. Group sekä muut käyttäjät saa vain luku ja ajo-oikeudet. Nämä tarkistettiin ls -la komennolla josta näemme oikeudet (rwxr-xr-x). 
