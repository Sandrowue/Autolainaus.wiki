Tiedokannan käsitemalli (ER-kaavio) on seuraava:

![javaw_JvemOAwv3T](https://github.com/user-attachments/assets/e52cd71d-733d-435d-98d6-ae36250cf784)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainus` joka yhdistää käsitteet toisiinsa 
1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta". 
Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.

# Tietokannan hallintajärjestlmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla.
