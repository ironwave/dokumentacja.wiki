<!-- na maku zrzuty ekranu krop ustawniony na wartosc 1440x750 !-->
<!-- pandoc file.md -f markdown -o file.pdf !-->

# Dokumentacja IronWave NextGen ACS

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Dokumentacja IronWave NextGen ACS](#dokumentacja-ironwave-nextgen-acs)
	- [Zarządzanie kartami kontroli dostępu](#zarzdzanie-kartami-kontroli-dostpu)
		- [Operacje na listach kart](#operacje-na-listach-kart)
			- [Lista kart aktywnych](#lista-kart-aktywnych)
			- [Lista kart nowych](#lista-kart-nowych)
			- [Lista kart zablokowanych](#lista-kart-zablokowanych)
			- [Lista kart tymczasowo zablokowanych](#lista-kart-tymczasowo-zablokowanych)
		- [Dodawanie nowej karty](#dodawanie-nowej-karty)
			- [Dodanie karty z wykorzystaniem rejestru zdarzen](#dodanie-karty-z-wykorzystaniem-rejestru-zdarzen)
				- [Formularz dodania nowej karty](#formularz-dodania-nowej-karty)
			- [Dodanie karty z wykorzystaniem dowolnego czytnika kontroli dostępu](#dodanie-karty-z-wykorzystaniem-dowolnego-czytnika-kontroli-dostpu)
			- [Dodanie karty z wykorzystaniem czytnika personalizacyjnego](#dodanie-karty-z-wykorzystaniem-czytnika-personalizacyjnego)
			- [Dodanie zakresu kart](#dodanie-zakresu-kart)
		- [Edycja karty](#edycja-karty)
		- [Usuwanie karty](#usuwanie-karty)
		- [Przypisanie karty kontroli dostepu Pracownikowi](#przypisanie-karty-kontroli-dostepu-pracownikowi)
		- [Blokada Karty](#blokada-karty)
		- [Tymczasowa blokada karty](#tymczasowa-blokada-karty)
		- [Aktywacja karty (deaktywowanie tymczasowej blokady)](#aktywacja-karty-deaktywowanie-tymczasowej-blokady)
	- [Aliasy kart](#aliasy-kart)
	- [Karty jednorazowe](#karty-jednorazowe)
	- [Moduly systemowe](#moduly-systemowe)
		- [Modul Awizacji](#modul-awizacji)
		- [Modul Wspomagania Procedury Ewakuacyjnej](#modul-wspomagania-procedury-ewakuacyjnej)


<!-- /TOC -->

## Zarzadzanie czytnikami

#### Typy czytników kontroli dostępu w systemie
W systemie można zdefiniować wiele rodzajów czytników, w zależności od tego w jaki sposób
mają być autoryzowane osoby.

Dostępne typy czytników
- **Czytnik standardowy**: czytnik służący do autoryzacji kartą kontroli dostępu, kodem pin lub dynamicznym kodem pin
- **Czytnik OSDP**: czytnik służący do autoryzacji kartą kontroli dostępu, kodem pin lub dynamicznym kodem pin  z wykorzystaniem protokołu OSDP v.2, zapewniającym szyfrowanie danych na linii sygnałowej do kontrolera
- **Czytnik wirtualny**: Czytnik wirtualny (logiczny) nie jest podłączany do kanałów wejściowych kontrolera. Odczyt kodu karty na czytniku wirtualnym polega na odczycie kodu z kanału czytnika standardowego (CZ.STD) i przy spełnieniu dodatkowych warunków zamianie danych odczytanych z czytnika standardowego na czytnik wirtualny. Typowe zastosowanie może miec miejsce w przypadku realizacji rejestracji wejścia i wyjścia z pomieszczenia przy użyciu jednego czytnika i dodatkowych przycisków.
- **Czytnik ewakuacji - autoryzujący**: Dedykowany czytnik pełniący logiczną rolę obsługi wspomagania procedury ewakuacyjnej. Czytnik służy autoryzacji operacji operatora oraz otwieraniu skrzynki ewakuacyjnej
- **Czytnik ewakuacji**: Dedykowany czytnik pełniący logiczną rolę obsługi wspomagania procedury ewakuacyjnej. Czytnik służy zliczaniu liczby osób w punkcie zbronym.
- **Czytnik IWACS - LPR - rozpoznawanie tablic**: Czytnik LPR. Czytnik służy do autoryzacji w Systemie z użyciem numerów tablic pojazdów odczytanych i rozpoznanych przez System LPR.
- **Czytnik personalizacyjny**: Czytnik biurkowy / personalizacyjny. Czytnik nie pełni logicznej roli realizacji procesu kontroli dostępu. Jego zadanie polega wyłącznie na przechwytywaniu numerów kart i ułatwieniu procesu rejestracji nowych kart kontroli dostępu. Czytnik powinien być podłączony do jednego z kanałów wejściowych kontrolera.
- **Czytnik GSM**: Wirtualny czytnik GSM. Czytnik jest fizycznym modułem kontrolera kontroli dostępu. Jego wirtualny kanał połączeniowy to 255.
- **Czytnik wirtualny SMS**: Czytnik wirtualny GSM - obsługa kontroli dostępu poprzez kanał GSM (SMS)

--------------------------------------------------------------------------------

#### Tryby pracy czytników kontroli dostępu
Czytniki kontroli dostępu, mogą autoryzować Osoby w oparciu o jeden z czterech zdefiniowanych trybów pracy:
- **Karta**: autoryzacja Osoby w oparciu o kartę kontroli dostępu
- **Karta i pin dynamiczny**: dwuskładnikowa autoryzacja, mogąca posłużyć w przypadku zabezpieczenia przejścia krytycznego. Po autoryzacji kartą Osoba wpisuje dynamiczny kod PIN, który wygenerowany jest na dedykowanym tokenie sprzętowym, bądź dedykowanej aplikacji mobilnej (PIN zmieniany jest automatycznie co 30 sekund). Poprawne złożenie tych dwóch składników autoryzacji uprawnia Osobę do otwarcia przejścia
- **Karta i pin statyczny**: autoryzacja kartą i przywiązanym do niej statycznym kodem PIN
- **Karta lub pin dynamiczny**: autoryzacja kartą lub samym dynamicznym kodem PIN

> Uwaga - autoryzacja z pinami możliwa jest tylko na czytnikach z klawiaturą numeryczną.

#### Komisyjny tryb otwierania przejścia

#### Tryb nadzoru operatora do przejścia

#### Tryb rejestracji czasu pracy dla czytnika

#### Losowa kontrola na Osob



#### Definicja czytnika kontroli dostępu - czytnik standardowy
Podstawowym komponenetem służącym do auroryzacji Osób są czytniki kontroli dostępu, aby w systemie zdefiniować nowy czytnik należy z górnego menu wybrać: ```Kontrola Dostępu / Czytniki / Nowy czytnik```

a następnie wypełnić pola formularza, których opis znajduje się w tabeli:

<sup>Sekcja | <sup>Parametr | <sup>Opis
:------: | :-------:  | ----
<sup>Dane czytnika  | <sup>Kontroler  |  <sup>Pole wyboru, określające kontroler, do którego przyłączony jest czytnik
<sup>Dane czytnika  |  <sup>Typ | <sup>Typ czytnika kontroli dostępu:<br/> - **Czytnik standardowy**, <br/>- Czytnik OSDP, <br/>- Czytnik wirtualny, <br/>- Czytnik ewakuacji - autoryzujący,  <br/>- Czytnik ewakuacji, <br/>- Czytnik LPR - rozpoznawanie tablic, <br/>- Czytnik personalizacyjny, <br/>- Czytnik GSM,  <br/>- Czytnik IronWave BLE, <br/>- Czytnik wirtualny SMS  
<sup>Dane czytnika  |  <sup>Kod czytnika | <sup>Skrócona nazwa definiowanego czytnika
<sup>Dane czytnika  |  <sup> Nazwa czytnika |  <sup>Pełna nazwa definiowanego czytnika
<sup>Dane czytnika  |  <sup>Dodatkowy opis/ uwagi |  <sup>Dodatkowy opis
<sup>Dane czytnika  | <sup> Rodzaj  | <sup> Określenie trybu pracy czytnika: wejście / wyjście
<sup>Dane czytnika  | <sup> Status  |  <sup> Aktywny / Nieaktywny
<sup>Dane czytnika  |  <sup>Tryb Pracy | <sup> - Karta <br/>- Karta i pin dynamiczny <br/>- Karta i pin statyczny <br/>- Karta lub pin dynamiczny
<sup>Dane czytnika  | <sup>Kodowanie  | <sup><br/>- Wiegand (standardowy tryb wieganda) <br/>- Wiegand.c (obsługa protokołu abbatrack)
<sup>Dane czytnika  |  <sup>Kanał |  <sup>Numer kanału wejścia czytnikowego kontrolera, do którego dołączony jest czytnik kontroli dostępu  
<sup>Dane czytnika  | <sup>Format odczytu kodu PIN na czytniku z pinpadem  | <sup>Tryb A - domyślny, Tryb B - rewersyjny  
<sup>Dane czytnika  | <sup>Czasowe ignorowanie duplikatów numerów kart  |  <sup>Włączenie tej funkcji, pozwala na kolejny odczyt tej samej karty po wskazanym czasie (standardowa wartość to 60 sekund), zastosowanie tej funkcji może mieć miejsce np. w przypadku czytników UHF, które odczytują numery z transponderów EPC 200 razy na sekundę
<sup>Dane czytnika  | <sup>Komisyjny tryb otwierania przejścia  | <sup>Włączenie tego trybu wymusza autoryzację dwóch uprawnionych osób do otwarcia przejścia, z którym skorelowany jest czytnik (po komisynym otwarciu przejście może zostać przełączone w tryb normalny)
<sup>Dane czytnika  | <sup>Tryb rejestracji zdjęć  |  <sup>Włączenie tego trybu, pozwala na integrację z kamerami telewizji przemysłowej i dołączanie zrzutów wideo do zdarzeń, które wystapią dla danego czytnika. Po wyborze tej opcji, system wyświetli zdefiniowane kamery, które mogą zostać sparowane z czytnikiem.   
<sup> Dane czytnika  | <sup>Tryb nadzoru operatora do przejścia  | <sup> Aktywacja tego trybu pozwala na dodatkową weryfikację operatora, Osoby autoryzującej się na przejściu. Próba autoryzacji, powoduje otwarcie nowego okna z podglądem na żywo z kamery i wyświetlenie przycisków pozwalających Operatorowi na podjęcie decyzji. Pola konfiguracyjne dozoru:  <br/>- **Czas potrzebny na weryfikację operatora do przejścia**: czas w sekundach, jaki będzie miał operator na podjęcie decyzji <br/>- **Użytkownicy uprawnieni do weryfikacji operatorskiej**: Lista operatorów uprawnionych do podjęcia decyzji dla przejścia skorelowanego z czytnikiem <br/>- **Zbiór pracowników objętych nadzorem operatora**: wskazanie listy Osób objętych dozorem <br/>- **Aktywacja trybu nadzoru stanem PPOŻ**: aktywacja dozoru w przypadku ustawienia systemu w tryb PPOŻ <br/>- **Aktywacja trybu nadzoru stanem trybu nocnego**:  aktywacja dozoru w przypadku ustawienia systemu w tryb Nocny <br/>- **Aktywacja trybu nadzoru stanem alarmu**: aktywacja dozoru w przypadku ustawienia systemu w tryb Alarmu <br/>- **Aktywacja trybu nadzoru stanem procedury ewakuacyjnej**:  aktywacja dozoru w przypadku ustawienia systemu w przypadku rozpoczęcia procedury ewakuacyjnej <br/>- **Adres URL podglądu kamery 1 z przejścia dozorowanego**: Pełny adres url do ścieżki ze strumieniem mjpeg kamery powiązanej z przejściem, do którego dołączony będzie definiowany czytnik <br/>- **Szerokość obrazu podglądu kamery 1 z przejścia dozorowanego**: szerokość obrazu w pixelach <br/>- **Wysokość obrazu podglądu kamery 1 z przejścia dozorowanego**: wysokość obrazu w pixelach
<sup>Dane czytnika  |  <sup>Tryb wł/wył. kart pracownika |  <sup>Włączenie tego trybu, pozwala na opcję aktywacji lub deaktywacji karty użytej do autoryzacji Osoby (deaktywacja karty powoduje jej [tymczasową blokadę](#lista-kart-tymczasowo-zablokowanych))
<sup>Konfiguracja rejestratora czasu pracy (RCP) |   |  <sup>Pozwala ustawić funkcję rejestracji czasu pracy dla definiowanego czytnika
<sup>Tryb transformacji odczytanych numerów kart |  <sup>Tryb transformacji odczytanych numerów kart | <sup>Włączenie trybu transformacji numerów kart, pozwala Operatorowi na docinanie numeru karty przesyłanego poprzez złącze wiegand. Operacja taka pozwala na dopasowanie numeru karty w przypadku korzystania z czytników z różną długością numeru wiegand. Po aktywacji trybu transformacji podajemy nominalną długość formatu numeru  a następnie ilość bitów "ucinanych" z prawej i lewej strony
<sup>Moduł losowego przechwytywania poprawnych autoryzacji kartą pracownika  |  <sup>Tryb wł/wył. losowego przechwytywania poprawnych autoryzacji kartą pracownika | <sup>Tryb włączony dla tej funkcji umożliwia funkcjonalność **losowej kontroli** osób autoryzujących się na czytniku  

>Uwaga! Pola wymagane zaznaczone są znakiem wykrzyknika

Tryb rejestracji zdjęć:
![](https://ironwave.eu/imgs/001-rdr-add01.png "Wybór kamery")

Transformacja numeru wiegand:
![](https://ironwave.eu/imgs/001-rdr-wiegandtrim01.png "Transformacja wiegand ")

Definicja dla dozoru operatorskiego:
![](https://ironwave.eu/imgs/001-rdr-doz01.png "Definicja dozoru ")



------------------------------------------------------------------------------
#### Definicja czytnika kontroli dostępu - czytnik - rozpoznawanie tablic rejestracyjnych
------------------------------------------------------------------------------
#### Definicja czytnika kontroli dostępu - czytnik GSM
------------------------------------------------------------------------------


## Definicja czujników i wejść sygnałowych
Czujniki i wejścia sygnałowe pozwalają w sposób elastyczny na konfigurację w systemie takich mechanizmów jak np. obsługa:
- kontaktronów
- przycisków wejścia / wyjścia
- przycisków bezpieczeństwa
- pętli indukcyjnych
- domofonów
- czujkników ruchu
- wszystkich urządzeń i elementów, mogących wygenerować sygnał logiczny na linię wejściową kontrolerów IronWave

Przy definiowaniu czujników Operator ma możliwość dodatkowej konfiguracji skorelowanych z czunikami wyjść przekaźnikowych kontrolera, czy też dopięcia zrzutów obrazu z kamer telewizji przemysłowej.

Standardowo kontroler **IW-ACU-6** (https://ironwave.eu/?page_id=345) pozwala na definicję 12 niezależnych wejść logicznych i elastyczną ich konfigurację.


#### Dodanie nowego czujnika / wejścia sygnałowego
Definicja nowego czujnika w systemie realizowana jest z górnego menu z sekcji: ```Kontrola dostępu / Czujniki / Nowy czujnik```,  

Parametry definiowanego czujnika oraz ich opisy, zostały zamieszczone w tabeli poniżej:

<sup>Parametr | <sup>Opis
:--------: | -----
<sup>Kontroler  |  <sup>Kontroler na którym konfigurujemy czujnik (lista rozwijana)
<sup>Typ|  <sup>P.STD - pole wybierane automatycznie przez system  
<sup>Kod czujnika  | <sup>Skrócona nawaz czujnika  
<sup>Nazwa czujnika  | <sup>Pełna nazwa definiowanego czujnika  
<sup>Dodatkowy opis/ uwagi  |  <sup>Dodatkowe dane czujnika
<sup>Status  |  <sup>Aktywny / Nieaktywny  
<sup>Kanał  | <sup>Kanał kontrolera do którego podłączony jest czujnik (numeracja czujników rozpoczyna się od wartości 0, tak więc np. dwunasty kanał będzie oznaczony wartością 11)  
<sup>Kanał elektrozaworu  |  <sup>W przypadku definicji kontaktronu, podajemy skorelowany z czunjnikiem kanał przekaźnika sterującego przejściem (związanie to pozwala systemowi na określenie czy otwarcie przejścia miało charakter normalny, czy też siłowy)
<sup>Tryb rejestracji zdjęć  |  <sup>Tryb rejestracji TV nieaktywny / Tryb rejestracji TV Aktywny - po wyborze aktywacji, Operator ma możliwość wskazania kamer telewizji przemysłowej, z których do zdarzeń związanych z czujnikiem będą dodawane zrzuty obrazu
<sup>Tryb nadzoru operatora do przejścia  | <sup>Lista rozwijana, pozwalająca na włączenie / wyłączenie trybu dozoru operatorskiego dla definiowanego wejścia sygnałowego  

![](https://ironwave.eu/imgs/0001-inputs01.png "Nowy czujnik")

> Uwaga! Kod i nazwa czunika zdefiniowany przy tworzeniu czujnija, zostanie automatycznie przeniesiony na etykiety opisowe z module wizualizacji. Jeżeli kod i nazwa czujnika ma być inna, należy je zmienić w polach etykiet edycji kontrolera (górne menu):
```Kontrola dostępu / Kontrolery / Lista kontrolerów``` a następnie prawy klawisz myszy na wybranym kontrolerze i opcja ````Edytuj kontroler systemu kontroli dostępu```` i zmiana poszczególnych opisów dla wejść kontrolera:

![](https://ironwave.eu/imgs/001-inputs-acsedit01.png "KO IO opisy")
------------------------------------------------------------------------------


#### Edycja czujnika / wejścia sygnałowego
Operację edycji czujnika inicjujemy poprzez wybranie z górnego menu sekwencji: ```Kontrola dostępu / Czujniki /Lista Czujników```, następnie wyszukujemy czujnik  w oparciu o filtry wyszukiwania i z menu kontekstowego wybieramy: ```Edytuj czujnik``` (alternatywnie w linii tabeli dla czujnika wybieramy ikonę edycji)

![](https://ironwave.eu/imgs/001-inputs-edit01.png "Edycja czujnika")

> Uwaga! Kod i nazwa czunika zdefiniowany przy tworzeniu czujnija, zostanie automatycznie przeniesiony na etykiety opisowe z module wizualizacji. Jeżeli kod i nazwa czujnika ma być inna, należy je zmienić w polach etykiet edycji kontrolera (górne menu):
```Kontrola dostępu / Kontrolery / Lista kontrolerów``` a następnie prawy klawisz myszy na wybranym kontrolerze i opcja ````Edytuj kontroler systemu kontroli dostępu```` i zmiana poszczególnych opisów dla wejść kontrolera:

![](https://ironwave.eu/imgs/001-inputs-acsedit01.png "KO IO opisy")
------------------------------------------------------------------------------

#### Usunięcie czujnika / wejścia sygnałowego

Operację usunięcia czujnika inicjujemy poprzez wybranie z górnego menu sekwencji: ```Kontrola dostępu / Czujniki /Lista Czujników```, następnie wyszukujemy czujnik  w oparciu o filtry wyszukiwania i z menu kontekstowego wybieramy: ```Usuń rekord``` (alternatywnie w linii tabeli dla czujnika wybieramy ikonę Usunięcia).

![](https://ironwave.eu/imgs/001-inputs-delete01.png "IO skasuj")

Jeżeli z kasowanym czujnikiem powiązane były dodatkowe konfiguracje, system wyświetli informację o powyższym fakcie, z dodatkowym pytanie czy powiązane informację mają również zostać usunięte z systemu.

![](https://ironwave.eu/imgs/001-inputs-delete02.png "IO skasuj 2")


------------------------------------------------------------------------------

## Definicja przejść
------------------------------------------------------------------------------
#### Stworzenie grupy przejść
------------------------------------------------------------------------------
#### Stworzenie przejścia
------------------------------------------------------------------------------
#### Edycja przejścia
------------------------------------------------------------------------------
#### Usunięcie przejścia
------------------------------------------------------------------------------
#### Definicja harmonogramu czasowego dostępu do przejścia
------------------------------------------------------------------------------
#### Podgląd harmonogramu czasowego dostępu do przejścia
------------------------------------------------------------------------------

## Definicja pomieszczeń
#### Stworzenie pomieszczenia
#### Tryby poruszania się dla pomieszczenia
#### Edycja pomieszczenia
#### Usunięcie pomieszczenia



## Zarządzanie kartami kontroli dostępu
Karty kontroli dostępu są nośnikami informacji, pozwalającymi na identyfikację osoby, która próbuje uzyskać dostęp do określonej strefy kontroli dostępu. Każda z kart może znajdować się w jednym ze stanów określonych statusem:
- [Nowa](#lista-kart-aktywnych) (nie przypisana do żadnego Pracownika)
- [Aktywna](#lista-kart-aktywnych)
- [Zablokowana](#lista-kart-zablokowanych)
- [Wyłączona](#lista-kart-tymczasowo-zablokowanych) (tymczasowa blokada)
- Obca - karta nie wprowadzona do systemu a użyta na jednym z czytników kontroli dostępu.


Jako, że uprawnienia w systemie są związane ściśle z Osobą, Opeator ma możliwość [wydania](#przypisanie-karty-kontroli-dostepu-pracownikowi) kilku kart jednemu Pracownikowi. Parametry indywidualne każdej wydawanej karty opisane zostały poniżej:


<sup>Parametr | <sup>Opis
:--------: | -----
<sup>Kod karty  | <sup>Fizyczny numer karty CSN lub szyfrowany sektor z numerem karty (wartość odczytana z rejestru zdarzeń, dowolnego czytnika bądź czytnika personalizacyjnego)
<sup>Przechwyć nieznany kod karty z dowolnego czytnika i umieść w polu formularza  |  <sup>Opcja pozwalająca na wprowadzenie kodu karty z wykorzystaniem dowolnego czytnika kontroli dostępu w [sposób automatyczny](#dodanie-karty-z-wykorzystaniem-dowolnego-czytnika)
<sup>Alias  |  <sup>Wartość opisująca kartę i jej kod w sposób, umożliwiający jej łatwą identyfikację zarówno przez właściciela jak i operatora. Wartość automatycznie nadawana wedle ustalonego przez [Operatora wzorca](#aliasy-kart).
<sup>Kod PIN (statyczny)  | <sup> Kod pin przywiązany do karty
<sup>Kod grupy  |  <sup>Kod grupy A,B,C - pozwalający na ustawienie systemu w taki sposób aby np. automatycznie otwierać przejście na dłuższy okres czasu dla osób ograniczonych ruchowo
  <sup> Tryb uwzględniania karty w module Awizacji  | <sup> Parametr, określający czy kartę będzie można używać w module [Awizacji Gości](#modul-awizacji)
<sup> Data ważności karty  | <sup>Termin (data ważności karty)
<sup> Godzina ważności karty  | <sup>Termin (godzina ważności karty)  
<sup>Aktwytny tryb zliczania użyć karty  |  <sup>Parametr konfiguracyjny pozwalający na sumowanie użyć karty
<sup> Dopuszczalna maksymalna liczba użyć danej karty  |  <sup>W przypadku włączenia aktywnego trybu zliczania, system nie pozwoli na autoryzację po przekroczeniu wartości tego parametru
<sup>Aktwytny tryb automatycznej zmiany statycznego kodu pin karty  | <sup>Dla kart ze zdefiniowanym statycznym kodem PIN, operator ma możliwość wyboru parametru automatycznej zmiany PIN w okresie: 24 godzin, co 7 dni oraz 30 dni  
<sup>Tryb powiadamiania pracownika o nowym kodzie pin  | <sup> Sposoby notyfikacji Pracownika o zmianie kodu PIN: sms, e-mail oraz sms + e-mail
<sup>Godzina powiadamiania pracownika o nowym kodzie pin  |  <sup>Godzina wysłania powiadomienia o zmianie kodu PIN


Operacje na kartach wykonywane przez Operatora systemu:
- [Dodanie](#dodawanie-nowej-karty) nowej Karty
- [Edycja](#edycja-karty) Karty
- [Usunięcie](#usuwanie-karty) Karty
- [Blokada](#blokada-karty) Karty
- [Wyłączenie](#tymczasowa-blokada-karty) Karty (tymczasowa blokada)
- [Aktywacja](#aktywacja-karty-deaktywowanie-tymczasowej-blokady) tymczasowo zablokowanej Karty
- [Przypisanie (wydanie)](#przypisanie-karty-kontroli-dostepu-pracownikowi) karty Pracownikowi



### Operacje na listach kart

#### Lista kart aktywnych
Karty **aktywne** to, karty które są aktualnie przypisane do Pracowników w ramach organizacji. Wsród kart aktywnych (przypisanych) mogą znaleźć się dodatkowo takie, które mają jeden z wymienionych statusów:
- karta **zablokowana** - karta wyłączona permamentnie, np. zagubiona lub skradziona.
- karta **wyłączona** (tymczasowo zablokowana)

>Uwaga!
>
> Karty zablokowanej nie da się ponownie użyć w systemie (dokonać na niej operacji ponownej aktywacji)

Aby wyświetlić listę kart aktywnych z górnego menu systemu wybieramy:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu - aktywne```

![](https://ironwave.eu/imgs/001_card_list_active_02.png "Lista Kart Aktywnych")

Alternatywnie operator może wybrać zestawienie wszystkich kart, które są wprowadzone do systemu, a następnie wynik przefiltrować tak aby uzyskać tylko karty o statusie Aktywny.

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu```

![](https://ironwave.eu/imgs/001_card_list_active_01.png "Lista kart aktywnych")

po wybraniu jednej z powyższych opcji system wyświetli zestawienie tabelaryczne dla kart o statusie Nowa, wraz z dodatkowymi informacjami.

------------------------------------------------------------------------

#### Lista kart nowych
Karty **nowe** to, karty które zostały wprowadzone do systemu ale nie zostały przypisane żadnemu z Pracowników, lub karty które zostały od Pracowników odpięte i trafiły do puli kart wolnych. Karty w tym statusie mogą zostać:
- przypisane dowolnemu Pracownikowi
- usunięte
- zablokowane
- wyłączone (tymczasowo zablokowane)

Aby wyświetlić listę kart nowych z górnego menu systemu wybieramy:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu - nowe```

Alternatywnie operator może wybrać zestawienie wszystkich kart, które są wprowadzone do systemu, a następnie wynik przefiltrować tak aby uzyskać tylko karty o statusie **Nowa**.

![](https://ironwave.eu/imgs/002_card_list_new.png "Lista kart aktywnych")

------------------------------------------------------------------------

#### Lista kart zablokowanych
Karty **zablokowane** to, karty które zostały ręcznie zablokowane przez Operatora systemu np. w wyniku kradzieży, zagubienia lub przypuszczenia, że karta kontroli dostępu została skompromitowana (np. sklonowana).

> Karty, które zostały zablokowane nie mogą zostać ponownie użyte w systemie, ze względów bezpieczeństwa i powodów blokady, o których wspominaliśmy wcześniej

Aby wyświetlić listę kart zablokowanych z górnego menu systemu wybieramy:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu - zablokowane```

Alternatywnie operator może wybrać zestawienie wszystkich kart, które są wprowadzone do systemu, a następnie wynik przefiltrować tak aby uzyskać tylko karty o statusie **Zablokowana**.

![](https://ironwave.eu/imgs/003_card_list_blocked.png "Lista kart aktywnych")


------------------------------------------------------------------------

#### Lista kart tymczasowo zablokowanych

Karty **wyłączone** (tymczasowo zablokowane) to, karty które zostały
- ręcznie wyłączone przez Operatora systemu,
- automatycznie wyłączone przez czytniki deaktywacyjne
- wyłączone przez system w przypadku przekroczenia terminu ważności czasowej karty
-  wyłączone przez system w przypadku przekroczenia limitu ilości wykorzystania (maksymalnej ilości autoryzacji kartą.)

Aby wyświetlić listę kart zablokowanych z górnego menu systemu wybieramy:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu - wyłączone```

Alternatywnie operator może wybrać zestawienie wszystkich kart, które są wprowadzone do systemu, a następnie wynik przefiltrować tak aby uzyskać tylko karty o statusie **Wyłączona**.

![](https://ironwave.eu/imgs/004_card_list_temporary_blocked.png "Lista kart aktywnych")

> W odróżnieniu do kart zablokowanych, których nie da się ponownie użyć w systmie, karty wyłączone mogą zostać ponownie aktywowane przez operatora systemu, bądź na czytnikach z włączoną funkcją aktywacji.

Zobacz także:
- [Wyłączanie kart kontroli dostępu przez Operatora](#tymczasowa-blokada-karty)
- [Ponowna aktywacja tymczasowo zablokowanej karty](#aktywacja-karty-deaktywowanie-tymczasowej-blokady)

------------------------------------------------------------------------

### Dodawanie nowej karty
Operator systemu IronWave ma możliwość dodania nowej karty kontroli dostępu na wiele sposobów, w sekcji tej omówimy poszczególne funkcjonalności i scenariusze, związane z wprowadzaniem kart do systemu. Dodanie nowej karty, powoduje dołączenie jej do puli kart [Nowych](#lista-kart-nowych), które to można wydać ([przypisać](#przypisanie-karty-kontroli-dostepu-pracownikowi)) wybranemu Pracownikowi.

Próba autoryzacji kartą, która nie jest dodana do systemu, spowoduje wystąpienie zdarzenia: **ODCZYT_BLAD - karta nieznana**.

![](https://ironwave.eu/imgs/001-card-unknown-01.png "Odczyt Karta Nieznana")


Analogicznie próba autoryzacji kartą o statusie Nowa, wygenruje zdarzenie typu **ODCZYT_NIEPRZYPISANA**.

![](https://ironwave.eu/imgs/001-card-unasigned-01.png "Odczyt Karta Nie Nieprzypisana")

------------------------------------------------------------------------

#### Dodanie karty z wykorzystaniem rejestru zdarzen
Dodanie karty z wykorzystaniem rejestru zdarzeń, nie wymagają użycia czytników personalizacyjnych i opierają się na wyszkukanie w rejestrze zdarzeń kodu karty, przyłożonej do dowolnego czytnika zdefiniowanego w systemie.

Próba autoryzacji kartą, która nie jest dodana do systemu, spowoduje wystąpienie zdarzenia: **ODCZYT_BLAD - karta nieznana**.

![](https://ironwave.eu/imgs/001-card-unknown-01.png "Odczyt Karta Nieznana")

Wyszukiwanie kart obcych w rejestrze zdarzeń należy rozpocząc od wyboru z menu górnego sekwencji:

```Kontrola dostępu / Zdarzenia / Rejestr Zdarzeń```, alternatywnie operator może wybrać z szybkiego menu ikonę rejestru

![](https://ironwave.eu/imgs/001_reg_menu_001.png "Rejestr zdarzeń")

Kolejnym krokiem jest wyszukanie zdarzeń dla próby autoryzacji kartą obcą, w tym celu rozwijamy menu filtrowania danych tabelarycznych:

![](https://ironwave.eu/imgs/000_table_filter.png "Rejestr zdarzeń - filtrowanie")

i z pola rozwijanego wybieramy typ zdarzenia: [````ODCZYT_BLAD] Odczyt numeru karty z czytnika (karta nieznana)```` i naciskamy przycisk ```Szukaj```.

![](https://ironwave.eu/imgs/000_table_filter2.png "Rejestr zdarzeń - wybór zdarzenia dla karty obcej")

Oczywiście aby zawężyć zakres wyszukiwania, można w zakresie wyszukiwania wskazać czytnik bądź zakres czasowy dla zdarzenia autoryzacji kartą obcą. Po znalezieniu zdarzenia z numerem karty, którego szukamy, kopiujemy wartośc pola **Kod karty**, i z górnego menu wybieramy: ```Kontrola dostępu / Karty dostępu / Nowa karta kontroli dostępu```, alternatywnie operator może wybrać z szybkiego menu ikonę dodawania nowej karty:

![](https://ironwave.eu/imgs/000-addcard-menus.png "Menu dodaj nową kartę")

następnie należy [wypełnić formularz](#formularz-dodania-nowej-karty) z danymi   karty kontroli dostępu.

--------------------------------------------------------------------------------

##### Formularz dodania nowej karty

Opis parametrów dodawanej karty:

<sup>Sekcja | <sup>Parametr | <sup>Opis
:--------: | :-----: | -----------
<sup>Dane karty  | <sup>Wybór Pracownika  | <sup>Pracownik do, którego przypisana ma być wprowadzana karta. Jeżeli wskażemy Pracownika, nowo dodawana karta zostanie mu automatycznue przypisana. Jeżeli Operator nie wskaże Pracownika, karta ze statusem Nowa trafi do puli kart wolnych
<sup>Dane karty  | <sup>Rodzaj wprowadzanej karty dostępu  | <sup>Dla kart kontroli dostępu wybieramy z rozwijanej listy wartość: ````Karta````  
<sup>Dane karty | <sup>Kod karty  | <sup>Fizyczny numer karty CSN lub szyfrowany sektor z numerem karty (wartość odczytana z rejestru zdarzeń, dowolnego czytnika bądź czytnika personalizacyjnego)
<sup>Dane karty  | <sup>Przechwyć nieznany kod karty z dowolnego czytnika i umieść w polu formularza  |  <sup>Opcja pozwalająca na wprowadzenie kodu karty z wykorzystaniem dowolnego czytnika kontroli dostępu w [sposób automatyczny](#dodanie-karty-z-wykorzystaniem-dowolnego-czytnika)
<sup>Dane karty  | <sup>Alias  |  <sup>Wartość opisująca kartę i jej kod w sposób, umożliwiający jej łatwą identyfikację zarówno przez właściciela jak i operatora. Wartość automatycznie nadawana wedle ustalonego przez [Operatora wzorca](#aliasy-kart).
<sup>Dane karty  | <sup> Kod PIN (statyczny)  | <sup>  Kod pin przywiązany do karty
<sup> Dane karty  | <sup>Kod grupy  |  <sup>Kod grupy A,B,C - pozwalający na ustawienie systemu w taki sposób aby np. automatycznie otwierać przejście na dłuższy okres czasu dla osób ograniczonych ruchowo
<sup> Dane karty  | <sup>Tryb uwzględniania karty w module Awizacji  | <sup>Parametr, określający czy kartę będzie można używać w module [Awizacji Gości](#modul-awizacji)  
<sup>Data ważności karty | <sup>Data ważności karty  | <sup>Termin (data ważności karty)  
<sup>Data ważności karty | <sup>Godzina ważności karty  | <sup>Termin (godzina ważności karty)  
<sup>Parametry określające dopuszczalny limiit użyć danej karty | <sup>Aktwytny tryb zliczania użyć karty  |  <sup>Parametr konfiguracyjny pozwalający na sumowanie użyć karty
<sup>Parametry określające dopuszczalny limiit użyć danej karty | <sup>Dopuszczalna maksymalna liczba użyć danej karty  |  <sup>W przypadku włączenia aktywnego trybu zliczania, system nie pozwoli na autoryzację po przekroczeniu wartości tego parametru
<sup>Parametry określające mechanizm automatycznej zmiany statycznego kodu pin karty | <sup>Aktwytny tryb automatycznej zmiany statycznego kodu pin karty  | <sup>Dla kart ze zdefiniowanym statycznym kodem PIN, operator ma możliwość wyboru parametru automatycznej zmiany PIN w okresie: 24 godzin, co 7 dni oraz 30 dni
<sup>Parametry określające mechanizm automatycznej zmiany statycznego kodu pin karty | <sup>Tryb powiadamiania pracownika o nowym kodzie pin  |  <sup>Sposoby notyfikacji Pracownika o zmianie kodu PIN: sms, e-mail oraz sms + e-mail
<sup>Parametry określające mechanizm automatycznej zmiany statycznego kodu pin karty | <sup>Godzina powiadamiania pracownika o nowym kodzie pin  |  <sup>Godzina wysłania powiadomienia o zmianie kodu PIN

Po wypełnieniu pól wymaganych, należy wybrać przycisk ```Zapisz zmiany```. Zapisane dane możemy zweryfikować w liście kart o statusie
- [Nowa](#lista-kart-nowych) - jeżeli nie wskazywaliśmy do kogo będzie należeć karta
- [Aktywna](#lista-kart-aktywnych) - jeżeli na etapie definicji karty wskazaliśmy Pracownika.

> Uwaga!
>
> Pole ```Kod karty``` jest **unikalne**, próba dodania numeru karty która jest już w systemie zakończy się błędem
> ```Alias``` jest polem, które jest [automatycznie wypełniane](#aliasy-kart) przez system wedle zdefiniowanego wzorca, niemniej jednak Operator, może wypełnić je we własnym zakresie. Próba wprowadzenia aliasu, który jest już przypisany do innej karty również zakończy się błędem.

![](https://ironwave.eu/imgs/000-addcard-error01.png "Bład, karta/alias istnieje")


--------------------------------------------------------------------------------

#### Dodanie karty z wykorzystaniem dowolnego czytnika kontroli dostępu)
Wybranie opcji: ```Przechwyć nieznany kod karty z dowolnego czytnika i umieść w polu formularza```, wypełnione w [formularzu dodawania nowej karty](#formularz-dodania-nowej-karty), ustawia system w tryb **aktywnego nasłuchu**. Przyłożenie karty do dowolnego czytnika zdefiniowanego w systemie spowoduje przepisanie kodu karty do pola ```Kod karty```. Reszta parametrów nowo dodawanej karty opisana jest [tutaj](#formularz-dodania-nowej-karty).

--------------------------------------------------------------------------------

#### Dodanie karty z wykorzystaniem czytnika personalizacyjnego
W przypadku posiadania czytnika personalizacyjnego, operator wybiera opcję dodania nowej karty, a następnie odczytuje numer z czytnika personalizacyjnego, po ustawieniu kursora w polu ```Kod karty``` - reszta parametrów  dodawanej karty opisana jest [tutaj](#formularz-dodania-nowej-karty).


#### Dodanie zakresu kart

------------------------------------------------------------------------

### Edycja karty
Edycję karty rozpoczynamy od jej znalezienia na liście kart: ```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu```, na liście szukamy pozycji do edycji a następnie wybieramy prawy klawisz myszy i opcję: ```Edytuj kartę kontroli dostępu```, bądź ikonkę edycji.

![](https://ironwave.eu/imgs/001-card-edit-menu.png "Menu Edycja Karty")

Po edycji danych zgodnie z [formularzem danych karty](#formularz-dodania-nowej-karty), wybieramy przycisk ```Zapisz zmiany```.

------------------------------------------------------------------------

### Usuwanie karty

W celu usunięcia karty kontroli dostępu, przechodzimy do sekcji listy kart: ```Kontrola dostepu / Karty dostępu / Lista kart kontroli dostępu``` a następnie wysukujemy kartę, która ma zostać usunięta.

Dla wyszukanej karty wybieramy prawy klawisz myszy a następnie opcję ```Usuń rekord``` (alternatywnie możemy wybrać ikonkę usunięcia karty z wiersza tabeli)

![](https://ironwave.eu/imgs/001-card-delete.png "Usuwanie karty menu")

Jeżeli z usuwaną karty kontroli dostępnie, nie były związane żadne historyczne zdarzenia, system poprosi operatora o potwierdzenie operacji usunięcia:

![](https://ironwave.eu/imgs/003-card-del-message01.png "Usuwanie karty ok")

a następnie wyświetli stosowny komunikat:

![](https://ironwave.eu/imgs/003-card-del-message02.png "Usuwanie karty ok")

W przypadku, w którym z usuwaną kartą, związane są zdarzenia historyczne, system nie pozwoli na jej usunięcie a system wyświetli komunikat:

![](https://ironwave.eu/imgs/002-card-delete-err01.png "Usuwanie karty error")

W takim przypadku, uprawionny Operator powinien skasować zdarzenia historyczne, a następnie potwórzyć operację kasowania karty.


------------------------------------------------------------------------

### Przypisanie karty kontroli dostepu Pracownikowi

Opcję przypisania (wydania) karty, w systemie można przeprowadzić w kilku scenariuszach:
- przy [dodawaniu](#dodawanie-nowej-karty) nowej Karty
- przy [edycji](#edycja-karty) istniejącej Karty
- przy tworzeniu kartoteki pracownika
- z menu kontekstowego kartoteki Pracownika
- z wykorzystaniem mechanizmu selfservice

W trakcie dodawania nowej karty - z pola ```Wybór Pracownika``` mamy możliwość wskazania Pracownika, do którego przywiązana będzie dodawana karta (poprzez opcję wyszukiwania, bądź też wybór z listy):

![](https://ironwave.eu/imgs/001-card-assign01.png "Przypisanie karty 1")

![](https://ironwave.eu/imgs/001-card-assign02.png "Przypisanie karty 2")

po przypisaniu Pracownika, wybieramy przycisk zapisu zmian formularza. Analogiczne operacje, można wykonać w przypadku operacji edycji karty. Pamiętać należy jedynie, że w przypadku edycji karty i wskazania nowego właściciela dla kart, które już są do kogoś przypisane, w pierwszej kolejności usuwamy imię i nazwisko starego właściciela a następnie wyszukujemy lub wybieramy personalia Pracownika, do którego przypisujemy nową kartę.

> Uwaga! W przypadku zmiany właściela edytowanej karty, system nie traci danych histowycznych autoryzacji poprzedniego właściciela karty.

Kartę kontroli dostępu, można również przydzielić podczas tworzenia kartoteki Pracownika w systmie. Po zapisaniu danych podstawowych, związanych z Pracownikiem, w górnej sekcji formularza pojawią się przyciski: ```Nowa karta kontroli dostępu``` oraz ```Przypisz kartę kontroli dostępu```.

Opcja ```Nowa karta kontroli dostępu``` przeniesie nas do formularza dodania nowej karty zaś ```Przypisz kartę kontroli dostępu```, wyświetli listę kart w statusie Nowa, możliwych do przydzielenia Pracownikowi.

![](https://ironwave.eu/imgs/001-card-assign03.png "Przypisanie karty 3")

Kolejnym sposobem wydania karty Pracownikowi jest wybór menu kontekstowego dla wybranej kartoteki Pracowniczej listy Pracowników: ```ERP / Pracownicy / Lista Pracowników``` i opcji: ```Nowa karta kontroli dostępu``` dla waraintu, w którym chcemy dodać kartę lub przydzielenie karty już zdefiniowanej w systemie poprzez opcję: ```Przypisz kartę kontroli dostępu```

![](https://ironwave.eu/imgs/001-card-assign04.png "Przypisanie karty 4")

W celu zweryfikowania listy kart przypisanych Pracownikowi, wybieramy listę kart a następnie zakładamy warunki filtrowania na dane osobowe Pracownika:

![](https://ironwave.eu/imgs/001-card-assign-list01.png "Przypisanie karty - lista kart")

alternatynwnie przez wywołanie menu kontekstowego na kartotece Pracownika i wybór opcji: ```Karty kontroli dostępu```:

![](https://ironwave.eu/imgs/001-card-assign-list02.png "Przypisanie karty - lista kart")

> Uwaga! System pozwala na przypisanie Pracownikowi wielu kart, w takim wypadku przypisanie karty, spowoduje wyświetlenie informacji z prośbą o potwierdzenie wydania kolejnej karty.

![](https://ironwave.eu/imgs/001-card-assing-another.png "Przypisanie karty - dodatkowa karta")

Ostatni wariant wydania karty, to rozwiązanie opierające się o mechanizm **selfservice**. Podczas tworzenia lub edycji kartoteki Pracownika, operator w sekcji: ```Moduł self-service (samodzielnego przypisywania kart kontroli dostępu)```
ma możliwość ustawienia parametrów, które pozwolą Pracownikowi na przypisanie dowolnej karty ze statusem Nowa lub Aktywna na dowolnym czytniku z klawiaturą numeryczną do swojej kartoteki.
Operator w tym wariancie nie musi wykonywać czynności przypisywania karty, czy też wyszukiwania jej celem wydania.

Opis parametrów sekcji selservice przy tworzeniu / edycji kartoteki Pracownika:

<sup>Parametr | <sup>Opis
:-----: | -----------
<sup>Tryb aktywacji modułu self-service  |  <sup>Czy dla wybranego Pracownika moduł selservice ma zostać aktywowany
<sup>Zakres czasowy (data od) obowiązywania kodu aktywującego  |  <sup>Data początku obowiązywania kodu PIN funkcji selservice  
<sup>Zakres czasowy (data do) obowiązywania kodu aktywującego  |  <sup>Data końca obowiązywania kodu PIN funkcji selservice
<sup>Tryb wyłączania aktywującego kodu PIN po przypisaniu karty kontroli dostępu  | <sup> Czy funkcja selservice ma mieć charakter jednorazowy czy wielokrotny
<sup>Kod PIN aktywujący nową kartę  |  <sup>Pin generowany przez system celem autoryzacji operacji samo-wydania przez Pracownika
<sup>Zakres czasowy (godzina od) obowiązywania kodu aktywującego  | <sup>Godzina rozpoczęcia  obowiązywania kodu aktywującego
<sup>Zakres czasowy (godzina do) obowiązywania kodu aktywującego  | <sup>Godzina zakończenia  obowiązywania kodu aktywującego

![](https://ironwave.eu/imgs/001-card-assign-ss01.png "Przypisanie karty - selfservice")

Po zapisaniu danych i wydaniu dowolnej karty ze statusem Nowa lub Aktywna, Pracownik wpisuje kod pin na czytniku z klawiaturą numeryczną - podanie kodu będzie sygnalizowane sygnałem dźwiękowym czytnika a przyłożenie karty Przez Pracownika, sposowuje jej automatyczne przypisanie (w przypadku kart o statusie Aktywna lub Nowa) oraz stworzenie karty i jej przypisanie do Pracownika dla kart nie wprowadzonych jeszcze do systemu.

> Uwaga! Operacja przypisania karty przez Pracownika, ma swój odrębny kod zdarzenia w rejestrze zdarzeń: ```AUT_REJESTRACJA_KARTY```

![](https://ironwave.eu/imgs/001-card-assing-ss02.png "Przypisanie karty - selfservice")


------------------------------------------------------------------------

### Blokada Karty
Operator systemu ma możliwość **permamentnej** blokady karty w przypadku np. zagubienia lub kradzieży.

W celu zablokowania karty, należy w górnym menu wybrać opcję:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu```

a następnie w oparciu o kryteria wyszukiwania, wyfiltrować kartę, która ma zostać Zablokowana. W celu zablokowania wyszukanej karty, wybieramy na niej prawy klawisz myszy i opcję: ```Zablokuj kartę kontroli dostępu```

System przewiduje też możliwość blokady **wszystkich** kart przypisanych Pracownikowi, aby wykonać takową operację należy wyszukać Pracownika w sekcji ```ERP / Pracownicy / Lista pracowników``` i z menu kontekstowego, aktywowanego prawym klawiszem myszy wybrać opcję: ```Zablokuj karty```.

![](https://ironwave.eu/imgs/001-card-block-allcards.png "Zablokuj wszystkie karty")

> Uwaga!
Raz zablokowanej karty nie da się przywrócić do ponownego użytku!

Zobacz także: [Lista kart zablokowanych](#lista-kart-zablokowanych)



------------------------------------------------------------------------

### Tymczasowa blokada karty
Operator systemu ma możliwość tymczasowej blokady (wyłączenia karty). Sytuacja taka może mieć miejsce np. w przypadku kiedy Pracownik zapomniał swojej karty i należy wydać mu kolejną (lub zastępczą).

> Karty mogą zostać wyłączone automatycznie systemowo przez:
> - czytniki z funkcją deaktywacji kart
- system w przypadku przekroczenia terminu ważności czasowej karty
- system w przypadku przekroczenia limitu ilości wykorzystania (maksymalnej ilości autoryzacji kartą.)

W celu wyłączenia karty, należy w górnym menu wybrać opcję:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu```

a następnie w oparciu o kryteria wyszukiwania, wyfiltrować kartę, która ma zostać tymczasowo zablokowana (wyłączona). W celu zablokowania wyszukanej karty, wybieramy na niej prawy klawisz myszy i opcję: ```Wyłącz (tymczasowa blokada) kartę kontroli dostępu```

![](https://ironwave.eu/imgs/001-card-temdisable.png "Wyłącz kartę - tymczasowa blokada")

Po wykonaniu tej operacji karta zmieni swój status na Wyłączona i nie będzie mogła być użyta w procesie autoryzacji Pracownika.

> Uwaga! Karta może zostać automatycznie odblokowana w przypadku autoryzacji Pracownika na czytniku z funkcją aktywacji, bądź w przypadku przedłużenia jej terminu ważności przez operatora

Zobacz także: [Lista kart zablokowanych tymczasowo](#lista-kart-tymczasowo-zablokowanych)

-------------------------------------------------------------------------------

### Aktywacja karty (deaktywowanie tymczasowej blokady)

Karta tymczasowo zablokowana przez Operatora, może zostać ponownie **aktywowana**. Proces włączenia karty rozpoczynamy wybierając z górnego menu:

```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu```

a następnie w oparciu o kryteria wyszukiwania, wyfiltrować kartę, która ma zostać aktywowana.

Alternatywnie, z górnego menu można wybrać opcję wprost prowadzącą do listy tymczasowo zablokowanych kart: ```Kontrola dostępu / Karty dostępu / Lista kart kontroli dostępu - wyłączone```

W celu odblokowania wyszukanej karty, wybieramy na niej prawy klawisz myszy i opcję: ```Włącz (aktywuj) kartę kontroli dostępu```

![](https://ironwave.eu/imgs/002-card-enable.png "Włącz/aktywuj kartę")


Po wykonaniu tej operacji karta zmieni swój status na Aktywna i nie będzie mogła być użyta w procesie autoryzacji Pracownika, bądź też przypisana innej osobie.

> Uwaga! Karta może zostać automatycznie odblokowana w przypadku autoryzacji Pracownika na czytniku z funkcją aktywacji, bądź w przypadku przedłużenia jej terminu ważności przez operatora



-------------------------------------------------------------------------------

## Aliasy kart
Aliasy kart sa wartością opisująca kartę i jej fizyczny w sposób, umożliwiający jej łatwą identyfikację zarówno przez właściciela jak i operatora systemu. W celu sprawdzenia / zmiany formatu aliasu wybieramy z menu górnego ścieżkę: ```Konfiguracja / Konfiguracja ustawień systemu / Parametry z grupy firma``` i przechodzimy do sekcji:  **Ustawienia dotyczące IO i kart**

![](https://ironwave.eu/imgs/001-alias-enum-forma01.png "Szablom numeracji aliasów")

aby zmienić format dla aliasów kart pracowników z listy rozwijanej dla pola: ```Tryb automatycznej numeracji aliasów``` kart wybieramy wartość **Tryb automatycznej numeracji aliasów kart kontroli dostępu aktywny** a następnie definiujemy wzorzec numeracji w oparciu o metawartości:

<sup>Metawartość | <sup>Opis
:---------: | -----
<sup>[:ROK:]  | <sup>Bieżący Rok  
<sup>[:MIESIAC:]| <sup>Bieżący miesiąc   
<sup>[:DZIEN:]| <sup>Bieżący dzień
<sup>[:ENUM:]  |  <sup>Globalny numer kroczący (wartość bieżącą możemy sprawdzić lub ustawić w sekcji górnego menu: Konfiguracja / ```Konfiguracja enumeratorów / Enumeratory kart kontroli dostępu```) <br><br> ![](https://ironwave.eu/imgs/001-enums-value01.png "Globalna wartość enumeratora aliasów")
<sup>[:ENUM_ROK:]  |  <sup>Numer kolejny w roku - kroczący w skali roku
<sup>[:ENUM_MIESIAC:] | <sup>Numer kolejny w miesiącu - kroczący w skali miesiąca  |  
<sup>[:ENUM_DZIEN:]|  <sup>Numer koleny w dniu - kroczący w skali dnia

i tak zakładając, że globalna wartość enumeratora w systemie aktualnie wynosi: **1149** a aktualna data to **10 października 2018** -
alias w formacie dla kolejnej dodawanej karty będzie miał przykładowe wartości:

<sup>Format aliasu | <sup>Wartośc aliasu dla dodawanej karty kontroli dostępu
----- | ---
<sup>[:ENUM:]  |  <sup>```1150```
<sup>NAZWA_FIMY-[:ENUM:]  |  <sup>````NAZWA_FIRMY-1150````
<sup>[:ROK:]/[:MIESIAC:]/[:DZIEN:]/[:ENUM:]  |  <sup>```2018/10/11/1150```
<sup>FIRMA-[:ENUM_ROK:]/[:ENUM_MIESIAC:] | <sup>```FIRMA-200/2``` (o ile w roku wydanych było już 200 a w październiku 2 karty)
<sup>[:ENUM_ROK:]/[:ENUM:]  | <sup>```2000/1150```  (o ile w roku wydanych było już 200 a globalna wartość enumeratora wynosik 1149)

> Uwaga! Operator w trakcie dodawania nowej karty, bądź jej edycji może manualnie wprowadzić alias karty niezależnie od formatu i enumeratorów np: GOSC-010222, wartość pojedynczej zmiany aliasu na poziomie karty nie ma wpływu na globalną wartość enumeratora czy numery kroczące w funkcji roku/miesiąca/dnia,  a co za tym idzie kolejna dodawana karta bez zmiany ręcznej aliasu, przyjmie wartość i format skonfigurowany w systemie a opisany powyżej.


-------------------------------------------------------------------------------

## Karty jednorazowe
Mechanizm kart jednorazowych, pozwala Pracownikom na autoryzacje na czytnikach z klawiaturą numerczyną w przypadku, w którym nie mają karty kontroli dostępu. Charakterystyczną cechą kart jednorazowych jest to, że działają tak jak normalne karty kontroli dostępu, tj. mają swój unikalny alias oraz generują zdarzenie w systemie, tak jak w przypadku użycia klasycznej karty.

Aby dodać nową kartę jednorazową z górnego menu należy wybrać sekwencję: ```Kontrola dostępu / Jendorazowe karty dostępu / Nowa jednorazowa karta kontroli dostępu``` a następnie wypełnić pola:

<sup>Parametr | <sup>Opis
:---: | ----
<sup>Wybór pracownika  |  <sup>Pracownik, któremu należy przypisąc dodawaną kartę
<sup>Kod karty  | <sup>Kod karty jednorazowej, który należy wpisać na czytniku z klawiaturą numeryczną w celu autoryzacji. Pole te generowane jest automatycznie przez system i składa się z 6 cyfr, tworzących losowy numer  
<sup>Alias  | <sup>Pole generowane przez system  
<sup>Początek okresu obowiązywania  |  <sup>Ważność karty jednorazowej - początek (data)
<sup>Koniec okresu obowiązywania  |  <sup>Ważność karty jednorazowej - koniec (data)

po wypełnieniu wszystkich wymaganych pól, należy wybrać przycisk ```Zapisz zmiany```.

![](https://ironwave.eu/imgs/001-one-time-card.png "Karty jednorazowe")

-------------------------------------------------------------------------------




## Moduly systemowe
### Awizacja
### Wspomaganie Procedury Ewakuacyjnej
### Integracja z MS Active Directory
### Door Audio
### Globalny Antypassback
### Integracja z kamerami CCTV
### Rozpoznawanie Tablic Rejestracyjnych
### Wizualizacja
### Rejestracja i Ewidencja Czasu Pracy
### Elektroniczna Ewidencja Kluczy
### Integracje i API
### Straznik, system obchodowy
### GSM
### Analityka i korelacja zdarzen



# Reguły kontrolera (wersja pełna)
## Typy zdarzeń wraz z opisem i możliwymi akcjami (konfiguracja kontrolera wersja pełna)

Kod zdarzenia | Sekcja logiczna | Opis | Możliwe akcje
:-:| :-: | - | -
<sup>**authcard_ok**  | <sup>Autoryzacja kartą  | <sup>Poprawna autoryzacja kartą przez uprawnioną osobę  | <sup>feedback, io, io_multi, io_set_state, audio, audio_kiosk, timer_clear, http_request
<sup>**authcard_error**  | <sup>Autoryzacja kartą  | <sup>Niepoprawna autoryzacja kartą (brak uprawnień, brak uprawnień w czasie)  | <sup>feedback, io, io_multi, io_set_state, audio, audio_kiosk,  timer_clear, http_request, block_reader_timeout, alarm, alarm_pomieszczenie,  alarm_strefa
 <sup>**authcard_unknown**  | <sup>Autoryzacja kartą  | <sup>Karta nieznana (obca)  | <sup>feedback, io, io_multi, io_set_state, audio, audio_kiosk, timer_clear, http_request, block_reader_timeout, alarm, alarm_pomieszczenie, alarm_strefa
<sup>**authcard_random_ok**  | <sup> x | <sup>x  | <sup>x
<sup>**authcard_token_ok**  | <sup>Autoryzacja dynamicznym kodem PIN  | <sup>Prawidłowy dynamiczny kod PIN przy autoryzacji w układzie karta i pin dynamiczny, karta lub pin dynamiczny  | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**authcard_token_error**  | <sup>Autoryzacja dynamicznym kodem PIN  | <sup>Nieprawidłowy dynamiczny kod PIN przy autoryzacji w układzie karta i pin dynamiczny, karta lub pin dynamiczny  | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**authphone_ok**  | <sup> Autoryzacja GSM  | <sup> Prawidłowa autoryzajca numerem telefonu (wdzwanianie się na numer przywiązany do kontrolera)  |<sup>io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**authphone_error**  | <sup>Autoryzacja GSM  | <sup>Nieprawidłowa autoryzajca numerem telefonu (wdzwanianie się na numer przywiązany do kontrolera)  |<sup>io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**authsms_ok**  | <sup>Autoryzacja GSM  | <sup>Poprawna autoryzacja z wykorzystaniem sms  | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**authsms_error**  | <sup>Autoryzacja GSM  | <sup>Niepoprawna autoryzacja z wykorzystaniem sms  | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**auth_quest_verify_req**  | <sup>Awizacja  | <sup>Potrzeba weryfikacji osoby doprowadzającej w module **Awizacji Gości** (mechanizm w module awizacji, który wymaga potwierdzenia autoryzacji kartą Gościa przez uprawiononą osobę doprowadzającą) | <sup>feedback, io, io_multi, io_set_state, audio,  timer_clear, http_request
<sup>**auth_quest_verify_ok**  | <sup>Awizacja  | <sup>Weryfikacja osoby doprowadzającej w module Awizacji Gości **poprawna** (mechanizm w module awizacji, który wymaga potwierdzenia autoryzacji kartą Gościa przez uprawiononą osobę doprowadzającą) | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**auth_quest_verify_error**  | <sup>Awizacja  | <sup>Weryfikacja osoby doprowadzającej w module Awizacji Gości **niepoprawna** (mechanizm w module awizacji, który wymaga potwierdzenia autoryzacji kartą Gościa przez uprawiononą osobę doprowadzającą) | <sup>feedback, io, io_multi, io_set_state,audio, timer_clear, http_request
<sup>**auth_quest_verify_timeout**  | <sup>Awizacja  | <sup>Weryfikacja osoby doprowadzającej w module Awizacji Gości **nie zakończona w skonfigurowanym czasie** (mechanizm w module awizacji, który wymaga potwierdzenia autoryzacji kartą Gościa przez uprawiononą osobę doprowadzającą) | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**auth_verify_req**  | <sup>Dozór Operatorski  | <sup>Wymagane potwierdzenie operatora po autoryzacji Osoby na przejściu ze zdefiniowaną funkcją dozoru operatorskiego  | <sup> feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**auth_verify_ok**  | Dozór Operatorski  |  <sup>Zgoda Operatora na otwarcie przejścia z dozorem | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**auth_verify_error**  | <sup>Dozór Operatorski  | <sup>Brak zgody Operatora na otwarcie przejścia z dozorem | <sup>feedback, io, io_multi, io_set_state, audio,  timer_clear, http_request
<sup>**auth_verify_timeout**  | <sup>Dozór Operatorski  |  <sup>Brak reakcji Operatora na akcję dozoru w założonym konfiguracją czasie | <sup>feedback, io, io_multi,  io_set_state, audio, timer_clear, http_request
<sup>**inputchange_ok_open**  | <sup>Stan Przejścia  | <sup>Prawidłowe otwarcie przejścia (po uprzedniej prawidłowej autoryzacji Osoby)  | <sup> io, io_multi, io_set_state, event, audio, buzzer_start, buzzer_stop, timer_clear, http_request
<sup>**inputchange_error_open**  | <sup>Stan Przejścia  | <sup>Nieprawidłowe (siłowe) otwarcie przejścia (bez prawidłowej autoryzacji Osoby)  | <sup>io, io_multi, io_set_state, event, audio, buzzer_start, buzzer_stop, timer_clear, http_request, alarm, alarm_pomieszczenie, alarm_strefa
<sup>**inputchange_ok_close**  | <sup>Stan Przejścia  | <sup>Zamknięcie przejścia | <sup>io, io_multi, io_set_state, event, audio, buzzer_start, buzzer_stop, timer_clear, http_request
<sup>**inputchange_timeout**   | <sup>Stan Przejścia  | <sup>Przejście otwarte zbyt długo |<sup> io, io_multi, io_set_state, event, audio, buzzer_start, buzzer_stop, timer_clear, http_request
<sup>**securecard_ok**   | <sup>Wspomaganie procedury ewakuacyjnej | <sup>Poprawna autoryzacja osoby uprawnionej do zarządzania procedurą ewakuacyjną | <sup> feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**antypassback_local_seq**  | <sup>Antypassback  | <sup>Uruchomienie mechanizmu lokalnego antypassback'u  | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, http_request
<sup>**antypassback_global_seq**  | <sup>Antypassback  | <sup>Uruchomienie mechanizmu globalnego antypassback'u  | <sup>feedback, io, io_multi, io_set_state, audio ,  timer_clear, http_request
<sup>**antypassback_local_tmin**  | <sup>Antypassback  |   | <sup>feedback, io, io_multi,  io_set_state, audio, timer_clear,  http_request
<sup>**antypassback_global_tmin**  | <sup>Antypassback  |   | <sup>feedback, io, io_multi, io_set_state, audio, timer_clear, event, alarm, alarm_strefa, alarm_pomieszczenie, http_request
<sup>**block_out_min**  | <sup>Stan Pomieszczenia  | <sup>Próba przekroczenia wartości dla **minimalnej ilości** Osób w pomieszczeniu  | <sup>feedback, io, io_multi, io_set_state, event, audio, timer_clear, http_request
<sup>**block_in_cmax**  | <sup>Stan Pomieszczenia  | <sup>Próba przekroczenia wartości dla **maksymalnej ilości** Osób w pomieszczeniu  | <sup>feedback, io, io_multi, io_set_state, event, audio, timer_clear, http_request
<sup>**tamper_reader**  | <sup>Bezpieczeństwo  | <sup>Wykrycie sygnału tampera czytnika   | <sup> event, audio, block_controler, block_reader, buzzer_start, buzzer_stop,  timer_clear, alarm, alarm_pomieszczenie, alarm_strefa, http_request
<sup>**tamper_controler**  |  <sup>Bezpieczeństwo |<sup> Wykrycie sygnału tampera kontrolera  | <sup>event, audio, block_controler, block_reader, buzzer_start, buzzer_stop, timer_clear, alarm alarm_pomieszczenie, alarm_strefa, http_request
<sup>**button_click_in**  | <sup>IO  | <sup>Wciśnięcie przycisku  | <sup>feedback_custom, io, io_multi, io_set_state, event, audio, alarm_ppoz, tryb_nocny, alarm, alarm_pomieszczenie, alarm_strefa, buzzer_start, buzzer_stop,  timer_clear, http_request
<sup>**button_click_out**  | <sup>IO  | <sup>Zwolnienie przycisku  | <sup>feedback_custom, io, io_multi, io_set_state, event, audio, alarm_ppoz, tryb_nocny,  alarm, alarm_pomieszczenie, alarm_strefa, buzzer_start, buzzer_stop, timer_clear, http_request  
<sup>**door_error**  | <sup>Stan Przejścia  | <sup>Wykrycie uszkodzenia drzwi (brak rozwarcia kontaktronu, po określonej parametrem ilości poprawnych autoryzacji kartą)  |<sup> event, audio, buzzer_start, buzzer_stop, io, io_multi,  timer_clear, http_request  
<sup>**state_action**  | <sup>IO  | <sup>Sprawdzenie stanów dowolnych wejść lub wyjść i wykonanie akcji na tej podstawie  | <sup>feedback_custom , io, io_multi, io_set_state, event, audio, buzzer_start, buzzer_stop, alarm_ppoz, tryb_nocny, alarm,  alarm_pomieszczenie, alarm_strefa, timer_clear, http_request

------------------------------------------------------------------------------
