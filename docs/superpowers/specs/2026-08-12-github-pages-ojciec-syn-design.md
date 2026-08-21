# Projekt publikacji planu ojca i syna w GitHub Pages

## Cel

Usunąć informacje o wieku ojca i syna z planu, nadać głównym plikom neutralne nazwy oraz opublikować stronę w publicznym repozytorium GitHub `plan-treningowy` przez GitHub Pages.

## Zmiany treści i nazw

- `plan-treningowy-9-latek.md` zostanie przemianowany na `plan-treningowy-ojciec-syn.md`.
- `plan-treningowy-9-latek.html` zostanie przemianowany na `plan-treningowy-ojciec-syn.html`.
- Tytuł obu dokumentów będzie brzmiał „Trzy wspólne zestawy treningowe dla ojca i syna”.
- Opis nie będzie zawierał wieku żadnej osoby; będzie wskazywał, że plan jest przeznaczony dla ojca i syna.
- Nagłówki tabel „Dziecko” i „Rodzic” pozostaną bez zmian.
- Wartości ćwiczeń, zasady intensywności, bezpieczeństwa i progresji pozostaną bez zmian.

## Linki

Wszystkie pliki `cwiczenia/*.md` i `cwiczenia/*.html` zostaną zaktualizowane tak, aby ich linki „Powrót do planu” prowadziły do nowych nazw plików. Po zmianie w śledzonych plikach nie może pozostać odwołanie do `plan-treningowy-9-latek`.

## Strona startowa

W katalogu głównym powstanie `index.html`. Będzie zawierał czytelny link do `plan-treningowy-ojciec-syn.html` oraz automatyczne przekierowanie do niego. Dzięki temu strona będzie dostępna zarówno pod krótkim adresem repozytorium, jak i bezpośrednim adresem planu.

## GitHub i publikacja

- Powstanie publiczne repozytorium GitHub o nazwie `plan-treningowy` na koncie uwierzytelnionym w dostępnym narzędziu GitHub.
- Lokalne repozytorium otrzyma zdalne repozytorium `origin`, o ile nie jest ono jeszcze ustawione.
- Gałąź `main` zostanie wysłana do GitHuba.
- GitHub Pages zostanie skonfigurowany do publikacji z gałęzi `main` i katalogu głównego.
- Po wdrożeniu zostaną sprawdzone publiczny adres strony, przekierowanie z `index.html` oraz co najmniej po jednym linku ćwiczenia z każdego zestawu i link powrotny.
- Jeśli uwierzytelnienie GitHub wymaga działania użytkownika, wykonanie zatrzyma się na tym kroku i poda dokładną instrukcję autoryzacji.

## Kryteria ukończenia

- Główne pliki mają nowe nazwy i nie zawierają wieku ojca ani syna.
- Wszystkie lokalne linki wskazują istniejące pliki.
- W śledzonych plikach nie ma starej nazwy `plan-treningowy-9-latek` poza historyczną dokumentacją specyfikacji i planów, która opisuje wcześniejszy stan projektu.
- `index.html` prowadzi do właściwego planu.
- Repozytorium GitHub jest publiczne, a GitHub Pages odpowiada poprawnie pod opublikowanym adresem.
