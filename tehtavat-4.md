Palvelinkäyttöjärjestelmät ja –arkkitehtuurit		Viikko 36-loppu
Harjoitus	

Tehtävä 1: Verkon rakentaminen
Tee 3. virtuaalikone ja tee kuvaa vastaava verkkotopologia siten, että verkkokonfiguraatiot on tehty asetustiedostoon. Toisin sanoen, verkkoasetukset ovat pysyvät.

Kytke keskimmäisestä koneesta reititys päälle ja testaa pingaamalla oman verkon toimivuus. Kokeilen siis pingata kaikki mahdolliset konbinaatiot omassa verkossa. Reunakoneiden välillä voit kokeilla myös optiota –R pingissä. Asenna reitittimeen Wireshark ja katso sillä mahdollisia virheviestejä/kyselyjä, jos verkko ei toimi. 
Tehtävä 2: Reititystaulut
Miltä näyttävät koneiden reititystaulut?
Tehtävä 3: Iptools2
Selvitä ip komennon manuaalisivujen tai Internetin välityksellä miten saat tehtyä seuraavat konfiguraatit? Testaa komentojesi toimivuus
	•	Verkkorajapinnan nostaminen ylös ja laskeminen alas
	•	Verkkorajapinnan konfiguraatioiden näyttäminen
	•	Reititystaulun tietojen näyttäminen
	•	IP-osoitteen lisääminen verkkorajapintaan
	•	IP-osoitteen tuhoaminen verkkorajapinnasta
	•	Yhdyskäytävän lisääminen
	•	Reitin tuhoaminen reititystaulusta 
Tehtävä 4: TCPDUMP

Käynnistä reitittimellä Tcpdump ohjelma (katso ohjeet tcpdumpin manuaalisivuilta) kuuntelemaan jompaa kumpaa sisäisen verkon rajapintaa. Laita sitten reunimmaiset koneet pingaamaan keskenään ja tulkitse tcpdumpin tuloste.
Tehtävä 5: MTR
Tutustu MTR työkaluun. Mitä sillä voi tehdä. Testaa sen toiminta.
Tehtävä 6: Yhdistetyn verkkokortin konfiguraatit
Etsi luennoissa annetusta lähteistä seuraavat asiat:
	•	Selvitä mikä on yhdistetyn verkkokortin oletus arvo parametrille miimon?
	•	Mitä tekevät moodit 1,3,5 ja 6?