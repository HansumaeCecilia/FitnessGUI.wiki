# UI-tiedoston kääntäminen
Komennolla `pyuic6 mainwindow.ui -o MainWindow.py` luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostosta (ui).

![image](https://user-images.githubusercontent.com/122267926/228072026-d35d5946-d617-472b-ae0a-273839f7e5a4.png)

`.ui`-tiedostosta käännetyn Python-sovelluksen heikkoutena on se, että tiedostoon käsinkirjoitetut ohjelmarivit häviävät, mikäli `.ui`-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovelluksen moduuleiksi, jossa käyttöliittymän elementit tuodaan `import`-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että `.ui`-tiedostoa ei käännetä vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.