# Sprawdzian 2 — lekcje 10–17 — WERSJA A

**Przedmiot:** Aplikacje desktopowe (Python, Tkinter)
**Imię i nazwisko:** ___________________________________
**Klasa:** ___________  **Data:** ___________
**Czas:** 75 minut | **Punktacja:** ___ / 5

> Sprawdzian jest **praktyczny**: piszesz jeden program na komputerze.
> **Możesz korzystać** z własnych notatek, plików z lekcji, dokumentacji na docs.python.org i ściągawki na końcu arkusza.
> **Nie możesz korzystać** z asystentów AI, wyszukiwarek, innych stron ani pomocy innych osób.
> Plik zapisz jako `nazwisko_imie_A.py`. Po skończeniu pracy zostaw otwarty edytor i zgłoś się do oceny: nauczyciel sprawdzi program na Twoim komputerze.

**Jak liczymy punkty:** każdy etap to **1 punkt** i jest oceniany osobno. Jeśli coś nie działa, przejdź dalej, bo kolejny etap też da punkt. Po każdym etapie uruchom program. **Program, który nie uruchamia się z powodu błędu, traci punkty za etap z tym błędem**, więc zakomentuj (`#`) fragment, którego nie udało się naprawić.

---

# Aplikacja „Myjnia Lśniąca Felga”

Zbuduj aplikację do zamawiania mycia samochodu. Cena ma się liczyć **na żywo**, a formularz ma działać także z klawiatury.

## Etap 1 (1 pkt) — Układ okna

- Tytuł okna: `"Myjnia Lśniąca Felga — zamówienia"`, rozmiar `480x420`.
- Główne części okna ułóż przez `pack`:
  - **nagłówek** u góry, na całą szerokość: `tk.Frame` z tłem `"#0277bd"`, a w nim biały napis „Myjnia samochodowa Lśniąca Felga”,
  - **pasek statusu** na dole, na całą szerokość: `tk.Label` z tekstem „Gotowy”, szarym tłem `"#e0e0e0"`, tekst wyrównany do lewej (`anchor="w"`),
  - **ramka formularza** `ttk.Frame` (`padding=15`), która zajmuje całą pozostałą przestrzeń.
- W ramce formularza używaj **tylko `grid`**: etykiety w kolumnie 0, wyrównane **do prawej**; pola w kolumnie 1, rozciągnięte na całą szerokość komórki. Na razie dodaj etykiety i pola z Etapu 2.
- Pod polami dodaj **panel ceny**: `tk.Label` z jasnoniebieskim tłem `"#e1f5fe"` i pogrubioną czcionką, zajmujący **obie kolumny** i wypełniający całą komórkę.
- Okno ma być responsywne: po poszerzeniu okna **pola rosną, a etykiety nie**; po powiększeniu okna w pionie **rośnie panel ceny**.

## Etap 2 (1 pkt) — Pola z walidacją blokującą

Dodaj w kolejnych wierszach formularza:
- `Combobox` „Program mycia” z wartościami: Podstawowe, Standard, Premium. Użytkownik **nie może** wpisać własnego tekstu, na starcie wybrana jest pierwsza wartość.
- `Checkbutton` „Woskowanie (+15 zł do każdego mycia)” w kolumnie 1.
- Pole „Liczba myć” — da się wpisać **tylko cyfry**, najwyżej **2** znaki.
- Pole „Nr rejestracyjny” — da się wpisać **tylko litery i cyfry** (bez spacji i myślników), najwyżej **8** znaków.

Niedozwolony znak ma się **w ogóle nie pojawić** w polu (walidacja blokująca, `validate="key"`). Oba pola muszą dać się **całkowicie wyczyścić**.

## Etap 3 (1 pkt) — Cena na żywo

Ceny programów: Podstawowe **30 zł**, Standard **45 zł**, Premium **70 zł**. Woskowanie to **+15 zł do każdego mycia**.

Wzór: `(cena programu + ewentualnie 15) × liczba myć`.

- Panel ceny pokazuje np. `Do zapłaty: 255.00 zł` i zmienia się **od razu** po zmianie programu, woskowania albo liczby myć — bez klikania żadnego przycisku. Użyj `trace_add` na zmiennych kontrolnych.
- Gdy liczba myć jest pusta albo równa `0`, panel pokazuje `Do zapłaty: — (podaj liczbę myć)`, a w konsoli nie pojawia się żaden błąd.
- Taki sam tekst ma być widoczny zaraz po uruchomieniu programu.

## Etap 4 (1 pkt) — Zamówienie i klawiatura

- Dodaj przycisk **Zamów** pod panelem ceny, wyśrodkowany pod obiema kolumnami.
- Po kliknięciu **Zamów**:
  1. gdy liczba myć jest pusta albo równa `0` — pasek statusu: `Błąd: podaj liczbę myć (co najmniej 1).`,
  2. gdy numer rejestracyjny ma mniej niż **4** znaki — pasek statusu: `Błąd: numer rejestracyjny musi mieć co najmniej 4 znaki.`,
  3. w przeciwnym razie pasek statusu pokazuje podsumowanie, np. `Zamówienie: WA12345, Premium + wosk, myć: 3, 255.00 zł` (bez woskowania: `Premium`, bez „+ wosk”).
- Klawisz **Enter** naciśnięty w **dowolnym** miejscu okna działa tak samo jak kliknięcie **Zamów**. Nie kopiuj kodu z funkcji przycisku — „kliknij” przycisk z kodu.
- Klawisz **Esc** (w dowolnym miejscu okna) czyści formularz: pierwszy program, bez woskowania, puste pola, a pasek statusu pokazuje `Formularz wyczyszczony`. Panel ceny ma się zaktualizować sam.

## Etap 5 (1 pkt) — Szybki wybór

Pod przyciskiem **Zamów** dodaj ramkę z napisem „Szybki wybór:” i trzema przyciskami **obok siebie**:

| Przycisk | Program | Woskowanie | Liczba myć |
|---|---|---|---|
| Szybkie | Podstawowe | nie | 1 |
| Na błysk | Premium | tak | 1 |
| Flota | Standard | nie | 5 |

- Dane zestawów zapisz w **liście**, a przyciski utwórz w **pętli**. Wszystkie przyciski wywołują **jedną** funkcję `apply_preset(...)`, tylko z innymi argumentami.
- Kliknięcie przycisku ustawia program, woskowanie i liczbę myć, a pasek statusu pokazuje np. `Wybrano zestaw: Flota`. Cena aktualizuje się sama.

## ⭐ Zadanie dodatkowe (nieobowiązkowe, bez wpływu na ocenę)

Gdy kursor myszy **najedzie** na przycisk szybkiego wyboru, pasek statusu pokazuje jego opis, np. `Flota: program standard, 5 myć`. Gdy kursor **opuści** przycisk, pasek statusu wraca do `Gotowy`.

---

## Sprawdź przed zgłoszeniem

- [ ] Program uruchamia się bez błędów.
- [ ] Premium, z woskowaniem, 3 mycia: **255.00 zł**.
- [ ] Podstawowe, bez woskowania, 2 mycia: **60.00 zł**.
- [ ] Litera w polu „Liczba myć” w ogóle się nie pojawia, a pole da się wyczyścić do końca.
- [ ] Po poszerzeniu okna pola są szersze, a etykiety zostają tej samej szerokości.

---

## Ściągawka

| Co | Nazwy, które się przydadzą |
|---|---|
| `pack` | `side=`, `fill=`, `expand=`, `padx=`, `pady=` |
| `grid` | `row=`, `column=`, `sticky=` (`"e"`, `"w"`, `"ew"`, `"nsew"`), `columnspan=`, `padx=`, `pady=` |
| Responsywność | `kontener.grid_columnconfigure(nr, weight=...)`, `kontener.grid_rowconfigure(nr, weight=...)` |
| Walidacja | `root.register(funkcja)`, `"%P"`, `validate="key"`, `validatecommand=`, `.isdigit()`, `.isalnum()`, `len()` |
| Powiązane zmienne | `zmienna.trace_add("write", funkcja)`, `def funkcja(*args):` |
| Zdarzenia | `widżet.bind(...)`, `root.bind_all(...)`, `"<Return>"`, `"<Escape>"`, `"<Enter>"`, `"<Leave>"`, `def funkcja(event):`, `przycisk.invoke()` |
| Wiele przycisków | `from functools import partial`, `partial(funkcja, argument1, argument2, ...)` |
| Inne | `ttk.Combobox(values=..., state=...)`, `.current()`, `tk.BooleanVar()`, `.config(text=...)`, f-string `{x:.2f}` |
