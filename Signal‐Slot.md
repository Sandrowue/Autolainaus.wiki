# Pääohjelman signaalit ja slotit

Kun käyttölittymän elementtiin kohdistuu käyttäjän toiminto (event), sille määritellään signaali, joka käynnistää halutun metodin. Näitä metodeja kutsutaan nimellä slot. Signaalin mukaan lähetetään dataa, jonka määrä vaihtelee elementin ja tapahtuman mukaan. Tästä syystä signaali ei voi käynistää suoraan metodia, jolle on määritelty argumentteja. Seurauksena on argumenttien määrää koskeva virheilmoitus.

