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
