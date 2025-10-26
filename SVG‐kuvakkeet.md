# Vektorigrafiikkaan perustuvat kuvakkeet

Web-fonttien lisäksi kuvakkeita voi luoda **SVG**-tiedostojen avulla. CSS-tiedostoja muotoiluilla kuvakkeiden ominaisuuksien muuttaminen saattaa olla hankalaa silloin, kun SVG-kuvaa ei upoteta html-dokumenttiin. Ratkaisuna on **SVG Sprite** -tiedostojen luominen. Ne ovat **XML**-tiedostoja, jotka tallennetaan `.svg`-päätteellä. Tiedoston sisälle sijoitetaan erillisten SVG-tiedostojen koodi.
```xml
?xml version="1.0" encoding="utf-8"?>
<svg xmlns="http://www.w3.org/2000/svg">
  <defs>
    <symbol id="openFolder" viewBox="0 0 0 24 24">
        <path d="M2.106,6.677l-0.112,14.224l17.254,-0.128l0.223,-17.674l-7.372,-0l-0,3.45l-9.993,0.128Z" style="fill:none;stroke:#000;stroke-width:1px;"/><path d="M19.409,6.652l3.354,0l-3.515,14.121" style="fill:none;stroke:#000;stroke-width:1px;"/>
    </symbol>
    <symbol id="openFolderColor" viewBox="0 0 0 24 24">
        <path d="M2.106,6.677l-0.112,14.224l17.254,-0.128l0.223,-17.674l-7.372,-0l-0,3.45l-9.993,0.128Z" style="fill:#E5A91A;stroke:#000;stroke-width:1px;"/><path d="M19.409,6.652l3.354,0l-3.515,14.121" style="fill:725500;stroke:#000;stroke-width:1px;"/>
    </symbol>

...

</defs>
</svg
```
Tiedoston alussa on `<svg>`-tagi, jolla kerrotaan että sisältö on SVG-grafiikkaa. `<defs>`-tagin sisällä määritellään yksittäiset SVG-kuvakkeet. Niiden koodi sijoitetaan `<symbol>`-tagin sisälle. XML-attrivuutteina käytetään symbolin nimeä `id` ja `viewBox` määrittelee symbolin alkuperäisen koon. Esimerkissä se on 25 x 25 px. Monimutkaisemmat kuviot muodostuvat poluista, jotka sijaitsevat `<path>`-tagin sisällä. Niihin sisältyy myös tyylimääritykset, kun viivan väri ja objektin täyttöväri.
