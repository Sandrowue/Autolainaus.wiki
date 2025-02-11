Tiedokannan käsitemalli (ER-kaavio) on seuraava:

![javaw_JvemOAwv3T](https://github.com/user-attachments/assets/e52cd71d-733d-435d-98d6-ae36250cf784)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainus` joka yhdistää käsitteet toisiinsa 
1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta". 
Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.

# Tietokannan hallintajärjestlmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla.

# Liitostyypit
Tauluja ja näkymiä voidaan liittää eri tavoin toisiinsa. Tietokantapalvelimesta riippuen käytettävissä on seuraavat liitokset:

* INNER JOIN ne rivit valitaan, joissa molempien taulujen vastinkentissä on sama arvo
* LEFT OUTER JOIN vasemmanpuoleisesta taulusta valitaan kaikki rivit ja oikenpuoleista vain ne rivit, joissa arvo on sama.
* RIGHT OUTER JOIN oikeanpuoleisesta taulusta valitaan kaikki rivit ja vasemmanpuoleisesta vain ne rivit, joissa arvo on sama.
* FULL OUTER JOIN molemmista tauluista valitaan kaikki rivit
* NATURAL JOIN yhdistää taulut kuten INNER JOIN, mutta sarakenimiä ei määritellä erikseen, ei susiteltava tapa, eikä tuettu kaikissa palvelimissa.
* CROSS JOIN tulosjoukossa vesemman taulun rivimäärä x oikean taulun rivimäärä -> puutaheimää