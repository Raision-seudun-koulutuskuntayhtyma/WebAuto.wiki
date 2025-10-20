# Handlebars-sivut
Sovelluksen sivut on tallennettu `views`-hakemistoon. Sivuissa on HTML-dokumentin `body`-osat. `head`-osan sisältö on tallennettu `main.handlebars`-tiedostoon, joka sijaistsee `views`-hakemiston `layouts`-alihakemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/vehicleList` | Luettelo ajoneuvoista ja niiden tila | Tulosjoukko: `vehicleList`. Sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`.
`/vehicleDetail` | Yksittäisen ajossa olevan auton tiedot | Sarakkeet: `rekisterinumero`, `kuljettaja`, `tarkoitus`, `otto`.
`/diary` | Kaikkien autojen ajopäiväkirjat yhdessä taulukossa | Tulosjoukko: `diaryData`. Sarakkeet ks. [tietokantadokumentaatio](https://github.com/TiViOpetus/Autolainaus_hallinta/wiki/Yll%C3%A4pit%C3%A4jille#ajop%C3%A4iv%C3%A4kirja) 

## VehicleList

Sivulla nälyvät kaikki autot kortteina. Alle 600 px leveydellä autot ovat yhdessä sarakkeessa. Suuremmilla resoluutioilla enintään 4 saraketta.

![Autoluettelo-sivu](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/VehicleListPage.png)

Painikkeilla avataan auton tarkemmat tiedot VehicleDetail-sivulta.

## VehicleDetail
Auton käyttäjän tiedot ja ajon tarkoitus sekä aloitusaika näkyvät sivulla. 