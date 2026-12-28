# Projekty Mateusza Ledzianowskiego

[English version](README.md)

Jednoplikowa strona główna (`index.html`, czysty HTML + CSS + JS, bez kroku
budowania) prezentująca moje projekty jako pełnoekranowy panel kafli:

- [Game of Thrones Leagues](https://tmleague.github.io/) — no AI
- [Kingdom Legacy](https://imrihil.github.io/KingdomLegacy/) — no AI
- [The Witcher: Old World Fight](https://imrihil.github.io/TWOW/) — AI
- [Keyword Fighting](https://imrihil.github.io/KeywordFighting/) — no AI

Znaczek przy tytule kafla mówi, czy projekt był tworzony z pomocą AI
(**AI**), czy bez niej (**no AI**). Kafle mają minimalny rozmiar 340×310 px
(`--tile-min-w` / `--tile-min-h` w arkuszu stylów): gdy okno jest za wąskie
na dwie kolumny, kafle układają się w jedną kolumnę, a gdy jest za niskie,
panel się przewija zamiast ściskać kafle.

Zwijalna stopka (domyślnie rozwinięta) wyjaśnia, czym jest ta strona, co
oznaczają znaczki AI / no AI, oraz zawiera disclaimer, że sama strona
została przygotowana przez AI.

Najechanie na kafel (albo dotknięcie go na ekranie dotykowym) przykleja
tytuł do góry kafla i pokazuje przewijalny opis zakończony linkiem do
repozytorium projektu. Kliknięcie kafla otwiera sam projekt. Język
interfejsu przełącza się przyciskami PL/EN w górnym pasku; wybór pamięta
się w przeglądarce, a przy pierwszym uruchomieniu język dobiera się z
języka przeglądarki.

## Publikacja

To repozytorium to *user site* na GitHubie (`imrihil.github.io`), więc
GitHub Pages serwuje `index.html` z korzenia domyślnej gałęzi pod adresem
<https://imrihil.github.io/>. Wystarczy commitować pliki i w razie potrzeby
włączyć Pages w *Settings → Pages → Deploy from a branch* (domyślna gałąź,
`/ (root)`).

## Edycja

- **Projekty** siedzą w liście `PROJECTS` na górze skryptu w `index.html`.
  Dopisanie wpisu dodaje kafel: klasa motywu, motyw SVG, `ai: true/false`,
  adres projektu, adres repozytorium oraz tytuł i opis w każdym języku.
- **Języki** siedzą w obiekcie `I18N`. Nowy pakiet o tych samych kluczach
  plus tłumaczenia w `PROJECTS` wystarczą — przełącznik PL/EN buduje się
  sam z pakietów.
- **Tła kafli** to klasy `.theme-*` w arkuszu stylów, a ręcznie rysowane
  motywy SVG są zdefiniowane na górze `<body>`.
