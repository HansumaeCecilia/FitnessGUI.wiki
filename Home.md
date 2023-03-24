# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö (venv). Sen pitää käyttää Python-versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä. 

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavalla komennolla:

`Set-ExecutePolicy -ExecutePolicy RemoteSigned` (komento tarvitsee antaa vain kerran per kone).

Virtuaaliympäristö luodaan Visual Studio Coden PowerShellin terminaali-ikkunassa seuraavalla komennolla:
`python -m venv venv` joka luo projektin hakemiston alihakemistosta.