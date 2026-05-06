# Ajoneuvojen paikannustiedot
Ajoneuvojen paikannustiedot saadaan `app.paikannin.com`-osoitteesta API-kutsujen avulla. Seuraavassa esimerkissä haetaan Rasekon kaikkien ajoneuvojen nykyinen sijainti URL-osoitteesta `https://app.paikannin.com/public/api/devices/location/allpublic`. Kyselyn otsakkeisiin lisätään `API_KEY`-otsake, jonka arvoksi annetaan yrityksen toimittaman avaimen arvo. **Avain on tallennettu Vainion Dropboxiin**. Se löytyy myös Vainion sähköpostista ja lokan opettajankoneelta: `"C:\Users\MikaVainio.STARASOFT\Documents\Paikannin.comn API-avain.txt"`. Lopullisessa sovelluksessa se tallennetaan `.env`-tiedostoon ja estetään `.env`:n päivittäminen repositorioon.

Seuraavassa kuvassa on tehty kysely, joka palauttaa kaikkien ajoneuvojen sijainnin. Kyselyn tekemiseen on käyttetty Visual Studio Coden **Thunder Client**-laajennusta. Sen huonona puolena on se, ettei kyselyitä voi tallentaa ilmaisversiolla.

![Api-kyselyn testaaminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/APIKEY.png)

API-kysely palauttaa seuraavan tulosjoukon:

```json
[
  {
    "altitude": 0,
    "deviceId": 104619,
    "deviceName": "FNK-129",
    "heading": 0,
    "lat": 60.47749710083008,
    "lon": 22.165159225463867,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:22:19Z",
    "timestamp": 1770898939000
  },
  {
    "altitude": 0,
    "deviceId": 98457,
    "deviceName": "FPB-343",
    "heading": 0,
    "lat": 60.4775390625,
    "lon": 22.165109634399414,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:59:20Z",
    "timestamp": 1770901160000
  },
  {
    "altitude": 0,
    "deviceId": 110844,
    "deviceName": "FPV-789",
    "heading": 0,
    "lat": 60.479000091552734,
    "lon": 22.162464141845703,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:20:39Z",
    "timestamp": 1770978039000
  },
  {
    "altitude": 0,
    "deviceId": 59640,
    "deviceName": "OXZ-915",
    "heading": 0,
    "lat": 60.477760314941406,
    "lon": 22.165241241455078,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:01:53Z",
    "timestamp": 1770976913000
  },
  {
    "altitude": 0,
    "deviceId": 70417,
    "deviceName": "XOE-689",
    "heading": 0,
    "lat": 60.479007720947266,
    "lon": 22.16250991821289,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T08:04:26Z",
    "timestamp": 1770969866000
  },
  {
    "altitude": 0,
    "deviceId": 98437,
    "deviceName": "XUX-682",
    "heading": 0,
    "lat": 60.67884826660156,
    "lon": 21.970617294311523,
    "namedLocations": [],
    "speed": 0,
    "timest": "2026-02-13T07:23:11Z",
    "timestamp": 1770967391000
  }
]
```

# Paikannin-palvelun käyttäminen Fetch-kirjaston avulla

Järjestelmässä käytetään API-kutsuja. Selainkäyttäjä saa omalta sovelluspalvelimelta dataa rajapinnan (Application Interface, API) kautta. Oma palvelin puolestaan hakee ajoneuvojen sijaintitiedot **paikannin.com**-palvelun rajapinnan kautta. Sen käyttämiseen tarvitaan erillinen avain (API-key), joka on vain oman palvelimen käytössä. Sitä ei milloinkaan paljasteta selainsovellukselle. Toimintaperiaate ilmenee seuraavasta kaaviosta:

![API-kutsujen käyttäminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/apicall.png)

Autolainaus-sovelluksen palvelimella on omat URL-osoitteet API-kutujen tekemistä varten. Käyttäjän selain hakee auton paikkatiedon `.handlebars`-tiedostoon upotetun skriptin perusteella oman palvelimen kautta. Auton paikantamiseen ja kartan piirtämiseen tarvittava koodi on seuraava:

