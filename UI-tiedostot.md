# UI-tiedoston kääntäminen
Komennolla `pyuic6 mainwindow.ui -o MainWindow.py` luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostosta (ui).

![image](https://user-images.githubusercontent.com/122267926/228072026-d35d5946-d617-472b-ae0a-273839f7e5a4.png)

`.ui`-tiedostosta käännetyn Python-sovelluksen heikkoutena on se, että tiedostoon käsinkirjoitetut ohjelmarivit häviävät, mikäli `.ui`-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovelluksen moduuleiksi, jossa käyttöliittymän elementit tuodaan `import`-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että `.ui`-tiedostoa ei käännetä vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.

# UI-tiedoston lataaminen sovellukseen

Monimutkaisemmissa sovelluksissa saatetaan käyttää useita eri tiedoissa määriteltyjä `.ui`-tiedostoja erilaisten ikkunoiden muodostamiseen. Seuraavassa koodikatkelmassa on minimalistinen esimerkki, miten käyttöliittymiä ladataan ja sen kontrollit sekä indikaattorit määritellään. Kontrollilla (Control) tarkoitetaan käyttöliittymän elementtiä, johon syötetään tietoa tai jonka avulla hallitaan sovelluksen toimintaa. Indikaattori taas on elementti, joka näyttää käyttäjälle tietoja datasta tai sovelluksen tilasta.

```python
# LABEL FOR THE PURPOSE OF THIS APPLICATION
# =========================================

# LIBRARIES AND MODULES
from PyQt5 import QtWidgets, uic # Elements and a tool to load the UI from ui file
import sys # For accessing system parameters


# CLASS DEFINITIONS

# Class for the main window
class MainWindow(QtWidgets.QMainWindow):

    # Constructor method
    def __init__(self):
        super().__init__()

        # Load the ui file
        uic.loadUi('mainWindow.ui', self)

        # UI OBJECTS

        # Controls
        self.controlName = self.uiFileConntrolName # Direct assignment, the simple way
        self.anotherControlName = self.findChild(QtWidgets.QLineEdit, 'anotherUiFileControlName') # Assignment by pointer for a line edit

        # Indicators
        self.indicatorNamer = self.uiFileIndicatorName
        self.anotherindicatorName = self.findChild(QtWidgets.QLabel , 'uiFileAnotherIndicatorName')

        # SIGNALS
        # Signals are triggered when something happens

        # When a button has been clicked by the user call a method (slot)
        self.controlName.clicked.connect(self.someMethod)  

        # MAKE UI VISIBLE
        self.show() # Ui can be made visible also later in main part of the program

    # SLOTS
    # Methods to execute when the corresponding signal is emitted
    
    def someMethod(self)
        self.indicatorName.setText('Hippopotamus') # Sets the text of label

# CREATE & RUN UI
if __name__ == '__main__':
    app = QtWidgets.QApplication(sys.argv) # Create the application
    mainwindow = MainWindow() # Create the ui
    app.exec_() # Start the app
```

> ⚠️ Edellisessä esimerkissä luotiin luokkaan kentät (tulevan olion ominaisuudet) kutakin käyttöliittymäelementtiä varten. Tätä ei välttämättä tarvitse tehdä erikseen, vaan solvellus voi käyttää `.ui`-tiedostoon määriteltyjen elementtien nimiä viittaamalla niihin suoraan. Intellisense ei kuitenkaan osaa näyttää elementtien nimiä. Jos niille tehdään vastineet luokan määritykseen, Intellisense osaa näyttää nämä kentät. Kentän nimi ei kuitenkaan saa olla sama kuin elementin nimi, esim. `self.firstNameLinEdit = self.firstNameLinEdit`, koska siitä syntyy kehäviittaus. Jos kentän määrittelee esimerkiksi muotoon `self.FirstNameLE = self.firstNameLinEdit`, koodi toimii halutulla tavalla eli Intellisense tuntee `self.firstNameLE`:n