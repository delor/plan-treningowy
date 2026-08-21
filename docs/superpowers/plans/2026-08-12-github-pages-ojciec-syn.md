# Plan ojca i syna w GitHub Pages — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Usunąć wiek z planu, zmienić nazwy głównych plików i wszystkich linków oraz opublikować projekt jako publiczną stronę GitHub Pages.

**Architecture:** Dwa główne dokumenty zachowują równoległą treść Markdown i HTML pod nazwą `plan-treningowy-ojciec-syn`. Wszystkie 32 pary opisów ćwiczeń wskazują nowe nazwy, a mały `index.html` stanowi stabilny punkt wejścia GitHub Pages i przekierowuje do planu HTML. Publikacja korzysta z publicznego repozytorium `delor/plan-treningowy`, gałęzi `main` i katalogu głównego.

**Tech Stack:** Git, Markdown, HTML5, Python 3 standard library, GitHub CLI 2.97+, GitHub Pages.

## Global Constraints

- Tytuł obu dokumentów: „Trzy wspólne zestawy treningowe dla ojca i syna”.
- Opis nie zawiera wieku ojca ani syna.
- Nagłówki tabel „Dziecko” i „Rodzic” pozostają bez zmian.
- Wartości ćwiczeń, intensywność 4–6/10, bezpieczeństwo i progresja nie zmieniają się.
- Historyczne pliki `docs/superpowers/specs/` i `docs/superpowers/plans/` mogą opisywać starą nazwę; nie należy przepisywać historii projektu.
- Repozytorium GitHub ma być publiczne i nazywać się `delor/plan-treningowy`.
- GitHub Pages publikuje gałąź `main` z katalogu `/`.

---

### Task 1: Zmiana nazw i treści głównych dokumentów

**Files:**
- Rename: `plan-treningowy-9-latek.md` → `plan-treningowy-ojciec-syn.md`
- Rename: `plan-treningowy-9-latek.html` → `plan-treningowy-ojciec-syn.html`

**Interfaces:**
- Consumes: aktualne, zweryfikowane wersje wspólnego planu Markdown i HTML.
- Produces: dwa główne dokumenty bez wieku, pod nowymi nazwami używanymi przez Task 2 i Task 3.

- [ ] **Step 1: Uruchom test stanu docelowego i potwierdź, że początkowo nie przechodzi**

```bash
python3 - <<'PY'
from pathlib import Path
for path in ['plan-treningowy-ojciec-syn.md', 'plan-treningowy-ojciec-syn.html']:
    assert Path(path).is_file(), path
assert not Path('plan-treningowy-9-latek.md').exists()
assert not Path('plan-treningowy-9-latek.html').exists()
PY
```

Expected: FAIL, ponieważ nowe pliki jeszcze nie istnieją.

- [ ] **Step 2: Przemianuj pliki przez Git**

```bash
git mv plan-treningowy-9-latek.md plan-treningowy-ojciec-syn.md
git mv plan-treningowy-9-latek.html plan-treningowy-ojciec-syn.html
```

- [ ] **Step 3: Usuń wiek z tytułów i opisów**

W `plan-treningowy-ojciec-syn.md` ustaw:

```markdown
# Trzy wspólne zestawy treningowe dla ojca i syna
```

Zastąp pierwsze zdanie opisu tekstem:

```markdown
Plan jest przeznaczony dla ojca i syna. Ćwiczycie razem, ale korzystacie z osobnych wartości w tabelach.
```

Pozostaw dalsze zdanie o spokojnym ćwiczeniu, braku rywalizacji i ćwiczenia do upadku.

W `plan-treningowy-ojciec-syn.html` ustaw identyczny tekst w `<title>` i `<h1>`, a akapit w `.intro` odwzoruj zgodnie z Markdown. Nie zmieniaj nagłówków `Dziecko` i `Rodzic` ani wartości tabel.

- [ ] **Step 4: Sprawdź nowe nazwy, brak wieku i zachowanie danych treningowych**

