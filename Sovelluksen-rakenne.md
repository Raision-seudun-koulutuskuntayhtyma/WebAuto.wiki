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

## Juurihakemisto
Projektin juurihakemistossa on pääohjelma `app.js` sekä itse tehdyt kirjastot sekä ulkoisten kirjatojen lataamiseen tarvittavat tiedostot. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta.

| Tiedosto | Käyttötarkoitus |
|---|---|
`app.js` | Varsinainen Express-sovellus, projektin pääohjelma
`postgres-tools.js` | Moduuli tietokantaoperaatioiden suorittamiseen
`settings.json` | Sovelluksen asetukset
`package.json` | Sovelluksen tiedot ja riippuvuudet
`package-lock.json` | Tarkennetut riippuvuudet
`.gitignore` | Estää node.js:n roskatiedostojen päivitykset etärepositorioon

## Public
Hakemistosta löytyvät alihakemistot sivujen staattisille elementeille, kuten **css**-tiedostoille, kuville, kuvakkeille ja selainpään javascript-koodille.

## Views
Hakemistossa sijaitsevat **handlebars**-sivupohjat kullekin sivuston sivulle. Sivupohjissa on sivun `body`-osan elementit. `head`-elementin sisältö on määritelty tiedostossa `main.handlebars` ja se on tallennettu alihakemistoon `layouts`.

```html
<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Node-kertaus</title>
</head>
<body>
    {{{body}}}
</body>
</html>
```
`{{{body}}}` on paikkamerkki varsinaisille handlebars-sivuille. Niissä on vain html body-elementtiin kuuluvia osia. 

> :bulb: Jos haluat kirjoittaa Handlebars-tiedostoon kommentteja, ne tehdään seuraavasti: `{{!-- This is a comment --}}`.

## docs
Hakemisto on tarkoitettu sovelluksen dokumenttien säilyttämiseen. Wiki-sivujen kuvat löytyvät alihakemistosta `pictures`.