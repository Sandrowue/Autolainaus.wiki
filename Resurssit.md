# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuttaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Rersource Browser** -työkalun, jonka avulla resurssitiedosto luodaan:

![firefox_q0hDlEIXuU](https://github.com/user-attachments/assets/d48f562c-115d-439f-99fe-c246d0f5f77a)

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain kuvaketta saadaan näkyviin työkalu, jolla resurssitiedosto luodaan:

![firefox_zr3wQpbWqg](https://github.com/user-attachments/assets/2c8b7ab4-6541-41bd-a256-84e5facfd5d1)

Uusi resurssitiedosto luodaan painikkeella (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätään varsinaiset kuvatiedostot.

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuvilla voi määritellä kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUIResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `UserUiResources_rc.py` -tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementteille:

![firefox_bcn7edWsNT](https://github.com/user-attachments/assets/99ee3bae-1c87-43f0-9ad3-d1bf93680cdd)

