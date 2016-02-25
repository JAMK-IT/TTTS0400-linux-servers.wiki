Lue läpi ARP/RARP/DHCP sekä DNS teoriaslaidit (perusperiaatteet pitää tietää kokeessa. **Löytyy myös ghostilta!**). Jos teet labraa nyt niin tarkasta omalla ajallasi arp-taulu sekä konfiguroi DHCP routterillesi niin että vm1 ja vm2 saavat dhcp:lla dynaamisesti ip:n.

Tee logeihin liittyen seuraavat tehtävät:

## Tehtävä 1 

Mitä log-tiedostoja on Debianissa oletuksena?

## Tehtävä 2

Selvitä logien prioriteettien erot?

## Tehtävä 3

Mistä palveluista ja minkälaisia tietoja (prioriteetti) kerätään ja mihin tiedostoon Debianissa?

## Tehtävä 4

Ohjaa kaikki daemonien tuottamat log-tiedot daemon.log tiedostoon. Käynnistä DHCP-palvelin uudestaan ja tarkista, että logit tulevat kyseiseen tiedostoon. Muuta daemonien tuottaamaa log-tiedostoa siten, että vain warn- ja info-prioriteetilla tuleva tieto tulee tiedostoon. 