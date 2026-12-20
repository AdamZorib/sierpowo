# Sierpowo · Breitenfelde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 20 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Kronika zawiera 66 pozycji bibliograficznych, 44 pozycje w czytelni, dwie mapy z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Plan sadu” otwiera plik `opowiesc.html`. Prolog, 26 rozdziałów i epilog liczą łącznie 6070 słów. Przy tempie 180–200 słów na minutę lektura zajmuje 30–34 minuty. To wydanie tekstowe bez nagrania audio.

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
