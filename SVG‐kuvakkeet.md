# Vektorigrafiikkaan perustuvat kuvakkeet

<img alt="image" src="https://github.com/user-attachments/assets/c8772453-2f80-4337-a731-0a215c47559e" />

_Eri kokoisia ja värisiä SVG-kuvakkeita web-sivulla._

Web-fonttien lisäksi kuvakkeita voi luoda **SVG**-tiedostojen avulla. CSS-tiedostojen muotoiluja käyttämällä kuvakkeiden ominaisuuksien muuttaminen saattaa muodostua hankalasi silloin, kun SVG-kuvaa ei upoteta suoraan html-dokumenttiin.

HTML-dokumenttiin upotettu SVG-koodi voi tehdä suuremmasta sivusta erittäin hankalasti luettavaa, kuten seuraavassa esimerkissä yksinkertaisen kuvakkeen koodista sivulla:

```html
<!-- frame: Graphics / navigation / action.svg -->
<div class="frame graphics-03a2f9ba13cb">
  <!-- group: Graphics / navigation / action.svg -->
  <div class="shape group graphics-03a2f9ba13cc">
    <svg width="342" xmlns="http://www.w3.org/2000/svg" height="385" id="screenshot-cfe2b744-3ab9-8090-8007-03a2f9ba13cc" viewBox="385 478 342 385" style="-webkit-print-color-adjust::exact" xmlns:xlink="http://www.w3.org/1999/xlink" fill="none" version="1.1">
      <g id="shape-cfe2b744-3ab9-8090-8007-03a2f9ba13cc" style="fill:#000000" width="500" height="500" rx="0" ry="0">
        <defs></defs>
        <g id="shape-cfe2b744-3ab9-8090-8007-03a2f9ba13cd" style="display:none">
          <defs></defs>
          <g class="fills" id="fills-cfe2b744-3ab9-8090-8007-03a2f9ba13cd">
            <rect rx="0" ry="0" x="385.0000000000001" y="478" transform="matrix(1.000000, 0.000000, 0.000000, 1.000000, 0.000000, 0.000000)" width="341.9999999999999" height="385" fill="none" style="fill:none"></rect>
          </g>
        </g>
        <g id="shape-cfe2b744-3ab9-8090-8007-03a2f9ba5d2c">
          <defs></defs>
          <g class="fills" id="fills-cfe2b744-3ab9-8090-8007-03a2f9ba5d2c">
            <path d="M516.087158203125,862.04052734375C510.7658386230469,860.4072875976562,506.0467224121094,857.4235229492188,502.03680419921875,853.1554565429688C495.97442626953125,846.70068359375,492.9595031738281,839.5240478515625,491.9000549316406,829.02978515625C491.5427551269531,825.4895629882812,490.6638488769531,821.3538208007812,489.9203186035156,819.7115478515625C489.18487548828125,818.09033203125,471.7050476074219,788.2619018554688,451.07635498046875,753.4254150390625C430.4476013183594,718.5919189453125,412.83172607421875,688.2130126953125,411.9299621582031,685.9180297851562C407.4403381347656,674.4883422851562,405.3725891113281,660.21630859375,406.9625244140625,651.6259765625C410.0584716796875,634.9025268554688,423.60223388671875,622.4742431640625,438.7099914550781,622.4953002929688C446.6730041503906,622.5043334960938,458.2998352050781,626.7603759765625,465.5887145996094,632.3308715820312C467.3572998046875,633.6843872070312,473.7872009277344,640.319580078125,479.8774108886719,647.0781860351562C485.9676208496094,653.833740234375,491.154296875,659.1334838867188,491.40338134765625,658.853759765625C491.6524353027344,658.5740356445312,491.856201171875,624.9617309570312,491.856201171875,584.1607666015625C491.856201171875,520.8312377929688,492.0020446777344,509.347412109375,492.8529052734375,505.671875C495.8709411621094,492.6269836425781,504.7481384277344,482.6019592285156,516.272216796875,479.2211608886719C521.7785034179688,477.6089782714844,547.388916015625,477.5879211425781,552.8646850585938,479.194091796875C563.4912719726562,482.30718994140625,571.15283203125,490.1034240722656,575.610107421875,502.33319091796875C576.9890747070312,506.1170349121094,577.0617065429688,507.6630554199219,577.3821411132812,540.1263427734375L577.7161865234375,573.9732666015625L586.4024047851562,574.4244384765625C595.550537109375,574.899658203125,599.0366821289062,575.92236328125,604.9407348632812,579.8595581054688C608.9180908203125,582.5094604492188,613.647705078125,588.209228515625,616.2879638671875,593.5300903320312L618.527099609375,598.0447998046875L628.1893310546875,598.4869384765625C638.411376953125,598.9531860351562,641.558349609375,599.8314208984375,647.7036743164062,603.9281005859375C651.6810302734375,606.5809936523438,656.41064453125,612.2777709960938,659.0509033203125,617.6016235351562L661.2900390625,622.1133422851562L670.9522705078125,622.5554809570312C681.1589965820312,623.0216674804688,684.263427734375,623.8849487304688,690.4759521484375,627.9845581054688C697.1038818359375,632.35791015625,703.3424072265625,642.4461059570312,705.009765625,651.4876098632812C705.4957885742188,654.1224365234375,705.661376953125,673.1257934570312,705.5213012695312,710.2061157226562L705.314208984375,765.0265502929688L703.5125122070312,771.5264282226562C702.5216064453125,775.0996704101562,700.9964599609375,779.8369750976562,700.1232299804688,782.0567626953125C698.2137451171875,786.9053344726562,665.348388671875,842.7574462890625,661.5311889648438,847.64208984375C657.8952026367188,852.2921752929688,650.4012451171875,857.7664184570312,643.8890380859375,860.5305786132812L638.5197143554688,862.8104858398438L579.0525512695312,862.9608764648438C529.3445434570312,863.0872192382812,519.01123046875,862.9368286132812,516.087158203125,862.04052734375ZM638.8675537109375,836.7026977539062C640.8963012695312,835.580810546875,643.5721435546875,833.550537109375,644.8137817382812,832.18798828125C647.6449584960938,829.0869140625,678.5972290039062,776.967529296875,680.745361328125,771.685791015625C684.158935546875,763.2940063476562,684.265380859375,761.3419799804688,684.27783203125,706.8915405273438C684.2890625,657.9423828125,684.2459716796875,656.1828002929688,682.9682006835938,653.3615112304688C682.2415161132812,651.75830078125,680.6630249023438,649.6558837890625,679.4603271484375,648.6903686523438C677.5027465820312,647.1203002929688,676.5384521484375,646.936767578125,670.2578125,646.936767578125L663.2420654296875,646.936767578125L662.907958984375,666.9297485351562L662.5738525390625,686.9226684570312L660.7741088867188,689.5755615234375C656.1008911132812,696.469482421875,647.9661254882812,696.2679443359375,643.2382202148438,689.1454467773438C641.9187622070312,687.1572875976562,641.846435546875,685.8699340820312,641.5264892578125,658.667236328125L641.1923828125,630.2675170898438L639.3926391601562,627.611572265625C636.5619506835938,623.436767578125,633.8955078125,622.3960571289062,626.6724853515625,622.648681640625L620.4791259765625,622.8652954101562L620.14501953125,642.9334106445312C619.8324584960938,661.7081909179688,619.7221069335938,663.1338500976562,618.4332885742188,665.076904296875C615.8135375976562,669.023193359375,613.678955078125,670.2533569335938,609.4542846679688,670.2533569335938C605.2294311523438,670.2533569335938,603.0946655273438,669.023193359375,600.4752807617188,665.076904296875C599.1558227539062,663.0887451171875,599.0835571289062,661.8013916015625,598.7635498046875,634.5987548828125L598.429443359375,606.1959838867188L596.6296997070312,603.5430908203125C593.7990112304688,599.3682250976562,591.132568359375,598.3275146484375,583.9096069335938,598.5802001953125L577.7161865234375,598.7967529296875L577.3821411132812,618.7896728515625L577.0479736328125,638.7825927734375L575.248291015625,641.4354858398438C572.8107299804688,645.0328369140625,569.287353515625,646.8284912109375,565.5988159179688,646.3623046875C562.513427734375,645.9713134765625,558.6343994140625,643.1890869140625,557.1788940429688,640.3226318359375C556.5242919921875,639.0352783203125,556.2597045898438,624.2188110351562,556.0006103515625,574.3492431640625L555.66650390625,510.0392150878906L554.10693359375,507.5758056640625C553.2490844726562,506.2222900390625,551.3485107421875,504.4266357421875,549.8833618164062,503.5844421386719C547.418701171875,502.1707763671875,546.2071533203125,502.071533203125,533.6824340820312,502.2850646972656C520.1527099609375,502.5166931152344,520.1441040039062,502.5166931152344,517.787841796875,504.5439453125C512.8873291015625,508.7548828125,513.2376708984375,500.5976867675781,513.2376708984375,610.4550170898438C513.2376708984375,720.3153686523438,513.5883178710938,712.1552124023438,508.6855163574219,716.3661499023438C506.7662048339844,718.014404296875,505.62078857421875,718.3933715820312,502.54693603515625,718.3933715820312C499.4119873046875,718.3933715820312,498.3377685546875,718.0234375,496.2434387207031,716.2247924804688C492.746826171875,713.2229614257812,491.856201171875,710.344482421875,491.856201171875,702.0519409179688L491.856201171875,695.0648193359375L472.64630126953125,673.5138549804688C461.1267395019531,660.59228515625,452.366455078125,651.3673095703125,450.7637023925781,650.4739990234375C447.0072326660156,648.3775634765625,441.2626037597656,646.5578002929688,438.44830322265625,646.5728759765625C432.9927673339844,646.5999145507812,427.7454528808594,652.6997680664062,427.7228088378906,659.0372314453125C427.7086181640625,663.0105590820312,429.89715576171875,672.62353515625,431.7440185546875,676.6961059570312C432.53704833984375,678.4466552734375,449.9658508300781,708.2119750976562,470.4747314453125,742.837890625C490.983642578125,777.4668579101562,508.3663024902344,807.1268920898438,509.10296630859375,808.7540893554688C511.0317687988281,813.0101318359375,512.531494140625,819.2784423828125,513.1817626953125,825.8084106445312C513.831787109375,832.3323364257812,515.3474731445312,835.3341674804688,519.1380004882812,837.60205078125C521.5200805664062,839.0277099609375,523.2054443359375,839.0638427734375,578.3843383789062,838.9044189453125L635.1788330078125,838.7420043945312Z"></path>
          </g>
        </g>
      </g>
    </svg>
  </div>
</div>

```

