# Handlebars-sivut
Sovelluksen sivut on tallennettu `views`-hakemistoon. Sivuissa on HTML-dokumentin `body`-osat. `head`-osan sisältö on tallennettu `main.handlebars`-tiedostoon, joka sijaistsee `views`-hakemiston `layouts`-alihakemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/vehicles` | Luettelo ajoneuvoista ja niiden tila | tulosjoukko: `vehicleList`, sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`