# Sovelluksen testaaminen
Testit on sijoitettu omaan kansioon `tests`. Silloin, kun testit sijaitsevat muualla kun juurikansiossa, testikansioon luodaan `__init__.py`-tiedosto, jotta Python-tulkki löytää tiedostot. Projektissa käytetään testaamiseen **pytest**- kirjaston työkaluja. Testausympäristön on määriteltävä ennen testien kirjoittamista. Jos määritystä ei kysytä automaattisesti, annetaan komento `ctrl + shift + P` `Python: Configure Tests`. Testauskirjastoksi valitaan `Pytest` ja testaushakemistoksi `tests`-kansio. Joskus saatetaan joutua asentamaan testauskirjasto uudelleen. Se tapahtuu kommennolla `pip install pytest`.

## Testien kirjoittaminen
Testiä varten luodaan Python-tiedosto. Esim. kun testataan moduulin `cipher.py` toimintoja luodaan tiedosto `test_cipher.py`. Testitiedostojen pitää alkaa `test_`-alkuliitteellä (prefix). Yksikkötestit (unit test) ovat funktioida, joiden nimi alkaa myös `test_`-alkuliitteellä. Seuraavassa esimerkissä on `cipher.py` -moduulin testejä.

```python
import pytest

import cipher


keyword = cipher.newKey()
print(keyword)

test_cipher = cipher.createChipher(keyword)
print(test_cipher)

encryption = cipher.encrypt(test_cipher, b'Kukkaruukku')
print(encryption)

decryption = cipher.decrypt(test_cipher, encryption)
print(decryption)

def test_decryption():
    assert cipher.decrypt(test_cipher, encryption) == 'Kukkaruukku'

string_encryption = cipher.encryptString('Kastelukannu')
print(string_encryption)

def test_decryptString():
    assert cipher.decryptString(string_encryption) == 'Kastelukannu'
```