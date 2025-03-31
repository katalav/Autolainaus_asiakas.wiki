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

## Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmistoympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristä komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistossa `venv\scripts`. Jos koneessa on useampia Python-versioita virtuaaliympäristö luodaan komennolla `py -3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Stidio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjä **Powershell**-komento `Set-ExecutionPolicy - ExecutionPolicy RomoteSingned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skripten suorittamisen.

Kun virtuaaliympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla  `user.py`.

#Sovelluksen muuttaminen ajettavaksi tiedostoksi 

Sovellus muunnetaan ajettavaan muotoon **PyInstaller**-ohjelmalla. Ohjeet tehtävän suorittamiseen löytyvät hallintaohjelman repositoriosta (https://github.com/katalav/Autolainaus_hallinta/wiki/Sovelluskehitt%C3%A4j%C3%A4lle#sovelluksen-muuttaminen-ajettavaksi-tiedostoksi).

# Asennusohjelman rakentaminen

Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repositoriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennusskriptin rakentamiseen. Varsinainen asennusskripti on `administrative.nsi`. Asiakasohjelman repositoriossa (https://github.com/katalav/Autolainaus_hallinta) on vastaavat asennusskriptit.

Asennusskripti käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositorion `dist\administrative`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston ja käyttämällä NSIS-ohjelman toimintoa `Installer based on .ZIP file`.

Asennusskriptiin lisätään funktio, joka mahdollistaa ohjelman suorittamisen asennuksen päätyttyä. Ohjelma antaa koneen kaikille käyttäjille oikeuden päivittää `currentCar.png`-tiedostoa. Oikeus tarvitaan, mikäli sovellus asennetaan suojattuun hakemistoon, kuten `programfiles`.