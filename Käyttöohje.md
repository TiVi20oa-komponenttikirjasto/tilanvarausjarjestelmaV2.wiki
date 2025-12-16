# 1. Tilanvarausjärjestelmä - Käyttöohjeet

1. Peruskäyttäjän ohjeet
2. Tilan omistajan ohjeet
3. Järjestelmänvalvojan ohjeet

## Peruskäyttäjän ohjeet

## 1. Rekisteröityminen

Vaihe 1: Mene sovelluksen etusivulle. 
Avaa selain ja mene osoitteeseen `http://127.0.0.1:8000/` (kehitys-sivu) sovelluksen osoite.

Vaihe 2: Napsauta "Rekisteröidy" -linkki

Vaihe 3: Täytä rekisteröintilomake

| Kenttä | Kuvaus |
|---|---|
Etunimi | Sinun etunimi |
Sukunimi | Sinun sukunimi |
Käyttäjänimi | Järjestelmässä käytettävä nimi (ei välejä) |
Sähköpostiosoite | Sähköpostiosoitteesi (varmista oikeinkirjoitus) |
Puhelinnumero | Puhelinnumerosi (valinnainen) |
Salasana | Vahva salasana (vähintään 8 merkkiä) |
Salasanan vahvistus | Kirjoita sama salasana uudelleen |

Vaihe 4: Napsauta "Rekisteröidy" -painiketta

- Järjestelmä luo sinulle käyttäjätilin
- Sinut ohjataan kirjautumissivulle

## 2. Kirjautuminen

Vaihe 1: Napsauta "Kirjaudu" -painiketta navigaatiosta

Vaihde 2: Täytä kirjautumistieto

| Kenttä | Kuvaus |
|---|---|
Käyttäjänimi | Rekisteröinnissä luomasi käyttäjänimi
Salasana | Rekisteröinnissä valitsemasi salasana

Vaihe 3: Napsauta "Kirjaudu" -painiketta

- Järjestelmä vahvistaa tietosi ja kirjaa sinut sisään
- Pääset sovelluksen kaikkiin ominaisuuksiin

Huomio: Jos unohdat salasanasi, ota yhteyttä järjestelmänvalvojaan.

## 3. Tilojen etsiminen ja suodattaminen

Vaihe 1: Siirry tilojen sivulle

- Napsauta "Tilat" navigaatiossa tai mene osoitteeseen /spaces/

Vaihe 2: Näet tilakorteissa seuraavat tiedot:

-> `Tilan ID`, `Tilan tyyppi`, `Sijainti (Maakunta)`, `Osoite ja kunta`, `Palvelutyyppi`, `Koko`, `Kapasiteetti`.

Vaihe 3: Käytä suodattimia tilojen etisimiseksi (valinnainen)

ID: Kirjoita tilan ID-numero jos tiedät sen

Sijainti: Kirjoita maakunta (esim. "Uusimaa", "Varsinais-Suomi")

Kunta: Kirjoita kunnan nimi (esim "Helsinki", "Turku")

Tilan tyyppi: Valitse lista
- Kaikki tyypit
- Toimisto
- Kokoushuone
- Konferenssihuone
- Tapahtumatila

Julkisuus
- Kaikki julkisuudet
- Julkinen (Kaikille avoin)
- Yksityinen (rajoitettu)

Palvelutyyppi
- Kaikki palvelut
- Vuokra (maksetaan käytöstä)
- Laina (ilmainen käyttö)

Koko neliömetrit: Anna pienin ja suurin koko
- Min: esim. 20
- Max: esim.20

Vaihe 4: Napsauta "Hae" -painiketta

- Järjestelmä näyttää suodatetut tilat
- Napsauta "Tyhjennä" jos haluat poistaa suodattimet ja nähdä kaikki tilat.

## 4. Tilan varaaminen

Vaihe 1: Valitse tila ja napsauta "Näytä tiedot & varaa"

- Näet yksityiskohtaiset tilan tiedot
- Näet vuosikalenterin varaustilanteen

Vaihe 2: Tutustu tilan tietoihin

Näkyvissä olevat tiedot:
- ID: Tilan tunniste
- Sijainti (maakunta): Tilan maakunta
- Osoite: Tilan fyysinen osoite
- Tilan tyyppi: Mikä tilan tyyppi on
- Palvelutyyppi: Vuokra vai laina
- Tilan julkisuus: Julkinen vai yksityinen
- Tilan koko: Neliömetrit
- Tilan kapasiteetti: Montako henkilöä mahtuu

Vaihe 3: Tee varaus kalenterin avulla

Kalenterin värikoodaus:

| VÄRI | MERKITYS |
|---|---|
Punainen | Muiden varaama (ei voi varata) |
Oranssi | Sinun varaama (voit perua)
Vihreä | Valitsemasi päivät varattavaksi |
Keltainen | Tämän hetkinen päivä |

