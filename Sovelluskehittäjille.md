# Sovelluksen rakenne

Sovellus on Python 3.12 versiolla kirjoitettu PySide6-sovellus. Sovellus on muokattu ajettavaksi PyInstaller-ohjelmalla ja siitä on tehty NSIS-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana on myös PyInstallerin ja NSIS: n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista: 

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma 
`user_ui.py` | Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesingner-muodossa
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot 