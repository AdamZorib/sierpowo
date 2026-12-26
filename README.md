# Sierpowo · Breitenfelde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 21 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Liczba pozycji bibliograficznych wynosi 251. Kronika zawiera reprodukcje w czytelni (64), dwie mapy z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Plan sadu” otwiera plik `opowiesc.html`. Prolog, 33 rozdziały i epilog liczą łącznie około 5200 słów. Przy tempie 200 słów na minutę lektura zajmuje około 26 min. To wydanie tekstowe bez nagrania audio.

Opowieść można też odsłuchać na stronie. Nagrania z katalogu `audio` czyta głos syntetyczny Google Chirp 3 HD (Algieba).

Obie strony, ilustracje i kroje pisma działają lokalnie. Odsyłacze do bibliotek, archiwów i sąsiednich kronik wymagają internetu.

## Publikacja na GitHub Pages

Rozpakuj ZIP. Do głównego katalogu repozytorium `sierpowo` skopiuj **zawartość** katalogu wydania, łącznie z ukrytym plikiem `.nojekyll`. Plik `index.html` ma leżeć bezpośrednio w katalogu publikacji. Strona działa bez kompilacji. Po włączeniu Pages dla głównego katalogu gałęzi publikacyjnej sprawdź stronę główną, powiększanie mapy i przypis w opowieści.

### Polecenie dla Claude Code

> Przygotuj publikację tej kroniki w repozytorium adamzorib/sierpowo. Sprawdź bieżący katalog, zdalny adres i lokalne zmiany. Zachowaj pliki niezwiązane z kroniką. Przenieś zawartość rozpakowanego folderu wydania do katalogu głównego repozytorium, zachowując ścieżki względne, podkatalogi i .nojekyll. Uruchom python3 narzedzia/sprawdz.py. Po udanym teście sprawdź różnice, wykonaj commit i wypchnij zmiany. Sprawdź konfigurację Pages oraz działanie obu stron po wdrożeniu.

## Późniejsze poprawki

Edytuj teksty w `index.html` i `opowiesc.html`. Po zmianie faktów sprawdź oba teksty. Kopie redakcyjne `Kronika.md` oraz `Zrodla.csv` powstają z głównej kroniki. Eksport zastępuje te dwie kopie. W katalogu głównym uruchom kolejno

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Skrypty korzystają ze standardowej biblioteki Pythona 3. Kontrola sprawdza m.in. pliki lokalne, wewnętrzne odsyłacze, spis rozdziałów, ilustracje oraz spójność kopii. Dostępność serwisów zewnętrznych może się zmieniać.

## Źródła i ilustracje

- Zdjęcia kościoła i cmentarza © MOs810, 8 marca 2016, Wikimedia Commons, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Zmniejszono rozdzielczość i zmieniono format na WebP. Oryginały są też w bibliografii pod numerami 25–30.
  - [foto2.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(2).JPG>)
  - [foto3.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(3).JPG>)
  - [foto5.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(5).JPG>)
  - [foto7.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(7).JPG>)
  - [foto8.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(8).JPG>)
  - [foto13.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Sierpowo,_pomorskie)_(Saints_Jude_Thaddeus_church_in_Sierpowo)_(13).JPG>)

- Okładka w pliku `assets/krajobraz.webp` jest współczesną ilustracją stworzoną z pomocą AI na podstawie zdjęcia nr 2 wykonanego przez MOs810. Zmieniono styl, perspektywę i otoczenie. Woźnica i zaprzęg są wyobrażone. Ilustracja na tej samej licencji [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Dwie mapy wykorzystują wycinki arkusza Hammerstein 2367, Meßtischblatt, 1∶25 000, wydanie z 1928 roku z uzupełnieniami z 1935 roku. AMPG, skan z Archiwum Map WIG. Punkty służą orientacji na dawnej mapie.
- Skany dokumentów nr 29, 132 i 168 pochodzą z edycji Paula Panskego z 1921 roku. Datę pierwszego nadania pozostawiamy otwartą. Zestawienie przekazu z 1381 roku z chronologią urzędu Winricha von Kniprode znajduje się w części „Skąd dwie daty założenia?”.
- Oddzielne pliki alfabetyczne katastru Drefsa są osobnymi pozycjami bibliografii. Nie zsumowano powtarzających się wpisów. Zbiór Ost-Dok 3 opisano według inwentarza. Plan wsi ze zbioru i oryginalny plan nasadzeń pozostają do odnalezienia w dalszych badaniach. Opisane w prasie relacje o losach sadu wymagają porównania z aktami zakładu.
- Zostaw przy obrazach podpisy, odnośniki i atrybucję autorów. Licencje krojów pisma znajdują się w katalogu `assets`. Zdjęcia z Commons, opracowania i reprodukcje pochodzą z różnych zbiorów i nie mają jednej wspólnej licencji.

## Uzupełnienia z 21 grudnia 2026 r.

Nowe reprodukcje są fragmentami druków. Przypis pod każdą reprodukcją prowadzi do całego dokumentu. Przy relacjach osobistych podano autora i okoliczności powstania. Tropy archiwalne opisane w inwentarzach wymagają sprawdzenia w samych aktach.

- [„Ostdeutsche Presse”, nr 290, 11 XII 1915 r., Gerichtssaal](https://kpbc.umk.pl/Content/285897/Publikacja-121317.pdf#page=7)
- [Rozporządzenie Rady Ministrów z 22 VIII 1953 r., Dz.U. nr 41, poz. 194](https://dziennikustaw.gov.pl/D1953041019401.pdf#page=2)
- [Dziennik Urzędowy Województwa Słupskiego, 11 VII 1988 r.](https://bibliotekacyfrowa.eu/Content/434/465.pdf#page=11)
- [Na nudę, „Dziennik Człuchowski”, 10 VIII 2001 r.](https://bibliotekacyfrowa.eu/Content/67604/74107.pdf#page=8)
- [Prezydium Gromadzkiej Rady Narodowej w Sierpowie, 27/769/0](https://www.szukajwarchiwach.gov.pl/en/web/archiwum-panstwowe-w-koszalinie-oddzial-w-slupsku/zespoly?_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_cur=8&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_delta=100&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_resetCur=false&p_p_id=ZespolyWeb_INSTANCE_zEpUTaJhvA5o&p_p_lifecycle=0&p_p_mode=view&p_p_state=normal)
- [Stefan Żurawski, „Słupskie Studia Historyczne” 2, 1993, s. 155–162](https://bazhum.muzhp.pl/media/texts/supskie-studia-historyczne/1993-tom-2/slupskie_studia_historyczne-r1993-t2-s155-162.pdf#page=3)
- [„Głos Pomorza”, początek roku szkolnego 1986/87](https://bibliotekacyfrowa.eu/Content/6063/Image001.pdf#page=8)
- [„Głos Słupski”, nr 133 (1384), 10 VI 1996 r.](https://bibliotekacyfrowa.eu/Content/30510/29972-0001.pdf#page=16)
- [Uchwała WRN w Koszalinie nr 45/54 z 5 X 1954 r.](https://jbc.bj.uj.edu.pl/Content/674244/0018_NDIGCZAS038477_106109773.pdf#page=11)
- [Nie ma potrzeby wyruszać poza województwo, 21 IX 1983 r.](https://bibliotekacyfrowa.eu/Content/3821/Image001.pdf#page=7)
- [Starosta załatwi?, „Głos Słupski”, nr 114, 18 V 2001 r.](https://bibliotekacyfrowa.eu/Content/35774/34642-0001.pdf#page=5)
