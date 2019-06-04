1. Plany
a) skakanie po wysokich drzewach
b) bujanie się po linie
c) znajdowanie nowych broni: bicz
d) życia wypadają z przeciwników
e) Na końcu lasu boss minotaur
f) kawałki mapy skarbów do zabrania
g) statki toną, bujają się
h) znalezienie sprzętu do nurkowania
i) na końcu boss pirat
j) uciekamy przed rekinem z poprzedniego etapu
k) Na końcu walka z bossem Kałamarnica

2. Elementy zaimplementowane
a) Podstawowe elementy rozgrywki
- Ruch, bujanie się, ataki oraz podstawowe grafiki postaci zaimplementowane
- Postać spadając z platform poprawnie ginie
- Przeciwnicy poruszają się po platformach, nie spadają z nich, zadają graczowi obrażenia
- Poprawne zbieranie przedmiotów oraz zwiększanie wyniku punktowego gracza
- Wyświetlanie fabuły działa poprawnie
- Menu główne działa poprawnie, umożliwiając wybranie nowego etapu
- Efekty dźwiękowe
b) Etap 1
- Boss poprawnie działa, porusza się po polu bitwy, rzuca bronią, atakuje gracza z bliska
- Na początku etapu wyświetla się tekst fabularny ze zdjęciami
- Etap w pełni rozbudowany - platformy, przeciwnicy, znajdźki oraz boss rozmieszczone na planszy
- Komplet grafik
c) Etap 2
- Stworzone dwa statki pirackie, na drugim znajduje się boss
- Boss poprawnie działa, rzuca pociskami, przywołuje słabszych przeciwników, atakuje gracza z bliska
d) Etap 3
- Ruch - w dwóch wymiarach, w oparciu o siły fizyczne
- Boss poprawnie działa, wystrzeliwuje pociski oraz przywołuje słabszych przeciwników
- Przeciwnicy poprawnie działają, poruszając się wg. wektoru swojego ruchu

3. Elementy niezaimplementowane
- Na żadnym z etapów nie pojawia się tekst po zakończeniu etapu, wstęp znajduje się tylko na pierwszym etapie
- Etap pierwszy: nie ma skakania po drzewach (uznano za element kosmetyczny, który łatwo będzie się dało zastąpić); gracz od początku posiada bicz do bujania się (o wiele łatwiej zaprojektować etap, gdy gracz od razu ma pełną możliwość ruchu, w razie konieczności byłoby możliwe jego proste włączenie/wyłączenie); z przeciwników nie wypadają żadne znajdźki
- Etap drugi: nie ma zbierania kawałków mapy, okręty ani się nie bujają ani nie toną (ze względu na specyfikę systemu tilemap, użytego w trakcie produkcji, byłoby to utrudnione), nie znajdujemy sprzętu do nurkowania
- Etap trzeci: boss-kałamarnica zastąpiono waleniem (obecność grafik), nie ma uciekania przed rekinem, nie ma ukrytego skarbu, postać gracza nie posiada animacji. Etap niezdatny do grania, wymagałby dodatkowej pracy nad połączeniem istniejących elementów w całość

4. Metodyka
- Merge'owanie branchy przebiegało bez zakłóceń, nie wynikały z niego żadne problemy, poprawna konfiguracja git_ignore'a w połączeniu z regularnym merge'owaniem ułatwiło znacząco pracę
- Cotygodniowe spotkania w celu przedyskutowania błędów nie były przeprowadzane, błędy zgłaszano i eliminowano na bieżąco po ich wykryciu
- Planowanie postępów pracy miało miejsce w nieregularnych odstępach czasu, na co duży wpływ miały m.in takie czynniki jak czas (konieczność zdawania warunków z Modelowania Cyfrowego bardzo negatywnie wpłynęła na jakość gry)
- Mimo nieregularności temat projektu nie był ignorowany - dyskusje projektowe, programistyczne oraz praca przebiegały przez cały czas, po prostu nie zawsze (nigdy) zgodnie z planowanym harmonogramem

5. Wnioski
- Największa efektywność pracy miała miejsce w trakcie spotkań na uczelni, gdy można było poświęcić czas na wspólną pracę, doszlifowanie elementów i wspólnie rozwiązywać problemy
- Trello działa o wiele lepiej gdy ma pozwolenie na wyświetlanie powiadomień oraz wysyłanie przypomnień
- Discord ostatecznie okazał się mniej użyteczny niż zakładano na początku. Nadał się na składowisko linków, ale większość problemów rozwiązywano w toku dyskusji na facebooku - na FB wyświetlane są powiadomienia kto przeczytał post (dzięki czemu wiadomo czy pytanie zostało w ogóle odczytane) oraz jest on o wiele powszechniej używany.
- Brak grafików oraz muzyków wymuszał wyszukiwanie dużych ilości assetów
- Brak z góry ustalonych metod zachowania higieny projektu ostatecznie zaowocował dość chaotycznym rozmieszczeniem assetów w projekcie
- Nie wszystkie osoby posiadały taki sam stopień doświadczenia w Unity
- Unity Hub miał tendencję do zmieniania działającej wersji Unity, co w połączeniu z przypadkowymi odpaleniami złej wersji (i sporadycznymi pushami z niej) powodowało problemy w kodzie - sporadycznie poświęcano dużo czasu na wyszukiwanie błędów, które wynikały tylko i wyłącznie z problemów z kompatybilnością wsteczną