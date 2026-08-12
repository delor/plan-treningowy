# Wspólny plan treningowy rodzica i dziecka — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Przekształcić obecny plan dla 9-latka w plan wspólny z osobnymi, bezpiecznymi zaleceniami dla początkującego 41-letniego rodzica.

**Architecture:** `plan-treningowy-9-latek.md` pozostaje źródłem czytelnej treści, a odpowiadający mu plik HTML zachowuje tę samą informację i istniejący styl. Obie osoby wykonują równocześnie te same ćwiczenia; osobne kolumny określają wariant oraz liczbę powtórzeń lub czas.

**Tech Stack:** Markdown, HTML5, CSS3, Python 3 standard library do automatycznej kontroli treści, linków i składni HTML.

## Global Constraints

- Trening odbywa się co drugi dzień według schematu A → przerwa → B → przerwa → C → przerwa.
- Każda sesja trwa około 20–25 minut i obejmuje rozgrzewkę, całe ciało, przerwy oraz wyciszenie.
- Początkowo wykonuje się 2 rundy, z możliwością rozpoczęcia od 1 rundy.
- Przez pierwsze 2 tygodnie rodzic nie dodaje trzeciej rundy ani zewnętrznego obciążenia.
- Docelowy wysiłek rodzica wynosi 4–6/10; powinien móc wypowiedzieć pełne zdanie.
- Nie stosuje się rywalizacji, maksymalnych obciążeń ani ćwiczenia do upadku mięśniowego.
- Trening należy przerwać przy bólu, zawrotach głowy, nietypowej duszności lub złym samopoczuciu.
- Po 2–3 tygodniach zmienia się tylko jeden parametr naraz.
- Zachować wszystkie istniejące względne linki do opisów ćwiczeń.

---

### Task 1: Dostosowanie planu Markdown

**Files:**
- Modify: `plan-treningowy-9-latek.md:1-86`

**Interfaces:**
- Consumes: istniejące nazwy ćwiczeń i względne linki `cwiczenia/*.md`.
- Produces: kompletną treść planu wspólnego, która jest wzorcem merytorycznym dla pliku HTML w Task 2.

- [ ] **Step 1: Uruchom kontrolę stanu wyjściowego, która ma wykazać brak wersji wspólnej**

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('plan-treningowy-9-latek.md').read_text()
required = [
    'dla 9-latka i rodzica',
    '| Ćwiczenie | Dziecko | Rodzic |',
    '4–6/10',
    'pełne zdanie',
    'przez pierwsze 2 tygodnie',
]
missing = [text for text in required if text not in p]
assert not missing, f'Brak wymaganych elementów: {missing}'
PY
```

Expected: FAIL z listą brakujących elementów.

- [ ] **Step 2: Zmień tytuł i wprowadzenie**

Użyj tytułu `# Trzy wspólne zestawy treningowe dla 9-latka i rodzica`. We wprowadzeniu zachowaj schemat oraz czas 20–25 minut i dodaj:

```markdown
Plan jest przeznaczony dla zdrowego 9-latka oraz początkującego, 41-letniego rodzica. Ćwiczycie razem, ale korzystacie z osobnych wartości w tabelach.

**Intensywność rodzica:** około **4–6/10** — oddech może przyspieszyć, ale nadal powinno dać się wypowiedzieć pełne zdanie. Jeśli nie, zwolnij, wybierz łatwiejszy wariant albo wydłuż przerwę.
```

Zachowaj informację o spokojnym wykonaniu, braku rywalizacji i ćwiczenia do upadku.

- [ ] **Step 3: Zastąp tabele obwodów tabelami trzykolumnowymi**

Wstaw dokładnie następujące wartości, zachowując obecne linki w nazwach ćwiczeń:

