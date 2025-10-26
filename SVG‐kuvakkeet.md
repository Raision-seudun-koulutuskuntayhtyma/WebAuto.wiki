# Vektorigrafiikkaan perustuvat kuvakkeet

<img alt="image" src="https://github.com/user-attachments/assets/c8772453-2f80-4337-a731-0a215c47559e" />

_Eri kokoisia ja värisiä SVG-kuvakkeita web-sivulla._

Web-fonttien lisäksi kuvakkeita voi luoda **SVG**-tiedostojen avulla. CSS-tiedostoja muotoiluita käyttämällä kuvakkeiden ominaisuuksien muuttaminen saattaa muodostua hankalasi silloin, kun SVG-kuvaa ei upoteta html-dokumenttiin. Ratkaisuna on **SVG Sprite** -tiedostojen luominen. Ne ovat **XML**-tiedostoja, jotka tallennetaan `.svg`-päätteellä. Tiedoston sisälle sijoitetaan erillisten SVG-tiedostojen koodi.

## SVG Image Sprite -tiedoston rakentaminen
Seuraavassa esimerkissä on osa SVG Sprite -tiedoston sisällöstä:

```xml
?xml version="1.0" encoding="utf-8"?>
<svg xmlns="http://www.w3.org/2000/svg">
  <defs>
    <symbol id="openFolder" viewBox="0 0 24 24">
        <path d="M2.106,6.677l-0.112,14.224l17.254,-0.128l0.223,-17.674l-7.372,-0l-0,3.45l-9.993,0.128Z" style="fill:none;stroke:#000;stroke-width:1px;"/><path d="M19.409,6.652l3.354,0l-3.515,14.121" style="fill:none;stroke:#000;stroke-width:1px;"/>
    </symbol>
    <symbol id="openFolderColor" viewBox="0 0 24 24">
        <path d="M2.106,6.677l-0.112,14.224l17.254,-0.128l0.223,-17.674l-7.372,-0l-0,3.45l-9.993,0.128Z" style="fill:#E5A91A;stroke:#000;stroke-width:1px;"/><path d="M19.409,6.652l3.354,0l-3.515,14.121" style="fill:725500;stroke:#000;stroke-width:1px;"/>
    </symbol>

...

</defs>
</svg
```
Tiedoston alussa on `<svg>`-tagi, jolla kerrotaan, että sisältö on SVG-grafiikkaa. `<defs>`-tagin sisällä määritellään yksittäiset SVG-kuvakkeet. Niiden koodi puolestaan sijoitetaan `<symbol>`-tagin sisälle. XML-attribuutteina käytetään symbolin nimeä `id` sekä alkuperäisen koon määrittävää `viewBox`-attribuuttia. Esimerkissä se on 25 x 25 px. Monimutkaisemmat kuviot muodostuvat poluista, jotka sijaitsevat `<path>`-tagin sisällä. Niihin sisältyy myös tyylimääritykset, kuten viivan väri ja objektin täyttöväri. SVG-grafiikan perusmuodot, kuten viivat (line), suorakulmiot (rectangle) jne. voivat myös esiintyä SVG-tiedoston tageina.

Vektorigrafiikkaohjelmat tuottavat tarvittavat tiedostot. Esimerkkien kuvat on tehty **Affinity Designer**-ohjelmalla piirtämällä kuvat ja viemällä ne SVG-tiedostoiksi. Ohjelmalla on piirretty kuvakkeet ns. Artboardeille, jotka on viety piirtämisen jälkeen SVG-tiedostoiksi. Ohjelman oikeassa reunassa nähdään SVG Sprite -tuotantoon sopivat vientiasetukset, joista ohjelmaan on tehty oma valinta (Preset SVGSprite), jota käyttämällä oikeat asetukset saadaan valittua kerralla.

<img alt="image" src="https://github.com/user-attachments/assets/e935f5d4-ece3-4efc-b0fa-c1ebb3dda88a" />

_Joukko kuvakkeita Affinity Designer -ohjelman Export Persona -tilassa valmiina siirrettäväksi SVG-tiedostoiksi._

Vektorigrafiikkaohjelmilla tallennetuissa SVG-tiedosto on SVG Image Sprite -tallennuksen kannalta ylimääräisiä tietoja, jotka poistetaan. Seuraavassa esimerkissä on raaka piirto-ohjlman tuottama SVG-tiedosto:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" 

"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg width="100%" height="100%" viewBox="0 0 24 24" version="1.1" 

xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xml:space="preserve" xmlns:serif="http://www.serif.com/" 

style="fill-rule:evenodd;clip-rule:evenodd;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:1.5;">
<rect id="Artboard2" x="0.401" y="0.397" width="24" height="24" style="fill:none;"/>
<path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:none;stroke:#000;stroke-width:1px;"/></svg>
``` 
> :bulb: Visual Studio Code avaa SVG-kuvat oletuksena katselutilaan. Klikkaa hiiren 2-painikkeella tiedoston välilehteä ja valitse `Reopen Editor With...` ja valitse `Text Editor`.

Alkuperäisessä tiedostossa näkyvät `viewBox`:n koko. Ensimmäinen `rect id="Artboard2"` on SVG-kuvan tausta, jota ei tuola varsinaiseen kuvakeen koodiin. Seuraava määritys, joka alkaa merkinnällä `<path d=` on varsinainen piirros, jonka koodi otetaan talteen `</svg>`-päättötagiin asti. Muunnettu kuvake näyttää seuraavalta:

```xml
<symbol id="star" viewBox="0 0 24 24">
        <path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:none;stroke#000;stroke-width:1px;"/>
    </symbol>
```
Symbolille on annettu nimeksi _star_ antamalla se `id`-attribuutin arvoksi. Alkuperäisen Artboard2:n koko on annettu `viewBox`-attribuutin arvoksi kulmapisteinä. Koodissa on kovakoodatut värisävyt `style="fill:none;stroke#000;`. Jos niitä halutaan muuttaa ohjelmallisesti, ne voidaan muuttaa CSS-muutujiksi, kuten seuraavassa on tehty:

```xml
<symbol id="star" viewBox="0 0 24 24">
        <path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:var(--icon-fill-color);stroke:;stroke-width:1px;"/>
    </symbol>
```
`var(--icon-fill-color)` ja  `var(--icon-stroke-color)` viittaavat CSS-tiedostossa määriteltyihin muuttujiin. Yleensä ne määritellään globaaleiksi `:root`-määrityksellä. Seuraavassa katkelmassa on `styles.css`-tiedoston määritykset väreille:

## CSS-tiedoston muokkaaminen

```css
/* Set a global variables to change colors in icons */
:root {
    --icon-stroke-color: black;
    --icon-fill-color: none;
}
...

.icon-enermous-red{
    width: 8em;
    height: 8em;
    --icon-fill-color: red;
}
```
## SVG Sprite ja CSS HTML-tiedostossa

Sivun koodissa kuvakeen muoto määritellään yksilöllisen tunnisteen ja tyyli luokan `class` perusteella. Kuva ladataan `<use>`-tagin sisällä ja kuvan id kirjoitetaan yhteen kuvan hakemistopolun kanssa. Seuraavassa koodissa ladataan `images`-hakemistosta sijaitsevasta `sprites.svg`-tiedostosta kuvake jonka tunniste on `star`. Kuvan CSS-luokaksi määritellään `icon-enermous-red`.

```html
<body>
Minun värini on muutettu ohjelmallisesti CSS-luokan avulla:
    <svg class="icon-enermous-red"><use href="images/sprites.svg#star" /></svg>
</body>