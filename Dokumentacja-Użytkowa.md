


# Instrukcja

## [Formularz DFP](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#strona-g%C5%82%C3%B3wna)
```curl
/ (brak)
```
- Nacisnij "Rozpocznij ankiete"
- Wybierz pasujące odpowiedzi
- Zapoznaj się z wynikiem poradnika.




## Admin 

### [Dodaj pytanie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--poka%C5%BC-pytania--edytuj-pytanie)
```curl
/admin/dodaj_pytanie
```
- Przycisk ❌ obok odpowiedzi usuwa odpowiedź (Minimalna ilość odpowiedzi - 2)
- Przycisk "Dodaj odpowiedź" dodaje pole wprowadzania dla kolejnej odpowiedzi
- Przycisk "Dalej" zapisuje pytanie wraz z odpowiedziami do bazy danych.

### [Edytuj pytanie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--poka%C5%BC-pytania--edytuj-pytanie)
**(Admin > Pokaz pytania > (Kliknij na pytanie))**
```curl
/admin/edytuj_pytanie/<id>
```
- By edytować pytanie, trzeba kliknąć odnośnik interesującego nas pytania na stronie widoku pytań
- Przycisk ❌ obok odpowiedzi usuwa odpowiedź (Minimalna ilość odpowiedzi - 2)
- Przycisk "Dodaj warunki" przenosi użytkownika na stronę zarządzania warunkami.
- Przycisk "Zapisz" zapisuje pytanie wraz z odpowiedziami do bazy danych.

### [Pokaż pytania](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--poka%C5%BC-pytania)
**(Admin > Pokaż pytania)**
```curl
/admin/pokaz_pytania
```
- Strzałka obok pytania przełącza widoczność listy przypisanych mu odpowiedzi 
- Każde pytanie jest odnośnikiem które przenosi użytkownika na edycje wybranego pytania

### [Dodaj Warunki](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--poka%C5%BC-pytania--edytuj-pytanie--dodaj-warunki)
**(Admin > Pokaż pytania > (Kliknij na pytanie) > Dodaj warunki)**
```curl
/admin/dodaj_warunek/<id>
```
Dodawanie warunku odbywa się poprzez wybranie pytania, interesującej nas odpowiedzi, i wybranie typu różne lub równe
- Przycisk "Dodaj warunek" dodaje warunek do listy poniżej z wczesniej wypełnionych danych.
- Przyciski ⬆️ ⬇️ ❌ zarządzają danym warunkiem
  - ⬆️ Przenosi warunek o pozycje wyżej
  - ⬇️ Przenosi warunek o pozycje niżej
  - ❌ Usuwa warunek
- Przycisk "Dodaj OR" dodaje warunek 
- Przycisk "Dodaj" wysyła wszystkie ustawione warunku do bazy danych.

Każdy warunek nie mający pomiędzy OR jest traktowany jako zestaw warunków który musi być spełniony w całości
Chcąc wstawić warunek np. 101 = a or 101 = b należy:
- Dodać warunek 101 = a
- Dodać OR
- Dodać warunek 101 = b

### [Dodaj Kategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--dodaj-kategorie)
**(Admin > XXX. Dodaj Kategorie)**
```curl
/admin/dodaj_kategorie
```
- Wprowadź nazwę kategorii
- Kliknij "Dodaj"

### [Edytuj Kategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--edytuj-kategorie)
**(Admin > (Kliknij w kategorie))**
```curl
/admin/edytuj_kategorie/<kat>
```
- Wprowadź nową nazwę kategorii
- Kliknij "Edytuj"

### [Usuń Kategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--edytuj-kategorie)
**(Admin > (Kliknij w kategorie))**

> [!CAUTION]
> **Wysłanie zapytania (otwarcie tego linku) natychmiastowo usuwa podkategorie bez prośby o potwierdzenie**
```curl
/admin/usun_kategorie/<kat>
```

- Kliknij "Usuń kategorie"
- Potwierdz usunięcie


### [Dodaj Podkategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--dodaj-kategorie)
**(Admin > Dodaj Podkategorie)**
```curl
/admin/dodaj_podkategorie
```

- Wprowadź nazwę kategorii
- Kliknij "Dodaj"

### [Edytuj Podkategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--edytuj-podkategorie)
**(Admin > (Kliknij w podkategorie))**
```curl
/admin/edytuj_podkategorie/<kat>/<podkat>
```
- Wprowadź nową nazwę podkategorii
- Kliknij "Edytuj"

### [Usuń Podkategorie](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-U%C5%BCytkowa#admin--edytuj-podkategorie)
**(Admin > (Kliknij w podkategorie))**
```curl
/admin/usun_podkategorie/<kat>/<podkat>
```
**❗Wysłanie zapytania (otwarcie tego linku) natychmiastowo usuwa podkategorie bez prośby o potwierdzenie**

- Kliknij "Usuń podkategorie"
- Potwierdź usunięcie



# Zrzuty ekranu poszczególnych akcji
## Strona główna
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/f7b77274-fde3-4b4b-868a-182222e50b11)

## Logowanie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/c42c5779-775c-446d-b813-592a79f381b9)

## Panel Admina
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/2eb3e0c6-213c-4bf9-91c7-c26ea541acb1)

### Admin > Dodaj Pytanie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/dd567d94-a858-42fa-9516-2e661516aad1)

### Admin > Pokaż pytania
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/30f598fc-1e3b-4278-95df-edaa0c8ea36f)

### Admin > Pokaż pytania > Edytuj pytanie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/215dacaf-dc1b-46b3-bb3b-5e82feafa7e8)
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/0ce44c67-c500-4b73-94e7-338b82dc07ce)

### Admin > Pokaż pytania > Edytuj pytanie > Dodaj Warunki
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/eba8888c-5699-4efa-afcc-00e16d6e372f)

### Admin > Edytor 
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/08f7c6c4-1022-47ee-b869-8a903b087897)


### Admin > Edytuj Kategorie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/7181fcce-2cf5-42b4-a768-2106dbc5668e)
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/60a8ea81-bdfb-4b5b-8f11-2b86ba9741ba)

### Admin > Edytuj Podkategorie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/1c8a42cc-2077-4b5d-a41e-390b237ccfad)
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/953e2d27-5997-4ca5-a2ef-107ca22c4b1e)

### Admin > Dodaj Kategorie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/7fac3663-f472-48c6-8491-e4337731b480)
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/8e04754a-3eea-4de9-8e35-d2cce1e2edc9)

### Admin > Dodaj Podkategorie
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/0389536e-1871-499d-a445-955a816e9f8f)
![image](https://github.com/MakaiuPL/dfp-wiki/assets/75569480/756467dd-0f5e-4582-84ec-af57a51ce989)


