# VMWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on myös mahdollisuus tallentaa 
virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest) se liitetään johonkin kolmesta VMWaren vakioverkosta. Oletukena uusi kone luodaan 
NAT-verkkoon (Network Address Translation). Siinä virtaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että Nat-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun Vm liikennöi internettiin, VMWaren NAT-plavelin vaihtaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla reittittimenä todelliseen lähiverkkoon. 



![Untitled Diagram drawio](https://github.com/Sandrowue/VMWare-verkot/assets/71585959/485843ac-3e3e-410e-b299-ab4acfbf990a)

## Aiheeseen liittyvät linkit:
https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki


### DHCP-palvelin
DHCP (Dynamic Host Configuration Protocol) on palvelu jo protokolla määritys siitä, miten tietokone saa automaattisesti toimivat IP-asetukset. VMWaren DHCP jakaa virtuaalikoneille osoitteita väliltä 192.168.196.128 - 192.168.196.250. Verkkopeitteenä (net mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoitteesta kuuluu verkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodossa `11111111` kertoo, että vastaavot osoitteen 8 bittiä (octet) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa osoitteesta on viimeinen oketti `128`. Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on vaihdellut 5 - 8 bittiin. Koneelle ei voi koskaan antaa osoitetta, jonka koneosa on ´0´ tai ´255´. IP-osoitetta, jossa kaikki koneosan bitit olisivat `1`-bittejä ei voi myöskään antaa koneelle. NAT- verkossa osoite `192.168.196.255` on varattu sanomien (pakettien) lähettämiseen verkon kaikille koneille. Osoitetta kutsutaan suunnatuksi levitysosoitteeksi (directed broadcast address). 
IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast address) jolla paketin voi lähettää kaikkien verkkojen kaikille koneille.
Jokaisen reitittimen ja palomuurin tehtävä on suodattaa nämä yleslevitysosoitteella varastetut paketit.

Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein), vaan jakamine voidaan tehdä vapaasti 2- 30 bittiä. Tällöin puhutaan ns. CIDR-merkinnästä (Classless Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko-osan kuuluvien bittien määrän perusteella, virtuaalikoneemme tapauksessa se olisi `192.168.196.128/24`.

DHCP-palvelin antaa koneille, joilla ei ole kiinteästi määriteltyjä Ip-asetuksia, tarvittavat tiedot lähiverkko- ja internetliikennettä varten. Perustiedot ovat:

* IP-osoite
* siihen liittyvä verkkopeite
* lähimmän reitittimen (default gateway, oletusyhdyskäytävä), jonka kautta pääsee omasta lähiverkosta ulos, IP-osoite
* Nimipalvelimen (DNS), josta saadaan tieto kohdekoneen nimeä vastaavasta IP-osoitteesta, IP-osoite
* muita tietoja, kuten toimialueen (domain) nimen ja asetusten maksimikäyttöajan

DHCP-palvelin antaa asetukset aina määräajaksi käyttöön. Kun puolet määräajasta on kulunut, DHCP-asiakas pyytää jatkoaikaa. Jos palvelimen asetuksia ei ole muutettu, se myöntää lisää käyttöaikaa. Jos muutoksia on tehty, asiakas joutuu pyytämään itselleen uudet asetukset.

### IP-osoitteet ja verkkopeitteet

Esimerkkejä verkkopeittestä:
| IP-osoite | Perinteinen maski | CIDR-maski | Verkko-osa (net) | Kone-osa (host) | Max konemäärä / verkko
|---|---|---|---|---|---|
192.168.196.128 | 255.255.255.0 | 24 | 192.168.196. | 128 | 254
172.16.184.250 | 255.255.0.0 | 16 | 172.16 | 184.250 | 65534
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 miljoonaa

### luokalliset ja luokattomat osoitteet
Alunperin verkkopeitettä ei tarvittu, vaan IP-osoitteen ensimmäisestä oktetista voitiin päätellä verkko- ja koneosien välinen raja.
Kyseessä ovat ns. luokalliset osoitteet (class based addressing scheme).

* A-luokka 1 - 127 16 miloonaa konetta / verkko järjetön määrä yhteen verkkoon
* B-luokka 128 - 191, 65 tuhatta konetta / verkko, edelleen liian suuri määrä koneita yhteen verkkoon
* C-luokka 192 - 223, 254 konetta / verrko, useimille suuryrityksille liian pieni
* D-luokka 224 - 239, ryhmälähetysosoitteet (multicast group)
* E-luokka 240 - 255, kekeilut ja kehitysprojektit (experimental)

😃 Ja ymmärsivät aikoinaan varat oman koneen sisäiseen liikenteeseen viimeisen A-luokan. Windows-koneiden reititystaulussa ohjataan kaikki 127-alkuisiin osoitteisiin liikenteen yhteen **loopback**-osoitteeseen `127.0.0.1` eli vedettiin 16 miljoonaa osoitetta kankkulakaivoon. 

Jos verkko- ja kone osan raja on muodostettu muuten kuin 8 bitin välein, kyseessä on luokaton osoite. Esimerkiksi voimme yhdistää kaksi peräkkäistä C-luokan osoitersarjaa yhdeksi n. 500 koneen verkoksi muuttamalla maskia:

Alkuperäiset C-luokat 192.168.2.0/24 ja 192.168.3.0/24 voidaan yhdistää verkoksi 192.168.2.0/23. Desimaalimaskiksi tulisi tässä tapauksessa 255.255.254.0. Verkon osoite olisi nyt 192.168.2.0 ja levitysosoite 192.168.3.255. Joissakin ohjelmistoissa ei kuitenkaan voi käyttää osoitteita 192.168.2.255 tai 192.168.3.0, vaikka ne ovat standardin mukaisest toimivia osoitteita. 

Toinen tyypillinen tilanne on minimikokoisin verkon luominen kodin ja operaattorien välille. Siinä on 4 osoitetta: verkon osoite, verkon levitysosoite sekä osoite ADSL-reitittimella ja sen vastinparille operaattorin päätekeskuksessa. CIDR-maski on `/30` ja desimaalimaski 255.255.255.252. Todellisuudessa sekä osoite että maski ovat 32-bittisiä binäärilukuja. Maskissa oleva 1-bitti kertoo, että vastaava bitti osoitteesta kuluu osoitteen verkko-osaan, 0-bitti taaas kertoo sen kuuluvan koneosaan.

Esim. `/30` tai `255.255.255.252` maski on todellisuudessa `11111111111111111111111111111100`. Maskissa ei voi koskaan oll nollia ykkösten välissä, eikä viimeinen bitti voi olla 1.

### Yksityiset ja julkiset osoitteet
Yksityisiä (private, intranet) osoitteita ei omista kukaan, vaan kaikki halukkaat voivat käyttää niitä omien sisäisten verkkojensa laitteissa. Tästä syystä niillä ei voi suoraan käydä internet-liikennettä, vaan ve on vaihdettava NAT-palvelussa julkisiksi IP-osoitteiksi (public, internet). Julkiset IP-osoitteet on ostettava ja rekisteröitävä niitä käyttäville organisaatioille. Myös yksityishenkilö voi ostaa itselleen osoitteen. Käytännössä yksiyishenkilö käyttää oman operaattorinsa julkista IP-osoitetta. Se voi olla muuttumaton (kiinteä, static) tai muuttuva. (dynaaminen), jolloin se saadaan operaattorin DHCP-palvelimelta.

Yksityiset osoitteet:
* A-luokka 10.0.0.0 (1 kpl à 16 miljoonaa konetta)
* B-luokat 172.16.0.0/16 - 172.31.0.0/16 (16 kpl à 65 000 konetta)
* C-luokat 192.168.0.0/24 - 192.168.255.0/24 (256kpl à 250 konetta)

### DNS-palvelin
Domain Name Services on koko internetin kattava hajautettu tietokanta, josta löytyvät koneiden nimet ja niitä vastaavat IP-osoitteet. Jokaisessa internettiin näkyvällä verkolla pitää olla DNS-palvelin, joka tuntee tämän verkon koneiden nimet ja IP-osoitteet. DNS-palvelimen ei tarvitse olla fyysisesti samassa verkossa, vaan sen voi ostaa palveluna omalta operaattorilta. Yleensä organisaatiot asentavat DNS-palvelimen myös sisäisiin verkkoihinsa, joiden ei haluta näkyvän internettiin. Tähän tarkoitukseen luodaan verkkotyyppi, joka ei sisälly internetin hierarkiaan, esim. `.intra` tai `.local`.

#### Domain-nimet
Internetissä käytetään ns. hierarkkisia nimiä, jotka nimeävät yleensä koneen, omistavan organisaation ja verkon tyypin.
Esim. `www.raseko.fi` DNS nimessä www on koneen nimi, raseko on orgaisaation nimi, ja verkon tyyppi on kansallinen (Suomalainen) verkko. Nimi voidaan muodostaa myös pidemmäksi, esim. `www.europe.bigcompany.com`, jossa on mukana organisaatioyksikkö (OU) europe tai lyhyemmäksi esim. `www.fi`, jossa on vain organisaatio (www) ja verkon tyyppi. Koneet rekisteröidään omaan DNS-palvelimeen osoitetietueina (A-record IPv4:ssä AAAA-record IPv6:ssä). A-tietue näyttää seuraavalta `postgres1 IN A 192.168.196.10` tietue sijaitsee tietokannassa vyöhykkeessä (zone) `tivi20oa.intra`. Tällä rakenteella voidaan selvittää koneen `postgres.electricity.intra` IP-osoite.

### NAT-palvelin

NAT-palvelin muuttaa lähiverkon sisällä käytettävät yksiyiset IP-osoitteet julkisiksi IP-osoitteiksi silloin, kun lähiverkosta liikennöidään internettiin. Monissa organisaatioissa palvelua käytetään myös omien sisäisten lähiverkkojen välillä liikennöitäessä. Palvelua käytetään IPv4 osoitteiden kanssa, koska niitä ei riitä enää kaikille maailman internettiin liitetyille koneille. IPv6, jossa osoitteesa on 128 bittiä, ei käytä NAT-palvelua.
![Kotiverkko](https://github.com/Sandrowue/VMWare-verkot/assets/71585959/59ee2448-deba-408c-b37c-cd7ebb7c3b9d)
Edellisessä kuvassa on tyypillisen kodin tai pienyrityksen verkko. Tietokoneissa käytetään intranet-osoitteita. (ADSL-)reitittimessä on operaattorilta saatu julkinen IP-osoite. Kun työasema lähettää dataa internettiin lähettäjän IP-osoitteen tilalle pannaan reitittimen julkinen IP-osoite. Laitteiden NAT-palvelu on oikeasti NAPT(Network Address and Port Translation) tai PAT-prosessi (Port Address Taranslation).

### Aiheeseen liittyvät linkit:
https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki

# Verkkoasetusten muuttaminen WMWaressa
VMWare Workstation -ohjelmat Edit-valikosta löytyvällä **Network Editor**-työkalulla kannattaa muuttaa oman tietokoneen verkot samoiksi kuin koulussa. Silloin kopioidut virtuaalikoneet toimivat ilman asetusmuutoksia. Koulun verkot ilmenevät seuraavasta kuvasta.

![kuva](https://github.com/Sandrowue/VMWare-verkot/assets/71585959/3ddd31c6-05a3-4417-afae-d3f76d6d7eab)

Ikkunasta näkyvät käytössä olevat verkot:
* VMnet0 Bridged: virtuaalikone liittyy suoraan oikeaan lähiverkkoon. Jos siinä on DHCP-palvelin virtuaalikone saa siltä asetukset.
* VMNet1 HostOnly: virtuaalikoneet voivat liikennöidä keskenään sekä todellisen tietokoneen kanssa, ei internet-yhteyttä.
* VMNet8 NAT: Kuten edellinen, mutta internetyhteys NAT-palvelimen kautta.



![kuva](https://github.com/Sandrowue/VMWare-verkot/assets/71585959/df11cb5e-77cf-456a-84cb-676e594829e0)