Varaaminen: 
- Valitse haluamasi vapaat päivät väri valkoisella ja kun varaat niitä ne muuttuvat vihreäksi. 
- Voit maalata päivät vetämällä aloitus päivästä siihen päivään johon asti haluat tehdä varauksen.
- Jos teit virheen, napsauta "Tyhjennä valinnat" -painiketta ja aloita uudelleen. Edellyttää sitä ettei ole jo hyväksynyt varausta.

Vaihe 4: Täytä varaajan tiedot

Jos olet kirjautunut:
- Tiedot täytetään automaattisesti
- Voit tarkastaa että ne ovat oikein

Jos et ole kirjautunut:
- Täytä nimesi
- Täytä sähköpostiosoitteesi
- Täytä puhelinnumerosi (valinnainen)

Vaihe 5: Tarkista varaus ja vahvista
- Tarkista valitut päivät 
- Tarkista varaajan tiedot
- Napsauta "Vahvista varaus" -painiketta

Vaihe 6: Varaus vahvistetaan
- Järjestelmä tallentaa varauksesi
- Näet vahvistussanoman
- Kalenterissa näkyvät päivät muuttuvat oranssiksi (omat varaukset)

## 5. Varausten hallinta

Varausten katseleminen:

1. Kirjaudu sisään
2. Etsi navigaatiosta "Profiili" tai "Omat varaukset" -linkki
2. Näet listan kaikista varauksistasi

Varausten peruuttaminen:

Tapa 1: Tilojen sivulta

1. Siirry tilojen sivulle (/spaces/)
2. Kirjautuneena käyttäjänä näet sivupalkissa "Omat varaukset"
3. Etsi peruutettava varaus
4. Napsauta "Peruuta" -painiketta
5. Vahvista kysymykseen "Haluatko varmasti peruuttaa varauksen?"
6. Varaus peruutetaan

Tapa 2: Tilan tiedot -sivulta

1. Avaa tila jonka varausta haluat peruuttaa
2. Kalenterissa näet omat varaukset (oranssi)
3. Napsauta oranssilla värillä olevaa päivää
4. Napsauta "Peruuta varaus" -painiketta
5. Vahvista peruutus

## 6. Profiilin hallinta
Profiilin katseleminen:
1. Kirjaudu sisään
2. Napsauta `kirjautunut` nappia
3. Näet seuraavat tiedot Oma profiili: `Käyttäjänimi`, `Sähköposti`, `Etunimi`, `Sukunimi`, `Liittynyt`, `Muokkaa profiilia`, `Omat varaukset`, `Luo tila`, `Omat tilat`.

## Profiilin muokkaaminen:
1. Kirjaudu sisään
2. Napsauta `kirjautunut` nappia
3. Napsauta `Muokkaa profiilia`
4. Muuta haluamasi tiedot:
- `Käyttäjä`
- `Sähköposti`
- `Etunimi`
- `Sukunimi`
5. Napsauta `Tallenna muutokset` (Jos haluat peruttaa muutokset, paina peruta nappia)
6. Tiedot päivitetään

## Salasanan muokkaaminen:
1. Kirjaudu sisään
2. Napsauta `kirjautunut` nappia
3. Napsauta `Muokkaa profiilia`
4. Täytä lomake
- `Nykyinen salasana (varmistukseski)`
- `Uusi salasana`
- `Uusi salasana (uudelleen)`
4. Napsauta `Vaihda salasana` -painiketta
5. Salasana vaihtuu ja sinut ohjataan kirjautumissivuille

# 2. Tilan omistajan ohjeet
1. Tilan omistaja on käyttäjä, jonka omistuksessa jokin tila on. Omistaja voi hallita omia tilojaan.
2. Oman tilan pystyy luomaan, kun on rekisteröitynyt käyttäjäksi
3. Kun näpäytät omat tilat, näet kaikki omat tilasi
4. Tilakortissa on nämä tiedot
- `Sijainti (Maakunta)`
- `Osoite`
- `Kunta`
- `Tyyppi`
- `Palvelutyyppi`
- `Julkisuus`
- `Koko`
- `Kapasiteetti`
5. Tiloja pystyy muokkaamaan ja poistamaan halutessaan
6. Tilaa luotaessa täytetään kaikki tilakortin vaadittavat tiedot. 

## Oman tilan hallinta Admin-paneelin kautta:
1. Kirjaudu sisään Django Administration /admin/ puolelle
2. Näet tilat `Spaces` puolella.

oman tilan muokkaaminen:
1. Admin-paneelissa valitse oman tilasi
2. Muuta haluamasi tiedot:
- `Sijainti (Maakunta)`
- `Osoite`
- `Kunta`
- `Tyyppi`
- `Palvelutyyppi`
- `Julkisuus`
- `Koko`
- `Kapasiteetti`
3. Napsauta "Save"

oman tilan poistaminen: Paina tilanmuokkauksessa `Delete` nappia, jos haluat poistaa tilan

## Varausten katseleminen Admin paneelista:
1. Kirjaudu sisään Django Administration /admin/ puolelle
2. Valitse → "Events"
3. Näet kaikki varaukset

Tilassa olevat varaukset:
1. Siirry tilojen sivuille /spaces/
2.Näet kalenterissa kaikki tilalla olevat varaukset.

