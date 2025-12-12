# Tilanvarausjärjestelmä kaikkien tilojen varaamiseen/vuokraamiseen.
Wikissä on käyttöohjeet ja ohjeita ohjelmistokehittäjälle, sovelluksen jatkokehitystä varten.

## Tilanvarausjärjestelmän toiminta
Järjestelmän tarkoituksena on tarjota käyttäjälle tilanvarausjärjestelmä, jonka kautta voidaan varata/vuokrata tiloja yksityisiltä ja julkisilta toimijoilta. Käyttäjä näkee vapaana olevat tilat ja pystyy valitsemaan niistä itselle parhaan sopivan vaihtoehdon. Käyttäjä näkee myös, jos tilat ovat varatut, jotta ei pysty varaamaan/vuokraamaan päällekkäin tilaa muiden käyttäjien kanssa. Peruskäyttäjät näkee myös kaikki omat varaukset ja ajankohdat varauksille ja näin ollen pystyy myös muokkaamaan ja peruttamaan niitä. Käyttäjä näkee myös tilojen koot ja pystyy valitsemaan itselleen tilan, jossa järjestää tilaisuus tietylle henkilömäärälle. Ylläpitäjä käyttäjä pystyy tekemään varauksia, näkemään ajankohdat, muokata ja peruttaa varauksia.

[Ylläpitäjälle sivu](url)

# Yleiskatsaus 
Tilanvarausjärjestelmä(TilanvarausjärjestelmäV2) on Django-pohjainen web-sovellus, joka mahdollistaa tilojen esim. (toimistojen, kokoushuoneiden, konferenssihuoneiden, ja tapahtumatilojen) varaamisen online-järjestelmän kautta. Järjestelmä on suunniteltu tilojen hallintaan ja niiden varaamiseen käyttäjien kesken.

## Pääominaisuudet
Kaikki järjestelmän tilat näytetään listauksena ja ne voi filtteröidä sen mukaan minkälaista tilaa etsii ja miltä alueelta.
Tiloista näkee yksittäisen tilan tiedot ja varauskalenterin, josta voi varata itselleen tilan haluamalleen vapaille päiville.
Tiloja voidaan etsiä seuraavilla kriteereillä: `ID-numero`, `Sijainti (Maakunta)`, `Kunta`, `Tilan tyyppi (Toimisto, Kokoushuone, Konffrenssihuone, tapahtumatila)`, `Julkisuus (Julkinen/Yksityinen)`, `Palvelutyyppi (Vuokra/Laina)`, `Koko (neliömetrit, min.max)`, `Kapasiteetti (henkilöt, min-max)`.

## Tilojen varaaminen
Tilaa vuokraava näkee interaktiivisen `FullCalendar`-pohjaisen varauskalenterin, josta hän voi tehdä varauksia, että näkemään jo tekemänsä varauksen. Käyttäjä pystyy myös poistamaan varauksensa. Käyttäjät voivat nähdä jo muitten varaamat päivät punaisella. Omat varaukset näkyvät oranssina ja vapaat päivät muuttumat vihreiksi, kun on valinnut päivät, jotka eivät ole varatut. Kalenterissa näkyy myös keltaisella, se päivä joka on tänään. Omat varaukset näkyvät myös sivupalkista.

## Käyttäjäprofiili
Uuden käyttäjän pitää rekisteröityä käyttäjäksi, jos hän haluaa nähdä omat tiedot ja varaushistorian. Varauksia voi tehdä myös ilman käyttäjää, tulee vain täyttää omat tiedot, kuten nimi ja sähköpostiosoite, jotta varaus menee läpi. Tiedot täytetään kalenteri näkymän yllä olevaan lomakkeeseen. Varaukset liitetään tunnistettuihin käyttäjiin, eli rekisteröityihin käyttäjäiin, että lomakkeen täyttäneisiin henkilöihin, jotka on antanut tarvittavat tiedot itsestään.

## Tilojen hallinta
Admin käyttöliittymällä on oikeus muokata ja hallita kaikkia tiloja. Myös rekisteröityneet käyttäjät pystyvät hallitsemaan omia lisäämiään tiloja. Rekisteröitynyt käyttäjä pystyy poistamaan tiloista Vuokrauksen/Lainauksen ja käyttäjä voi poistaa koko tilan järjestelmästä.

## Projektin arkkitehtuuri
`Backend: Django 4.2.21 (Python web-framework)`, `Tietokanta: SQLLite3 (kehitys) / tuotanto-konfigurointi saatavilla`, `Frontend: Django Templates (HTML + CSS + JavaScript)`, `Kalenteriliitäntä: Fullcalendar`,  