Ratkaisuna on **SVG Sprite** -tiedostojen luominen. Ne ovat **XML**-tiedostoja, jotka tallennetaan `.svg`-päätteellä. Tiedoston sisälle sijoitetaan erillisten SVG-tiedostojen koodi.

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

Vektorigrafiikkaohjelmilla tallennetuissa SVG-tiedostoissa on SVG Image Sprite -tallennuksen kannalta ylimääräisiä tietoja, jotka poistetaan. Seuraavassa esimerkissä on raaka piirto-ohjelman tuottama SVG-tiedosto:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" 

"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg width="100%" height="100%" viewBox="0 0 24 24" version="1.1" 

xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xml:space="preserve" xmlns:serif="http://www.serif.com/" 

style="fill-rule:evenodd;clip-rule:evenodd;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:1.5;">
<rect id="Artboard2" x="0.401" y="0.397" width="24" height="24" style="fill:none;"/>
<path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:none;stroke:#000;stroke-width:1px;"/></svg>
``` 
> :bulb: Visual Studio Code avaa SVG-kuvat oletuksena katselutilaan. Klikkaa hiiren 2-painikkeella tiedoston välilehteä ja valitse `Reopen Editor With...` ja valitse `Text Editor`.

Alkuperäisessä tiedostossa näkyy tarvittava `viewBox`:n koko. Ensimmäinen `rect id="Artboard2"` on SVG-kuvan tausta, jota ei tuoda varsinaiseen kuvakkeen koodiin. Seuraava määritys, joka alkaa merkinnällä `<path d=` on varsinainen piirros, jonka koodi otetaan talteen `</svg>`-päättötagiin asti. Muunnettu kuvake näyttää seuraavalta:

```xml
<symbol id="star" viewBox="0 0 24 24">
        <path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:none;stroke#000;stroke-width:1px;"/>
    </symbol>