# 3. Järjestelmänvalvojan ohjeet
Järjestelmänvalvoja (Admin) hallinnoi koko järjestelmää ja admin oikeudet kattavat:
- `Uusien tilojen luomisen`
- `Tilojen poistamisen`
- `Varausten hallinnan`
- `Käyttäjäoikeuksien hallinta`
- `Tilan omistajien määritteleminen`

## 1. Admin-paneelin pääsy
Vaihe 1: Siirry osoitteeseen `/admin/`
Vaihe 2: Kirjaudu sisään Django Administration /admin/ puolelle
- Käytä `superuser-tunnusta`
- `Käyttäjänimi` ja `Salasana` jotka loit alussa.
Vaihe 3: Tämän jälkeen näet admin-paneelin päävalikon

## 2. Tilojen hallinta
Tilojen listaus: 
1. Admin-paneelissa napsauta -> `spaces`
2. Näet kaikki järjestelmän tilat taulukosta 

Sarakkeet taulukossa:
- `ID: Tilan tunniste`
- `Owner: Tilan omistaja`
- `Location: Tilan sijainti`
- `Address: Osoite`
- `Municipality: Kunta`
- `Publicity: Julkisuus`
- `Service Type: Palvelutyyppi`
- `Size: Koko`
- `Capacity: Kapasiteetti`

## 3. Uuden tilan lisääminen:
1. Napsauta `Add space` - painiketta
2. Täytä kaikki vaaditut kentät

| PAKOLLINEN TIETO | SELITYS |
|---|---|
OWNER | VALITSE KÄYTTÄJÄ (TILAN OMISTAJA) |
TYPE | VALITSE: OFFICE, MEETING_ROOM, CONFERENCE_ROOM, EVENT_SPACE |
LOCATION | MAAKUNTA (ESIM. "UUSIMAA") |
ADDRESS | KATUSOITE (ESIM. "TESTIKATU 1" )
MUNICIPALITY | KUNNAN NIMI (ESIM. "HELSINKI")
PUBLICITY | VALITSE : PUBLIC (JULKINEN) TAI PRIVATE (YKSITYINEN) |
SERVICE TYPE | VALITSE: RENTAL (VUOKRA) TAI LOAN (LAINA)
SIZE | NELIÖMETRIT (ESIM. "50") |
CAPACITY | HENKILÖMÄÄRÄ (ESIM. "10")

3. Täytä valinnaiset kentät
4. Napsauta "Save" -painiketta
5. Tila luodaan ja se näkyy tilojen listassa.

## 4. Tilan muokkaaminen: 
1. Napsauta muokattavaa tilaa
2. Muuta haluamasi kentät
3. Napsauta "Save"

## 5. Tilan poistaminen
1. Valitse tila /spaces/ kohdasta ja paina poista niin tila poistuu listalta

## 6 Varausten hallinta
Varausten listaus: 
1. Admin-paneelissa napsauta → "Events"
2. Näet kaikki varaukset taulukossa

Varausten sarakkeet:
- `ID: Varauksen tunniste`
- `User: varauksen tekijä`
- `Reserver Email: Varaajan sähköposti`
- `Title: Varattu` 
- `Start: Varauksen loppumisaika`
- `End: Varauksen loppumisaika`

Varausten tarkastelu Django Administration /admin/ puolella
1. Napsauta varauksen ID:tä
2. Näet kaikki varauksen tiedot

Varauksen Poistaminen:

1. Mene varausten listaan
2. Valitse poistettava varaus (valintaruutu)
3. Valitse "Delete selected events" pudotusvalikosta
4. Napsauta "Go"
5. Vahvista
6. Varaus poistetaan

Uuden varauksen luominen (admin):
1. Napsauta "Add Event"
2. Täytä:
- Space: Valitse varataan tila
- User: Valitse varauksen tekijä
- Start: Varauksen alkamisaika
- End: Varauksen loppumisaika
- Reserver Email: Varaajan sähköposti
3. Napsauta "Save"

## 7. Käyttäjien hallinta
Käyttäjien Listaus:

1. Admin-paneelissa napsauta "Authentication and Authorization" → "Users"
2. Näet kaikki käyttäjät

Käyttäjän Tarkastelu:

1. Napsauta käyttäjän nimeä listasta
2. Näet käyttäjän tiedot ja kaikki hänen tekemänsä varaukset

Staff-oikeuksien Antaminen:

1. Avaa muokattava käyttäjä
2. Merkitse "Staff status" -valintaruutu
3. Napsauta "Save"
4. Käyttäjä näkee nyt admin-paneelin

Superuser-oikeuksien Antaminen:

1. Avaa muokattava käyttäjä
2. Merkitse sekä "Staff status" että "Superuser status"
3. Napsauta "Save"
4. Käyttäjällä on kaikki oikeudet

Käyttäjän Poistaminen:

1. Mene käyttäjien listaan
2. Valitse poistettava käyttäjä
3. Valitse "Delete selected users" pudotusvalikosta
4. Napsauta "Go"
5. Vahvista
6. Käyttäjä poistetaan (myös hänen varauksensa)