```handlebars
         <script>
                // Async function to get data from server API
                const loadJsonData = async() => {

                    // Get vehicles registernumber from element and construct an api call
                    let queryRegister = document.getElementById('register').innerHTML;
                    let apicall = '/api/vehiclePositionData?register='+queryRegister;

                    // Use Javascript native fetch function to get data
                    const response = await fetch(apicall);

                    // Get data as json
                    const jsonData = await response.json();

                    // Convert it back to object
                    const data = await JSON.parse(jsonData);
                
                    // Get individual properties
                    let latitude = data.lat;
                    let longitude = data.lon;
                    let register = data.register;
                    
                    // Initialize the map and set its view to the specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([latitude, longitude], 16);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add a marker at the specified coordinates
                    let marker = L.marker([latitude, longitude]).addTo(rasekomap);

                    // Set the popup text by handlebars variable
                    marker.bindPopup(`{{register}}`);
                }

                // Call the function
                loadJsonData();
            </script>
```
Palvelinsovelluksen `app.js`-tiedostossa on URL-reititys, joka palauttaa tarvittavat tiedot. Seuraavassa esimerkissä annetaan esimerkkinä kiinteät paikkatiedot:

```javascript
app.get('/api/vehiclePositionData', (req, res) =>{

    register = req.query.register
    console.log(register)

    // Example data as JavaScipt object from external source
    let data = {lat: 60.4786,
                lon: 22.1636,
                register: register
    }

    // Convert data to JSON
    let jsonData = JSON.stringify(data)
    
    // Send JSON-data as response
    res.json(jsonData)
})

```

Silloin, kun palvelin hakee dynaamisesti tiedot toiselta palvelimelta, URL-reititys käyttää `fetch`-funktiota lukeakseen tietot paikannin.com:n API-kutsujen avulla. Ne on suojattu API-avaimella, joka on lisättävä API-kutsun otsaketietoihin (HTTP header). Seuraavassa esimerkissä on kuvattu, miten otsaketietoihin lisätään API-avain.

```javascript
// Vaadittu URL
fetch("https://api.example.com/data", {
  // tehdään pyyntö GET metodina
  method: "GET",

  // Headerin käyttö
  headers: {
    "Authorization": "Bearer YOUR_TOKEN"
  }
})
  // Response kääntää datan JSON muodossa
  .then(response => response.json())

  // Tulostetaan sivulta tuleva tieto konsoliin
  .then(data => console.log(data))

  // Catch hoitaa vikatilanteen ja tulostaa vian konsoliin
  .catch(error => console.error(error));
```


# Paikannin-palvelun käyttäminen Requests-kirjaston avulla

**Requests** on kirjasto, jonka avulla Python-sovellus pystyy hakemaa dataa Web-palveluista. Seuraavassa koodikatkelmassa on esimerkki kirjaston käyttämisestä. Kirjasto asennetaan komennolla `pip install requests`.

> ⚠️  Teamsissa oleva alkuperäinen requests-kirjaston ohje on vanhentunut, eikä toimi kuvatulla tavalla. Lisäksi paikannin.com:n ohjeessa on ylimääräiset aaltosulkeet syntaksissa. Ajatus on ilmeisesti ollut, että niillä kuvataan muuttuvia parametreja.

