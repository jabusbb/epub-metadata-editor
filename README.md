# Edytor metadanych EPUB

Prosty, lekki edytor metadanych plików EPUB. To jeden plik HTML (ok. 15 KB), który działa w przeglądarce, bez instalacji i bez żadnych zależności.

Przeciągasz plik `.epub` do okna, poprawiasz dane i klikasz **Zapisz**. Wszystko dzieje się lokalnie na Twoim komputerze, plik nie jest nigdzie wysyłany.

## Co można edytować

- tytuł
- autor
- język
- wydawca
- data
- opis
- seria i numer książki w serii

## Jak używać

1. Pobierz plik `epub-metadane.html`.
2. Otwórz go dwukrotnym kliknięciem (w Safari, Chrome lub Firefoksie).
3. Przeciągnij plik `.epub` na ramkę albo kliknij ją i wybierz plik.
4. Zmień dane i kliknij **Zapisz**.
5. Przeglądarka pobierze plik `nazwa_edytowany.epub`. Oryginał pozostaje bez zmian.

## Seria

Seria jest zapisywana w dwóch formatach naraz, żeby działała w jak największej liczbie programów:

- `calibre:series` i `calibre:series_index` (Calibre, Kobo i większość czytników),
- `belongs-to-collection` (EPUB 3, np. Apple Books), dodawane tylko dla plików w formacie EPUB 3.

## Wymagania

Nowoczesna przeglądarka z obsługą `DecompressionStream` (Safari 16.4+, aktualny Chrome lub Firefox).

## Jak to działa

EPUB to plik ZIP. Program odczytuje plik OPF z metadanymi, podmienia w nim wybrane wartości i składa archiwum od nowa. Pozostałe pliki w środku są kopiowane bez zmian, a `mimetype` trafia na początek archiwum, bez kompresji, zgodnie ze specyfikacją.

## Ograniczenia

- Nie edytuje okładki.
- Edytuje tylko pierwszego autora, jeśli książka ma ich kilku.
- Nie obsługuje ZIP64 (bardzo dużych plików).
- Program nie był testowany na dużej liczbie różnych plików EPUB. Po zapisaniu warto sprawdzić wynik w swoim czytniku. Błędy można zgłaszać w zakładce Issues.

## Autor

Ten program został napisany przez **Claude** (model AI stworzony przez Anthropic) na prośbę użytkownika.