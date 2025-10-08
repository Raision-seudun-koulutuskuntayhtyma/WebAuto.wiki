# Postgresql-palvelin
Palvelimen asetukset ovat seuraavat:

```javascript
// Määritellään tietokantayhteyden parametrit
const pool = new Pool({
    user: 'websovellus',
    password: 'Q2werty7',
    host: '127.0.0.1',
    port: '5432',
    database: 'autolainaus'
});
```

Käyttäjällä `websovellus` on seuraavat oikeudet tietokantaobjekteihin:

| Objekti | Tyyppi | Oikeudet |
|---|---|---|
kaikki tietokannat | tietokanta | login
ajossa | näkymä | select, reference (rx)
vapaana | näkymä | select, reference (rx)
ajopaivakirja | näkymä | select, reference (rx)
autoittain | näkymä | select, reference (rx)
autojen_tila | näkymä | select, reference (rx)
aktiivinen_ajo | näkymä | select, reference (rx)

Muihin tietokantobjekteihin `websovellus`-roolilla ei ole oikeuksia.

## Web-sovelluksen näkymät
Selainpohjaista sovellusta ajatellen tietokantaan tehtiin uusia näkymiä. Niiden käyttämiseen luotiin uusi käyttäjärooli `websovellus`.

Käyttäjätunnus voidaan luoda seuraavalla komennolla:
```sql
-- Role: websovellus
-- DROP ROLE IF EXISTS websovellus;

CREATE ROLE websovellus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:CT+8QCdqwzCdubnkUsy9+w==$5X3iU53rqFI+S+S2DP8TT9ZuxK3DnvPUwWGph/VdYPo=:SoofVwqf7dtqxBu0OE4zsddUnG4bV961J6qJ+WPGbNY=';
```
Autojen tilatiedon saamiseksi luotiin näkymä `autojen_tila`:

```sql
(
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status
           FROM auto
          WHERE auto.kaytettavissa = true
        EXCEPT
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status
           FROM auto
             JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
          WHERE auto.kaytettavissa = true AND lainaus.palautusaika IS NULL
) UNION
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    auto.henkilomaara,
    auto.automaatti,
    'ajossa'::text AS status
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
  WHERE auto.kaytettavissa = true AND lainaus.palautusaika IS NULL;
```