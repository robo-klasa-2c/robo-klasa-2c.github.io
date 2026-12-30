# Klasa 2c – pomoce do nauki

Strona: https://robo-klasa-2c.github.io/

- `index.html` – strona główna (lista przedmiotów w tablicy `SUBJECTS` w skrypcie na dole pliku).
- `angielski/unit1/` – gra „Robo Space Mission” (`index.html`) i karty do druku (`karty-unit1.pdf`).
- `angielski/unit2/` – gra „Robo Family Mission” (Unit 2 „My family”: rodzina, drzewo rodziny `tree()`, karta Robo `robotCard()`, I've got / Have you got…?, zwierzęta; układanie zdań `genBuild` – pytania `kind: 'order'` –, typowe błędy `genFix`, list `genLetter`; film-lekcja „Robo Cinema” – sceny w tablicy `CINEMA`); ten sam silnik co Unit 1. Do druku: `karty-unit2.pdf` (plan, ściąga, ćwiczenia, próbny sprawdzian, odpowiedzi) i `wycinanki-unit2.pdf` (klocki ze słów w tych samych kolorach co w grze, rozetnij i przyklej, drzewo, karty).
- `matematyka/` – gra „Robo liczy” (m.in. planety Mnożenie do 30 – `genMul`, `groups()` –, Termometr – `genTemp`, `thermo()` – i Litr – `genLitre`, `jug()`, `tank()`; każde pytanie ma pole `en` – przycisk „EN” czyta je angielskim głosem i pokazuje tekst); `polski/` – gra „Robo i słowa” (z lekturą „Brzydkie kaczątko”); `informatyka/` – gra „Robo koduje” (kodowanie, wzory, bezpieczny internet, AI).
- `logika/` – gra „Robo myśli” (gry logiczne: co nie pasuje, wzory i pary, zagadki, sudoku 4×4, tor przeszkód ze strzałkami, memory – treści z bieżących tematów klasy).
- `obby/` – gra „Robo Obby”: platformówka tor przeszkód (canvas, bez bibliotek). 5 planet budowanych w `level1()`…`level5()` (wysokość 1 = dolny rząd), pytania z lekcji na flagach etapów (`genMath`, `genEn`, `genPl`), szafa z wyglądem postaci, zapis w `localStorage`.
- `robo3d/` – gra „Robo 3D”: tor przeszkód w 3D (three.js r160 w `wspolne/three-r160/`, licencja MIT, bez CDN). Plansze w `level1()` (`P(x, wierzch, z, szer, głęb)`; przód to −z), pytania jak w Robo Obby, monety i wygląd wspólne z Robo Obby (`robo-obby-2c`), gwiazdki w `robo-3d-2c`. Grafika: cienie, blask (bloom), niebo, chmury, lawa, drzewa i kryształy (dodatki three.js w `wspolne/three-r160/addons/`, importy przepisane na ścieżki względne); jakość „automatyczna / piękna / szybka” (`save.q`), automat mierzy FPS i przy < 38 przełącza na szybką. `window._r3d` służy do testów.
- `wspolne/` – wspólny silnik gier (`robo.js`) i wygląd (`robo.css`) dla gier z matematyki, polskiego, informatyki i logiki. Pytania typu `custom` wstawiają własną mini-grę (sudoku, labirynt, memory).

Statystyki (tylko dla właściciela, po zalogowaniu): https://robo-klasa-2c.goatcounter.com – anonimowy licznik bez ciasteczek. Każda strona ma w `<head>` skrypt GoatCounter i funkcję `roboTrack(nazwa)`; gry zapisują zdarzenia (start/koniec poziomu z gwiazdkami, flagi i meta w Robo Obby, zakupy w szafie, kliknięcia w materiały na stronie głównej). `roboPlayer(sekcja)` przy starcie gry wysyła raz na urządzenie „nowy gracz”, potem najwyżej raz dziennie „gracz wraca” (w przeglądarce zapisuje się tylko data). Nowa strona: skopiuj te 5 linii z `<head>` innej strony.

Nowy materiał: dodaj folder (np. `matematyka/dodawanie/`) i wpis w `SUBJECTS`.
Bez danych osobowych dzieci i nauczycieli; strony mają `noindex`.
