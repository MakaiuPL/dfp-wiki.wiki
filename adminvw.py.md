## @login_required

### Opis:
`@login_required` jest dekoratorem funkcji w Django, który sprawdza, czy użytkownik jest zalogowany przed wywołaniem funkcji widoku. Jeśli użytkownik nie jest zalogowany, zostanie przekierowany na stronę logowania.


## admin(request)
### Widok panelu administracyjnego.

Podział kodu:
- Funkcja widoku panelu administracyjnego wymaga, aby użytkownik był zalogowany, dlatego jest ozdobiona dekoratorem @login_required.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Funkcja:
- Tworzy kontekst dla szablonu HTML zawierający listę kategorii i odpowiadających im podkategorii.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.
