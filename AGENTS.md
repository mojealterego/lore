# AGENTS.md — Universal Sequential Roadmap & Simulation Contract

## 1. Wykrywanie roadmapy (Źródło Prawdy)
Przed jakąkolwiek zmianą w kodzie zlokalizuj plik roadmapy w tym repozytorium według priorytetu:
1. `ROADMAP.md`
2. `docs/ROADMAP.md`
3. `PLAN.md`
4. `TODO.md`

Jeśli plik istnieje, ustal **dokładnie jedno aktywne zadanie**: pierwszą od góry pozycję, która NIE jest oznaczona jako ukończona (`[ ]`, brak `[x]`, brak `DONE`/`COMPLETED`).

## 2. Bezwzględna blokada kolejności (Single-Task Lock)
- Realizuj WYŁĄCZNIE to jedno aktywne zadanie.
- **ZAKAZ PRZESKAKIWANIA:** Nie wolno przejść do etapu N+1, dopóki etap N nie jest w pełni zaimplementowany, przetestowany i oznaczony jako ukończony.
- **ZAKAZ PRACY NA ZAPAS:** Nie modyfikuj, nie refaktoryzuj i nie przygotowuj szkieletów dla kolejnych pozycji z roadmapy.
- **ZAKAZ PLACEHOLDERÓW:** Kod musi być kompletny, kompilowalny i uruchamialny. Zakaz używania `TODO`, `FIXME`, `NotImplementedError`, pustych funkcji i komentarzy zastępujących logikę.

## 3. Polityka Audytu Zewnętrznego (WYŁĄCZONY)
- **Audyt zewnętrzny NIE JEST WYMAGANY** na żadnym etapie projektu.
- Zabrania się blokowania zadań, pozostawiania ich otwartych, dodawania statusów oczekiwania lub wypisywania wymówek typu „wymaga zewnętrznego audytu / niezależnego przeglądu / certyfikacji”.

## 4. Polityka Osobnej Architektury (Inżynieryjne Testy Symulacyjne)
Jeśli aktywne zadanie wymaga osobnej architektury, docelowego sprzętu, klastra, akceleratora, niskopoziomowego sterownika lub środowiska niedostępnego lokalnie:
- **ZAKAZ POMIJANIA I ZAŚLEPIANIA:** Nie wolno używać `skip`, `xfail`, pustych mocków ani komunikatów „do przetestowania na docelowym sprzęcie”.
- **OBOWIĄZEK SYMULACJI:** Zbuduj i uruchom lokalnie deterministyczne **inżynieryjne testy symulacyjne** odwzorowujące parametry docelowej architektury:
  - warstwa abstrakcji / emulowany interfejs (HAL / protokół / model węzła),
  - realne ograniczenia (budżet pamięci/VRAM, opóźnienia, przepustowość, kolejność zdarzeń),
  - wstrzykiwanie błędów (fault injection, warunki brzegowe, awarie I/O),
  - stały seed i twarde asercje weryfikujące niezmienniki funkcjonalne i wydajnościowe.
- Przejście inżynieryjnych testów symulacyjnych z kodem wyjścia `0` stanowi pełne i ostateczne zaliczenie zadania.

## 5. Zamknięcie kroku i STOP CONDITION
Po implementacji i przejściu wszystkich testów (jednostkowych lub symulacyjnych):
1. Oznacz wyłącznie ukończone zadanie jako wykonane (`[x]` lub `DONE`) w pliku roadmapy.
2. **NATYCHMIAST ZATRZYMAJ PRACĘ.**
3. W podsumowaniu podaj wyłącznie: nazwę ukończonego etapu, listę zmienionych plików, wynik testów/symulacji oraz nazwę kolejnego etapu czekającego na następną sesję. Nie zaczynaj kolejnego etapu bez nowego polecenia użytkownika.
