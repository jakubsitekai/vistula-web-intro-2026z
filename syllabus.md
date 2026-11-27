# Sylabus roboczy — Wprowadzenie do technologii internetowych
**Uczelnia:** Vistula  
**Semestr:** zimowy 2026/2027 (01.10.2026–12.02.2027)  
**Prowadzący:** Jakub Sitek  
**Wymiar:** 10 godzin dydaktycznych wykładu + 14 godzin dydaktycznych laboratorium.  
**Status:** plan dydaktyczny do wykorzystania przy prowadzeniu zajęć; formalny sylabus uczelni i regulamin mają pierwszeństwo.

## Cele
- Zrozumienie działania internetu i aplikacji webowych w modelu klient–serwer.
- Budowa statycznej i interaktywnej strony HTML/CSS/JavaScript.
- Poznanie DOM, JSON, asynchronicznego pobierania danych przez fetch i podstaw REST.
- Korzystanie z Git i GitHuba do wersjonowania i oddawania kodu; opcjonalna publikacja przez GitHub Pages.
- Poznanie podstaw backendu, baz danych i bezpieczeństwa aplikacji webowych.

## Efekty uczenia się
**Wiedza:** student opisuje HTTP/HTTPS, URL, HTML, CSS, JavaScript, DOM, JSON, REST, relacje w bazie danych oraz podstawowe ryzyka bezpieczeństwa.
**Umiejętności:** student tworzy stronę i zapisuje projekt na GitHubie (opcjonalnie publikuje go w GitHub Pages), wykorzystuje responsywny CSS, obsługuje zdarzenia i DOM, pobiera JSON przez fetch, rozpoznaje błędy w konsoli i narzędziach developerskich.
**Kompetencje:** student dokumentuje pracę w GitHub, wykorzystuje materiały techniczne i narzędzia AI krytycznie, potrafi wyjaśnić własne rozwiązania w zakresie wybranej ścieżki.

## Wykłady
1. W1 (2,5 h): Internet, WWW, DNS, URL, model klient–serwer, protokół HTTP/HTTPS, HTML5, Git i hosting.
2. W2 (2,5 h): CSS3 — kaskada, selektory, box model, Flexbox, Grid, responsywność i dostępność.
3. W3 (2,5 h): JavaScript — typy danych, funkcje, tablice, obiekty, zdarzenia, DOM, formularze.
4. W4 (2,5 h): JSON, Promise/async-await, fetch, REST, statusy HTTP, CORS, backend, SQL, Supabase, RLS i bezpieczne wykorzystanie AI.

## Laboratoria
1. L1 (2 h): CV HTML5, repozytorium GitHub (GitHub Pages dodatkowo, nieobowiązkowo).
2. L2 (2 h): CSS, układ responsywny CV.
3. L3 (2 h): JavaScript i interaktywne CV.
4. L4 (2 h): JSON, fetch, dynamiczne budowanie CV przez DOM; standardowy termin ukończenia pakietu podstawowego.
5. L5 (3 h): prezentacje indywidualne, konsultacje i poprawki.
6. L6 (3 h): prezentacje indywidualne, konsultacje i zakończenie oceniania.

## Warunki zaliczenia
**3,0:** zadania CV 1–4 w publicznym repozytorium GitHub, w katalogach `zad1`–`zad4` (lub w osobnych repozytoriach). W każdym zadaniu w Platonie można przesłać link do katalogu albo całego repozytorium. GitHub Pages i indywidualna obrona nie są wymagane. AI dopuszczalne.
**4,0:** trzy ścieżki: **A — Coursera:** ukończony zaakceptowany kurs i certyfikat lub screenshoty ukończenia zamieszczone na własnym GitHubie; **wystarcza to do uzyskania 4,0 bez egzaminu, obrony i obowiązku CV 1–4**. **B:** CV 1–4, rozszerzenie o formularz, walidację i localStorage oraz indywidualna obrona. **C:** CV 1–4, materiały W1–W4, szerszy egzamin teoretyczny i obrona. W ścieżkach B/C liczą się rzeczywiste umiejętności.
**5,0:** CV 1–4, zaliczenie jednej ze ścieżek na 4,0 (Coursera A bez obrony albo B/C z weryfikacją) oraz aplikacja Biblioteka autorzy–książki z bazą danych i REST API (preferowane GitHub Pages + Supabase). Wymagana jest pełna indywidualna obrona Biblioteki.
**3,5 / 4,5:** możliwe jako oceny pośrednie zależnie od stopnia realizacji wymagań i wykazanych umiejętności.
Nie trzeba kupować certyfikatu — screenshoty potwierdzające ukończenie kursu na GitHubie są akceptowane. Zakres kursu spoza rekomendowanej listy należy wcześniej zaakceptować z prowadzącym. Materiały W1–W4 dostępne na stronie kursu służą ścieżce C z szerszym egzaminem. Sonda GitHub Issues (#1) ma charakter organizacyjny.

## Konto GitHub
Rekomendowany login zgodny z Team Project: `vistula-team-project-123456` albo `vistula-team-project-123456-abc`, gdzie `123456` to przykładowy numer indeksu. To samo konto może służyć do obu przedmiotów. Nazwisko nie jest wymagane. Jeśli student nie chce ujawniać numeru indeksu publicznie, wiąże swoje istniejące konto z tożsamością uczelnianą prywatnie. Numer indeksu to potencjalna dana osobowa, nie metoda uwierzytelnienia.

## Termin i elastyczność
Zadania CV oddawane są do Platona za pomocą linków do katalogów `zad1`–`zad4` w repozytorium GitHub albo linków do całego repozytorium. Terminy: 29.11, 13.12, 20.12.2026 i 24.01.2027, godz. 23:59. W weekend 28–29.11 prowadzący jest dostępny online na laboratoriach, lecz ze względu na możliwe problemy z łącznością obecność studentów nie jest wymagana. Wykład jest dobrowolny i polecany do pytań i konsultacji. Po zaakceptowaniu czterech zadań ocena 3,0 z laboratorium i wykładu może zostać wpisana do USOS przed końcem semestru.

## Ocenianie praktyczne
W ścieżce CV sprawdzana jest kompletność i poprawność działania. Na 4,0 Coursera sprawdzane jest ukończenie zaakceptowanego kursu na podstawie certyfikatu lub screenshotów na GitHubie, bez dodatkowego egzaminu. W ścieżkach 4,0 B/C i na 5,0 sprawdza się wiedzę, kod i modyfikacje podczas obrony. Auth i RLS w Supabase są opcjonalne; nie publikuj kluczy secret/service_role. AI jest dozwolone.

## Literatura i materiały
- MDN Learn Web Development: https://developer.mozilla.org/en-US/docs/Learn_web_development
- freeCodeCamp: https://www.freecodecamp.org/learn/
- GitHub Pages: https://docs.github.com/en/pages
- JavaScript fetch: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- Supabase: https://supabase.com/docs
- Coursera — wybrane kursy: odsyłacze na stronie kursu.
