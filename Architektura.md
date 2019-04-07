## Architektura aplikacji
Zespołowo została podjęta decyzja odnośnie oparcie projektu o silnik Unity. Jest to popularny, przystępny w użyciu silnik 3D do produkcji gier komputerowych. Swoją popularność zdobył ze względu na brak wstępnych opłat i dużą społeczność tworzącą materiały szkoleniowe i poradniki do początkujących, którzy chcieliby zacząć przygodę z GameDevem.
Użycie Unity bezpośrednio określa ramową strukturę projektu i obiektów w nim się znajdujących. Istnieje kilka głównych typów obiektów na których operuje stwórca gry:

Scene - Obiekt sceny będącej miejsce trwania rozgrywki. To na niej znajdują się wszystkie obiekty gry (GameObject). Jedna scena reprezentuje zazwyczaj jeden poziom gry lub jego część.
GameObject - Podstawowy typ obiektu w dziedzinie, po którym dziedziczą wszystko obiekty które mogą obyć umieszczone na scenie. Obiekty gry stanową kontener dla pomniejszych komponentów takich jak renderer, collider, skrypty, komponenty fizyki itp.

Script - Komponent zawarty w obiekcie gry w których w języku skryptowym znajduje się właściwa logika danego elementu w grze (np. implementacja sterowania postacią).
Prefab - Obiekt stanowiący formę lub wzór obiektu który umożliwia prostsze dodawanie podobnych lub takich samych obiektów na scenę i później ich masową edycję.

Obecność tych elementów definiuje architekturę gry w związku z tym że wszystkie te elementy zawierają się w sobie nawzajem bądź mają do siebie nawzajem odniesienia umożliwiające ich komunikacji w wyniku której gra działa. 
Do zarządzania elementami które powinny być aktywne przez całą rozgrywkę (obecny stan gracza, zebrane przez niego przedmioty etc.) zastosowany zostanie wzorzec projektowy singleton, umożliwiający stworzenie pojedynczego obiektu-managera, który będzie w stanie zarządzać stanem gry oraz udostępniać wszystkim potrzebującym tego klasom metody umożliwiające jego zmianę w kontrolowany sposób.

Diagramy UML
![](https://i.imgur.com/DV4qB2x.png)
Ze względu na charakterystykę silnika Unity, utworzenie maszyny stanów jest zalecanym podejściem przy programowaniu gry platformowej. Umożliwia to zarówno zarządzanie animacjami i sposobami na kontrolę postaci. Wyżej przedstawiony schemat opisuje obecnie zaplanowane stany postaci sterowanej przez gracza.

![](https://i.imgur.com/uSMPrIl.png)
Często spotykanym elementem rozgrywki w grach platformowych są tak zwane “znajdźki” 
- obiekty które znajdują się na planszy i które można zbierać. W razie kolizji gracza z tego typu obiektem jego reprezentacja na scenie zostanie zniszczona i zostanie zaktualizowany stan gracza. W grze zaplanowaliśmy na chwilę obecną trzy rodzaje “znajdziek” - monety, których zbieranie zwiększa liczbę punktów zdrowia, serca, które przywrócą zdrowie, oraz fragmenty mapy, która może odblokować dostęp do ukrytej skrzyni.

![](https://i.imgur.com/qsxbEeX.png)
Każdy etap ma się skończyć walką z wyjątkowo silnym przeciwnikiem - tak zwanym “bossem”. Każdy z nich stanowi specjalną odmianę przeciwnika, i każdy z nich będzie posiadał specjalne metody umożliwiające mu na wyprowadzenie nieco odmiennych ruchów.
