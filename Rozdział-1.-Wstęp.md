
## 1.1 O Box2D
Box2D jest biblioteką umożliwiającą dwuwymiarową symulację ciał sztywnych w grach. Programiści mogą z niej skorzystać by nadać obiektom realistyczny ruch i sprawić by świat gry był bardziej interaktywny. Z punktu widzenia silnika gry, silnik fizyczny to tylko system do proceduralnej animacji. 

Box2D zostało napisane w przenośnym kodzie C++. Większość typów zdefiniowanych w silniku zaczyna się prefixem „b2”.
Mam nadzieję, że wystarczy to by uniknąć konfliktów w nazewnictwie z twoim silnikiem gry.

## 1.2 Wymagania
W tej dokumentacji zakładam, że znasz podstawowe zagadnienia fizyczne jak masa, siła, moment obrotowy i popęd. Jeśli nie, najpierw uzupełnij wiedzę korzystając z Google i Wikipedii.

Box2D został stworzony jako część kursu fizycznego na _Game Developer Conference_. Możesz pobrać te kursy z sekcji download na [oficjalnej stronie Box2D](http://box2d.org)

Box2D jest napisany w C++, wymaga się więc od ciebie doświadczenia w programowaniu w tym języku. Box2D nie powinno być twoim pierwszym projektem w C++! Kompilacja, linkowanie i debugowanie nie powinny stanowić dla ciebie problemu.

**Uwaga** 
Przed pracą z Box2D naucz się programowania w C++.

Jest mnóstwo dobrych źródeł z których możesz się uczyć w internecie. Na przykład [cpp0x.pl](http://cpp0x.pl).

## 1.3 O tej dokumentacji
Ta dokumentacja pokrywa większość API Box2D. Jednak, nie każdy jego aspekt jest poruszony. Zachęcam cię do zerknięcia na środowisko testowe (testbed), dołączone do Box2D by dowiedzieć się więcej. Baza kodu Box2D posiada komentarze sformatowane pod [Doxygen](http://www.stack.nl/~dimitri/doxygen/), więc łatwo jest stworzyć dokument opisujący API z hiperłączami.

Ta dokumentacja jest aktualizowana tylko wraz z wyjściem nowej wersji Box2D. 

## 1.4 Wsparcie i informacje o błędach
Jeśli masz pytanie lub chciałbyś podzielić się swoją opinią czy pomysłem, zostaw komentarz na [forum](http://www.box2d.org/forum/index.php). Jest to też świetne miejsce do wszelkiego rodzaju dyskusji.

Problemy i błędy zgłaszaj na [GitHubie](https://github.com/erincatto/Box2D/issues).

By upewnić się, że błąd na który natrafiłeś zostanie naprawiony, szczegółowo opisz problem. Idealne byłoby podanie kroków potrzebnych do reprodukcji błędu w środowisku testowym, o którym możesz przeczytać w tej dokumentacji.

## 1.5 Podstawowe pojęcia
Box2D korzysta z kilku fundamentalnych pojęć. Krótko je tutaj przedstawimy, a więcej o nich, dowiesz się w dalszej części dokumentacji.

_**shape** - kształt_  
Kształt to dwuwymiarowy obiekt geometryczny, taki jak koło czy wielokąt.

_**rigid body** - ciało sztywne_  
Bryła materii na tyle silnie związana, że odległości między poszczególnymi kawałkami tej materii w bryle są stałe.
Jest twarda jak diament. W dalszej częsci dokumentacji używamy terminu _ciało_ wymiennie z terminem _ciało sztywne_.

_**fixture** - fikstura_  
Fikstura wiąże kształt z ciałem i nadaje mu materiałowe właściwości takie jak gęstość, tarcie i restytucja.
Fikstura umieszcza kształt w systemie kolizji (broad-phase), żeby mógł kolidować z innymi kształtami.

_**constraint** - wiązanie_  
Wiązanie to fizyczne ograniczenie które blokuje płaszczyzny swobody ruchu ciał. Dwuwymiarowe ciało ma 3 płaszczyzny swobody ruchu (dwie współrzędne przesunięcia i jedna współrzędna rotacji). Jeśli przypniemy ciało do ściany za pomocą szpilki (jak wahadło) to stworzyliścmy więzanie ograniczające ruch ciała względem ściany. W takiej sytuacji ciało może tylko obracać się dookoła szpilki, więc wiązanie ogranicza swobodę ruchu ciała na dwóch płaszczyznach.

_**contact constraint** - wiązanie styczności_  
Wyjątkowy rodzaj wiązania, stworzony by zapobiec penetracji ciał sztywnych i by symulować tarcie i restytucje.
Nie możesz stworzyć wiązania styczności, jest one tworzone automatycznie przez Box2D.

_**joint** - połączenie_  
Połączenie to wiązanie używane do trzymania dwóch lub więcej ciał razem. Box2D wspiera kilka typów połączeń:
_revolute - obrotowe_, _prismatic - pryzmatyczne_, _distance - odległości_ i inne. Niektóre połaczenia mogą mieć granice i motory.

_**joint limit** - granica połączenia_  
Granica połączenia reguluje zasięg ruchu połączenia. Na przykład, ludzki łokieć umożliwia pewien ograniczony zakres ruchu. 


