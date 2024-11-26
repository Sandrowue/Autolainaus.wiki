# Projektin alkutoimet
Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan `venv\scrips`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseen voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** komenolla `python -m pip install -- upgrade pip`.

Kun pakettien hallinta on päivitetty asennetaan **PySide6** kirjaston komennolla `pip instll PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt`-tiedoston komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositoriosta riippuvuudet komennolla `pip install -r requirements.txt`