```
Symbolille on annettu nimeksi _star_ antamalla se `id`-attribuutin arvoksi. Alkuperäisen Artboard2:n koko on annettu `viewBox`-attribuutin arvoksi kulmapisteinä. Koodissa on kovakoodatut värisävyt `style="fill:none;stroke#000;`. Jos niitä halutaan muuttaa ohjelmallisesti, ne voidaan muuttaa CSS-muutujiksi, kuten seuraavassa on tehty:

```xml
<symbol id="star" viewBox="0 0 24 24">
        <path d="M14.693,4.512l4.582,3.33l-2.291,3.153l3.707,1.205l-1.75,5.387l-3.707,-1.204l-0,3.898l-5.665,0l-0,-3.898l-3.708,1.204l-1.75,-5.387l3.707,-1.205l-2.291,-3.153l4.583,-3.33l2.291,3.154l2.292,-3.154Z" style="fill:var(--icon-fill-color);stroke:var(--icon-stroke-color);stroke-width:1px;"/>
    </symbol>
```
`var(--icon-fill-color)` ja  `var(--icon-stroke-color)` viittaavat CSS-tiedostossa määriteltyihin muuttujiin. Yleensä ne määritellään globaaleiksi `:root`-määrityksellä. Seuraavassa katkelmassa on `styles.css`-tiedoston määritykset väreille:

