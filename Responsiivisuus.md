Koska sovellusta käytetään enimmäkseen puhelimen avulla, sivujen suunnittelussa noudatetaan **Mobile First**-ajattelua. Näytön koon mukaan skaalautuvat sivut voidaan tehdä useilla eri tekniikoilla. Seuraavassa on esimerkkejä sivujen toteuttamisesta **Float**, **Flex** ja **Grid layout** tekniikoiden avulla. Esimerkeissä on käytetty staattisia elementtejä yksinkertaisuuden vuoksi. Viimeisessä esimerkissä on tuotantoon valittu vaihtoehto, jossa on myös käytetty dynaamisia elementtejä.

Kaikissa esimerekissä on käytetty samaa `.handlebars.tiedostoa, jonka sisältö on seuraava:

```handlebars
<body>
    <div class="card-group">
        
        <div class="card"><img class="vehicle-image" src="/images/FNK-129.png" />
            <div class="card-body">
                <h4 class="card-title">FNK-129  <br>on vapaana</h4>
                <p class="card-text">Joku auto ja malli<br />henkilömäärä 5<br />automaatti </p>
                <button class="vapaana" type="button">Näytä</button>
            </div>
        </div>

        <div class="card"><img class="vehicle-image" src="/images/FPB-343.png" />
            <div class="card-body">
                <h4 class="card-title">FPB-343  <br>on vapaana</h4>
                <p class="card-text">Joku auto ja malli<br />henkilömäärä 5<br />automaatti </p>
                <button class="vapaana" type="button">Näytä</button>
            </div>
        </div>

        <div class="card"><img class="vehicle-image" src="/images/XUX-682.png" />
            <div class="card-body">
                <h4 class="card-title">XUX-682  <br>on ajossa</h4>
                <p class="card-text">Joku auto ja malli<br />henkilömäärä 5<br />automaatti </p>
                <button class="ajossa" type="button">Näytä</button>
            </div>
        </div>
        <div class="card"><img class="vehicle-image" src="/images/XUX-682.png" />
            <div class="card-body">
                <h4 class="card-title">XUX-682  <br>on ajossa</h4>
                <p class="card-text">Joku auto ja malli<br />henkilömäärä 5<br />automaatti </p>
                <button class="ajossa" type="button">Näytä</button>
            </div>
        </div>
        <div class="card"><img class="vehicle-image" src="/images/XUX-682.png" />
            <div class="card-body">
                <h4 class="card-title">XUX-682  <br>on ajossa</h4>
                <p class="card-text">Joku auto ja malli<br />henkilömäärä 5<br />automaatti </p>
                <button class="ajossa" type="button">Näytä</button>
            </div>
        </div>
    </div>
</body>
</body>
```
Autojen tietoja on tarkoituksella enemmän, kuin autoja on todellisuudessa. Tällä pyritään selvittämään, miten autokortit rivittyvät eri näyttötarkkuuksilla.

![Rivittyminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/MontaAutoa.png)

# Tavoite
Sivujen näkyminen luettavassa muodossa sekä pienillä että suurilla näytöillä:

![Flex-asettelu](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/CardsFlex.png)

# Float

## Tyylitiedosto
Sivu muodostuu korteista, joiden tyyli on määritelty luokassa `.card`. Kortit sisällytetään konttiin, jonka luokka on `.card-goup`. 
```css
/* Set size to follow parent's size*/
* {
    box-sizing: border-box;
}

/* Card layout for vehicle list */
.card-group {
    float: left;
    gap: 20px;
    margin-top: 20px;
}

/* Individual card styling */
.card {
    float: left;
    /* Set card width to 25% for 4 columns */
    width: 25%;
    margin: 1%;
    background: #ffffff;
    border: 1px solid #ddd;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    padding: 10px;

    /* Adjust width for smaller screens */
    @media (max-width: 600px) {
        width: 100%;
    }
    
}
```
# Flex


## Tyylitiedosto
Sivu muodostuu korteista, joiden tyyli on määritelty luokassa `.card`. Kortit sisällytetään konttiin, jonka luokka on `.card-goup`. 

```css
/* Set size to follow parent's size */
* {
    box-sizing: border-box;
}

/* Card layout for vehicle list */
.card-group {
    display: flex;
    flex-wrap: wrap;
}

/* Individual card styling */
.card {
    
    /* Prevent cards to occupy empty space in the page*/
    flex: none;
    margin: 1%;
    background: #ffffff;
    border: 1px solid #ddd;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    padding: 10px;
}

/* Responsive adjustments for small screens*/
@media (min-width: 600px) {
    .card{
        flex: 100%;
    } 
}
```
Kuvien koon aisoissa pitämiseksi on käytetty mediakyselyä:

```css
.vehicle-image {

    /* Set image size relative to viewport width */
    width: 25vw;
    height: auto;
    border-radius: 5px;
    margin-bottom: 15px;

    /* Adjust width for smaller screens */
    @media (max-width: 600px) {
        width: 80vw;
    }
}
```

> :bulb: CSS-määrityksissä voi käyttää useita eri yksiköitä koon määrittämiseen. [ks. W3 Schools:n sivut](https://www.w3schools.com/cssref/css_units.php)