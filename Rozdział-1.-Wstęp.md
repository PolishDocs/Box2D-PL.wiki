## Spis treści:
- [ 1.1 O Box2D](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#11-o-box2d)  
- [ 1.2 Wymagania](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#12-wymagania)  
- [ 1.3 O tej dokumentacji](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#13-o-tej-dokumentacji)  
- [ 1.4 Wsparcie i informacje o błędach](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#14-wsparcie-i-informacje-o-b%C5%82%C4%99dach)  
- [ 1.5 Podstawowe pojęcia](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#15-podstawowe-poj%C4%99cia)  
- [ 1.6 Moduły](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#16-modu%C5%82y)  
- [ 1.7 Jednostki](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#17-jednostki)    
- [ 1.8 Fabryki i definicje](https://github.com/PolishDocs/Box2D-PL/wiki/Rozdzia%C5%82-1.-Wst%C4%99p#18-fabryki-i-definicje)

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
Fikstura wiąże kształt z ciałem i nadaje mu materiałowe właściwości takie jak gęstość, tarcie i "odbijalność" ( ang. _restitution_).
Fikstura umieszcza kształt w systemie kolizji (broad-phase), żeby mógł kolidować z innymi kształtami.

_**constraint** - wiązanie_  
Wiązanie to fizyczne ograniczenie które blokuje płaszczyzny swobody ruchu ciał. Dwuwymiarowe ciało ma 3 płaszczyzny swobody ruchu (dwie współrzędne przesunięcia i jedna współrzędna rotacji). Jeśli przypniemy ciało do ściany za pomocą szpilki (jak wahadło) to stworzyliścmy więzanie ograniczające ruch ciała względem ściany. W takiej sytuacji ciało może tylko obracać się dookoła szpilki, więc wiązanie ogranicza swobodę ruchu ciała na dwóch płaszczyznach.

_**contact constraint** - wiązanie styczności_  
Wyjątkowy rodzaj wiązania, stworzony by zapobiec penetracji ciał sztywnych i by symulować tarcie i "odbijalnosć".
Nie możesz stworzyć wiązania styczności, jest one tworzone automatycznie przez Box2D.

_**joint** - połączenie_  
Połączenie to wiązanie używane do trzymania dwóch lub więcej ciał razem. Box2D obsługuje kilka typów połączeń:
_revolute - obrotowe_, _prismatic - pryzmatyczne_, _distance - odległości_ i inne. Niektóre połaczenia mogą mieć granice i motory.

_**joint limit** - granica połączenia_  
Granica połączenia reguluje zasięg ruchu połączenia. Na przykład, ludzki łokieć umożliwia pewien ograniczony zakres ruchu. 

_**joint motor** - motor połączenia_  
Motor połączenia powoduje ruch połączonych ciał, zgodnie z płaszczyznami swobody ruchu. Na przykład, motor powoduje rotacje łokcia.

_**world** - świat_  
Fizyczny świat jest zbiorem ciał, fikstur i wiązań które oddziałowują ze sobą. Box2D umożliwia tworzenie wielu światów, jednak nie jest to zazwyczaj potrzebne czy pożądane.

_**solver** - system liczący_  
Świat fizyczny ma system liczący, który jest używany do postępu czasu i obsługiwania _wiązań styczności_ i _połączeń_.
System liczący w Box2D jest wysoce wydajnym, iteracyjnym systemem o złożoności czasowej _O(n)_, gdzie _n_ jest liczbą wiązań. 

_**continues collision** - kolizja ciągła_  
Postęp czasu w systemie liczącym odbywa się przy użyciu dyskretnych kroków. Bez interwencji może to prowdzadzić do zjawiska zwanego tunnelingiem.

![efekt tunnelingu](http://i.imgur.com/gopDljd.png)  
Box2D posiada specjalne algorytmy by móc radzić sobie z tunnelingiem. Po pierwsze, algorytmy kolizyjne mogą posłużyć się interpolacją ruchu dwóch ciał by wyznaczyć czas kolizji (ang. _time of impact - TOI_). Po drugie, istnieje system który przesuwa ciała na pozycje ich pierwszego kontaktu i dopiero wtedy obsługuje kolizje.

## 1.6 Moduły  
Box2D składa się z trzech modułów: _Common_, _Collision_ i _Dynamics_. Moduł _Common_ zawiera kod do alokacji, obliczeń matematycznych i ustawień. Moduł _Collision_ zawiera definicje kształtów, i funkcji odpowiedzialnych za kolizje. A moduł _Dynamics_ odpowiedzialny jest za symulacje świata, ciał, fikstur i połączeń.  

![Dynamics <- Common -> Collision -> Dynamics](https://google.github.io/liquidfun/Programmers-Guide/html/image_1.png)  

## 1.7 Jednostki
Box2D operuje na liczbach zmiennoprzecinkowych. Aby Box2D było w stanie dobrze spełniać swoje zadanie musiał zostać wprowadzony pewien zakres tolerancji dla wielkości obiektów. Ten zakres tolerancji został dostosowany do pracy z jednostkami metr-kilogram-sekunda (MKS). Konkretnie, Box2D został dostosowany do pracy z kształtami o wielkości między 0.1 a 10 metrów. Oznacza to, że obiekty o wielkości nie mniejszej niż puszka zupy i nie większej niż autobus, będą dobrze współpracowały z silnikiem. Obiekty statyczne (nie poruszające się), mogą mieć długość nawet do 50 metrów.

Biorąc pod uwagę fakt, że Box2D operuje w dwuwymiarowym świecie, intuicyjne wydaje się korzystanie z pikseli jako jednostki. Niestety, prowadzi to do obniżenia jakości symulacji i możlwości wystąpienia dziwnych zachowań. Obiekt o długości 200 pikseli zostałby zinterpretowany przez Box2D jako 45 piętrowy budynek.  

**Uwaga** Box2D jest przystosowany do układu jednostek MKS. Utrzymuj rozmiar poruszających się obiektów mniej więcej w granicach 0.1 - 10 metrów. Będziesz potrzebować jakiegoś systemu skalowania do renderowania tych obiektów. NIE UŻYWAJ PIKSELI.

O ciałach w Box2D najlepiej jest myśleć jako poruszających się bilbordach, na których możesz umieścić swoje grafiki. Bilbord porusza się w systemie metrycznym jednak możesz skonwertować położenie w metrach na współrzędne w pikselach, korzystając z współczynnika skali. Mając dostęp do współrzędnych w pikselach możesz odpowiednio rozmieścić swoje sprite'y itp.

Box2D korzysta z radianów do wyrażania kątów. Rotacja ciała przechowywana jest w radianach i może rosnąć w nieskończonść. Rozważ normalizację kątów rotacji swoich ciał jeśli kąt staje się zbyt duży (użyj _b2Body::SetAngle_).

**Uwaga** Box2D wyraża kąty w radianach, nie stopniach.

## 1.8 Fabryki i definicje  
Szybkie zarządzanie pamięcią odgrywa główną rolę w projekcie API Box2D. Jeśli tworzysz _b2Body_ lub _b2Joint_ musisz wywołać funkcję tworzącą obiekt na rzecz b2World. Nie powinieneś próbować alokacji tych typów w żaden inny sposób.   

Oto funkcje tworzące obiekt:  
```c++   
b2Body* b2World::CreateBody(const b2BodyDef* def); 
b2Joint* b2World::CreateJoint(const b2JointDef* def);
```
A to odpowiadające nim funkcje usuwające obiekt:  

```c++  
void b2World::DestroyBody(b2Body* body);
void b2World::DestroyJoint(b2Joint* joint);
```
Gdy tworzysz ciało lub połączenie musisz je najpierw zdefiniować w kodzie. Te definicje zawierają wszelkie dane potrzebne do stworzenia ciała lub połączenia. To podejście zapobiega błędom przy tworzeniu obiektów, utrzymuje małą liczbę parametrów funkcji, zapewnia sensowne wartości domyślne i redukuje liczbę akcesorów (getterów).

Fikstury(kształty) muszą być przypisane do ciała, więc są tworzone i usuwane za pomocą funkcji wywoływanych na rzecz b2Body:  
```c++ 
b2Fixture* b2Body::CreateFixture(const b2FixtureDef* def);
void b2Body::DestroyFixture(b2Fixture* fixture);  
```
A to skrócony sposób stworzenia fikstury bezpośrednio z kształtu i gęstości:  
```c++ 
b2Fixture* b2Body::CreateFixture(const b2Shape* shape, float32 density);  
```
Fabryki nie przechowują referencji do definicji. Możesz więc definiować obiekty na stosie i trzymać je w pamięci.
