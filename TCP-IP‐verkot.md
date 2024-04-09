# TCP/IP-verkon periaate

![ApplicationFrameHost_muokattu](https://github.com/Sandrowue/Verkot/assets/71585959/8309b73d-5ff7-44b1-a50d-072af03299ff)

![TCP IP verkko drawio](https://github.com/Sandrowue/Verkot/assets/71585959/bc2eb41b-106b-4bd5-8e51-593dbe0b9030)


Kuvassa on kuvattu koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone on Windows 11 käyttöjärjestelmää käyttävä työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelimelta.

## DHCP-palvelu
Nykyaikaisissa koti- ja yritysverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol** -protokolla (DHCP) käyttavältä palvelimelta. Se antaa työasemille tyypillisesti seuraavat asetukset.

* IP-osoite
* IP-osoiteen verkko- ja koneosaan jakava verkkopeite (maski)
* Lähimmän reittitimen IP-osoite eli ns. oletusyhdyskäytävä (Default Gateway)
* Internet-nimipalvelinten (Domain Name Service, DNS) IP-osoitteet

Asetuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä lueteltut riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainostaan IPv4 osoitteita.

### DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHC DiscoveryP**-viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer**-viestillä, jossa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää viestin, jolla se tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement**-viestillä.

Työasema saa asetukset käyttöönsä vain määrä ajaksi (lease time) joka vaihtelee tyypillisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request -viestin. Jos palvelin vassta siihen DHCP Acknowledgement viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledged** -viestillä. Silloin vanhojen asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. 

## DNS-palvelu
Jokainen organisaatio vastaa palvelimiensa nimipalveluista. Yleisin nimipalvelu on Domain Name Service. Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastaavaa IP-osoitetta palvelimelta. Jos kysely koskee jonkin toisen organisaation laitetta, kysely välitetään eteenpäin, esim. oman operaattorin nimipalvelimelle (Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

![dna drawio](https://github.com/Sandrowue/Verkot/assets/71585959/24639e98-cba8-44d7-a7be-a2624476ea2b)

Internetissä tietokoneiden nimet ovat hierarkisia. Täydellisesti muodostuettu nimi (Fully Qualified Domain Name, FQDN) on muotoa
`kone.organisaatio.verkkotyyppi.`. Arkisessa käytössä jätetään viimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQDN-muodossa `www.raseko.fi.`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internettiin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operaattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu alias. Oikea nimi on `fi-rantala.seravo.com` jolle on luotu alias, jotta kone löytyy organisaation nimellä. Nykyisin nimien merkitys Internetissä on vähentynyt, koska koneet saavutetaan pääasiassa hakukoneiden, kuten Googlen avulla. Organisaation sisäisessä käytössä nimipalvelinten rooli on edelleen ensiarvoisen tärkeä. Tästä syystä sisäverkossa on yleensä vähintään kaksi DNS-nimipalvelinta.

## WINS-palvelu
Suuremmissa organisaatioissa saataa olla useita reitittimien erottamia lähiverkkoja, joissa käytetään **NetBIOS**-nimiä. Ne ovat ei-hierarkkisia konenimiä. Tyypillinen esimerkki voisi olla SQL Server -tietokantapalvelimen instanssinimi. `\\SERVER1\SQLEXPRESS`. Nimiä vastaavia IP-osoitteita voi tallentaa **Windows Internet Name Services** -palvelimelle. Jos sellainen on käytössä DHCP-palvelin kertoo osoitteen työasemille. 

## Reititys
Koneen paikallisessa lähiverkossa käymä liikenne perustuu fyysisiin eli ns MAC-osoitteisiin (Media Access Control). Kun työasema haluaa muodostaa yhteyden palvelimenn selvitetään ensin, mitä IP-osoitetta palvelin käyttää. Yleensä tieto saadaan DNS-palvelimelta. Seuraavaksi selvitetään kuuluvatko työasema ja palvelin samaan lähiverkkoon. Se tehdään vertaamalla omaa IP-osoitetta ja maskia palvelimen IP-osoitteeseen. Jos verkko-osat molemmissa osoitteissa ovat samat, molemmat koneet kuuluvat samaan lähiverkkoon ja ne voivat keskustella suoraan keskenään.

Esim. halutaan muodostaa yhteys palvelimeen `sql1.starasoft.intra`: 

1. Katsotaan omist IP-asetuksista DNS-palvelimen IP-osoite ja kysytään siltä palvelimen IP-osoitetta.
