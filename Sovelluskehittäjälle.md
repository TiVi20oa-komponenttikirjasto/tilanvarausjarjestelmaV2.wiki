# Virtuaaliympäristön luominen ja Web-sovelluksen testaaminen

Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Web-sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistosssa `venv\scripts`. Jos koneessa on useampia Python-versioita virtuaaliympäristö luodaan komennolla py `-3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä Powershell-komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen.

Kun virtuaaliympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Jos sinulla on vanha Python versio suorita komento `python.exe -m pip install --upgrade pip` päivittääksesi `pip` uusimpaan versioon.  Jos teet muutoksia koodin muista tehdä migraatiot suorittamalla komento `python manage.py makemigrations` ja tämän jälkeen suortiteaan komento `python manage.py migrate`. Web-sovelluksen toiminta testataan käynnistämällä sivusto ja katsomalla aukeaako se oikein suorittamalla komento `python manage.py runserver`.

## TilanvarausjärjestelmäV2 - Tekninen dokumentaatio kehittäjälle

### Projektin yleiskuvaus
#### Projektin nimi: tilanvarausjarjestelmaV2
#### Tyyppi: Django-pohjainen web-sovellus
#### Tarkoitus: Tilojen varausjärjestelmä
#### Repository: https://github.com/TiVi20oa-komponenttikirjasto/tilanvarausjarjestelmaV2

TEKNOLOGIA STACK
- `Backend`
- `Framework: Django 4.2.21`
- `Python: 3.13 (cpython-313)`
- `Tietokanta: SQLite3 (kehitys) - db.sqlite3`
- `ORM: Django ORM`
- `Authentication: Django built-in auth system`
- `Admin: Django Admin (customized)`

Frontend
- `Template Engine: Django Templates`
- `CSS: Custom CSS (ei frameworkeja)`
- `JavaScript: Vanilla JS + FullCalendar v5`
- `Kalenteri: FullCalendar (local static bundle)`
- `Responsive Design: Custom media queries`
 
Riippuvuudet (requirements.txt)
- `Django==4.2.21`
- `Pillow==10.1.0`

Tiedostojen Hallinta
- Static Files: Django staticfiles
- Media Files: Django media handling + Pillow

## Dokumentaation päivitys
#### Kun teet muutoksia projektiin, päivitä:
1. `README.md` - Yleiskatsaus ja pika-aloitus
2. Tämä dokumentti - Tekninen yksityiskohta
3. Koodikommentit - Docstringit funktioille ja luokille
4. GHANGELOG.MD - Versiohistoria