## CSS-tiedoston muokkaaminen

```css
/* Set global variables to change colors in icons */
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
```
## Kuvakkeiden tuottaminen Inkscape-sovelluksella
SVG-kuvia voidaan tuottaa ilmaisella **Inkscape**-ohjelmalla. Kun kuvake on piirretty oikean kokoiselle arkille, esim. 25 x 25 px on sopiva, voidaan tallentaa kuva SVG-muotoon. Ohjelmalla voi tallentaa useita eri variaatioita SVG-tiedostoista. Sprite-tiedostojen tuottamisessa kannattaa käyttää optimoitua SVG-tiedostomuotoa.

<img alt="image" src="https://github.com/user-attachments/assets/f6ee3e5d-6cc6-40e8-89af-d734714f1489" />

_Kuvassa sivun asetukset on muutettu siten, että yksikkönä on pikselit ja koko on 24 x 24 pikseliä. Tarkkuudeksi asetetaan 72 dpi._

Kuvat tallennetaa `Tiedosto - Tallenna Nimellä - Optimoitu SVG`. Dialogissa annetaan tiedostolle nimi ja määritellään optimointiasetukset:

<img alt="image" src="https://github.com/user-attachments/assets/5d6e8ab2-1294-4660-bce6-ba1d88764a8b" />

_Asetukset välilehdeltä valitaan heksadesimaalivärikoodit (1) ja poistetaan CSS-attribuuttien muunnos XML-muotoon (2)_

<img width="401" height="472" alt="image" src="https://github.com/user-attachments/assets/422bef86-f3e0-4c89-bef0-9ed1434a233f" />

_SVG-tallennus-sivulta valitaan XML-määritysten poisto (1), lisätään alkuperäisen koon tiedot (2) sekä poistetaan XML-nimiavaruus (3)._

Näillä asetuksilla tallennettu kuva näyttää tekstieditorissa seuraavalta:

```xml
<!-- Created with Inkscape (http://www.inkscape.org/) -->
<svg version="1.1" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
 <ellipse cx="12.377" cy="8.6564" rx="3.5448" ry="3.8489" style="fill:none;stroke-linecap:round;stroke-linejoin:round;stroke:#000"/>
 <path d="m5.2166 19.587s1.5039-5.564 6.6643-5.4655c5.2753 0.10077 6.7352 5.6194 6.7352 5.6194" style="fill:none;stroke-linecap:round;stroke-linejoin:round;stroke:#000"/>
 <circle cx="12.07" cy="12.072" r="10.74" style="fill:none;stroke-linecap:round;stroke-linejoin:round;stroke:#000"/>
</svg>
```
`<svg>`-tagin tiedoista saadaan `viewBox`-attribuutti ja sen arvo. Itse `<svg>`-tagi poistetaan ja korvataan
`<symbol id="ringUser" viewBox="0 0 24 24">`-tagilla, jossa `id`-attribuutin arvoksi annetaan haluttu kuvakkeen nimi. Päättötagin `</svg>` tilalle tulee `</symbol>`-tagi. Kovakoodattujen väri- ja viivamäärityksien tilalle voidaan laittaa CSS-muuttujat `var(--muuttujan-nimi)`, esim. `style=fill:var(--icon-fill-color)`.