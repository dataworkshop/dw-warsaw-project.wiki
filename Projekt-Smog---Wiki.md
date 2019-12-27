**1. Cel projektu**
* Nauka nowych zagadnień związanych z ML i sieciami neuronowymi
* Predykcja zanieczyszczenia powietrza, pyłu zawieszonego PM10 oraz PM2,5 - 2h oraz 1 dzień do przodu
* Wizualizacja wyników predykcji

**2. Źródła danych**

Dane pogodowe dla Warszawy. Warszawa ma kod 375:
* [IMGW - 2014](https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2014/ )
* [IMGW - 2015](https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2015/ )
* [IMGW - 2016](https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2016/ )
* [IMGW - 2017](https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2017/ )
* [IMGW - 2018](https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2018/ )

Dane zanieczyszczenia:
* [GIOS](http://powietrze.gios.gov.pl/pjp/archives#)

**3. Założenia**

* analizujemy dane godzinowe / pogodowe z 4 lat (lata 2014-2018)
* dla stacji z al. Niepodległości 
* skasowaliśmy kolumny:
  * statusy
  * te, w których liczba pustych wierszy jest powyżej 6 tysięcy

