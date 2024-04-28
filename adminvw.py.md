# Dekoratory
## @login_required

### Opis:
`@login_required` jest dekoratorem funkcji w Django, który sprawdza, czy użytkownik jest zalogowany przed wywołaniem funkcji widoku. Jeśli użytkownik nie jest zalogowany, zostanie przekierowany na stronę logowania.

## @su_required

### Opis:
`@su_required` jest dekoratorem funkcji w Django, który sprawdza, czy użytkownik ma uprawnienia superusera. Jeśli nie posiada uprawnień jest przekierowany na strone admina (która wymaga zalogowania zanim się pokaże).


# Funkcje widoków

## admin(request)
### Widok panelu administracyjnego.

Podział kodu:
- Funkcja widoku panelu administracyjnego wymaga, aby użytkownik był zalogowany, dlatego jest ozdobiona dekoratorem @login_required.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required)

Funkcja:
- Tworzy kontekst dla szablonu HTML zawierający listę kategorii i odpowiadających im podkategorii.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.

## dodaj_pytanie(request)
### Dodawanie nowego pytania do bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do dodawania nowego pytania.

Funkcja:
- Obsługuje zapytania metodą POST, sprawdzając, czy przekazano treść pytania.
- Tworzy unikalny numer pytania, który składa się z kombinacji wybranej kategorii i podkategorii oraz kolejnego numeru (1-9) w obrębie tej kombinacji.
- Dodaje nowe pytanie i jego odpowiedzi do bazy danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML z odpowiednimi danymi kontekstowymi i zwraca go jako odpowiedź HTTP.

## usun_pytanie(request, id)
### Usuwanie pytania z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do usuwania pytania.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID pytania, które ma zostać usunięte.

Funkcja:
- Pobiera pytanie z bazy danych na podstawie przekazanego ID.
- Usuwa pytanie z bazy danych.
- Wyświetla komunikat potwierdzający usunięcie pytania.
- Przekierowuje użytkownika na stronę wyświetlającą pytania.


## edytuj_pytanie(request, id)
### Edycja istniejącego pytania w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do edycji pytania.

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


@login_required
def dodaj_warunek(request, id):
    pytanie = get_object_or_404(Pytania, nrpytania=id)
    if request.method == 'POST':
        warunek = request.POST['warunkipy']
        if pytanie.logika is not None:
            pytanie.logika = warunek
            pytanie.save()
            messages.success(request, 'Warunek edytowany poprawnie!')
        else:
            pytanie.logika = warunek
            pytanie.save()
            messages.success(request, 'Warunek dodany poprawnie!')
        return redirect('dodaj_warunek', id=id)
    template = loader.get_template('./admin/dodaj_warunek.html')
    if pytanie.logika is not None:
        warunek = pytanie.logika
    else:
        warunek = ""
    pytania = Pytania.objects.all().order_by('nrpytania')
    odpowiedzi_dict = {}
    for pytanie in pytania:
        odpowiedzi_dict[pytanie] = Odpowiedzi.objects.filter(pytanie=pytanie)
    
    context = {
        "odpowiedzi_dict": odpowiedzi_dict,
        "pytanie": pytanie,
        "warunek": warunek,
    }
    return HttpResponse(template.render(context, request))

## dodaj_kategorie(request)
### Dodawanie nowej kategorii do bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do dodawania nowej kategorii.

Funkcja:
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa kategorii nie jest pusta i czy nie istnieje już kategoria o takiej samej nazwie.
- Tworzy unikalny numer kategorii na podstawie istniejących kategorii.
- Dodaje nową kategorię do bazy danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

## dodaj_podkategorie(request, id)
### Dodawanie nowej podkategorii do bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do dodawania nowej podkategorii.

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

## edytuj_podkategorie(request, kat, podkat)
### Edycja istniejącej podkategorii w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do edycji podkategorii.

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

## usun_podkategorie(request, kat, podkat)
### Usuwanie istniejącej podkategorii z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do usuwania podkategorii.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `kat`: Numer kategorii, do której należy usuwana podkategoria.
- `podkat`: Numer podkategorii, która ma zostać usunięta.

Funkcja:
- Pobiera podkategorię z bazy danych na podstawie przekazanych numerów.
- Usuwa podkategorię z bazy danych.
- Wyświetla odpowiedni komunikat potwierdzający usunięcie podkategorii.
- Przekierowuje użytkownika na stronę panelu administracyjnego.


## usun_kategorie(request, id)
### Usuwanie istniejącej kategorii z bazy danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do usuwania kategorii.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: Numer kategorii, która ma zostać usunięta.

Funkcja:
- Pobiera kategorię z bazy danych na podstawie przekazanego numeru.
- Usuwa kategorię z bazy danych.
- Wyświetla odpowiedni komunikat potwierdzający usunięcie kategorii.
- Przekierowuje użytkownika na stronę panelu administracyjnego.

## edytuj_kategorie(request, id)
### Edycja istniejącej kategorii w bazie danych.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do edycji kategorii.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.
- `id`: ID kategorii, która ma zostać edytowana.

Funkcja:
- Pobiera kategorię z bazy danych na podstawie przekazanego ID.
- Obsługuje zapytania metodą POST, sprawdzając, czy podana nazwa kategorii nie jest pusta i czy nie istnieje już kategoria o takiej samej nazwie.
- Aktualizuje nazwę kategorii w bazie danych.
- Wyświetla odpowiednie komunikaty informujące o powodzeniu lub błędzie operacji.
- Renderuje szablon HTML i zwraca go jako odpowiedź HTTP.

## pokaz_pytania(request)
### Wyświetlanie wszystkich pytań z odpowiedziami.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do wyświetlania pytań z odpowiedziami.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Pobiera wszystkie pytania z bazy danych wraz z odpowiadającymi im odpowiedziami.
- Tworzy słownik, w którym pytania są kluczami, a odpowiadające im odpowiedzi są wartościami.
- Renderuje szablon HTML zawierający wszystkie pytania wraz z odpowiedziami i zwraca go jako odpowiedź HTTP.


## edytor(request)
### Obsługa edytora tekstu w panelu administracyjnym.

Dekorator:
- [`@login_required`](https://github.com/MakaiuPL/dfp-wiki/wiki/adminvw.py#login_required): Funkcja widoku wymaga, aby użytkownik był zalogowany, aby uzyskać dostęp do edytora tekstu.

Argumenty:
- `request`: Obiekt HttpRequest zawierający informacje o żądaniu HTTP.

Funkcja:
- Wyświetla edytor tekstu, który umożliwia użytkownikowi edycję treści.
- Pobiera wszystkie obiekty `Tekst` z bazy danych i sortuje je według kolejności.
- Obsługuje zapytania metodą POST, aktualizując treść obiektów `Tekst` na podstawie przesłanych danych formularza.
- Jeśli dane formularza zostały przesłane, usuwa wszystkie obiekty `Tekst` z bazy danych i tworzy nowe na podstawie przesłanych danych.
- Renderuje szablon HTML zawierający edytor tekstu i zwraca go jako odpowiedź HTTP.