| Zestaw | Ćwiczenie | Dziecko | Rodzic |
|---|---|---:|---:|
| A | Przysiady do krzesła | 10–12 | 12–15 |
| A | Pompki przy ścianie lub stabilnym stole | 6–10 | 8–12; wybierz wysokość pozwalającą zachować technikę |
| A | Most biodrowy | 10–12 | 12–15 |
| A | Pies–ptak na czworakach | 6 na stronę | 8 na stronę |
| A | Wspięcia na palce | 12–15 | 15–20 |
| A | Martwy robak | 6 na stronę | 8 na stronę |
| A | Deska na przedramionach | 10–20 s | 15–25 s; łatwiej: kolana na podłodze |
| B | Wykroki do tyłu, płytki zakres | 5–6 na nogę | 6–8 na nogę; w razie potrzeby z podparciem |
| B | Pompki na kolanach lub przy stole | 6–10 | 8–12 przy stole lub na kolanach |
| B | Niedźwiedzi chód | 20–30 s | 20–30 s |
| B | Superman — krótkie uniesienie rąk i nóg | 6–8 | 8–10 |
| B | Stanie na jednej nodze | 15–20 s na nogę | 20–30 s na nogę |
| B | Boczna deska na kolanie | 10–15 s na stronę | 15–20 s na stronę |
| B | Powolne „brzuszki” z małym uniesieniem łopatek | 6–10 | 8–12 |
| C | Pajacyki lub pajacyki bez podskoku | 20–30 s | 30–40 s; bez podskoku, jeśli trzeba |
| C | Przysiad i wyciągnięcie rąk nad głowę | 8–12 | 12–15 |
| C | Pompki przy niższym podparciu | 6–10 | 8–12; pozostań przy wyższym podparciu, jeśli technika słabnie |
| C | Krok łyżwiarski bez skakania | 8 na stronę | 10 na stronę |
| C | Chód kraba | 15–20 s | 20–30 s; łatwiej: krótsze odcinki |
| C | Wspinaczka górska wykonywana powoli | 6–8 na nogę | 8–10 na nogę; dłonie mogą być na stole |
| C | Deska z dotykaniem przeciwnego barku | 5–6 na stronę | 6–8 na stronę; łatwiej: kolana na podłodze |

Nagłówek każdej tabeli ma brzmieć `| Ćwiczenie | Dziecko | Rodzic |`.

- [ ] **Step 4: Uzupełnij przerwy, pierwsze dwa tygodnie, progresję i bezpieczeństwo**

W sekcji przerw pozostaw 20–40 sekund między ćwiczeniami oraz 1–2 minuty między rundami. Dodaj, że rodzic może wydłużyć przerwę do uspokojenia oddechu i że obie osoby mogą wybrać łatwiejszy wariant. Dodaj zdanie:

```markdown
Przez pierwsze 2 tygodnie rodzic nie dodaje trzeciej rundy ani zewnętrznego obciążenia.
```

W progresji zachowaj zmianę tylko jednego parametru po 2–3 tygodniach i doprecyzuj, że trzecią rundę wolno dodać tylko wtedy, gdy 2 rundy są wykonywane swobodnie, z poprawną techniką i umiarkowanym wysiłkiem. Zachowaj wszystkie cztery objawy wymagające przerwania treningu.

- [ ] **Step 5: Uruchom kontrolę struktury, wartości i linków**

```bash
python3 - <<'PY'
from pathlib import Path
import re
p = Path('plan-treningowy-9-latek.md').read_text()
assert p.count('| Ćwiczenie | Dziecko | Rodzic |') == 3
for text in ['4–6/10', 'pełne zdanie', 'przez pierwsze 2 tygodnie',
             '12–15', '15–25 s', '30–40 s', '8–10 na nogę',
             'bólu', 'zawrotach głowy', 'nietypowej duszności', 'złym samopoczuciu']:
    assert text in p, text
links = re.findall(r'\]\((cwiczenia/[^)]+\.md)\)', p)
assert links and all(Path(link).is_file() for link in links)
assert len(links) == len(set(links)) + 7, 'Nieoczekiwana liczba powtórzonych linków; sprawdź ręcznie strukturę'
print(f'OK: {len(links)} linków Markdown')
PY
```

Expected: PASS i komunikat z liczbą linków. Jeśli asercja o powtórzeniach nie odpowiada zachowanej strukturze, porównaj listę linków z wersją sprzed edycji zamiast usuwać prawidłowe powtórzenia ćwiczeń.

