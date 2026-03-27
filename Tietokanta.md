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

| Objekti | Tyyppi | Oikeudet | Sovellus |
|---|---|---|---|
kaikki tietokannat | tietokanta | login | työpöytä
ajossa | näkymä | select, reference (rx) | työpöytä
vapaana | näkymä | select, reference (rx) | työpöytä
ajopaivakirja | näkymä | select, reference (rx) | työpöytä, web
autoittain | näkymä | select, reference (rx) | työpöytä, web
autojen_tila | näkymä | select, reference (rx) | web
aktiivinen_ajo | näkymä | select, reference (rx) | web
web_autojen_tila | näkymä | select, reference (rx) | web
webaktiivinen_ajo | näkymä | select, reference (rx) | web
webajopaivakirja | näkymä | select, reference (rx) | web
webkuljettajat | näkymä | select, reference (rx) | web
webrekisterit | näkymä | select, reference (rx) | web
webtarkoitukset | näkymä | select, reference (rx) | web
webuser | taulu | select, reference (rx) | web
paikkatieto | taulu | seleclt, insert, reference (rwx) | työpöytä, web

Muihin tietokantobjekteihin `websovellus`-roolilla ei ole oikeuksia.

## Työpöytäsovelluksen näkymät
Työpöytäsovellusten käyttämät näkymät on dokumentoitu [Autolainaus hallinta -sovelluksen repositoriossa](https://github.com/TiViOpetus/Autolainaus_hallinta).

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
Autojen tilatiedon saamiseksi luotiin näkymä `autojen_tila`, jota käytetään sivulla `vehicleList.handlebars`:

```sql
CREATE VIEW autojen_tila AS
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
`websovellus`-käyttäjälle annetaan `SELECT`- ja `REFERENCES`-oikeus näkymään.

Näkymä `aktiivinen_ajo` hakee tietokannasta ajossa olevan auton tiedot. Sitä käytetään `vehicleDetail.handlebars`-sivun tuottamiseen.

```sql
-- View: public.aktiivinen_ajo

-- DROP VIEW public.aktiivinen_ajo;

CREATE OR REPLACE VIEW public.aktiivinen_ajo
 AS
 SELECT rekisterinumero,
    (etunimi::text || ' '::text) || sukunimi::text AS kuljettaja,
    tarkoitus,
    otto
   FROM ajopaivakirja
  WHERE palautus IS NULL;

ALTER TABLE public.aktiivinen_ajo
    OWNER TO postgres;

GRANT ALL ON TABLE public.aktiivinen_ajo TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.aktiivinen_ajo TO websovellus;

```

## Näkymät ajopäiväkirjan suodattamiseen
Ajopäiväkirjojen tietoja suodatetaan `filterDiary.handlebars`-sivun avulla. Lomakkeen luetteloruutujen arvot haetaan näkymistä.

![Suodatuslomake](https://github.com/Raision-seudun-koulutuskuntayhtyma/WebAuto/blob/dev-appframe/docs/pictures/Suodatusvalinnat.png)

### Webajot-näkymä

```sql
-- View: public.webajot

-- DROP VIEW public.webajot;

CREATE OR REPLACE VIEW public.webajot
 AS
 SELECT rekisterinumero,
    tarkoitus,
    (sukunimi::text || ' '::text) || etunimi::text AS nimi,
    otto,
    palautus
   FROM ajopaivakirja
  ORDER BY rekisterinumero, otto DESC;

ALTER TABLE public.webajot
    OWNER TO postgres;
COMMENT ON VIEW public.webajot
    IS 'Tiivistetty ajopäiväkirja web-sovellusta varten';

GRANT ALL ON TABLE public.webajot TO postgres;
GRANT SELECT ON TABLE public.webajot TO websovellus;

```
### Webkuljettajat-näkymä

```sql
-- View: public.webkuljettajat

-- DROP VIEW public.webkuljettajat;

CREATE OR REPLACE VIEW public.webkuljettajat
 AS
 SELECT DISTINCT nimi
   FROM webajot
  ORDER BY nimi;

ALTER TABLE public.webkuljettajat
    OWNER TO postgres;

GRANT ALL ON TABLE public.webkuljettajat TO postgres;
GRANT SELECT ON TABLE public.webkuljettajat TO websovellus;

```

### Webrekisterit-näkymä
```sql
-- View: public.webrekisterit

-- DROP VIEW public.webrekisterit;

CREATE OR REPLACE VIEW public.webrekisterit
 AS
 SELECT DISTINCT rekisterinumero
   FROM webajot
  ORDER BY rekisterinumero;

ALTER TABLE public.webrekisterit
    OWNER TO postgres;

GRANT ALL ON TABLE public.webrekisterit TO postgres;
GRANT SELECT ON TABLE public.webrekisterit TO websovellus;

```
### Webtarkoitukset-näkymä

```sql
-- View: public.webtarkoitukset

-- DROP VIEW public.webtarkoitukset;

CREATE OR REPLACE VIEW public.webtarkoitukset
 AS
 SELECT DISTINCT tarkoitus
   FROM webajot
  ORDER BY tarkoitus;

ALTER TABLE public.webtarkoitukset
    OWNER TO postgres;

GRANT ALL ON TABLE public.webtarkoitukset TO postgres;
GRANT SELECT ON TABLE public.webtarkoitukset TO websovellus;

```
### Web_autojen_tila-näkymä
```sql
-- View: public.web_autojen_tila

-- DROP VIEW public.web_autojen_tila;

CREATE OR REPLACE VIEW public.web_autojen_tila
 AS
(
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status,
            false AS ajossa
           FROM auto
          WHERE auto.kaytettavissa = true
        EXCEPT
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status,
            false AS ajossa
           FROM auto
             JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
          WHERE auto.kaytettavissa = true AND lainaus.palautusaika IS NULL
) UNION
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    auto.henkilomaara,
    auto.automaatti,
    'ajossa'::text AS status,
    true AS ajossa
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
  WHERE auto.kaytettavissa = true AND lainaus.palautusaika IS NULL
  ORDER BY 6 DESC;

ALTER TABLE public.web_autojen_tila
    OWNER TO postgres;

GRANT ALL ON TABLE public.web_autojen_tila TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.web_autojen_tila TO websovellus;
```
### Webaktiivinen_ajo-näkymä
```sql
-- View: public.webaktiivinen_ajo

-- DROP VIEW public.webaktiivinen_ajo;

CREATE OR REPLACE VIEW public.webaktiivinen_ajo
 AS
 SELECT rekisterinumero,
    (etunimi::text || ' '::text) || sukunimi::text AS kuljettaja,
    tarkoitus,
    to_char(otto, 'YYYY-MM-DD HH24:MI:SS'::text) AS otto
   FROM ajopaivakirja
  WHERE palautus IS NULL;

ALTER TABLE public.webaktiivinen_ajo
    OWNER TO postgres;

GRANT ALL ON TABLE public.webaktiivinen_ajo TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.webaktiivinen_ajo TO websovellus;
```
### Webajopaivakirja-näkymä

```sql
-- View: public.webajopaivakirja

-- DROP VIEW public.webajopaivakirja;

CREATE OR REPLACE VIEW public.webajopaivakirja
 AS
 SELECT rekisterinumero,
    tarkoitus,
    (sukunimi::text || ' '::text) || etunimi::text AS nimi,
    to_char(otto, 'YYYY-MM-DD HH24:MI:SS'::text) AS otettu,
    to_char(palautus, 'YYYY-MM-DD HH24:MI:SS'::text) AS palautettu
   FROM ajopaivakirja
  WHERE palautus IS NOT NULL
  ORDER BY rekisterinumero, otto DESC;

ALTER TABLE public.webajopaivakirja
    OWNER TO postgres;

GRANT ALL ON TABLE public.webajopaivakirja TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.webajopaivakirja TO websovellus;
```

### webuser-taulu
Taulussa on käyttäjätunnuksena toimiva sähköpostiosoite, salasana sekä käyttäjärooli: opiskelija, opettaja tai hallinto.

```sql
-- Table: public.webuser

-- DROP TABLE IF EXISTS public.webuser;

CREATE TABLE IF NOT EXISTS public.webuser
(
    email character varying(200) NOT NULL,
    password character varying(64) NOT NULL,
    user_role character varying(30) NOT NULL DEFAULT 'opiskelija',
    CONSTRAINT webusers_pkey PRIMARY KEY (email)
)


ALTER TABLE IF EXISTS public.webuser
    OWNER to postgres;

REVOKE ALL ON TABLE public.webuser FROM websovellus;

GRANT ALL ON TABLE public.webuser TO postgres;

GRANT SELECT, REFERENCES ON TABLE public.webuser TO websovellus;

```
> ⚠️ Taulujen tekstikenttien tietotyyppinä on character varying. Kentästä luetaan sovellukseen vain ne merkit, mitä on käytetty. Jos tietotyypiksi valitaan character, myös sovellukseen tulevat myös täytemerkit (padding). Esim. rooli opiskelija on `opiskelija            `. Siitä on poistettava lopussa olevat tyhjät, jotta voidaan tehdä vertailu tyyliin `if user_role == 'opiskelija'`

### Paikkatieto

```sql
-- Table: public.paikkatieto

-- DROP TABLE IF EXISTS public.paikkatieto;

CREATE TABLE IF NOT EXISTS public.paikkatieto
(
    kirjaus_id serial NOT NULL,
    device_id integer NOT NULL,
    drive_start_timest character varying(30) NOT NULL,
    drive_stop_timest character varying(30) NOT NULL,
    route_start_position json NOT NULL,
    route_stop_position json NOT NULL,
    drive_start_odo integer NOT NULL,
    drive_stop_odo integer NOT NULL,
    CONSTRAINT paikkatieto_pkey PRIMARY KEY (kirjaus_id)
);
```