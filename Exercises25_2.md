Lue läpi [ARP/RARP/DHCP](https://www.dropbox.com/s/zqlzv5hrxub6rph/ARP-RARP-DHCP-theory.pdf?dl=0) sekä [DNS](https://www.dropbox.com/s/zkrr77wa2dvi9tv/DNS-theory.pdf?dl=0) teoriaslaidit. Perusperiaatteet pitää tietää kokeessa. ( **Löytyy myös ghostilta!**). Jos teet labraa nyt niin lue  omalla ajallasi slaidit, tarkista arp-taulun peruskomennot sekä konfiguroi DHCP routterillesi niin että vm1 ja vm2 saavat dhcp:lla dynaamisesti ip:n.

Tee logeihin liittyen seuraavat tehtävät:

## Tehtävä 1 

Mitä log-tiedostoja on Debianissa oletuksena?

## Tehtävä 2

Selvitä logien prioriteettien erot?

## Tehtävä 3

Mistä palveluista ja minkälaisia tietoja (prioriteetti) kerätään ja mihin tiedostoon Debianissa?

## Tehtävä 4

Ohjaa kaikki daemonien tuottamat log-tiedot daemon.log tiedostoon. Käynnistä DHCP-palvelin uudestaan ja tarkista, että logit tulevat kyseiseen tiedostoon. Muuta daemonien tuottaamaa log-tiedostoa siten, että vain warn- ja info-prioriteetilla tuleva tieto tulee tiedostoon. 