- [ ] **Step 6: Przeczytaj cały dokument i sprawdź czas oraz kolejność**

Potwierdź ręcznie: A → B → C, 7 ćwiczeń w każdym obwodzie, 2 rundy, 20–25 minut, rozgrzewka przed każdym obwodem i wyciszenie po treningu. Sprawdź też, że wartości rodzica nie sugerują wyścigu z dzieckiem.

- [ ] **Step 7: Commit**

```bash
git add plan-treningowy-9-latek.md
git commit -m "docs: adapt workout plan for parent and child"
```

---

### Task 2: Aktualizacja i weryfikacja wersji HTML

**Files:**
- Modify: `plan-treningowy-9-latek.html:1-226`

**Interfaces:**
- Consumes: zatwierdzoną treść i wartości z `plan-treningowy-9-latek.md` po Task 1 oraz istniejące linki `cwiczenia/*.html`.
- Produces: responsywną, drukowalną wersję HTML zgodną merytorycznie z Markdown.

- [ ] **Step 1: Uruchom kontrolę stanu wyjściowego HTML, która ma wykazać brak trzech kolumn**

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('plan-treningowy-9-latek.html').read_text()
assert p.count('<th>Dziecko</th><th>Rodzic</th>') == 3
assert '4–6/10' in p and 'pełne zdanie' in p
PY
```

Expected: FAIL.

- [ ] **Step 2: Odwzoruj treść Markdown w semantycznym HTML**

Zmień `<title>` i `<h1>` na `Trzy wspólne zestawy treningowe dla 9-latka i rodzica`. W `.intro` dodaj informację o profilu rodzica, wspólnym ćwiczeniu, intensywności 4–6/10 i teście pełnego zdania. Każdą tabelę zbuduj z nagłówkiem:

```html
<thead><tr><th>Ćwiczenie</th><th>Dziecko</th><th>Rodzic</th></tr></thead>
```

Odwzoruj bez skracania wszystkie wartości oraz łatwiejsze warianty z tabel w Task 1. Uaktualnij sekcje przerw, progresji i bezpieczeństwa zgodnie z Markdown. Nie modyfikuj stron poszczególnych ćwiczeń.

- [ ] **Step 3: Dostosuj CSS tabel trzykolumnowych do małych ekranów i druku**

Usuń regułę nadającą szerokość wyłącznie ostatniej kolumnie. Użyj:

```css
th:first-child, td:first-child { width: 46%; }
th:nth-child(2), td:nth-child(2),
th:nth-child(3), td:nth-child(3) { width: 27%; }
th:nth-child(n+2), td:nth-child(n+2) { text-align: left; }

@media (max-width: 600px) {
  main {
    width: 100%;
    margin: 0;
    padding: 24px 18px;
    border-radius: 0;
  }
  table { font-size: 0.9rem; }
  th, td { padding: 7px 6px; }
}
```

Nie stosuj `white-space: nowrap`, ponieważ warianty rodzica muszą się zawijać bez poziomego przewijania.

- [ ] **Step 4: Uruchom automatyczną kontrolę HTML, treści i linków**

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
import re

class Parser(HTMLParser):
    pass

html = Path('plan-treningowy-9-latek.html').read_text()
Parser().feed(html)
assert html.count('<th>Dziecko</th><th>Rodzic</th>') == 3
assert html.count('<table>') == 3
assert html.count('<tbody>') == 3
for text in ['4–6/10', 'pełne zdanie', 'przez pierwsze 2 tygodnie',
             '15–25 s', '30–40 s', '8–10 na nogę',
             'bólu', 'zawrotach głowy', 'nietypowej duszności', 'złym samopoczuciu']:
    assert text in html, text
assert 'white-space: nowrap' not in html
links = re.findall(r'href="(cwiczenia/[^"]+\.html)"', html)
assert links and all(Path(link).is_file() for link in links)
print(f'OK: HTML poprawnie sparsowany, {len(links)} linków')
PY
```

Expected: PASS.

