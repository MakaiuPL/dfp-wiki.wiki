# Plik `quiz.py` zawiera widoki dotyczące wyświetlania formularza.

## weryfikacja_nip(nip, rq)
### Funkcja sprawdzająca poprawność numeru identyfikacji podatkowej (NIP).

Podział kodu:
- Sprawdza czy użytkownik nie musi podać numeru NIP na podstawie odpowiedzi w sesji.
- Sprawdza czy podany numer NIP ma poprawny format (10 cyfr).
- Oblicza sumę kontrolną NIP przy użyciu wag.
- Sprawdza czy suma kontrolna zgadza się z ostatnią cyfrą NIP.
- Zwraca True, jeśli numer NIP jest poprawny, w przeciwnym razie False.


## pytaniaws(request)
### Usuwa ostatnią odpowiedź użytkownika z sesji i przekierowuje na stronę pytania.

Podział kodu:
- Funkcja iteruje przez klucze sesji użytkownika (odpowiedzi) w odwrotnej kolejności.
- Jeśli wartość odpowiedzi dla klucza jest '0', usuwa ten klucz z sesji.
- Jeśli nie, usuwa ten klucz i przerywa iterację.
- Następnie funkcja ustawia klucz 'nr_pytania_form' w sesji użytkownika na klucz ostatniej nieusuniętej odpowiedzi lub 0, jeśli sesja użytkownika jest pusta.
- Ostatecznie funkcja przekierowuje użytkownika na stronę 'pytania'.

## pytania(request)
### Widok obsługujący pytania w ankiecie.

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

## def wynik(request)
### pokazuje ostatczną strone costam.....
