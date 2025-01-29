# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuttaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Rersource Browser** -työkalun, jonka avulla resurssitiedosto luodaan:

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain kuvaketta saadaan näkyviin työkalu, jolla resurssitiedosto luodaan.

Uusi resurssitiedosto luodaan painikkeella (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätään varsinaiset kuvatiedostot.

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuvilla voi määritellä kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUIResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `UserUiResources_rc.py` -tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementteille.