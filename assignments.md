# Zadania, rubryki i przykładowa struktura plików

## Zasady wspólne
- Ścieżki CV (3,0, 4,0 B/C i 5,0): można skorzystać z jednego publicznego repozytorium GitHub z katalogami `zad1`, `zad2`, `zad3` i `zad4`, każdy z własnym plikiem `index.html`. Osobne repozytoria są także dopuszczalne. W ścieżce Coursera na 4,0 CV nie jest obowiązkowe.
- Można używać fikcyjnych danych do CV; prawdziwe dane osobowe nie są potrzebne.
- Każde kolejne zadanie rozwija poprzednią wersję CV w nowym katalogu tego samego repozytorium. GitHub Pages jest opcjonalne.
- W odpowiednim zadaniu na Platonie można wkleić bezpośredni link do katalogu (np. `https://github.com/TWOJ_LOGIN/moje-cv/tree/main/zad1`) lub ten sam adres całego repozytorium we wszystkich czterech zadaniach. Nie potrzeba PR ani GitHub Pages. Potwierdzenia Coursera można zgłaszać również przez PR.
- Na 3,0 nie ma obrony. **Na 4,0 A (Coursera) nie ma dodatkowego egzaminu ani obrony** — wystarcza zatwierdzenie ukończenia kursu na podstawie potwierdzenia w GitHubie. Obrona dotyczy wariantów 4,0 B/C i oceny 5,0.
- Zadania CV 1–4 można wykonać asynchronicznie do terminów w Platonie: 29.11, 13.12, 20.12.2026 i 24.01.2027 (niedziela, 23:59). Nie wymaga się logowania na spotkania laboratoryjne w Teams. Wykład jest dobrowolną okazją do pytań i wspólnego omówienia. Po zaakceptowaniu wszystkich czterech zadań ocena 3,0 z laboratorium i wykładu może zostać wpisana do USOS wcześniej.

## Zadanie 1 — CV w HTML5

**Termin:** niedziela 29.11.2026, godz. 23:59

**Pliki:** katalog `zad1/` we wspólnym publicznym repozytorium GitHub, np. `moje-cv/zad1`.

**Wymagania:**
- Poprawny dokument HTML5 (index.html) z tytułem strony.
- Nagłówek h1, krótki opis osoby, co najmniej trzy sekcje (np. wykształcenie, doświadczenie i umiejętności).
- Lista punktowana lub numerowana, przynajmniej jeden link i znaczniki semantyczne (main, section, nagłówki).
- Strona działa bez CSS i JavaScript.

**Jak wykonać:**
1. Na GitHubie utwórz publiczne repozytorium, np. `moje-cv`, i dodaj w nim plik `zad1/index.html`.
2. Zacznij od szkieletu dokumentu HTML5 i w elemencie main umieść h1, opis oraz osobne sekcje.
3. Otwórz index.html w przeglądarce, sprawdź zawartość i działanie linków.
4. W zadaniu 1 na Platonie wklej link do katalogu `zad1` lub do repozytorium.

**Oddanie:** w Zadaniu 1 na Platonie umieść link do katalogu `zad1` na GitHubie lub do całego repozytorium.

**Organizacja:** zadanie można wykonać asynchronicznie do terminu. Nie wymaga się obecności na spotkaniu laboratoryjnym. Wykład jest dobrowolny; na nim najlepiej zadawać pytania.

## Zadanie 2 — Stylowanie CV — CSS i responsywność

**Termin:** niedziela 13.12.2026, godz. 23:59

**Pliki:** katalog `zad2/` we wspólnym publicznym repozytorium GitHub, np. `moje-cv/zad2`.

**Wymagania:**
- Nowe repozytorium z rozwiniętym CV z zadania 1.
- Osobny plik style.css dołączony do index.html.
- Własne kolory, typografia, odstępy i układ z użyciem Flexbox albo CSS Grid.
- Czytelny wygląd na telefonie i komputerze, bez poziomego przewijania.

**Jak wykonać:**
1. W tym samym repozytorium utwórz katalog `zad2` i skopiuj do niego plik `zad1/index.html`.
2. Dodaj style.css oraz odwołanie <link rel="stylesheet" href="./style.css"> w sekcji head dokumentu.
3. Ustal szerokość treści, marginesy i układ sekcji; zastosuj Flexbox lub Grid przynajmniej w jednym miejscu.
4. Zmniejsz szerokość okna przeglądarki, sprawdź responsywność i podaj link w Platonie.

**Oddanie:** w Zadaniu 2 na Platonie umieść link do katalogu `zad2` na GitHubie lub do całego repozytorium.

**Organizacja:** zadanie można wykonać asynchronicznie do terminu. Nie wymaga się obecności na spotkaniu laboratoryjnym. Wykład jest dobrowolny; na nim najlepiej zadawać pytania.

## Zadanie 3 — Interaktywne CV — JavaScript

**Termin:** niedziela 20.12.2026, godz. 23:59

**Pliki:** katalog `zad3/` we wspólnym publicznym repozytorium GitHub, np. `moje-cv/zad3`.

**Wymagania:**
- Nowe repozytorium z plikami index.html, style.css i script.js.
- Co najmniej dwie różne interakcje po stronie klienta (np. zmiana motywu, pokazywanie sekcji, filtrowanie umiejętności).
- Obsługa zdarzeń przez addEventListener oraz modyfikowanie DOM.
- Brak błędów w konsoli przeglądarki.

**Jak wykonać:**
1. W tym samym repozytorium utwórz katalog `zad3` i skopiuj do niego pliki z `zad2`.
2. Dodaj w HTML przycisk i sekcję, której widoczność ma się zmieniać.
3. Podepnij script.js za pomocą <script src="./script.js" defer></script> i obsłuż kliknięcie.
4. Dodaj drugą interakcję, sprawdź obie i umieść link do repozytorium w Platonie.

**Oddanie:** w Zadaniu 3 na Platonie umieść link do katalogu `zad3` na GitHubie lub do całego repozytorium.

**Organizacja:** zadanie można wykonać asynchronicznie do terminu. Nie wymaga się obecności na spotkaniu laboratoryjnym. Wykład jest dobrowolny; na nim najlepiej zadawać pytania.

## Zadanie 4 — Dynamiczne CV — JSON, fetch i DOM

**Termin:** niedziela 24.01.2027, godz. 23:59

**Pliki:** katalog `zad4/` we wspólnym publicznym repozytorium GitHub, np. `moje-cv/zad4`.

**Wymagania:**
- Nowe repozytorium z plikami index.html, style.css, script.js i cv.json.
- Dane co najmniej trzech sekcji CV umieszczone w cv.json, a nie wpisane na stałe w HTML.
- Pobranie danych przez fetch('./cv.json') i utworzenie elementów DOM na podstawie danych.
- Zmiana zawartości JSON powoduje zmianę treści strony bez edytowania HTML.
- Komunikat ładowania oraz obsługa błędu pobierania danych.
- Sprawdzenie działania przez serwer HTTP (np. lokalny lub GitHub Pages), ponieważ file:// może blokować fetch.

**Jak wykonać:**
1. W tym samym repozytorium utwórz katalog `zad4` z plikami poprzedniej wersji CV.
2. Zdefiniuj cv.json z tablicą sekcji zawierających tytuły i zawartość. Sprawdź poprawność JSON.
3. W HTML dodaj kontener na dane i element na komunikat stanu.
4. Użyj fetch, response.json(), createElement, textContent i append do zbudowania CV.
5. Uruchom stronę przez lokalny serwer HTTP lub opcjonalnie GitHub Pages, a następnie przetestuj zmianę cv.json.
6. Oddaj link do repozytorium w Platonie.

**Oddanie:** w Zadaniu 4 na Platonie umieść link do katalogu `zad4` na GitHubie lub do całego repozytorium.

**Organizacja:** zadanie można wykonać asynchronicznie do terminu. Nie wymaga się obecności na spotkaniu laboratoryjnym. Wykład jest dobrowolny; na nim najlepiej zadawać pytania.

## Ścieżka na 4,0 A — kurs
Ukończ zaakceptowany kurs Coursera z zakresu technologii webowych (rekomendowane: IBM HTML/CSS/JS, University of Michigan JavaScript/PHP, Spring dla znających Javę). **Samo ukończenie kursu daje ocenę 4,0, bez dodatkowego egzaminu, obrony i obowiązku wykonania CV 1–4.** Certyfikat lub screenshoty pokazujące ukończenie całego uzgodnionego zakresu wgraj do własnego repozytorium GitHub (np. folder `coursera/`) i podaj link w zgłoszeniu PR. Screenshot samego rozpoczęcia nauki czy pierwszego modułu nie jest wystarczający. Możesz zasłonić zbędne dane osobowe. Nie trzeba wykupywać certyfikatu. Inny kurs musi być zaakceptowany przez prowadzącego.

## Ścieżka na 4,0 B — projekt
Rozbuduj zad4 o formularz edycji pól CV, walidację (co najmniej dwa warunki), zapis zmienionych danych w localStorage i przywracanie przy kolejnym otwarciu strony. Przedstaw działające rozwiązanie i obroń je indywidualnie: wyjaśnij kod, odpowiedz na pytania teoretyczne i wykonaj polecone przez prowadzącego modyfikacje oraz debugowanie. Zakres weryfikacji nie ogranicza się do jednej zmiany. Oczekiwana wiedza: DOM, zdarzenia, JSON, fetch, localStorage, walidacja, rola serwera.

