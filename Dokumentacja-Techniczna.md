# Struktura bazy danych

## Baza Danych oraz połączenie

Dane logowania znajdują sie w settings.py
[Modele są zdefiniowane w pliku models.py](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-Techniczna#modelspy)

Uzupełnij dane:
- `<DBNAME>`
- `<USER>`
- `<PASSWORD>`
- `<IP>`

```py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        'NAME': '<DBNAME>',
        'USER': '<USER>',
        'PASSWORD': '<PASSWORD>',
        'HOST': '<IP>',
        'PORT': '3306',
        "OPTIONS": {
            "init_command": "SET sql_mode='STRICT_TRANS_TABLES'",
            'charset': 'utf8mb4'
}
    }
}
```


### Pytania
- `nrpytania`: INTEGER (Primary Key) 
  - Pole całkowite reprezentujące numer pytania (klucz główny). - składa sie kat + podkat + nr_pytania 
- `tresc`: TEXT
  - Pole tekstowe reprezentujące treść pytania. - tresc pytania
- `logika`: TEXT
  - Pole tekstowe reprezentujące warunki logiczne powiązane z pytaniem. - warunek wyswietlenia pytania

### Odpowiedzi
- `odpowiedzi_tresc`: TEXT
  - Pole tekstowe reprezentujące treść odpowiedzi. - tresc odpowiedzi
- `pytanie`: INTEGER (Foreign Key -> Pytania.nrpytania)
  - Pole klucza obcego, powiązane z modelem Pytania. - do jakiego pytania należy

### Kategoria
- `nrkat`: SMALLINT (Primary Key)
  - Pole całkowite reprezentujące numer kategorii (klucz główny). - numer kategorii
- `kategoria`: VARCHAR(200)
  - Pole tekstowe reprezentujące nazwę kategorii. - nazwa kategorii

### Podkategoria
- `nrpodkat`: INTEGER
  - Pole całkowite reprezentujące numer podkategorii. - numer podkat
- `kategoria_id`: SMALLINT (Foreign Key -> Kategoria.nrkat)
  - Pole klucza obcego, powiązane z modelem Kategoria. - obiekt kategori z którym nie połaczony
- `podkategoria`: VARCHAR(200)
  - Pole tekstowe reprezentujące nazwę podkategorii. - nazwa podkat

### Tekst
- `kolejnosc`: INTEGER (Primary Key)
  - Ustala kolejnosc wyświetlania (klucz główny)
- `nazwa`: TEXT
  - Nazwa akapitu wyniku
- `tresc`: TEXT
  - Tresc z warunkami



# models.py

## Pytania Model
Model reprezentujący pytania w systemie.

Pola:
- `nrpytania`: Pole całkowite reprezentujące numer pytania (klucz główny).
- `tresc`: Pole tekstowe reprezentujące treść pytania.
- `logika`: Pole tekstowe reprezentujące warunki logiczne powiązane z pytaniem.


## Odpowiedzi Model
Model reprezentujący odpowiedzi na pytania w systemie.

Pola:
- `odpowiedzi_tresc`: Pole tekstowe reprezentujące treść odpowiedzi.
- `pytanie`: Pole klucza obcego, powiązane z modelem Pytania.

## Kategoria Model
Model reprezentujący kategorie w systemie.

Pola:
- `nrkat`: Pole całkowite reprezentujące numer kategorii (klucz główny).
- `kategoria`: Pole tekstowe reprezentujące nazwę kategorii.

## Podkategoria Model
Model reprezentujący podkategorie w systemie.

Pola:
- `nrpodkat`: Pole całkowite reprezentujące numer podkategorii.
- `kategoria`: Pole klucza obcego, powiązane z modelem Kategoria.
- `podkategoria`: Pole tekstowe reprezentujące nazwę podkategorii.


## Tekst Model
Model reprezentujący teksty w systemie.

Pola:
- `kolejnosc`: Pole całkowite reprezentujące kolejność tekstów (klucz główny).
- `nazwa`: Pole tekstowe reprezentujące nazwę tekstu.
- `tresc`: Pole tekstowe reprezentujące treść tekstu.


# adminvw.py
## Dekoratory
Funkcje znajdują się w decorators.py
### @login_required

Opis:
`@login_required` jest dekoratorem funkcji w Django, który sprawdza, czy użytkownik jest zalogowany przed wywołaniem funkcji widoku. Jeśli użytkownik nie jest zalogowany, zostanie przekierowany na stronę logowania.

### @su_required

Opis:
`@su_required` jest dekoratorem funkcji w Django, który sprawdza, czy użytkownik ma uprawnienia superusera. Jeśli nie posiada uprawnień jest przekierowany na strone admina (która wymaga zalogowania zanim się pokaże).


## Funkcje widoków

### `admin(request)`
Widok panelu administracyjnego.

Podział kodu:
- Funkcja widoku panelu administracyjnego wymaga, aby użytkownik był zalogowany, dlatego jest ozdobiona dekoratorem @login_required.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Funkcja:
- Tworzy kontekst dla szablonu HTML zawierający listę kategorii i odpowiadających im podkategorii.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.

### dodaj_pytanie(request)
Dodawanie nowego pytania do bazy danych

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do dodawania nowego pytania.

Funkcja:
- Obsługuje zapytania metodą POST, sprawdzając, czy przekazano treść pytania.
- Tworzy unikalny numer pytania, który składa się z kombinacji wybranej kategorii i podkategorii oraz kolejnego numeru (1-9) w obrębie tej kombinacji.
- Dodaje nowe pytanie i jego odpowiedzi do bazy danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.

### usun_pytanie(request, id)
Usuwanie pytania z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID pytania, które ma zostać usunięte.

Funkcja:
- Pobiera pytanie z bazy danych na podstawie przekazanego ID.
- Usuwa pytanie z bazy danych.
- Wyświetla komunikat potwierdzający usunięcie pytania.
- Przekierowuje użytkownika na stronę wyświetlającą pytania.


### edytuj_pytanie(request, id)
Edycja istniejącego pytania w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID pytania, które ma zostać edytowane.

Funkcja:
- Pobiera pytanie z bazy danych na podstawie przekazanego ID.
- Jeśli zapytanie jest metodą POST, przetwarza dane formularza, takie jak treść pytania, kategoria, podkategoria i odpowiedzi.
- Sprawdza, czy kategoria lub podkategoria zostały zmienione. Jeśli tak, usuwa stare pytanie i tworzy nowe pytanie z unikalnym numerem.
- W przeciwnym razie aktualizuje istniejące pytanie i jego odpowiedzi.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.


### dodaj_warunek(request, id)
Dodawanie lub edycja warunku logicznego dla pytania.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: Numer pytania, do którego ma zostać dodany lub edytowany warunek.

Funkcja:
- Pobiera pytanie z bazy danych na podstawie przekazanego numeru.
- Obsługuje zapytania metodą POST, sprawdzając, czy przesłany warunek istnieje już dla pytania. W zależności od tego, czy warunek istnieje, edytuje istniejący warunek lub dodaje nowy.
- Renderuje szablon HTML zawierający formularz dodawania lub edycji warunku i zwraca go jako odpowiedź HTTP.


### dodaj_kategorie(request)
Dodawanie nowej kategorii do bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Funkcja:
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa kategorii nie jest pusta i czy nie istnieje już kategoria o takiej samej nazwie.
- Tworzy unikalny numer kategorii na podstawie istniejących kategorii.
- Dodaje nową kategorię do bazy danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

### dodaj_podkategorie(request, id)
Dodawanie nowej podkategorii do bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID kategorii, do której ma zostać dodana nowa podkategoria.

Funkcja:
- Pobiera kategorię z bazy danych na podstawie przekazanego ID.
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa podkategorii nie jest pusta i czy nie istnieje już podkategoria o takiej samej nazwie w tej samej kategorii.
- Tworzy unikalny numer podkategorii na podstawie istniejących podkategorii w danej kategorii.
- Dodaje nową podkategorię do bazy danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

### edytuj_podkategorie(request, kat, podkat)
Edycja istniejącej podkategorii w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `kat`: Numer kategorii, do której należy edytowana podkategoria.
- `podkat`: Numer podkategorii, która ma zostać edytowana.

Funkcja:
- Pobiera kategorię i podkategorię z bazy danych na podstawie przekazanych numerów.
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa podkategorii nie jest pusta i czy nie istnieje już podkategoria o takiej samej nazwie w tej samej kategorii.
- Aktualizuje nazwę podkategorii w bazie danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

### usun_podkategorie(request, kat, podkat)
Usuwanie istniejącej podkategorii z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `kat`: Numer kategorii, do której należy usuwana podkategoria.
- `podkat`: Numer podkategorii, która ma zostać usunięta.

Funkcja:
- Pobiera podkategorię z bazy danych na podstawie przekazanych numerów.
- Usuwa podkategorię z bazy danych.
- Wyświetla odpowiedni komunikat potwierdzający usunięcie podkategorii.
- Przekierowuje użytkownika na stronę panelu administracyjnego.


### usun_kategorie(request, id)
Usuwanie istniejącej kategorii z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: Numer kategorii, która ma zostać usunięta.

Funkcja:
- Pobiera kategorię z bazy danych na podstawie przekazanego numeru.
- Usuwa kategorię z bazy danych.
- Wyświetla odpowiedni komunikat potwierdzający usunięcie kategorii.
- Przekierowuje użytkownika na stronę panelu administracyjnego.

### edytuj_kategorie(request, id)
Edycja istniejącej kategorii w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID kategorii, która ma zostać edytowana.

Funkcja:
- Pobiera kategorię z bazy danych na podstawie przekazanego ID.
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa kategorii nie jest pusta i czy nie istnieje już kategoria o takiej samej nazwie.
- Aktualizuje nazwę kategorii w bazie danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

### pokaz_pytania(request)
Wyświetlanie wszystkich pytań z odpowiedziami.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Pobiera wszystkie pytania z bazy danych wraz z odpowiadającymi im odpowiedziami.
- Tworzy słownik, w którym pytania są kluczami, a odpowiadające im odpowiedzi są wartościami.
- Renderuje szablon HTML zawierający wszystkie pytania wraz z odpowiedziami i zwraca go jako odpowiedź HTTP.


### edytor(request)
Obsługa edytora tekstu w panelu administracyjnym.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Wyświetla edytor tekstu, który umożliwia użytkownikowi edycję treści.
- Pobiera wszystkie obiekty `Tekst` z bazy danych i sortuje je według kolejności.
- Obsługuje zapytania metodą POST, aktualizując treść obiektów `Tekst` na podstawie przesłanych danych formularza.
- Jeśli dane formularza zostały przesłane, usuwa wszystkie obiekty `Tekst` z bazy danych i tworzy nowe na podstawie przesłanych danych.
- Renderuje szablon HTML zawierający edytor tekstu i zwraca go jako odpowiedź HTTP.


# quiz.py
## Plik `quiz.py` zawiera widoki dotyczące wyświetlania formularza.

### weryfikacja_nip(nip, rq)
Funkcja sprawdzająca poprawność numeru identyfikacji podatkowej (NIP).

Podział kodu:
- Sprawdza czy użytkownik nie musi podać numeru NIP na podstawie odpowiedzi w sesji.
- Sprawdza czy podany numer NIP ma poprawny format (10 cyfr).
- Oblicza sumę kontrolną NIP przy użyciu wag.
- Sprawdza czy suma kontrolna zgadza się z ostatnią cyfrą NIP.
- Zwraca True, jeśli numer NIP jest poprawny, w przeciwnym razie False.


### pytaniaws(request)
Usuwa ostatnią odpowiedź użytkownika z sesji i przekierowuje na stronę pytania.

Podział kodu:
- Funkcja iteruje przez klucze sesji użytkownika (odpowiedzi) w odwrotnej kolejności.
- Jeśli wartość odpowiedzi dla klucza jest '0', usuwa ten klucz z sesji.
- Jeśli nie, usuwa ten klucz i przerywa iterację.
- Następnie funkcja ustawia klucz 'nr_pytania_form' w sesji użytkownika na klucz ostatniej nieusuniętej odpowiedzi lub 0, jeśli sesja użytkownika jest pusta.
- Ostatecznie funkcja przekierowuje użytkownika na stronę 'pytania'.

### pytania(request)
Widok obsługujący pytania w ankiecie.

Podział kodu:
- Sprawdza, czy użytkownik wysłał formularz metodą POST.
    - Jeśli odpowiedź na pytanie jest "normalna", zapisuje odpowiedź w sesji.
    - Jeśli odpowiedź na pytanie wymaga numeru identyfikacji podatkowej (NIP), sprawdza jego poprawność za pomocą funkcji `weryfikacja_nip()` i zapisuje go w sesji.
    - W przypadku niepoprawnego NIP-a, wyświetla błąd.
- Pobiera numer pytania z sesji i wyszukuje odpowiednie pytanie i odpowiedzi w bazie danych.
- Sprawdza warunki logiczne dla danego pytania.
- Jeśli warunki nie są spełnione, przekierowuje użytkownika do kolejnego pytania spełniającego warunki.
- Tworzy kontekst dla szablonu HTML zawierający numer pytania, treść pytania i dostępne odpowiedzi.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.

## Sprawdz_Warunek(request, warunek)
Funkcja sprawdzająca warunek logiczny.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `warunek`: Warunek logiczny do sprawdzenia.

Funkcja:
- Dzieli przekazany warunek na składniki: numer pytania, wartość oraz operator logiczny.
- Sprawdza, czy warunek jest spełniony, porównując wartość pytania z przekazaną wartością z sesji użytkownika.
- Zwraca `True`, jeśli warunek jest spełniony, w przeciwnym razie `False`.

## analiza_warunkow(request, logika)
Funkcja analizująca warunki logiczne.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `logika`: Ciąg znaków zawierający warunki logiczne do analizy.

Funkcja:
- Dzieli przekazaną logikę na zestawy warunków logicznych, które są oddzielone operatorem logicznym "OR".
- Dla każdego zestawu sprawdza, czy wszystkie warunki są spełnione, wykorzystując funkcję `Sprawdz_Warunek`.
- Zwraca tekst z drugiej części logiki (po operatorze "}") dla pierwszego zestawu, dla którego wszystkie warunki są spełnione. W przypadku braku spełnionych warunków zwraca specjalny znacznik "𒍼".

## analiza_Text(request, text)
Funkcja analizująca tekst z uwzględnieniem warunków logicznych.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `text`: Tekst do analizy zawierający warunki logiczne w formie `{warunek} tekst`.

Funkcja:
- Analizuje tekst, wyodrębniając warunki logiczne i sprawdzając ich spełnienie za pomocą funkcji `analiza_warunkow`.
- Zwraca przetworzony tekst, w którym warunki logiczne są zastępowane odpowiednim tekstem na podstawie spełnienia warunków.

## analiza(request)
Funkcja testowa.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Wykonuje testowy przypadek dla analizy tekstu.

## wynik(request)
Widok generujący wynik analizy tekstu z uwzględnieniem warunków logicznych.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Pobiera teksty z bazy danych.
- Analizuje każdy tekst za pomocą funkcji `analiza_Text`.
- Renderuje szablon HTML zawierający przetworzone teksty i zwraca go jako odpowiedź HTTP.