```bash
python3 - <<'PY'
from pathlib import Path
md = Path('plan-treningowy-ojciec-syn.md').read_text()
html = Path('plan-treningowy-ojciec-syn.html').read_text()
assert not Path('plan-treningowy-9-latek.md').exists()
assert not Path('plan-treningowy-9-latek.html').exists()
for text in [md, html]:
    assert 'Trzy wspólne zestawy treningowe dla ojca i syna' in text
    assert '9-latka' not in text
    assert '41-letniego' not in text
    for preserved in ['Dziecko', 'Rodzic', '4–6/10', '20–25 minut', 'przez pierwsze 2 tygodnie']:
        assert preserved in text, preserved
assert md.count('| Ćwiczenie | Dziecko | Rodzic |') == 3
assert html.count('<th>Dziecko</th><th>Rodzic</th>') == 3
print('PASS: nowe nazwy i treść bez wieku, dane planu zachowane')
PY
```

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add plan-treningowy-ojciec-syn.md plan-treningowy-ojciec-syn.html
git commit -m "docs: rename workout for father and son"
```

---

### Task 2: Aktualizacja 64 linków powrotnych

**Files:**
- Modify: `cwiczenia/*.md` (32 pliki)
- Modify: `cwiczenia/*.html` (32 pliki)

**Interfaces:**
- Consumes: nowe nazwy dokumentów z Task 1.
- Produces: linki Markdown do `../plan-treningowy-ojciec-syn.md` i linki HTML do `../plan-treningowy-ojciec-syn.html`.

- [ ] **Step 1: Uruchom kontrolę linków i potwierdź, że wykrywa starą nazwę**

```bash
python3 - <<'PY'
from pathlib import Path
files = list(Path('cwiczenia').glob('*.md')) + list(Path('cwiczenia').glob('*.html'))
stale = [str(p) for p in files if 'plan-treningowy-9-latek' in p.read_text()]
assert not stale, f'Stare linki w {len(stale)} plikach'
PY
```

Expected: FAIL z informacją o 64 plikach.

- [ ] **Step 2: Zamień stare cele linków w plikach ćwiczeń**

```bash
python3 - <<'PY'
from pathlib import Path
for pattern in ('*.md', '*.html'):
    for path in Path('cwiczenia').glob(pattern):
        old = path.read_text()
        new = old.replace('plan-treningowy-9-latek', 'plan-treningowy-ojciec-syn')
        assert new != old, f'Brak oczekiwanego linku w {path}'
        path.write_text(new)
PY
```

- [ ] **Step 3: Sprawdź dokładne cele, liczbę plików i istnienie linków**

```bash
python3 - <<'PY'
from pathlib import Path
md_files = sorted(Path('cwiczenia').glob('*.md'))
html_files = sorted(Path('cwiczenia').glob('*.html'))
assert len(md_files) == 32
assert len(html_files) == 32
for path in md_files:
    text = path.read_text()
    assert text.count('../plan-treningowy-ojciec-syn.md') == 1, path
    assert 'plan-treningowy-9-latek' not in text, path
for path in html_files:
    text = path.read_text()
    assert text.count('../plan-treningowy-ojciec-syn.html') == 1, path
    assert 'plan-treningowy-9-latek' not in text, path
assert Path('plan-treningowy-ojciec-syn.md').is_file()
assert Path('plan-treningowy-ojciec-syn.html').is_file()
print('PASS: 32 linki Markdown i 32 linki HTML wskazują nowe pliki')
PY
```

Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add cwiczenia
git commit -m "docs: update exercise links for renamed plan"
```

---

### Task 3: Strona startowa GitHub Pages

**Files:**
- Create: `index.html`

**Interfaces:**
- Consumes: `plan-treningowy-ojciec-syn.html` z Task 1.
- Produces: punkt wejścia `/` przekierowujący do głównego planu i zawierający dostępny link zapasowy.

- [ ] **Step 1: Uruchom test strony startowej i potwierdź, że początkowo nie przechodzi**

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('index.html')
assert p.is_file()
text = p.read_text()
assert text.count('plan-treningowy-ojciec-syn.html') >= 2
PY
```

Expected: FAIL, ponieważ `index.html` nie istnieje.

- [ ] **Step 2: Utwórz minimalną stronę startową**

Zapisz dokładnie:

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="refresh" content="0; url=plan-treningowy-ojciec-syn.html">
  <title>Plan treningowy ojca i syna</title>
  <link rel="canonical" href="plan-treningowy-ojciec-syn.html">
</head>
<body>
  <p><a href="plan-treningowy-ojciec-syn.html">Przejdź do planu treningowego ojca i syna</a>.</p>
</body>
</html>
```

- [ ] **Step 3: Sprawdź składnię, przekierowanie i cel**

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
class Parser(HTMLParser): pass
text = Path('index.html').read_text()
Parser().feed(text)
assert 'content="0; url=plan-treningowy-ojciec-syn.html"' in text
assert 'href="plan-treningowy-ojciec-syn.html"' in text
assert Path('plan-treningowy-ojciec-syn.html').is_file()
print('PASS: index.html przekierowuje do istniejącego planu')
PY
```

Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add GitHub Pages entry point"
```

---

### Task 4: Końcowa kontrola lokalna

**Files:**
- Verify: `index.html`
- Verify: `plan-treningowy-ojciec-syn.md`
- Verify: `plan-treningowy-ojciec-syn.html`
- Verify: `cwiczenia/*.md`
- Verify: `cwiczenia/*.html`

**Interfaces:**
- Consumes: wszystkie zmiany z Tasks 1–3.
- Produces: czysty, zatwierdzony commit gotowy do publicznego wysłania.

- [ ] **Step 1: Sprawdź wszystkie lokalne linki i wyklucz starą nazwę poza historią projektu**

```bash
python3 - <<'PY'
from pathlib import Path
import re
root_md = Path('plan-treningowy-ojciec-syn.md').read_text()
root_html = Path('plan-treningowy-ojciec-syn.html').read_text()
md_links = re.findall(r'\]\((cwiczenia/[^)]+\.md)\)', root_md)
html_links = re.findall(r'href="(cwiczenia/[^"]+\.html)"', root_html)
assert len(md_links) == 39 and all(Path(p).is_file() for p in md_links)
assert len(html_links) == 39 and all(Path(p).is_file() for p in html_links)
tracked_content = [Path('index.html'), Path('plan-treningowy-ojciec-syn.md'), Path('plan-treningowy-ojciec-syn.html')]
tracked_content += list(Path('cwiczenia').glob('*.md')) + list(Path('cwiczenia').glob('*.html'))
assert not [str(p) for p in tracked_content if 'plan-treningowy-9-latek' in p.read_text()]
assert not Path('plan-treningowy-9-latek.md').exists()
assert not Path('plan-treningowy-9-latek.html').exists()
print('PASS: 78 linków planu działa, 64 linki powrotne mają nowy cel')
PY
```

Expected: PASS.

- [ ] **Step 2: Sprawdź HTML lokalnie w przeglądarce**

Otwórz `index.html` przez adres `file://`. Potwierdź automatyczne przejście do `plan-treningowy-ojciec-syn.html`, poprawny tytuł bez wieku oraz brak poziomego przewijania przy 375 px. Otwórz po jednym ćwiczeniu z zestawów A, B i C i użyj linku „Powrót do planu”.

- [ ] **Step 3: Potwierdź czysty stan Git**

```bash
git diff --check
git status --short
git log -4 --oneline
```

Expected: brak błędów `git diff --check` i brak wpisów w `git status --short`.

---

### Task 5: Utworzenie repozytorium GitHub i publikacja Pages

**Files:**
- No local file changes expected.

**Interfaces:**
- Consumes: czystą lokalną gałąź `main`, aktywne uwierzytelnienie GitHub CLI konta `delor` oraz gotowy `index.html`.
- Produces: publiczne repozytorium `https://github.com/delor/plan-treningowy` i stronę `https://delor.github.io/plan-treningowy/`.

- [ ] **Step 1: Potwierdź konto, brak istniejącego repozytorium i czysty stan**

```bash
gh auth status
if gh repo view delor/plan-treningowy --json nameWithOwner 2>/dev/null; then
  echo 'Repozytorium delor/plan-treningowy już istnieje' >&2
  exit 1
fi
test -z "$(git status --porcelain)"
test "$(git branch --show-current)" = main
```

Expected: aktywne konto `delor`, repozytorium jeszcze nie istnieje, czysta gałąź `main`.

- [ ] **Step 2: Utwórz publiczne repozytorium, ustaw `origin` i wyślij `main`**

```bash
gh repo create delor/plan-treningowy \
  --public \
  --description "Wspólny plan treningowy dla ojca i syna" \
  --source=. \
  --remote=origin \
  --push
```

Expected: utworzenie `https://github.com/delor/plan-treningowy`, dodanie `origin` i ustawienie śledzenia `origin/main`.

- [ ] **Step 3: Włącz GitHub Pages z gałęzi `main` i katalogu głównego**

```bash
gh api --method POST repos/delor/plan-treningowy/pages \
  -f 'source[branch]=main' \
  -f 'source[path]=/'
```

Expected: odpowiedź JSON zawierająca `html_url` równy `https://delor.github.io/plan-treningowy/`. Jeśli API zwróci, że Pages już istnieje, pobierz konfigurację w Step 4 zamiast ponawiać POST.

- [ ] **Step 4: Zweryfikuj konfigurację repozytorium i Pages**

```bash
gh repo view delor/plan-treningowy --json nameWithOwner,visibility,url,defaultBranchRef
gh api repos/delor/plan-treningowy/pages --jq '{url: .html_url, status: .status, branch: .source.branch, path: .source.path}'
git remote -v
```

Expected: `visibility` = `PUBLIC`, domyślna gałąź `main`, Pages z `branch` = `main`, `path` = `/`, a `origin` wskazuje `delor/plan-treningowy`.

- [ ] **Step 5: Poczekaj na zakończenie pierwszego wdrożenia bez wielokrotnego ponawiania żądań**

Sprawdź najnowsze przebiegi i — jeśli istnieje aktywny przebieg — zaczekaj na niego jeden raz:

```bash
gh run list --repo delor/plan-treningowy --limit 5
RUN_ID=$(gh run list --repo delor/plan-treningowy \
  --json databaseId,status \
  --jq '[.[] | select(.status == "queued" or .status == "in_progress")][0].databaseId // empty')
if [ -n "$RUN_ID" ]; then
  gh run watch "$RUN_ID" --repo delor/plan-treningowy --exit-status
fi
```

Expected: przebieg Pages kończy się statusem success. Jeśli GitHub publikuje Pages bez widocznego workflow, przejdź do sprawdzenia HTTP w Step 6.

- [ ] **Step 6: Sprawdź publiczne adresy i treść**

```bash
python3 - <<'PY'
from urllib.request import urlopen
urls = [
    'https://delor.github.io/plan-treningowy/',
    'https://delor.github.io/plan-treningowy/plan-treningowy-ojciec-syn.html',
    'https://delor.github.io/plan-treningowy/cwiczenia/przysiad-do-krzesla.html',
]
for url in urls:
    with urlopen(url, timeout=30) as response:
        assert response.status == 200, (url, response.status)
        body = response.read().decode()
        assert body, url
        print('PASS', response.status, response.geturl())
PY
```

Expected: HTTP 200 dla strony głównej, bezpośredniego planu i przykładowego ćwiczenia; strona główna kończy na planie po przekierowaniu HTML w przeglądarce.

- [ ] **Step 7: Sprawdź opublikowaną stronę w przeglądarce**

Otwórz `https://delor.github.io/plan-treningowy/` na szerokościach około 1280 px i 375 px. Potwierdź przekierowanie, brak wieku, brak poziomego przewijania oraz działanie po jednym linku z zestawów A, B i C wraz z linkiem powrotnym.
