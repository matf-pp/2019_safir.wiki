# Ideja projekta:
Plugin za SketchUp u Ruby jeziku koji uzima selektovani objekat kao generator i modeluje novi centralno simetrični objekat rotirajući generator oko zadate prave.

## Prvi commit koda
### Do sada urađeno:
Napravljena je klasa Plugina i njena metoda koja ispituje da li je selektovan neki objekat i ako nije ispisuje poruku da ništa nije selektovano i odabira selection tool. Uvezena je metoda u SketchUp i uspešno radi.

![Nije selektovan ni jedan objekat.](https://i.imgur.com/5zhqm6u.png)_Poruka se ispisuje kada nije ništa selektovano i bira se selection tool(u gornjem levom uglu)._


![Kada je objekat selektovan.](https://i.imgur.com/STBRgg5.png)_Kada je nešto selektovano, uspešno se završava metoda._

### Plan za dalji rad:
Napisati metodu koja rotira objekat za zadati ugao oko zadate prave.

## Drugi commit koda
### Do sada urađeno:
Napravljena je metoda klase koja selektovani oblik rotira oko z ose zadatih n puta. n se zadaje u dijalogu koji se prikazuje kada se ispravno selektuje i primeni funkcija.

![Meni izbora broja n.](https://i.imgur.com/ougNTJg.png)
_Prikaz menija izbora broja n kada se pravilno selektuje model ili grupa i primeni funkcija._


![Primenjena funkcija na model.](https://i.imgur.com/wpiUJTP.png)
_Funkcija se primenjena na model i on je rotiran n puta oko z ose._

### Plan za dalji rad:
Omogućiti da prava oko koje se rotira model može proiyvoljno da se izbere biranjem 2 tačke.