# Kirjautumistietojen lähettäminen
Sovelluksen aloitussivulla pyydetään käyttäjältä käyttäjätunnusena Rasekon myöntämä sähkpostiosoite ja salasana, joka määritellään työpöytäsovelluksesta käyttöoikeuden myöntämisen yhteydessä. Aloitus-sivulle luodaan lomake, jonka avulla tiedot lähtetetään palvelimelle. Sovelluskehitysvaiheessa kirjautumistiedot lähetetään salaamattomina `http`-protokollan avulla. Tuotannossa käytetään `https`-protokollaa, joka salaa liikenteen. Jotta käyttäjätunnukset ja salasanat eivät näkyisi lomakeen tietoja lähetettäessä, käytetään `POST`-metodia. Seuraavassa koodikatkelmassa on lomakkeen koodi `index.handlebars`-tiedostossa.

```handlebars
{{!-- Home page for login --}}
<div class="container">
    <div class="alignment-box">
    <form action="/welcome" method="post">
        <label for="user">Sähköpostiosoite</label><br>
        <input class="input-field" type="email" name="user" id="user"><br>
        <label for="password">Salasana</label><br>
        <input class="input-field" type="password" name="password" id="password"><br>
        <input class="vapaana-btn" type="submit" value="Kirjaudu">
    </form>
    </div>
</div>
```
Kun oletuslomakerakenne luodaan Visual Studio Codessa, `form`-elementin `method` attrbuuttia ei määritellä, jolloin oletustoiminto on `GET`, jonka seurauksena käyttäjätunnus ja salasana näkyvät URL-osoitteessa. `POST`-metodi sijoittaa lomakkeen kenttien arvot sivun `body`-elementtiin, kun lähetyspainiketta painetaan. Silloin, kun tiedot ovat sivun `body`-elementissä, reititys tehdään `POST`-metodilla ja data luetaan `body`-elementistä:

```javascript
app.post('/welcome', (req, res) => {
    console.log('Welcome-sivulle lähetetty dataa POST-metodilla')
    console.log('Body-osa', req.body )
    res.render('welcome',{user: req.body.user})
})
```
Kirjautumistiedot käsitellään reitiyksessä ja tulos näytetään `welcome.handlebars`-sivulla:

```handlebars
{{!-- Page for showing authentiction data --}}
<body>
    <div class="container">
        <h1>Tervetuloa RASEKO:n ajoneuvojärjestelmään</h1>
        <h2>{{user}}</h2>
    </div>
</body>
```
# Käyttäjän pitäminen kirjautuneena
HTTP- ja HTTPS-protokollaa käytettäessä ei muodosteta samanlaista istuntoa (session) kuin perinteisissä asiakas-palvelin sovelluksissa. Kun käyttäjä vaihtaa suorittaa jonkin operaation ja siirrytään uudelle sivulle, tunnistautumistiedot eivät ole enää käytettävissä, koska teknisesti on kyseessä uusi istunto. Eräs ratkaisu ongelmaan on tallentaa käyttäjän tiedot **evästeeseen** (cookie), joka tallentuu selainkoneeseen. Silloin, kun koneella on eväste käytössään käyttäjätunnuksen ja salasanan asemesta tarkistetaan evästeen tiedot. Jos ne löytyvät selainkoneesta eivätkä ne ole ajallisesti vanhentuneita, voidaan jatkaa palvelimen käyttämistä.