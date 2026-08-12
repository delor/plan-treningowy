# Opisy ćwiczeń — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dodać polskojęzyczne instrukcje Markdown i HTML dla każdego ćwiczenia, elementu rozgrzewki i zakończenia oraz połączyć je z głównym planem.

**Architecture:** Każda unikalna aktywność ma statyczną parę `cwiczenia/<slug>.md` i `cwiczenia/<slug>.html`. Główne dokumenty zawierają linki względne do odpowiedniego formatu, a każda instrukcja prowadzi z powrotem do planu. Równoważne wystąpienia tej samej aktywności korzystają z jednego opisu.

**Tech Stack:** Markdown, HTML5, CSS3, Python 3 standard library wyłącznie do kontroli linków i składni HTML.

## Global Constraints

- Treść musi być po polsku i zrozumiała dla rodzica zdrowego 9-latka.
- Każdy opis zawiera wyjaśnienie, numerowane kroki, zasady techniki i bezpieczeństwa oraz łatwiejszy wariant, gdy jest potrzebny.
- Nie zalecać upadku mięśniowego, maksymalnego wysiłku ani rywalizacji o powtórzenia.
- Pliki HTML są statyczne, samodzielne, responsywne, drukowalne i nie korzystają z JavaScriptu ani zewnętrznych zależności.
- Slugi używają małych liter, znaków ASCII i łączników.
- Ten katalog nie jest repozytorium Git; kroki commitowania są celowo pominięte.

---

### Task 1: Opisy podstawowych ruchów rozgrzewki i zakończenia

**Files:**
- Create: `cwiczenia/marsz-i-lekki-trucht.{md,html}`
- Create: `cwiczenia/pajacyki.{md,html}`
- Create: `cwiczenia/krazzenia-ramion.{md,html}`
- Create: `cwiczenia/unoszenie-kolan.{md,html}`
- Create: `cwiczenia/przysiad-klasyczny.{md,html}`
- Create: `cwiczenia/marsz-bokiem.{md,html}`
- Create: `cwiczenia/krazzenia-bioder.{md,html}`
- Create: `cwiczenia/dotykanie-dlonia-kolana.{md,html}`
- Create: `cwiczenia/krok-odstawno-dostawny.{md,html}`
- Create: `cwiczenia/piety-do-posladkow.{md,html}`
- Create: `cwiczenia/spokojny-marsz.{md,html}`
- Create: `cwiczenia/spokojne-oddychanie.{md,html}`
- Create: `cwiczenia/delikatne-rozciaganie.{md,html}`

**Interfaces:**
- Produces: strony docelowe dla linków rozgrzewek i zakończenia z głównych dokumentów.
- Markdown return link: `../plan-treningowy-9-latek.md`.
- HTML return link: `../plan-treningowy-9-latek.html`.

- [ ] **Step 1: Utwórz katalog i pierwszą wzorcową parę**

Utwórz `cwiczenia/`. W `marsz-i-lekki-trucht.md` zastosuj strukturę:

```markdown
# Marsz i lekki trucht w miejscu

Marsz i lekki trucht stopniowo rozgrzewają całe ciało i przygotowują je do ćwiczeń.

## Jak wykonać

1. Stań prosto, pozostawiając wokół siebie wolne miejsce.
2. Maszeruj w miejscu, swobodnie poruszając rękami.
3. Po kilkunastu sekundach, jeśli czujesz się dobrze, przejdź do lekkiego truchtu.
4. Stawiaj stopy miękko i utrzymuj spokojne tempo.

## Ważne

- Patrz przed siebie i oddychaj swobodnie.
- Nie unoś kolan bardzo wysoko i nie przyspieszaj do sprintu.
- Przerwij przy bólu, zawrotach głowy lub złym samopoczuciu.

## Łatwiejszy wariant

Pozostań przy spokojnym marszu bez przechodzenia do truchtu.

[Powrót do planu](../plan-treningowy-9-latek.md)
```

HTML ma odwzorowywać tę samą treść w `main`, mieć `lang="pl"`, UTF-8, viewport, tytuł, listy semantyczne i link:

```html
<a class="back" href="../plan-treningowy-9-latek.html">← Powrót do planu</a>
```

- [ ] **Step 2: Utwórz pozostałe pary rozgrzewkowe**

Każdy plik zachowuje strukturę wzorca. Instrukcje muszą podkreślać: miękkie lądowanie i wariant bez podskoku dla pajacyków; mały kontrolowany zakres krążeń; brak szarpania; naturalną pozycję pleców; kolana zgodne z kierunkiem palców podczas przysiadu. `dotykanie-dlonia-kolana` opisuje naprzemienny ruch bez pochylania i skręcania na siłę.

- [ ] **Step 3: Utwórz trzy pary zakończenia**

`spokojny-marsz` obniża tempo stopniowo. `spokojne-oddychanie` zaleca naturalny wdech nosem i dłuższy wydech bez wstrzymywania oddechu. `delikatne-rozciaganie` opisuje łydki, przód uda, klatkę piersiową i ramiona, 10–15 sekund bez sprężynowania i bez bólu.

- [ ] **Step 4: Sprawdź kompletność par**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
root = Path('cwiczenia')
missing=[]
for stem in {p.stem for p in root.glob('*.*')}:
    for ext in ('.md','.html'):
        if not (root/f'{stem}{ext}').exists(): missing.append(f'{stem}{ext}')
assert not missing, missing
print('OK: wszystkie obecne opisy mają pary MD/HTML')
PY
```

Expected: `OK: wszystkie obecne opisy mają pary MD/HTML`.

---

### Task 2: Opisy ćwiczeń podstawowej siły

**Files:**
- Create: `cwiczenia/przysiad-do-krzesla.{md,html}`
- Create: `cwiczenia/pompki-z-podparciem.{md,html}`
- Create: `cwiczenia/most-biodrowy.{md,html}`
- Create: `cwiczenia/pies-ptak.{md,html}`
- Create: `cwiczenia/wspiecia-na-palce.{md,html}`
- Create: `cwiczenia/martwy-robak.{md,html}`
- Create: `cwiczenia/deska-na-przedramionach.{md,html}`

**Interfaces:**
- Consumes: układ treści i style strony z Task 1.
- Produces: cele linków dla całego obwodu zestawu A oraz pompki z podparciem w zestawie C.

- [ ] **Step 1: Utwórz siedem opisów Markdown**

Każdy opis ma tę samą strukturę co wzorzec z Task 1. `przysiad-do-krzesla` wykorzystuje zatwierdzoną instrukcję: stabilne krzesło, cofnięcie bioder, lekkie dotknięcie siedziska, całe stopy na podłodze i kolana zgodne z palcami. `pompki-z-podparciem` obejmują ścianę lub stabilny stół i opisują obniżanie podparcia dopiero po opanowaniu techniki. Pozostałe opisy wymagają neutralnej pozycji pleców, spokojnego tempa i ruchu tylko w bezbolesnym zakresie.

- [ ] **Step 2: Utwórz odpowiadające strony HTML**

Odwzoruj bez skracania wszystkie nagłówki, kroki, punkty bezpieczeństwa, warianty oraz linki powrotne z plików Markdown.

- [ ] **Step 3: Zweryfikuj wymagane sekcje**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
stems=['przysiad-do-krzesla','pompki-z-podparciem','most-biodrowy','pies-ptak','wspiecia-na-palce','martwy-robak','deska-na-przedramionach']
for stem in stems:
    text=Path(f'cwiczenia/{stem}.md').read_text()
    assert '## Jak wykonać' in text, stem
    assert '## Ważne' in text, stem
    assert '[Powrót do planu](../plan-treningowy-9-latek.md)' in text, stem
print('OK: opisy zestawu A mają wymagane sekcje')
PY
```

Expected: `OK: opisy zestawu A mają wymagane sekcje`.

---

### Task 3: Opisy równowagi i kontroli ciała

**Files:**
- Create: `cwiczenia/niedzwiedzi-chod.{md,html}`
- Create: `cwiczenia/wykroki-do-tylu.{md,html}`
- Create: `cwiczenia/pompki-na-kolanach.{md,html}`
- Create: `cwiczenia/superman.{md,html}`
- Create: `cwiczenia/stanie-na-jednej-nodze.{md,html}`
- Create: `cwiczenia/boczna-deska-na-kolanie.{md,html}`
- Create: `cwiczenia/brzuszki-z-malym-uniesieniem.{md,html}`

**Interfaces:**
- Consumes: wspólną strukturę i linki powrotne.
- Produces: cele linków dla obwodu zestawu B; `niedzwiedzi-chod` obsługuje też rozgrzewkę B.

- [ ] **Step 1: Utwórz siedem opisów Markdown**

Wymagania szczegółowe: wykrok ma być płytki i wykonywany przy stabilnej pozycji kolana; pompki na kolanach nie mogą powodować zapadania bioder; superman używa małego uniesienia bez odchylania głowy; przy równowadze wolno użyć ściany; boczna deska opiera się na kolanie; brzuszki unoszą tylko łopatki, bez ciągnięcia głowy i bez dociskania brody do klatki.

- [ ] **Step 2: Utwórz siedem odpowiedników HTML**

Zachowaj pełną zgodność merytoryczną z Markdown oraz wspólny responsywny i drukowalny styl.

- [ ] **Step 3: Sprawdź pary i linki powrotne**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
stems=['niedzwiedzi-chod','wykroki-do-tylu','pompki-na-kolanach','superman','stanie-na-jednej-nodze','boczna-deska-na-kolanie','brzuszki-z-malym-uniesieniem']
for stem in stems:
    assert Path(f'cwiczenia/{stem}.md').exists()
    html=Path(f'cwiczenia/{stem}.html').read_text()
    assert 'href="../plan-treningowy-9-latek.html"' in html, stem
print('OK: opisy zestawu B są kompletne')
PY
```

Expected: `OK: opisy zestawu B są kompletne`.

---

### Task 4: Opisy dynamicznego zestawu całego ciała

**Files:**
- Create: `cwiczenia/przysiad-z-rekami-w-gore.{md,html}`
- Create: `cwiczenia/krok-lyzwiarski.{md,html}`
- Create: `cwiczenia/chod-kraba.{md,html}`
- Create: `cwiczenia/wspinaczka-gorska.{md,html}`
- Create: `cwiczenia/deska-z-dotykaniem-barku.{md,html}`

**Interfaces:**
- Consumes: `pajacyki` z Task 1 i `pompki-z-podparciem` z Task 2.
- Produces: pozostałe cele linków rozgrzewki i obwodu zestawu C.

- [ ] **Step 1: Utwórz pięć opisów Markdown**

Przysiad ma spokojny ruch i ręce unoszone bez wyginania pleców. Krok łyżwiarski nie zawiera skoku. Chód kraba używa krótkich kroków i nie wymaga wysokiego unoszenia bioder. Wspinaczka górska jest powolna, bez podskoków. Przy dotykaniu barków stopy mogą być szerzej, a biodra powinny poruszać się możliwie mało.

- [ ] **Step 2: Utwórz pięć odpowiedników HTML**

Zachowaj te same instrukcje, ostrzeżenia, łatwiejsze warianty, styl i link powrotny.

- [ ] **Step 3: Sprawdź kompletność wszystkich 32 par**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
md={p.stem for p in Path('cwiczenia').glob('*.md')}
html={p.stem for p in Path('cwiczenia').glob('*.html')}
assert md == html, sorted(md ^ html)
assert len(md) == 32, f'oczekiwano 32 opisów, znaleziono {len(md)}'
print('OK: znaleziono 32 kompletne pary MD/HTML')
PY
```

Expected: `OK: znaleziono 32 kompletne pary MD/HTML`.

---

### Task 5: Linki z głównego planu i pełna walidacja

**Files:**
- Modify: `plan-treningowy-9-latek.md`
- Modify: `plan-treningowy-9-latek.html`

**Interfaces:**
- Consumes: wszystkie 32 pary opisów z Tasks 1–4.
- Produces: kompletną nawigację plan → opis → plan w obu formatach.

- [ ] **Step 1: Dodaj linki Markdown**

Zmień każdą nazwę aktywności w listach i tabelach na link względny, np.:

```markdown
| [Przysiady do krzesła](cwiczenia/przysiad-do-krzesla.md) | 10–12 |
```

Połącz wystąpienia równoważne: oba pajacyki → `pajacyki.md`; niedźwiedzi chód w rozgrzewce i tabeli → `niedzwiedzi-chod.md`; pompki przy ścianie/stole i przy niższym podparciu → `pompki-z-podparciem.md`; marsz/trucht w rozgrzewkach → `marsz-i-lekki-trucht.md`.

- [ ] **Step 2: Dodaj analogiczne linki HTML**

Zachowaj istniejący tekst i otocz nazwy odnośnikami, np.:

```html
<tr><td><a href="cwiczenia/przysiad-do-krzesla.html">Przysiady do krzesła</a></td><td>10–12</td></tr>
```

Dodaj styl linków zapewniający widoczny stan `:hover` i `:focus-visible` bez usuwania podkreślenia tekstu.

- [ ] **Step 3: Sprawdź wszystkie linki względne**

Run:

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
import re

class Links(HTMLParser):
    def __init__(self): super().__init__(); self.hrefs=[]
    def handle_starttag(self, tag, attrs):
        if tag == 'a':
            href=dict(attrs).get('href')
            if href: self.hrefs.append(href)

errors=[]
for page in Path('.').rglob('*.html'):
    parser=Links(); parser.feed(page.read_text())
    for href in parser.hrefs:
        if not href.startswith(('http://','https://','#')) and not (page.parent/href).resolve().exists():
            errors.append(f'{page}: {href}')
for page in Path('.').rglob('*.md'):
    for href in re.findall(r'\[[^]]+\]\(([^)]+)\)', page.read_text()):
        if not href.startswith(('http://','https://','#')) and not (page.parent/href).resolve().exists():
            errors.append(f'{page}: {href}')
assert not errors, '\n'.join(errors)
print('OK: wszystkie linki względne prowadzą do istniejących plików')
PY
```

Expected: `OK: wszystkie linki względne prowadzą do istniejących plików`.

- [ ] **Step 4: Sprawdź składnię wszystkich dokumentów HTML**

Run:

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
for page in Path('.').rglob('*.html'):
    parser=HTMLParser(); parser.feed(page.read_text()); parser.close()
print('OK: parser odczytał wszystkie dokumenty HTML')
PY
```

Expected: `OK: parser odczytał wszystkie dokumenty HTML`.

- [ ] **Step 5: Wykonaj kontrolę ręczną**

Otwórz `plan-treningowy-9-latek.html` w przeglądarce na szerokościach około 375 px i 1280 px. Kliknij co najmniej jeden link z każdej rozgrzewki, obwodu i zakończenia, a następnie link powrotny. Potwierdź czytelność tabel, widoczność fokusu klawiatury, zgodność treści par Markdown/HTML oraz brak poziomego przewijania.
