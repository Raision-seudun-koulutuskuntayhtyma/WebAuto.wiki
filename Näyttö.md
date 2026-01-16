# Tukihenkilöiden näyttö
Tukihenkilöt luovat palvelinarkkitehtuurin ja tekevät tietoturvatestauksen sekä laativat tarvittava tietosuojaan liittyvät asiakirjat

## Ajopäiväkirjojen siirtäminen keskitettyyn tietokantaan

Rasekon ajopäiväkirjat syntyvät tällä hetkellä yhdistämällä työpöytäsovelluksen paikalliseen tietokantaan tallentamia tietoja ja ulkoisen palveluntarjoajan tuottamia paikkatietoja. Työpöytäsovellusta käytetään **Windows 11 työasemista**. Tarkoitus on siirtää tietokanta erilliselle palvelimelle. Autojen seurantaa varten on suunnitteilla Web-sovellus, jonka avulla opiskelijat näkevät, mitkä autot ovat vapaana ja mitkä ajossa. Henkilökunta pystyy lisäksi selvittämään auton kuljettajan ja tarkastelemaan ajohistoriaa. 

<img width="699" height="544" alt="image" src="https://github.com/user-attachments/assets/a482945f-e050-4ff2-85c9-7abe7a72f36d" />



### Tietokantapalvelin
Tietokanta-palvelin asennetaan virtualisoituna Rasekon tietototeknisten palveluiden osoittamalle **Debian**-palvelimelle. Tietokantapalvelimelle luodaan erilliset sovellusroolit työpöytä-sovellukselle ja web-sovellukselle. Käyttöoikeudet tietokantaobjekteihin ilmenevät [hallinta työpöytäsovelluksen dokumentaatiosta](https://github.com/TiViOpetus/Autolainaus_hallinta) ja [asiakas työpöytäsovelluksen dokumentaatiosta](https://github.com/TiViOpetus/Autolainaus_Asiakas). Websovelluksen vaatimat käyttöoikeusmääritykset löytyvä [web-sovelluksen dokumentaatiosta](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/wiki/Tietokanta). 

Tietokantapalvelimen tiedot varmuuskopioidaan päivittäin tietohallinnon osoittamalle verkkolevylle.

Tietokantapalvelimeen rakennetaan SSH-tunneli, joka mahdollistaa raporttien tuottamisen tietokannan hallintajärjestelmästä käsin. Tähän käytetään **PGAdmin4**- ja **DBeaver**-ohjelmia. Hallintatyöaseassa käytetään Rasekon vakiokäyttöjärjestelmää **Windows 11 enterprize**

## NGINX-palvelin 

Web-käyttöä varten rakennetaan **NGIX**-välityspalvelin, joka käyttää HTTPS-protokollaa internet-liikenteessä ja HTTP-protokollaa välittäessään liikenteen **Node.js**-pohjaiselle sovelluspalvelimelle. HTTPS-liikenteessä tarvittavat varmenteiden hankkimisesta vastaa Rasekon tietotekniset palvelut.

## Node.js-sovelluspalvelin

Sovelluspalvelin toteutetaan **Docker**-konttina Debian-virtuaalikoneeseen. Konttien käyttämistä ja hallintaa varten asennetaan Docker ja **Portainer**-ohjelmat. Portainer Server asennetaan **Windows 11**-pohjaiseen tietokantahallintatyöasemaan ja agentti Debian-virtuaalikoneeseen.

## Työasemat
 
Sovelluksen asiakas- ja hallintatyöasemista tehdään massa-asennettavat mallikoneet. Myös tietokannan hallintatyöasemasta tehdään mallikone. Työasemien käyttöjärjestelmänä on Windows 11 Enterprise. Lainaus TA -koneisiin asennetaan autolainaus-sovellusten työpöytäversiot installer-ohjelman avulla ja varmistetetaan, että sovelluksilla on riittävät käyttöoikeudet. 

## Palomuurit
Pääsyä Debian-palvelimelle rajoitetaan tietotekniikkapalveluiden ylläpitämän reunapalomuurin säännöillä. Tiivistetysti säännöt ovat seuraavat:

* Internet -> DEBIAN/NGINX:HTTPS
* Sisäverkko -> DEBIAN/PostgreSQL:5432
* Kaikki -> DEBIAN/SSH
* DEBIAN/NODE -> Internet/paikkatietopalvelin:HTTPS
* Muu liikenne -> DEBIAN estetty

Palomuurisääntöjen toimivuutta testataan rakentamalla OPNsense-palomuuri.

## Kyberturvallisuuden ylläpitämien

Järjestelmästä laaditaan tietosisältöjä ja teknistä suojausta koskevat selosteet Rasekon hallintoa varten. Järjestelmään tehdään skannaus Nmap/Zenmap-sovelluksella ja dokumentoidaan tulokset.

## Tietosuojaseloste

Järjestelmälle laaditaan tietosuojaseloste.

# Ohjelmoijien näyttö
Ohjelmistokehittäjät luvat soveluksesta Docker-kontin, jolla osoitetaan ohjelmiston toimitukseen liittyvää osaamista. Tietokantojen ja rajapintojen osaamisen näyttämiseksi sovelluksen luodaan sovellukseen **WebAuto**-sovelluksen karttasivut ja niihin liittyvä paikkatietojen tallennus PostgreSQL-palvelimen tietokantaan.