## Pääsivut ja näkymät
Etusivu on sovelluksen pääsivu, joka näyttää tervetuloviestin ja linkit tärkeimpiin osioihin. Tilat luetteloidaan `spaces` sivulla. Sivulla näkee kaikki listatut tilat ja kalenteri näkymän saa näkyviin, kun avaat tilan tiedot. Spaces sivulla on interaktiivinen suodatinlomake. Tiloja voi etsiä esim. `ID`, `tyyppi`, `sijainti`, `kunta`, `osoite` mukaan. Jokaisessa tilassa on linkki `näytä tiedot & varaa`, josta pääsee kalenteri näkymään ja varaamaan tilasta itselleen sopivat vapaana olevat päivät. Tilan tiedot ja varaus osiossa näkyy tilan yksityiskohtaiset tiedot. Varauksen voi suorittaa kirjautuneena interaktiivisen kalenterin avulla ja kirjautumattomana varauksen vahvistamislomakkeella. Kirjautumattomanakin valitaan kalenterista haluamansa vapaat päivät sen jälkeen kun varaus vahvistuslomake on täytetty ja sen jälkeen painetaan vahvista varaus. Jos ei ole vielä vahvistanut varausta, voi painaa tyhjennä valinnat niin varaus peruutetaan, eikä se mene eteenpäin. Kirjautuneen, rekisteröityneen käyttäjän tiedot täyttyy automaattisesti, eikä hänen tarvitse täyttää niitä varausten yhteydessä. Värikoodit kalenterissa, `Keltainen` = tämä päivä, `Punainen` = muiden varaama, `Oranssi` = oma varaus, `Vihreä` = valittu varauksesi, jota ei ole vielä vahvistettu. Oma profiili näkymästä rekisteröityneet käyttäjät näkevät omat tietonsa kuten `Käyttäjänimi`, `Sähköposti`,  `Etunimi`, `Sukunimi`, `Liittymispäivä`. Oma profiilissa näkyy myös `Omat varaukset`, `Luo tila`, `Omat tilat`. Profiilin hallinta: Rekisteröityminen eli profiilin luominen, alkaa kun painat rekisteröitymis painiketta ja täytät lomakkeen. Luot ensin `käyttäjätunnuksen`, täytät `Etunimen` ja `Sukunimen`, sen jälkeen lisäät `Sähköpostin`, `Salasanan` ja `Puhelinnumeron`. Lopuksi painat `Luo tili` ja pääset kirjautumaan samalta sivulta sisään. Ohjelma ilmoittaa aina kun rekisteröityminen on onnistunut ja näin tiedät, että olet luonut onnistuneesti käyttäjän.

## Järjestelmänvalvojan ohjeet
Siirry osoitteeseen `/admin/`.
Kun olet luonut sinne superuser-tunnuksen, pystyt hallinnoimaan tiloja, varauksia ja käyttäjiä.
Uuden tilan lisääminen Admin puolella, valitset "Add Space" ja täytät kentät: `Omistaja (Owner)`, `Sijainti/Maakunta (Location)`, `Osoite (Address)`, `Kunta (Municipality)`, `Tyyppi (Type)`, `Julkisuus (Publicity)`, `Palvelutyyppi (Service Type)`, `Koko neliömetreinä (Size)`, `Kapasiteetti henkilöissä (Capacity)`. Tilojen muokkaaminen admin puolella: Napsauta muokattavaa tilaa ja muuta tiedot ja paina `tallenna (Save)`. Tilojen poistaminen `admin` puolella: Valitse poistettava tila ja napauta `Poista (Delete)`. Varausten hallinta: Kaikki varaukset näkyy `tapahtuma puolella (Events)` ja `admin` voi poistaa ja muokata niitä tarvittaessa. 

## Projektin lataaminen itselleen

```
# Kloonaa repo
git clone https://github.com/50904/tilanvarausjarjestelmaV2.git
cd tilanvarausjarjestelmaV2

# Luo virtuaaliympäristö
python -m venv venv
source venv/bin/activate  # Linux/Mac
# tai
venv\Scripts\activate     # Windows

# Asenna riippuvuudet
pip install -r requirements.txt

# Tee migraatiot
python manage.py makemigrations
python manage.py migrate

# Luo superuser
python manage.py createsuperuser

# Käynnistä dev-palvelin
python manage.py runserver
```
## Dev-palvelimen käyttäminen

```
python manage.py runserver
# Käy osoitteessa http://127.0.0.1:8000/
```
## Tietokannan resetointi (kehitys)

```
# Poista vanha tietokanta
rm db.sqlite3

# Poista migraatiot (paitsi __init__.py)
# Käy user/migrations/ ja poista kaikki paitsi __init__.py

# Tee uudet migraatiot
python manage.py makemigrations

# Käytä migraatioita
python manage.py migrate

# Luo uusi superuser
python manage.py createsuperuser
```