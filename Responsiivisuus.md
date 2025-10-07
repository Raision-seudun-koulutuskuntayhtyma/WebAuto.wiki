Koska sovellusta käytetään enimmäkseen puhelimen avulla, sivujen suunnittelussa noudatetaan **Mobile First**-ajattelua. Näytön koon mukaan skaalautuvat sivut voidaan tehdä useilla eri tekniikoilla. Seuraavassa on esimerkkejä sivujen toteuttamisesta **Float**, **Flex** ja **Grid layout** tekniikoiden avulla. Esimerkeissä on käytetty staattisia elementtejä yksinkertaisuuden vuoksi. Viimeisessä esimerkissä on tuotantoon valittu vaihtoehto, jossa on myös käytetty dynaamisia elementtejä.

# Float

# Flex
![Flex-asettelu](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/CardsFlex.png)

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
    /* Set card width to 25% for 4 columns */
    flex: 25%;
    margin: 1%;
    background: #ffffff;
    border: 1px solid #ddd;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    padding: 10px;   
}
/* Responsive adjustments for small screens*/
@media (min-width: 600px) {
    .card-group {
        flex: 100%;
    } 
}
```