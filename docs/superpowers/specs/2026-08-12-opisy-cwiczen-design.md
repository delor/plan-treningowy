# Projekt opisów ćwiczeń

## Cel

Rozbudować trzy zestawy treningowe dla zdrowego 9-latka o osobne, polskojęzyczne instrukcje wszystkich ćwiczeń z obwodów, rozgrzewek i zakończenia treningu. Instrukcje mają być czytelne dla rodzica i dostępne w formatach Markdown oraz HTML.

## Zakres

- Utworzyć katalog `cwiczenia/`.
- Dla każdego unikalnego ćwiczenia utworzyć parę plików `<nazwa>.md` i `<nazwa>.html`.
- Połączyć powtarzające się ćwiczenia i równoważne nazwy z jednym opisem, jeśli sposób wykonania jest taki sam.
- Uwzględnić ćwiczenia z tabel obwodów, wszystkie elementy rozgrzewek oraz spokojny marsz, oddychanie i delikatne rozciąganie z zakończenia.
- Nie dodawać zdjęć, filmów, JavaScriptu ani procesu budowania.

## Struktura opisu ćwiczenia

Każdy opis zawiera:

1. nazwę ćwiczenia,
2. krótkie wyjaśnienie jego celu i charakteru,
3. numerowaną instrukcję wykonania,
4. najważniejsze zasady techniki i bezpieczeństwa,
5. łatwiejszy wariant, gdy jest potrzebny,
6. odnośnik powrotny do głównego planu.

Treść jest dostosowana do zdrowego 9-latka. Nie zaleca ćwiczenia do upadku mięśniowego, maksymalnego wysiłku ani rywalizacji o powtórzenia. Opis nakazuje przerwanie ćwiczenia przy bólu, zawrotach głowy, nietypowej duszności lub złym samopoczuciu, gdy ma to zastosowanie.

## Organizacja plików

Pliki będą umieszczone parami w jednym katalogu:

```text
cwiczenia/
├── przysiad-do-krzesla.md
├── przysiad-do-krzesla.html
├── pajacyki.md
├── pajacyki.html
└── ...
```

Nazwy plików będą zapisane małymi literami, bez polskich znaków, ze słowami oddzielonymi łącznikami. Powtarzające się wystąpienia ćwiczenia będą wskazywać tę samą parę plików.

## Nawigacja

- W `plan-treningowy-9-latek.md` nazwa każdego ćwiczenia lub elementu aktywności będzie odnośnikiem względnym do odpowiedniego pliku `.md` w katalogu `cwiczenia/`.
- W `plan-treningowy-9-latek.html` nazwa każdego ćwiczenia lub elementu aktywności będzie odnośnikiem względnym do odpowiedniego pliku `.html`.
- Każda strona ćwiczenia HTML będzie zawierać link `Powrót do planu` prowadzący do `../plan-treningowy-9-latek.html`.
- Każdy opis Markdown będzie zawierać analogiczny link do `../plan-treningowy-9-latek.md`.

## HTML i wygląd

Strony HTML będą statycznymi, samodzielnymi dokumentami w języku polskim. Otrzymają:

- kodowanie UTF-8 i responsywny viewport,
- semantyczne nagłówki, listy i sekcje,
- spójne kolory i typografię z głównym planem,
- czytelny układ mobilny,
- podstawowe style wydruku,
- bez zależności zewnętrznych i JavaScriptu.

## Weryfikacja

Po wdrożeniu należy:

- sprawdzić, czy każde ćwiczenie, rozgrzewka i element zakończenia ma opis Markdown i HTML,
- sprawdzić, czy wszystkie linki względne wskazują istniejące pliki,
- porównać treść każdej pary `.md` i `.html`,
- sprawdzić poprawność składni HTML,
- upewnić się, że duplikaty prowadzą do wspólnego opisu,
- skontrolować instrukcje pod kątem spójności, zrozumiałości i zasad bezpieczeństwa z `AGENTS.md`.
