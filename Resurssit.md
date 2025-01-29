# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuttaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Rersource Browser** -työkalun, jonka avulla resurssitiedosto luodaan:

![designer_wf0Pr9Bp1A](https://github.com/user-attachments/assets/c4f5d422-f7bc-4ba7-9ec2-86ca29abaffc)

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain kuvaketta saadaan näkyviin työkalu, jolla resurssitiedosto luodaan.



Uusi resurssitiedosto luodaan painikkeella (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätään varsinaiset kuvatiedostot.