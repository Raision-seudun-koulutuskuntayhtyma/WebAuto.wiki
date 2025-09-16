# Kirjastot
Sovellus käyttää ulkoisia kirjastoja sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manager**-komennoilla **NPM**-repositoriosta. Sovellus käyttää seuraavia ulkoisia kirjastoja:

| Kirjasto | Käyttötarkoitus | Asennuskomento |
|---|---|---|
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-Handlebars | Sivumalline dynaamisen datan esittämiseen | `npm install express-handlebars`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintihin ja URL-reititykseen kuulumattomat tehtävät on määritelty erillisissä moduuleissa. Ne ilmenevät seuraavasta taulukosta:

| Kirjasto | Käyttötarkoitus |
|---|---|
postgres-tools | Tietokantaan liittyvät operaatiot

# Projektin hakemistorakenne
Projektia varten on luotu seuraava hakemistorakenne:

![Kansiorakenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/main/docs/pictures/Kansiorakenne.png)