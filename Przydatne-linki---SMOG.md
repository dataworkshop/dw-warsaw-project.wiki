Linki DW smog:
prognoza pogody dla Warszawy:
* https://api.openweathermap.org/data/2.5/forecast?id=7531926&APPID=d42ae0550e6312f9e3b422c84a7da8cb
* https://api.openweathermap.org/data/2.5/forecast?id=7531926&APPID=d42ae0550e6312f9e3b422c84a7da8cb
* https://www.analyticsvidhya.com/blog/2018/09/multivariate-time-series-guide-forecasting-modeling-python-codes/
* https://www.machinelearningplus.com/time-series/vector-autoregression-examples-python/
* http://aqicn.org/city/poland/mazowieckie/warszawa/marszalkowska/pl/m/
API pogodowe:
* https://darksky.net/dev/docs
* https://openweathermap.org/api
* https://developer.accuweather.com/packages
* https://api.meteo.pl/
* https://www.passageweather.com/
* Meteo dla żeglarzy: https://www.passageweather.com/ używa danych z GFS 0.5 stopnia https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/global-forcast-system-gfs pliki grib itp co można pod Pythonem obrabiać, przykłady: https://github.com/jswhit/pygrib https://retostauffer.org/software/GENSvis/ http://tech.weatherforce.org/blog/weather-notebook/index.html 
https://www.researchgate.net/publication/271212740_Spatial_interpolation_of_temperature_in_the_United_States_using_residual_Kriging )

* https://www.programmableweb.com/news/26-weather-apis-12-support-json/2012/01/11

* https://www.tensorflow.org/tutorials/structured_data/time_series

* https://darksky.net/dev/docs -do sprawdzenia

* https://airly.eu/map/pl/

* materiały z xgboosta (wytłumaczony tunning parametrów): https://github.com/statseye/MACHINE-LEARNING_Predicting-churn-with-XGBoost

Ściąganie danych pogodowych z DarkSky   przy użyciu Pythona, Heroku i bazy Postgres, zrobiłem to tak, lepiej lub gorzej i gorzej:
+ clone kodu https://github.com/BrianMitchL/weatherBot  i konfiguracja na Warszawę;  jest to bot w pythonie który co zadany czas pobiera dane z Api Darksky (korzysta z modułu python-forecastio , forecast.io to stara nazwa darksky)  i na ich podstawie podaje na twittera informacje o aktulanej pogodzie lub alerty ; gotowy do uruchomienia na Heroku
+ dodałem w kodzie  bota 'import psycopg2'  i zapis danych ściągnietych przez bota danych do bazy postgres podłączonej do tej appki na Heroku (otwarcie połaczenia, zapis danych, zamknięcie połaczenia)
+ poniewaz w pewnym momencie jednak stwierdziłem że nie będe zajmował danymi meteo, więc ten fragment kodu wyłaczyłem, bota zostawiłem (a nawet zrobiłem mu fanpage i akcje reklamową na facebooku) , tweetuje ciągle od 2017 plus minus problemy kiedy ew. scommitowałem jakies smieci :)

++ (drobiazgi bazodanowe może kogoś zainteresuje?) po stronie bazy tabele to były po prostu kolumna typu json (typ danych w postgresie)  podłaczoną przez foregin data wrapper do lokalnej bazy na moim komputerze gdzie kopiowałem zmienne zwykłym już sql i wyciągałem ładne tabelaryczne dane za pomocą widoku który z kolei był  zdefinowany i tworzony na podstawie listy zmiennych zdefiniownaych w innej tabeli (kolumny nazwa zmienna , sciezka w jsonie etc tak że zmiana w tabeli zmieniała postać sql widoku)  : głownie dlatego że miałem zamiar bezpośrednio te dane z bazy  pobierać na lokalny komputer ; efektywne to bardzo nie było jeśli chodzi o czas zapytań...

* Link do dokumentacji ELI5: https://eli5.readthedocs.io/en/latest/overview.html

http://faculty.marshall.usc.edu/gareth-james/ISL/

Darksky (wymaga rejestracji itd )
* https://darksky.net/dev/docs#time-machine-request dane historyczne
* https://darksky.net/dev/docs/sources źródła danych
* https://darksky.net/dev/docs/faq  'You get 1,000 API calls for free each day"
* https://darksky.net/dev/docs/libraries  biblioteki do korzystania (w tym python)

* https://dane.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/terminowe/synop/2018/

* https://www.yr.no/place/Poland/Masovia/Warszawa~7531926/

* https://api.meteo.pl/

* https://scikit-learn.org/stable/modules/impute.html


* http://powietrze.gios.gov.pl/pjp/documents/download/103120  i tam

na str 23 w tabeli 4.1.1   jest lista aż 6 stacji w tym Wa-wa-Anieli Krzywoń i Wa-wa Podleśna ale  nie ma tych stacji wymienionych w tabelik 4.1.2 w szczegółowej rozpisce dla PM2.5  więc pewnie nie prowadzą.

2. na str.10 jest lista zanieczyszczeń którą też można łatwo powiązać z plikami jak w danych :

"Lista zanieczyszczeń, jakie należy uwzględnić w ocenie dokonywanej pod kątem spełnienia kryteriów określonych w celu ochrony zdrowia ludzi, obejmuje 12 substancji:
− dwutlenek siarki SO 2 ,
− dwutlenek azotu NO 2 ,
− tlenek węgla CO
− benzen C 6 H 6 ,
− ozon O 3 ,
− pył PM10,
− pył PM2,5
− ołów Pb w PM10,
− arsen As w PM10
− kadm Cd w PM10,
− nikiel Ni w PM10,
− benzo(a)piren B(a)P w PM10.

W ocenach dokonywanych pod kątem spełnienia kryteriów odniesionych do ochrony roślin uwzględnia się 3 substancje:
− dwutlenek siarki SO 2 ,
− tlenki azotu NO x ,
− ozon O 3 .

https://www.datasciencecentral.com/profiles/blogs/list-of-time-series-methods-in-one-picture