```python
from lendingModules import dbOperations
from lendingModules import cipher
import requests
import json


# Rutiini, joka lukee asetukset, jos ne ovat olemassa
try:
    # Avataam asetustiedosto ja muutetaan se Python sanakirjaksi
    with open('settings.json', 'rt') as settingsFile: # With sulkee tiedoston automaattisesti
        
        jsonData = settingsFile.read()
        currentSettings = json.loads(jsonData)
    
    # Puretaan salasana tietokantaoperaatioita varten  
    plainTextPassword = cipher.decryptString(currentSettings['password'])

    print('Salasana on selväkielisenä', plainTextPassword)
        
# Jos asetusten luku ei onnistu, näytetäänvirheilmoitus
except Exception as error:
    title = 'Tietokanta-asetusten luku ei onnistunut'
    text = 'Tietokanta-asetuksien avaaminen ja salasanan purku ei onnistunut'
    print(title)
    

def saveReturnData():
    
    dbSettings = currentSettings
    dbSettings['password'] = plainTextPassword # Vaihdetaan selväkieliseksi
    dbConnection = dbOperations.DbConnection(dbSettings)
    registerNumber = f"'FNK-129'" # Tekstiä -> lisää ':t

    # dbConnection.updateReturnTimeStamp('lainaus', 'palautusaika', 'rekisterinumero', criteria)
    
    # Haetaan palautettavan auton lainausnumero
    #lendingId = dbConnection.getNotReturnedId(registerNumber)

    """  # Päivitetään palautuksen ajankohta
    dbConnection2 = dbOperations.DbConnection(dbSettings)
    dbConnection2.setReturnTimestamp(lendingId)

    # Haetaan aloitus ja päättymisaika lainauksesta
    # Päivitetään palautuksen ajankohta
    dbConnection3 = dbOperations.DbConnection(dbSettings)
    timeStamps = dbConnection3.getTimestamps(lendingId)
    startTime = timeStamps[0]
    endTime = timeStamps[1]

    # Haetaan auton paikannin.com:n laitetunnus
    dbConnection4 = dbOperations.DbConnection(dbSettings)
    deviceId = dbConnection4.getDeviceId(registerNumber) """

    # Haetaan paikannin.com:n API-avain tietokannasta
    print(dbSettings)
    dbConnection5 = dbOperations.DbConnection(dbSettings)
    apiKey = dbConnection5.getSettingsValue('paikkatietoAPI')
    print('API:n pituus on', len(apiKey))

    deviceId = 104619
    startTime = '2026-03-22T08:00:00Z'
    endTime = '2026-03-27T10:00:00Z'
    

    # Define URL for API call
    baseurl = f'https://app.paikannin.com/public/api/devices/routes/nopoints/'
    extension = f'{deviceId}/{startTime}/{endTime}'
    url = baseurl + extension
    # url = "https://app.paikannin.com/public/api/devices/routes/nopoints/104619/2026-03-22T08:00:00Z/2026-03-27T10:00:00Z"

    print(' URL on:', url)

    payload = ""
    headersApi = f'{apiKey}'
    headers = {
    "Accept": "*/*",
    "Accept-Encoding": "gzip, deflate, br",
    "User-Agent": "EchoapiRuntime/1.1.0",
    "Connection": "keep-alive",
    "API_KEY": headersApi
    }
    print('header on', headers)

    response = requests.request("GET", url, data=payload, headers=headers)

    print(response.text)

saveReturnData()

```
Toinen vaihtoehto on käyttää `HTTP`-kirjastoa, jolloin itse hakukomento näyttäisi seuraavalta:

```python
import http.client

conn = http.client.HTTPSConnection("app.paikannin.com")

payload = ""

headers = {
    'Accept': "*/*",
    'Accept-Encoding': "gzip, deflate, br",
    'Connection': "keep-alive",
    'API_KEY': {headersApi}
    }

conn.request("GET", "/public/api/devices/routes/nopoints/104619/2026-03-22T08:00:00Z/2026-03-27T10:00:00Z", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```
Visual Studio Codessa on useita eri vaihtoehtoja HTTP-pyyntöjen lähettämiseen ja vastausten tarkasteluun. Seuraavassa kuvassa on **EchoAPI**-laajennuksen avulla tehty kysely ajoneuvon sijainnista:

![Kysely paikannin.com apin avulla](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/EchoApi.png)

## Ajoneuvon ajopäiväkirjatietojen hakeminen

Ajopäiväkirjaan tarvittavat tiedot saadaan kyselyllä: `get https://app.paikannin.com/public/api/devices/routes/nopoints/{deviceId}/{startTime}/{endTime}`.

> ⚠️ Huomaa syntaksissa olevat aaltosulkeet eivät kuulu url:n merkkijonoon, vaan niillä viitataan parametreihin, jotka saadaan jostakin muuttujasta!

![Ajoon liittyvät osoitteet](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/AutonReittiAjoPK.png)