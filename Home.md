# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö (venv). Sen pitää käyttää Python-versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä. 

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavalla komennolla:

`Set-ExecutePolicy -ExecutePolicy RemoteSigned` (komento tarvitsee antaa vain kerran per kone).

Virtuaaliympäristö luodaan Visual Studio Coden PowerShellin terminaali-ikkunassa seuraavalla komennolla:
`python -m venv venv`, joka luo projektin hakemiston alihakemistosta, jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts`-hakemistosta löytyvän `Activate.ps1`-skriptin avulla. Terminaalissa voi antaa Scripts-kansiossa komennon `.\Activate.ps1`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi kannattaa tarkistaa, mitä Python-tulkkia VS Code käyttää.

![Capture](https://user-images.githubusercontent.com/122267926/228071527-2e2afb80-9888-42bd-a177-44a83524bce2.PNG)

## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Designer-ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools`

**Qt Designer**-ohjelma, jolla käyttöliittymä luodaan löytyy virtuaaliympäristön hakemisotosta `Lib\site-packages\qt6_applications\Qt\bin\designer.exe`