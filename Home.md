# Projektin alkutoimet
Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan `venv\scrips`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseen voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** komenolla `python -m pip install -- upgrade pip`.

Kun pakettien hallinta on päivitetty asennetaan **PySide6** kirjaston komennolla `pip instll PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt`-tiedoston komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositoriosta riippuvuudet komennolla `pip install -r requirements.txt`

# Käyttöliittymätiedoston kääntäminen Python-koodiksi
Visual Studio Code -laajennus **Qt for Python** mahdollistaa `.ui`-tiedostojen automaattisen konvertoinnin. Jos laajennus ei käynnisty:

    1.Sulje Visual Studio Code
    2.Avaa se uudelleen
    3.Tallenna ui-tiedosto QtDesignerissa uudelleen. Varmista, että tallennukansio on VSCodeessa projektin juurikansio.
    4.Kuittaa laajennuksen ilmoitusikkuna OK-painikkeella.

Jos `_ui.py`-tiedostoa ei muodostu, sen voi myös tehdä komentoriviltä `pyside6-uic tiedosto.ui  -o tiedosto_ui.py`, jossa `tiedosto` on QtDesignerin käyttöliittymätiedoston nimi.

# Sovelluksen moduulirakenne
Ohjelmisto hyödyntää PostgreSQL-tietokantapalvelinta. Siinä on kaksi erillistä sovellusta:
![firefox_tEdilMFU4H](https://github.com/user-attachments/assets/c27795db-5f20-455a-a14d-16d6aa7ed706)


    1.Opiskelijan sovellus, joka mahdollistaa ainoastaa auton lainaamisen ja palauttamisen. Sen pääikkunan sisältö on määritelty tiedostossa lending.ui. Python kielelle käännetty tiedosto on lending_ui.py ja varsinainen ohjelmatiedosto lending.py
    2.Opettajan sovellus, joka mahdollistaa uusien opiskelijoiden ja autojen rekisteröinnin. Pääikkuna on administrative.ui. Python kielelle käännetty tiedosto on administrative_ui.py ja varsinainen ohjelmatiedosto administrative.py

1. fdfd
1. dfd1. fdfd1. fdff1. 
