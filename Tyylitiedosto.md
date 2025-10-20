# Tyylimääritykset

Sovelluksen tyylit on määritelty tiedostossa `styles.css`. Se sijaitsee `public`-hakmistossa. Käytettävä tyylitiedosto on määritelty `main.handlebars`-tiedostossa, joka on tallennettu hakemistoon `views/layouts`.

## CSS-luokat
Tyyliemäärityksissä käytettävät luokat ilmenevät seuraavasta taulukosta.

| Luokka | Käyttötarkoitus |
|---|---|
`.container` | Yleinen määritys yksittäisen auton tms. tietojen esittämiseen sivulla: koko ja marginaalit
`.card-group` | Autokorttien ryhmä: float, välit ja marginaalit
`.card-ajossa` | Autokortin muotoilut (ajossa): float, värit, välit ja marginaalit
`.card-vapaana` | Autokortin muotoilut (vapaana): float, värit, välit ja marginaalit
`.vehicle-Image` | Auton kuvan skaalaus ja reunat
`.card-body` | Autokortin marginaalit
`.card-title` | Autokortin otsikon asetukset
`.card-text` | Autokortin leipätekstin asetukset
`.ajossa-btn` | Autokortin (ajossa) linkkinä toteutetun painikkeen asetukset
.vapaana-btn` | Autokortin (vapaana) linkkinä toteutetun painikkeen asetukset

## Mediakyselyt
Koko sivua koskeva mediakysely määrittelee alle 600 px leveiden näyttöjen toiminnan. Kyselyssä säädetään sivun pääkontainerin koko. Esimerkiksi autojen tilasivulla `vehiclelist.handlebars` määritellään `.card-group`-elementin levydeksi koko näytön leveys:

```css
@media (min-width: 600px) {
    .card-group {
        width: 100%;
    } 
}
```
## Luokkien dynaaminen valinta
Handlebars-tiedostossa voidaan valita elementin luokka dynaamisesti sivun renderöintidatan perusteella. Tästä syystä osa luokkien nimistä on suomeksi. Tietokannasta saatavan suomenkielisen tiedon perusteella valitaan sopiva luokka tiedon näyttämiseen. Seuraavassa esimerkissä on `vehiclelist.handlebars`-tiedostossa tehtyjä tyyliasetuksia:

```handlebars

```