- [ ] **Step 5: Porównaj wartości merytoryczne Markdown i HTML**

```bash
python3 - <<'PY'
from pathlib import Path
md = Path('plan-treningowy-9-latek.md').read_text()
html = Path('plan-treningowy-9-latek.html').read_text()
values = [
 '10–12','12–15','6 na stronę','8 na stronę','15–20 s','15–25 s',
 '5–6 na nogę','6–8 na nogę','20–30 s','20–30 s na nogę',
 '15–20 s na stronę','30–40 s','10 na stronę','8–10 na nogę','6–8 na stronę'
]
for value in values:
    assert value in md and value in html, value
print('OK: kluczowe wartości występują w obu formatach')
PY
```

Expected: PASS.

- [ ] **Step 6: Sprawdź wizualnie wersję szeroką, mobilną i druk**

Otwórz `plan-treningowy-9-latek.html` w przeglądarce na szerokościach około 1280 px oraz 375 px. Potwierdź brak poziomego przewijania, czytelne zawijanie wariantów rodzica i kolejność trzech kolumn. Otwórz podgląd wydruku i sprawdź, czy tabele nie są ucinane. Kliknij po jednym linku z każdego zestawu i sprawdź powrót do planu.

- [ ] **Step 7: Commit**

```bash
git add plan-treningowy-9-latek.html
git commit -m "docs: update shared workout HTML"
```

---

### Task 3: Końcowa kontrola spójności

**Files:**
- Verify: `plan-treningowy-9-latek.md`
- Verify: `plan-treningowy-9-latek.html`
- Verify: `cwiczenia/*.md`
- Verify: `cwiczenia/*.html`

**Interfaces:**
- Consumes: oba ukończone formaty planu.
- Produces: zweryfikowany plan gotowy do użycia przez rodzica i dziecko.

- [ ] **Step 1: Uruchom zbiorczą kontrolę repozytorium**

```bash
python3 - <<'PY'
from pathlib import Path
import re
for plan, ext in [('plan-treningowy-9-latek.md', 'md'), ('plan-treningowy-9-latek.html', 'html')]:
    text = Path(plan).read_text()
    links = (re.findall(r'\]\((cwiczenia/[^)]+\.md)\)', text) if ext == 'md'
             else re.findall(r'href="(cwiczenia/[^"]+\.html)"', text))
    missing = [link for link in links if not Path(link).is_file()]
    assert not missing, (plan, missing)
    for phrase in ['4–6/10', '20–25 minut', '2 rundy', '2–3 tygodniach']:
        assert phrase in text, (plan, phrase)
assert Path('plan-treningowy-9-latek.md').read_text().count('| Ćwiczenie | Dziecko | Rodzic |') == 3
assert Path('plan-treningowy-9-latek.html').read_text().count('<th>Dziecko</th><th>Rodzic</th>') == 3
print('OK: oba plany są spójne i wszystkie linki istnieją')
PY
git status --short
```

Expected: `OK: oba plany są spójne i wszystkie linki istnieją`; `git status --short` nie pokazuje niezatwierdzonych zmian dotyczących wdrożenia.

- [ ] **Step 2: Przeprowadź końcowy przegląd bezpieczeństwa**

Przeczytaj oba pliki od początku do końca i potwierdź obecność: umiarkowanego wysiłku 4–6/10, testu mowy, łatwiejszych wariantów, zakazu rywalizacji i ćwiczenia do upadku, ograniczeń pierwszych 2 tygodni oraz czterech sygnałów przerwania treningu. Potwierdź, że żadne zalecenie nie wymaga maksymalnego obciążenia ani maksymalnej liczby powtórzeń.

- [ ] **Step 3: Zapisz ewentualne poprawki po przeglądzie**

Jeżeli kontrola ujawni wyłącznie drobną niespójność, popraw oba formaty, ponownie uruchom Step 1 i zatwierdź:

```bash
git add plan-treningowy-9-latek.md plan-treningowy-9-latek.html
git commit -m "docs: align shared workout plan formats"
```

Jeżeli nie ma poprawek, nie twórz pustego commita.
