# 1.

**KUVA**

Make (or clone) a third virtual machine. Then make a network topology for your virtual machines as in the picture above. Make the network configurations in a config file so that the changes will stay.

Enable the routing for the machine in the middle and test the network with ping command. Ping all the possible combinations. You can also try the option -R for the outermost machines.

Install Wireshark on the router machine and see possible error messages if the network is not working.

# 2. Reititystaulut
Miltä näyttävät koneiden reititystaulut?

# 3. Iptools2
Selvitä ip komennon manuaalisivujen tai Internetin välityksellä miten saat tehtyä seuraavat konfiguraatit? Testaa komentojesi toimivuus
	•	Verkkorajapinnan nostaminen ylös ja laskeminen alas
	•	Verkkorajapinnan konfiguraatioiden näyttäminen
	•	Reititystaulun tietojen näyttäminen
	•	IP-osoitteen lisääminen verkkorajapintaan
	•	IP-osoitteen tuhoaminen verkkorajapinnasta
	•	Yhdyskäytävän lisääminen
	•	Reitin tuhoaminen reititystaulusta 

# 4. TCPDUMP

Käynnistä reitittimellä Tcpdump ohjelma (katso ohjeet tcpdumpin manuaalisivuilta) kuuntelemaan jompaa kumpaa sisäisen verkon rajapintaa. Laita sitten reunimmaiset koneet pingaamaan keskenään ja tulkitse tcpdumpin tuloste.

# 5. MTR

Tutustu MTR työkaluun. Mitä sillä voi tehdä. Testaa sen toiminta.

# 6. Yhdistetyn verkkokortin konfiguraatit

Etsi luennoissa annetusta lähteistä seuraavat asiat:
	•	Selvitä mikä on yhdistetyn verkkokortin oletus arvo parametrille miimon?
	•	Mitä tekevät moodit 1,3,5 ja 6?