# Sovelluksen rakenne

Sovellus on **Python 3.12** versiolla kirjoitettu **PySide6**-sovellus. Se on muokattu ajettavaksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat PyInstallerin ja NSIS: n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista: 

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma 
`user_ui.py` | Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesingner-muodossa
`userUiRecources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sevelluksen resurssit, kuten kuvakkeet, QtDesingner-muodossa
`setting.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot 
`sounds` | Sovelluksen äänitiedostot

## Moduulit 
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta: 

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaattorit: haku, lisäys, käivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen
`sound.py` | Sovelluksen äänipalautteen tuottamiseen tarkoitetut metodit

## Tarvittavat kirjastot 
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatiossa käytetään Psycopq2-kirjastoa ja salauksessa cryptography- kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta. 

## 