## Ścieżka na 4,0 C — dodatkowe materiały prowadzącego
Alternatywa dla Coursery jest już przygotowana w katalogu [lectures/](lectures/index.html). Obejmuje komplet czterech rozbudowanych wykładów: W1 internet, HTTP, HTML i Git; W2 CSS i responsywność; W3 JavaScript, DOM i zdarzenia; W4 JSON, fetch, REST, SQL i Supabase. Każdy rozdział zawiera przykłady i pytania do sprawdzenia wiedzy. W tym wariancie zakres egzaminu będzie szerszy: pytania ustne lub testowe z wszystkich czterech rozdziałów oraz pełna indywidualna obrona CV, w tym wyjaśnianie i modyfikowanie kodu. [Sonda grupowa dotycząca organizacji konsultacji](https://github.com/jakubsitekai/vistula-web-intro-2026z/issues/1) nie ogranicza prawa do tej ścieżki.

## Ścieżka na 5,0 — Biblioteka
**Warunek wstępny:** komplet CV 1–4 oraz zaliczenie jednej ze ścieżek na 4,0 (A — Coursera z potwierdzeniem, bez egzaminu; B — rozszerzony projekt i obrona; C — materiały W1–W4, egzamin i obrona). Dodatkowo wykonaj Bibliotekę i obroń ją indywidualnie. W ścieżce 5,0 CV i Biblioteka są obowiązkowe niezależnie od sposobu zaliczenia 4,0.

Frontend HTML/CSS/JS na GitHub Pages. Backend preferowany: Supabase Data API oraz PostgreSQL; alternatywnie równoważny REST backend w PHP, Javie albo Node.js po uzgodnieniu.
Model:
- authors: id, name
- books: id, title, publication_year, author_id (klucz obcy do authors)
Wymagane:
- CRUD autorów i książek przez formularze
- widok listy z nazwiskiem autora przy każdej książce
- filtrowanie/wyszukiwanie oraz walidacja danych
- async/await, obsługa loading i błędów API
- poprawny związek 1:N i integralność referencyjna
- uwierzytelnianie i polityki RLS to **zalecenia, nie wymagania na ocenę**; w ćwiczeniu używamy wyłącznie fikcyjnych danych i odrębnej bazy demonstracyjnej
- **nie udostępniaj** kluczy secret ani service_role w przeglądarce; do frontendu można stosować publiczny klucz publishable/anon; publiczny zapis pozwala obcym zmieniać rekordy
- README z opisem architektury i uruchomienia; działające demo
- zaliczenie jednej ze ścieżek na 4,0, CV 1–4 i pełna obrona Biblioteki (Coursera na 4,0 nie wymaga osobnej obrony)
Na obronie: prezentacja, wyjaśnienie przepływu HTTP/REST i relacji SQL, poprawianie błędów i modyfikacje kodu według decyzji prowadzącego, bez sztywnego limitu pytań lub zmian.

## Przykłady pytań na obronie
- Jak działa fetch i co oznacza asynchroniczność?
- Co robi textContent? Jak działa DOM?
- Jakie statusy HTTP zwraca API przy błędzie?
- Czym jest żądanie GET, POST, PATCH i DELETE?
- Na czym polega klucz obcy i relacja jeden-do-wielu?
- Czym różni się klucz publishable od secret w Supabase?
- Jak usunąć błąd w wywołaniu REST i jak sprawdzić odpowiedź serwera?
- (Pytanie dodatkowe, nieobowiązkowe) Czym jest RLS i jakie ryzyko niesie nieograniczony publiczny zapis?

## Co jest oceniane
3,0: kompletność czterech zadań CV, katalogi `zad1`–`zad4` w publicznym repozytorium GitHub (albo osobne repozytoria) i cztery zgłoszenia linków w Platonie. GitHub Pages i obrona nie są wymagane.
4,0 A: certyfikat albo screenshoty ukończenia zaakceptowanego kursu Coursera na własnym GitHubie; bez dodatkowego egzaminu i obrony.
4,0 B: działające rozszerzenie oraz pełna indywidualna obrona z pytaniami i modyfikacjami.
4,0 C: opanowanie dodatkowych materiałów prowadzącego, rozszerzony egzamin teoretyczny oraz pełna indywidualna obrona CV.
5,0: CV 1–4, ukończenie odpowiedniej ścieżki na 4,0, działająca Biblioteka z bazą danych i REST oraz pełna obrona Biblioteki.
