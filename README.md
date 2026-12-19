# Sterowanie taśmociągiem – TIA Portal V21 / S7-1200

Projekt programu PLC sterującego taśmociągiem produkcyjnym, napisany w **TIA Portal V21** dla sterownika **SIMATIC S7-1200 (CPU 1214C DC/DC/DC)**. Logika procesu powstała najpierw w języku **drabinkowym (LAD)**, a następnie została przepisana na **tekstowy SCL** – wersja SCL jest wersją główną, rozwijaną i testowaną, a bloki LAD pozostały w projekcie jako archiwum do porównania.

Program realizuje sekwencję startu z ostrzeżeniem, zliczanie sztuk w partii, obsługę wyłącznika awaryjnego z kwitowaniem, kontrolę zacięcia taśmy i statystyki produkcji. Logika jest podzielona na bloki wielokrotnego użytku (FB/FC). Układ obsługiwany jest z pulpitu (przyciski fizyczne) oraz z **panelu operatorskiego HMI KTP700 Basic PN (WinCC)**. Całość została **uruchomiona i przetestowana w symulatorach S7-PLCSIM V21 i WinCC RT Simulator**.

**Aktualna wersja: 1.1** – zmiany opisane w sekcji [Historia zmian](#historia-zmian).

---

## Funkcje

- **Sekwencja startu** – po wciśnięciu Start lampka ostrzegawcza świeci przez 5 s, dopiero potem rusza silnik taśmy.
- **Start/Stop z podtrzymaniem** – układ pracuje po puszczeniu przycisku Start, Stop zatrzymuje go w dowolnym momencie.
- **Start i kwitowanie na zboczu narastającym** – przytrzymany lub „zawieszony” przycisk Start nie uruchomi taśmy ponownie po zatrzymaniu, a przytrzymany Kwituj nie kasuje kolejnych alarmów.
- **Przycisk Stop jako styk NC (fail-safe)** – przerwany przewód lub uszkodzony przycisk działa jak wciśnięty Stop: taśma staje i nie da się jej uruchomić.
- **Licznik partii** – zliczanie sztuk z czujnika (tylko przy pracującym silniku), automatyczne zatrzymanie po osiągnięciu zadanej liczby sztuk; reset licznika możliwy tylko przy zatrzymanej taśmie.
- **Ustawienia z panelu operatorskiego** – liczba sztuk w partii (1–100) i czas nadzoru zacięcia (5–600 s) zmieniane z HMI, zapamiętywane po zaniku zasilania (Retain), walidowane na panelu i w sterowniku.
- **Wyłącznik awaryjny (E-Stop)** – natychmiastowe zatrzymanie, blokada ponownego startu do czasu odblokowania grzybka i skwitowania alarmu.
- **Kontrola zacięcia taśmy** – brak nowej sztuki przez ustawiony czas (domyślnie 15 s) podczas pracy silnika powoduje alarm i zatrzymanie. Wykrywanie na **zboczu narastającym**, dzięki czemu alarm działa również przy sztuce zaklinowanej przed czujnikiem.
- **Statystyki produkcji** – liczba wszystkich sztuk, liczba zakończonych partii i czas pracy silnika (motogodziny), zachowywane po zaniku zasilania, zerowane z panelu; osobny ekran HMI.
- **Sygnalizacja stanu** – trzy lampki z rozróżnieniem stanów (światło ciągłe / miganie z zegara systemowego CPU).
- **Zasada „żadnego samoczynnego startu”** – po każdym zatrzymaniu ponowne uruchomienie wymaga świadomego, nowego wciśnięcia Start.

---

## Struktura programu

```
Main [OB1]
 ├─ Network 1: FC_Przyciski_SCL                    – obsługa przycisków (pulpit OR HMI, Stop NC)
 ├─ Network 2: FB_Tasma_SCL (DB_Tasma1_SCL)        – logika procesu
 │     0. Zbocza przycisków Start i Kwituj
 │     1. Awaria – zapamiętanie zadziałania E-Stop
 │     2. Kontrola zacięcia – wykrycie nowej sztuki (zbocze narastające)
 │     3. Kontrola zacięcia – nadzór czasu między sztukami (TON, 5–600 s)
 │     4. Kontrola zacięcia – zapamiętanie alarmu
 │     5. Rozruch układu – Start/Stop z podtrzymaniem
 │     6. Opóźniony start silnika (TON 5 s)
 │     7. Licznik sztuk – zakończenie partii (CTU, 1–100 szt.)
 ├─ Network 3: FC_Sygnalizacja_SCL                 – sygnalizacja
 │     • Lampka 1 – rozruch / praca silnika
 │     • Lampka 2 – partia zakończona
 │     • Lampka 3 – wspólna lampka alarmowa (E-Stop, zacięcie)
 └─ Network 4: FB_Statystyki_SCL (DB_Statystyki_SCL) – statystyki produkcji
       • sztuki razem, partie razem, czas pracy silnika [s] (Retain)
       • przeliczenie czasu na godziny i minuty dla panelu
```

| Blok | Typ | Rola | Kod źródłowy |
|---|---|---|---|
| `Main [OB1]` | OB | Program główny – tylko wywołania bloków i przypisanie wejść/wyjść | `docs/Program_Tasmociag.pdf` |
| `FC_Przyciski_SCL` | FC (SCL) | Sumowanie sygnałów sterujących z pulpitu i panelu HMI (Start/Stop/Kwituj/Reset) | [`src/FC_Przyciski_SCL.scl`](src/FC_Przyciski_SCL.scl) |
| `FB_Tasma_SCL` | FB (SCL) | Logika procesu z pamięcią (podtrzymania, zbocza, timery i licznik jako multi-instancje) | [`src/FB_Tasma_SCL.scl`](src/FB_Tasma_SCL.scl) |
| `DB_Tasma1_SCL` | Instance DB | Dane instancji FB_Tasma_SCL dla taśmy nr 1 | – |
| `FC_Sygnalizacja_SCL` | FC (SCL) | Sygnalizacja bez pamięci – stan lampek wyliczany w każdym cyklu | [`src/FC_Sygnalizacja_SCL.scl`](src/FC_Sygnalizacja_SCL.scl) |
| `FB_Statystyki_SCL` | FB (SCL) | Zliczanie sztuk i partii na zboczach, sumowanie czasu pracy silnika z taktu 1 Hz, zerowanie z panelu | [`src/FB_Statystyki_SCL.scl`](src/FB_Statystyki_SCL.scl) |
| `DB_Statystyki_SCL` | Instance DB | Dane instancji FB_Statystyki_SCL – liczniki z atrybutem Retain | – |
| `DB_Ustawienia` | Global DB | Parametry procesu ustawiane z HMI (Retain): `Sztuk_W_Partii`, `Czas_Zaciecia_s` | [`src/DB_Ustawienia.db`](src/DB_Ustawienia.db) |
| `FC_Przyciski`, `FB_Tasma`, `FC_Sygnalizacja` | FC / FB (LAD) | Pierwotna wersja w języku drabinkowym – **archiwalna**, nie jest wywoływana w OB1 | `docs/Program_Tasmociag.pdf` |

Podział odpowiedzialności (wejścia → logika → wyjścia): **FC_Przyciski przygotowuje sygnały sterujące**, **FB_Tasma wyznacza stan procesu** (bity Rozruch, Partia_Gotowa, Awaria, Alarm_Zaciecie), a **FC_Sygnalizacja decyduje, jak go pokazać**. Każde wyjście fizyczne i każdy bit stanu jest przypisywany w dokładnie jednym miejscu programu.

Dzięki parametryzacji przez interfejs bloku FB_Tasma_SCL można użyć dla kolejnych taśm – wystarczy kolejne wywołanie z nową instancją DB.

---

## Wejścia i wyjścia

Nazwy zmiennych odpowiadają oznaczeniom elementów na schemacie elektrycznym: **S** – przycisk/łącznik, **B** – czujnik, **M** – silnik, **H** – lampka.

### Wejścia

| Adres | Zmienna | Opis |
|---|---|---|
| %I0.0 | `S1_Start` | Przycisk Start, zielony, styk NO |
| %I0.1 | `S2_Stop` | Przycisk Stop, czerwony, **styk NC** (1 = zwolniony, 0 = wciśnięty / przerwany obwód) |
| %I0.2 | `B1_Sztuka` | Czujnik optyczny obecności sztuki na końcu taśmy, PNP |
| %I0.3 | `S5_Reset_Licznika` | Reset licznika partii, styk NO |
| %I0.4 | `S3_E_STOP_OK` | Wyłącznik awaryjny (grzybek), **styk NC** (1 = odblokowany, 0 = wciśnięty / przerwany obwód) |
| %I0.5 | `S4_Kwituj` | Kwitowanie alarmów, styk NO |

### Wyjścia

| Adres | Zmienna | Opis |
|---|---|---|
| %Q0.0 | `H1_Lampka_Praca` | Lampka 1: ciągła – rozruch, miganie – praca silnika |
| %Q0.1 | `M1_Silnik_Tasma` | Stycznik silnika taśmy (przez przekaźnik pośredniczący) |
| %Q0.2 | `H2_Lampka_Partia` | Lampka 2: miganie – partia zakończona |
| %Q0.4 | `H3_Lampka_Awaria` | Lampka 3 (alarmowa): ciągła – E-Stop wciśnięty, miganie – alarm oczekuje na kwitowanie |

Miganie realizowane z bajtu zegarowego CPU (Clock memory, `MB100`): 1 Hz – praca, 2 Hz – partia / alarm.

Pełna lista zmiennych z komentarzami: [`docs/PLC_tags.xlsx`](docs/PLC_tags.xlsx).

---

## Panel operatorski HMI (WinCC)

Panel **KTP700 Basic PN** połączony ze sterownikiem przez PROFINET (HMI_Connection_1).

**Ekran „Praca”:**
- przyciski **START / STOP / KWITUJ / RESET** (przyciski chwilowe: *Press → SetBit*, *Release → ResetBit*),
- lampki **PRACA / AWARIA / PARTIA** (animacja koloru tła na podstawie wyjść Q),
- pole I/O **Liczba sztuk: x / cel partii** (tryb Output, cel z `DB_Ustawienia`),
- sekcja **USTAWIENIA**: pola I/O (Input/Output) *Sztuk w partii (1–100)* i *Czas zacięcia [s] (5–600 s)*.

**Ekran „Statystyki”** (przełączanie ekranów listą w górnym pasku – element wspólnego szablonu Template_1, przypisanego do obu ekranów):
- Sztuki razem, Partie razem, Czas pracy silnika `h` / `min` (pola I/O w trybie Output, minuty z zerami wiodącymi),
- przycisk **ZERUJ STATYSTYKI** (*Press → SetBit*, *Release → ResetBit* `HMI_Zeruj_Stat`).

**Ustawienia procesu (`DB_Ustawienia`, Global DB, Retain, dostęp symboliczny):**

| Zmienna | Typ | Domyślnie | Zakres | Opis |
|---|---|---|---|---|
| `Sztuk_W_Partii` | Int | 10 | 1–100 | Docelowa liczba sztuk w partii |
| `Czas_Zaciecia_s` | Int | 15 | 5–600 | Czas nadzoru zacięcia w sekundach |

Walidacja w dwóch warstwach:
1. **Panel HMI** – limity tagów (*Range: Upper 2 / Lower 2*); wartość spoza zakresu jest odrzucana z komunikatem systemowym.
2. **Sterownik** – FB_Tasma_SCL ogranicza wejścia funkcją `LIMIT`, bo blok nie może zakładać, że wartość zawsze przyjdzie z panelu.

Dolna granica czasu zacięcia wynosi 5 s, a nie 1 s: przy bardzo krótkim czasie alarm zadziałałby tuż po ruszeniu silnika, zanim pierwsza sztuka zdąży dojechać do czujnika.

**Bity sterujące z HMI (pamięć, MB30):**

| Adres | Zmienna | Opis |
|---|---|---|
| %M30.0 | `HMI_Start` | Start z panelu |
| %M30.1 | `HMI_Stop` | Stop z panelu |
| %M30.2 | `HMI_Kwituj` | Kwitowanie z panelu |
| %M30.3 | `HMI_Reset` | Reset licznika z panelu |
| %M30.4–%M30.7 | `Start/Stop/Kwituj/Reset_Zbiorczy` | Wyjścia FC_Przyciski (pulpit OR HMI) → wejścia FB_Tasma |
| %M31.0 | `HMI_Zeruj_Stat` | Zerowanie statystyk z panelu |

Wyłącznik awaryjny **nie jest obsługiwany z panelu** – funkcja bezpieczeństwa wymaga fizycznego przycisku.

Przyciski HMI zapisują bity pamięci (%M), a nie wejścia (%I) – wejścia procesowe są w każdym cyklu nadpisywane obrazem wejść, więc zapis z panelu nie miałby efektu.

---

## Wersja SCL (Structured Control Language)

Logika wszystkich bloków została przepisana z LAD na **SCL** – język tekstowy zgodny z IEC 61131-3 (Structured Text). Pełne źródła znajdują się w katalogu [`src/`](src/) (wyeksportowane z TIA Portal poleceniem *Generate source from blocks*). Poniżej najważniejszy blok.

**FB_Tasma_SCL** (fragment – pełny kod w [`src/FB_Tasma_SCL.scl`](src/FB_Tasma_SCL.scl)):

```pascal
// N0 - Zbocza przycisków (ochrona przed zawieszonym przyciskiem / samoczynnym restartem)
#Start_Zbocze := #Start AND NOT #Start_Pam;
#Start_Pam := #Start;
#Kwituj_Zbocze := #Kwituj AND NOT #Kwituj_Pam;
#Kwituj_Pam := #Kwituj;

// N1 - Awaria - zapamiętanie zadziałania wyłącznika awaryjnego
#Awaria := NOT #E_STOP_OK OR (#Awaria AND NOT #Kwituj_Zbocze);

// N2 - Kontrola zacięcia - wykrycie nowej sztuki (zbocze narastające)
#Nowa_Sztuka := #Czujnik AND NOT #Czujnik_Pam;
#Czujnik_Pam := #Czujnik;

// N3 - Kontrola zacięcia - nadzór czasu między sztukami (5..600 s)
#Czas_s_Ogr := LIMIT(MN := 5, IN := #Czas_Zaciecia_s, MX := 600);
#Timer_Zaciecie(IN := #Silnik AND NOT #Nowa_Sztuka,
                PT := DINT_TO_TIME(INT_TO_DINT(#Czas_s_Ogr) * 1000));

// N4 - Kontrola zacięcia - zapamiętanie alarmu zacięcia
#Alarm_Zaciecie := #Timer_Zaciecie.Q OR (#Alarm_Zaciecie AND NOT #Kwituj_Zbocze);

// N5 - Rozruch układu - Start/Stop z podtrzymaniem
#Rozruch := (#Start_Zbocze OR #Rozruch)
            AND NOT #Stop
            AND NOT #Partia_Gotowa
            AND NOT #Awaria
            AND NOT #Alarm_Zaciecie;

// N6 - Opóźniony start silnika taśmy (5 s)
#Timer_Rozruch(IN := #Rozruch,
               PT := T#5s,
               Q  => #Silnik);

// N7 - Licznik sztuk - zakończenie partii (1..100 szt.), reset tylko przy zatrzymanej taśmie
#Sztuk_Ogr := LIMIT(MN := 1, IN := #Sztuk_W_Partii, MX := 100);
#Licznik_Sztuk(CU := #Nowa_Sztuka AND #Silnik,
               R  := #Reset AND NOT #Rozruch,
               PV := #Sztuk_Ogr,
               Q  => #Partia_Gotowa,
               CV => #Liczba_Sztuk);
```

**FC_Przyciski_SCL** – Stop jest stykiem NC, więc w programie odwracany przez `NOT`:

```pascal
#Start  := #PB_Start OR #HMI_Start;
#Stop   := NOT #PB_Stop OR #HMI_Stop;    // S2_Stop NC: 0 = wciśnięty lub przerwany obwód
#Kwituj := #PB_Kwituj OR #HMI_Kwituj;
#Reset  := #PB_Reset OR #HMI_Reset;
```

Nazwy z prefiksem `#PB_` to parametry interfejsu bloku; globalne zmienne `S1_Start`, `S2_Stop`, `S4_Kwituj`, `S5_Reset_Licznika` są do nich przypisywane dopiero przy wywołaniu w OB1.

FC_Sygnalizacja jest blokiem FC, bo nie potrzebuje pamięci – stan lampek wynika wyłącznie z bieżących wejść (odpowiednik metody statycznej). FB_Tasma musi być blokiem FB, ponieważ podtrzymania, timery, licznik i pamięci zboczy muszą przetrwać między cyklami (instancja DB ≈ obiekt, sekcja Static ≈ pola obiektu).

### LAD → SCL – odpowiedniki

| LAD | SCL |
|---|---|
| Styk NO `-\| \|-` | `#Zmienna` |
| Styk NC `-\|/\|-` | `NOT #Zmienna` |
| Połączenie szeregowe / równoległe | `AND` / `OR` |
| Cewka `-( )-` | przypisanie `:=` |
| Podtrzymanie (gałąź równoległa) | `(#Start_Zbocze OR #Rozruch) AND NOT ...` |
| Styk P (zbocze) z bitem pamięci | `#Czujnik AND NOT #Czujnik_Pam;` + `#Czujnik_Pam := #Czujnik;` |
| Box TON / CTU | wywołanie multi-instancji z parametrami `:=` (wejścia) i `=>` (wyjścia) |

### Wnioski z przepisania na SCL

1. **`IF` bez `ELSE` działa jak SET.** Przypisanie wewnątrz `IF` wykonuje się tylko przy spełnionym warunku – zmienna zachowuje potem ostatnią wartość. W pierwszej wersji alarm zacięcia zapisany w `IF #Timer_Zaciecie.Q THEN ...` nie dawał się skwitować. Odpowiednikiem cewki z LAD jest zwykłe przypisanie wyrażenia logicznego, bez `IF`.
2. **Priorytet operatorów.** `AND` wiąże silniej niż `OR`: zapis `#Start OR #Rozruch AND NOT #Stop ...` oznacza `#Start OR (#Rozruch AND ...)` – wciśnięty Start omijałby wszystkie warunki zatrzymania. Poprawka: nawias `(#Start OR #Rozruch)`.
3. **Styki NC to `NOT`.** Pominięcie `NOT` przy `Awaria` i `Alarm_Zaciecie` odwraca sens warunku – taśma mogłaby ruszyć tylko przy aktywnym alarmie.
4. **Wykluczające się warunki w gałęziach.** W lampce H1 bez `NOT #Silnik` w górnej gałęzi bit `Rozruch` (aktywny przez całą pracę) trzymałby lampkę zapaloną na stałe i miganie z dolnej gałęzi nie byłoby widoczne.
5. **Kolejność instrukcji przy zboczu.** Najpierw porównanie z pamięcią, dopiero potem zapamiętanie stanu – zamiana linii daje zbocze, które nigdy nie wystąpi.
6. **Podwójne przypisanie lampki H3 (wykryte przy podpinaniu bloku SCL).** W wywołaniu FB_Tasma w OB1 wyjście `Awaria` było podpięte do `H3_Lampka_Awaria` (%Q0.4), którą steruje też FC_Sygnalizacja, a bit `Awaria` (%M0.2) czytany przez FC_Sygnalizacja nie był nigdzie zapisywany. Poprawka: `Awaria → %M0.2`, lampką H3 steruje wyłącznie FC_Sygnalizacja.
7. **Błędne podpięcie przy podmianie bloku.** Po wstawieniu FB_Tasma_SCL do OB1 wejścia Start/Stop/Reset/Kwituj podpięto pod bity panelu (`HMI_...`) zamiast pod sygnały zbiorcze (`..._Zbiorczy`). Objaw: z panelu wszystko działało, z pulpitu (PLCSIM) `Start_Zbiorczy` = 1, ale rozruch nie ruszał. Diagnoza tabelą obserwacji – śledzenie sygnału od wejścia %I przez FC_Przyciski_SCL do wejścia FB. Wniosek: przy podmianie bloku sprawdzić każde podpięcie i testować wszystkie źródła sygnału (pulpit i panel), nie tylko jedno.
8. **Przepełnienie Int przy przeliczaniu czasu.** Czas zacięcia w sekundach (Int) trzeba zamienić na Time (milisekundy, 32 bity). Mnożenie w Int: 600 s × 1000 = 600 000 > 32 767 – wynik się „przekręca” i timer dostaje błędny, krótszy czas, a program kompiluje się bez błędu. Poprawka: najpierw `INT_TO_DINT`, potem mnożenie i `DINT_TO_TIME`.
9. **Nigdy nie używać surowej wartości od operatora.** Zero lub liczba ujemna w PV licznika oznacza partię „gotową” przed startem, a zbyt krótki czas zacięcia – alarm zaraz po rozruchu. Każda wartość z zewnątrz przechodzi przez `LIMIT` do zmiennej Temp, a dopiero ta trafia do timera i licznika.
10. **Ustawienia wracały do wartości domyślnych po zaniku zasilania.** Test wyłączenia CPU pokazał, że statystyki przetrwały, ale liczba sztuk i czas zacięcia wracały do 10 i 15. Przyczyna: w `DB_Ustawienia` nie był zaznaczony atrybut **Retain** – zmienna bez Retain po restarcie dostaje wartość startową (*Start value*). Wniosek: *Start value* to wartość na pierwsze uruchomienie, a *Retain* decyduje, czy wartość zmieniona później przetrwa wyłączenie zasilania. Każdy parametr ustawiany przez operatora powinien być Retain.
11. **Typowe pułapki symulacji:**
    - CPU w trybie STOP po wgraniu (w oknie Download ustawione *No action* zamiast *Start module*) – program nie działa, lampki nie reagują;
    - *Start simulation* niedostępne, gdy TIA jest w trybie online – kolejność: offline → symulacja → wgranie → online;
    - **wejścia NC w symulacji trzeba ustawić na TRUE** (`S2_Stop` I0.1 i `S3_E_STOP_OK` I0.4 w tabeli SIM) – w PLCSIM wszystkie wejścia startują od 0, co dla styku NC oznacza „wciśnięty / przerwany obwód”, więc Stop i Awaria są aktywne i start jest zablokowany;
    - wejść i bitów wyliczanych w programie nie da się trwale zmienić z tabeli obserwacji – program nadpisuje je w każdym cyklu; wejścia ustawia się w tabeli SIM w PLCSIM.

---

## Statystyki produkcji (FB_Statystyki_SCL)

| Zmienna (Static, Retain) | Typ | Jak liczona |
|---|---|---|
| `Sztuki_Razem` | DInt | +1 na zboczu narastającym czujnika, tylko przy pracującym silniku |
| `Partie_Razem` | DInt | +1 na zboczu narastającym `Partia_Gotowa` |
| `Czas_Pracy_s` | DInt | +1 na zboczu bitu zegarowego 1 Hz (Clock memory), tylko przy pracującym silniku |

Wyjścia dla panelu: `Godziny := Czas_Pracy_s / 3600` (DInt) oraz `Minuty := DINT_TO_INT((Czas_Pracy_s MOD 3600) / 60)`. Zerowanie wejściem `Zeruj` wykonywane jest przed przeliczeniem, dzięki czemu panel pokazuje 0 w tym samym cyklu.

Pamięć zbocza `Partia_Pam` jest zmienną **Retain**: gdyby po zaniku zasilania przy zakończonej partii wróciła do 0, pierwsze wykonanie bloku uznałoby trwającą partię za nową i `Partie_Razem` wzrosłoby drugi raz.

**Dobór typów:** liczniki jako **DInt** – Int (max 32 767) przepełniłby się po kilku miesiącach produkcji; godziny jako DInt (Int wystarczyłby tylko na ok. 3,7 roku pracy ciągłej); minuty jako Int (zakres 0–59).

**`IF` – kiedy tak, a kiedy nie:** w logice taśmy i sygnalizacji stany są wyliczane przypisaniem wyrażenia logicznego (odpowiednik cewki), bo `IF` bez `ELSE` działa jak SET. W statystykach `IF` jest właściwy – zliczanie to **zdarzenie**: licznik ma wzrosnąć o 1 tylko w cyklu wystąpienia zbocza, a w pozostałych cyklach zachować wartość.

---

## Obsługa dla operatora

| Lampka | Stan | Znaczenie | Działanie |
|---|---|---|---|
| H1 | ciągła | rozruch – taśma ruszy za chwilę | odsunąć się od taśmy |
| H1 | miga | taśma pracuje | – |
| H2 | miga | partia zakończona | Reset licznika → Start |
| H3 | ciągła | E-Stop wciśnięty | odblokować grzybek |
| H3 | miga | alarm czeka na skwitowanie (E-Stop lub zacięcie) | usunąć przyczynę → Kwituj → Start |

---

## Uruchomienie i testy w S7-PLCSIM V21

Program został wgrany do symulowanego CPU 1214C i przetestowany przy użyciu **tabeli SIM w S7-PLCSIM V21** (ustawianie wejść I0.0–I0.5, obserwacja wyjść), **monitoringu online w TIA Portal** (stan zmiennych w bloku FB_Tasma_SCL) oraz **tabeli obserwacji** (Watch table).

> W symulacji wejścia NC (`S2_Stop` I0.1 i `S3_E_STOP_OK` I0.4) muszą być ustawione na **TRUE** – odpowiada to zwolnionemu przyciskowi Stop i odblokowanemu grzybkowi.

### Scenariusze testowe

| # | Test | Oczekiwany wynik | Wynik |
|---|---|---|---|
| 1 | Start symulacji (wejścia NC = 0), potem S3 = 1 i S2 = 1 | Awaria zapamiętana, start zablokowany do czasu skwitowania | ✅ |
| 2 | Kwitowanie + impuls Start | Lampka H1 ciągła 5 s, potem silnik Q0.1 i miganie H1 | ✅ |
| 3 | Puszczenie przycisku Start | Układ pracuje dalej (podtrzymanie bitu Rozruch) | ✅ |
| 4 | Impuls Stop (S2 = 0) | Natychmiastowe zatrzymanie silnika | ✅ |
| 5 | 10 impulsów czujnika B1_Sztuka | Partia_Gotowa = 1, zatrzymanie taśmy, miganie H2 | ✅ |
| 6 | Start przy zakończonej partii | Brak startu do czasu resetu licznika | ✅ |
| 7 | Reset licznika + Start | Licznik = 0, nowa partia | ✅ |
| 8 | Praca bez nowej sztuki przez 15 s | Alarm_Zaciecie = 1, zatrzymanie, miganie H3 | ✅ |
| 9 | Nowa sztuka w trakcie odliczania | Timer nadzoru zeruje się i liczy od nowa | ✅ |
| 10 | Kwitowanie alarmu zacięcia + Start | Alarm skasowany, ponowny start taśmy | ✅ |
| 11 | Start / Stop / Kwituj / Reset z panelu HMI | Takie same reakcje jak z pulpitu | ✅ |
| 12 | Liczba sztuk na panelu | Aktualizacja na żywo, 10/10 → lampka PARTIA | ✅ |
| 13 | Lampki na panelu | Miganie zgodne z wyjściami sterownika | ✅ |
| 14 | Testy 1–13 dla wersji SCL | Zachowanie identyczne jak w wersji LAD | ✅ |
| 15 | Zmiana liczby sztuk w partii z HMI na 3 | Partia zakończona po 3 sztukach, panel pokazuje „x / 3” | ✅ |
| 16 | Zmiana czasu zacięcia z HMI na 5 s | Alarm zacięcia po 5 s bez nowej sztuki | ✅ |
| 17 | Wpisanie na panelu liczby sztuk spoza 1–100 | Panel odrzuca wartość: „Valid range [1 - 100]” | ✅ |
| 18 | Wpisanie na panelu czasu zacięcia spoza 5–600 | Panel odrzuca wartość: „Valid range [5 - 600]” | ✅ |
| 19 | Liczba sztuk spoza zakresu wpisana z tabeli obserwacji (z pominięciem panelu) | Blok ogranicza ją funkcją LIMIT (np. −5 → 1) | ✅ |
| 20 | Czas zacięcia spoza zakresu wpisany z tabeli obserwacji (np. 2) | Blok ogranicza go funkcją LIMIT do 5 s | ✅ |
| 21 | Start i 5 impulsów czujnika | Sztuki razem = 5 | ✅ |
| 22 | Impulsy czujnika przy zatrzymanej taśmie | Sztuki razem nie rośnie | ✅ |
| 23 | Zakończenie partii | Partie razem +1 (jednorazowo, na zboczu) | ✅ |
| 24 | Praca taśmy ok. 2 min | Czas pracy 0 h 02 min | ✅ |
| 25 | Postój taśmy | Czas pracy nie rośnie | ✅ |
| 26 | ZERUJ STATYSTYKI z panelu | Wszystkie liczniki = 0, dalsze zliczanie od 0 | ✅ |
| 27 | Wyłączenie i ponowne włączenie CPU w PLCSIM | Statystyki zachowane (Retain) | ✅ |
| 28 | Zmiana ustawień z panelu (np. 7 szt., 20 s), wyłączenie i włączenie CPU | Ustawienia zachowane (Retain w DB_Ustawienia) | ✅ |
| 29 | Przerwany obwód Stop (S2 = 0 na stałe) i impuls Start | Stop_Zbiorczy = 1, taśma nie rusza (fail-safe) | ✅ |
| 30 | Start przytrzymany na stałe, Stop, zwolnienie Stop | Taśma **nie** rusza ponownie – potrzebne nowe wciśnięcie Start | ✅ |
| 31 | Kwituj przytrzymany na stałe, E-Stop wciśnięty i odblokowany | Awaria pozostaje do kolejnego wciśnięcia Kwituj | ✅ |
| 32 | Reset licznika w trakcie pracy taśmy | Reset ignorowany, licznik liczy dalej | ✅ |

### Wnioski z uruchomienia – znaleziony i poprawiony błąd

**Objaw:** po 15 s bez nowej sztuki taśma zatrzymywała się, ale alarm zacięcia nie był zapamiętywany – lampka H3 nie sygnalizowała przyczyny postoju.

**Diagnoza (monitoring online):** zmienna `Alarm_Zaciecie` była przypisywana w **dwóch sieciach** – cewką na wyjściu timera w Network 3 oraz w gałęzi zapamiętania alarmu w Network 4. Przebieg w kolejnych cyklach:

1. Timer kończy odliczanie → `Alarm_Zaciecie = 1`, Network 5 zrywa podtrzymanie Rozruch.
2. Silnik się zatrzymuje → timer się zeruje → wyjście Q timera = 0.
3. Cewka w Network 3 wpisuje `Alarm_Zaciecie = 0` i kasuje stan zapamiętany w Network 4.

Alarm trwał więc tylko jeden cykl sterownika.

**Poprawka:** usunięto cewkę z Network 3. Network 4 korzysta bezpośrednio z `#Timer_Zaciecie.Q`, a `Alarm_Zaciecie` jest przypisywany wyłącznie w jednym miejscu (podtrzymanie kasowane przyciskiem Kwituj). Po ponownym wgraniu programu test nr 8 i 10 przechodzi poprawnie.

### Wnioski z uruchomienia panelu HMI

Diagnostyka prowadzona tabelą obserwacji (Watch table) w TIA Portal – sprawdzanie sygnału bit po bicie od panelu do bloku FB.

1. **Konflikt adresów pamięci.** Pierwotnie bity HMI miały adresy %M10.x, które nakładały się na zmienną `Czas_Rozruchu` (%MD10 = bajty MB10–MB13). Przeniesiono je na wolny bajt MB30.
2. **Zmienne globalne wewnątrz FC.** W FC_Przyciski początkowo użyto zmiennych globalnych zamiast parametrów interfejsu (#). Wyjście bloku nadpisywało zapisany wynik – podwójne przypisanie w nowej formie. Poprawka: w blokach wyłącznie zmienne z interfejsu, zmienne globalne tylko przy wywołaniu w OB1.
3. **Niepodpięte wyjścia nowej warstwy.** Po dodaniu FC_Przyciski wejścia FB_Tasma nadal były podłączone bezpośrednio do przycisków pulpitu – start z pulpitu działał, z panelu nie. Poprawka: podpięcie bitów `..._Zbiorczy`.
4. **Zawieszone bity przycisków.** Brak (lub błędny tag w) zdarzeniu *Release → ResetBit* powodował, że bit pozostawał w stanie 1 po puszczeniu przycisku (np. stały Stop blokował start, stały Reset zerował licznik).
5. **Cykl odczytu tagów HMI.** Lampki migające 1 Hz nie migały na panelu – domyślny cykl odczytu 1 s dawał efekt stroboskopowy. Poprawka: Acquisition cycle 100 ms.
6. **STOP z panelu „nie zatrzymywał” taśmy.** Tabela obserwacji pokazała `HMI_Start = 1` na stałe (brak *Release → ResetBit* na przycisku START). Stop przerywał podtrzymanie, ale po jego puszczeniu wiszący Start od razu uruchamiał taśmę ponownie. Poprawka: ResetBit przy puszczeniu przycisku START. Wniosek: sygnał startu musi być impulsem, a zawieszony start to w realnej maszynie ryzyko niekontrolowanego ponownego rozruchu – w wersji 1.1 dodatkowo zabezpieczone w programie zboczem `Start_Zbocze`.

---

## Historia zmian

### Wersja 1.1 (grudzień 2026) – przegląd kodu i poprawki bezpieczeństwa

| Zmiana | Dlaczego |
|---|---|
| Start i Kwituj działają na **zboczu narastającym** (`Start_Zbocze`, `Kwituj_Zbocze`) | Przytrzymany lub zawieszony Start (np. bit HMI bez ResetBit) uruchamiał taśmę ponownie zaraz po zdjęciu przyczyny zatrzymania; przytrzymany Kwituj kasował każdy nowy alarm w tym samym cyklu, więc alarm byłby niewidoczny. |
| Stop odczytywany jako **styk NC**: `#Stop := NOT #PB_Stop OR #HMI_Stop` | Przy styku NO przerwany przewód oznaczał, że przycisku Stop nie da się użyć. Przy NC przerwa w obwodzie działa jak wciśnięty Stop (fail-safe). |
| Reset licznika tylko przy zatrzymanej taśmie: `R := #Reset AND NOT #Rozruch` | Przypadkowy reset w trakcie pracy psułby zliczanie bieżącej partii. |
| Licznik liczy na zboczu `Nowa_Sztuka` | Ten sam sygnał co w nadzorze zacięcia i statystykach – jedno źródło zdarzenia „nowa sztuka”. |
| Czas zacięcia: zakres **5–600 s** (było 1–600) w `LIMIT`, na panelu HMI i w opisie pola | Przy 1–4 s alarm zadziałałby tuż po ruszeniu taśmy, zanim pierwsza sztuka dojedzie do czujnika. |
| FB_Statystyki_SCL: `Partie_Razem` liczone jawnie na zboczu `Nowa_Partia` | Wcześniej warunek `IF #Partia_Gotowa AND #Silnik` działał tylko dzięki kolejności wykonania bloków w OB1 (silnik gasł cykl później). Zbocze nie zależy od kolejności. |
| Zmiana nazw wejść według oznaczeń schematowych: `S1_Start`, `S2_Stop`, `S5_Reset_Licznika`, `B1_Sztuka`, `HMI_Start`, `HMI_Stop` | Jedna konwencja dla wszystkich elementów (S, B, M, H) – nazwa zmiennej odpowiada oznaczeniu na schemacie. |
| Wartości startowe `DB_Ustawienia`: 10 szt. / 15 s | Sensowne wartości przy pierwszym uruchomieniu, zgodne z dokumentacją. |
| Bloki LAD oznaczone jako archiwalne, uzupełnione komentarze sieci i tagów | Jasne, która wersja jest aktualna. |
| Kod SCL wyeksportowany do plików w `src/`, lista zmiennych w `docs/PLC_tags.xlsx` | Kod czytelny bez TIA Portal i porównywalny w historii Git. |

### Wersja 1.0

Pierwsza wersja: logika w LAD, przepisanie na SCL, panel HMI z ustawieniami i statystykami, testy w PLCSIM.

---

## Czego się nauczyłem

- Podtrzymanie (self-hold) i projektowanie warunków zatrzymania w gałęzi podtrzymania, a nie bezpośrednio przed wyjściem.
- Timery IEC (TON) i liczniki (CTU) jako **multi-instancje** wewnątrz FB.
- Różnica między **FB (z pamięcią)** a **FC (bez pamięci)** oraz sekcje interfejsu: Input, Output, Static, Temp.
- **Wykrywanie zbocza narastającego** – reagowanie na zdarzenie zamiast na stan, także dla sygnałów sterujących (Start, Kwituj), nie tylko dla czujnika.
- Zasada **fail-safe**: przyciski zatrzymujące i E-Stop podłączone fizycznie jako NC i poprawnie odczytywane w programie (`NOT`); różnica między fizycznym typem styku a stykiem w programie.
- Alarmy z zapamiętaniem i **kwitowaniem**.
- Zasada „jedna cewka – jedno przypisanie” – również dla bitów stanu, nie tylko wyjść fizycznych (błąd znaleziony podczas testów).
- Oddzielenie logiki procesu od sygnalizacji.
- Adresowanie pamięci (bit / bajt / słowo / podwójne słowo) i unikanie nakładania się obszarów.
- Konfiguracja CPU: Clock memory, ustawienia ochrony i dostępu (Users and roles).
- **Uruchomienie w symulatorze:** wgrywanie programu do S7-PLCSIM, praca online, monitoring bloków, tabele SIM do symulacji wejść (w tym wejść NC).
- **Diagnostyka programu online** – szukanie przyczyny niedziałania po przebiegu sygnału (monitoring bloku, tabela obserwacji).
- Unikanie konfliktu adresów IP przy kilku instancjach sterowników w symulatorze.
- **Panel HMI w WinCC:** konfiguracja KTP700, połączenie z PLC, przyciski chwilowe (Press/Release), animacje, pola I/O, symulacja RT.
- **Tabele obserwacji (Watch tables)** i modyfikacja zmiennych online do diagnostyki.
- Warstwowa budowa programu: wejścia (FC_Przyciski) → logika (FB_Tasma) → wyjścia (FC_Sygnalizacja).
- Dokumentowanie programu: tytuły i komentarze sieci, bloków i zmiennych; nazewnictwo zmiennych według oznaczeń schematowych.
- **Parametry procesu z panelu:** globalny DB z dostępem symbolicznym, zmienne Retain, pola wprowadzania na HMI, walidacja na panelu i w sterowniku (`LIMIT`).
- **Statystyki i motogodziny:** zliczanie zdarzeń na zboczach, sumowanie czasu z bitu zegarowego, dzielenie całkowite i `MOD`, zmienne Retain w sekcji Static bloku FB.
- **Kilka ekranów HMI:** szablon ekranów (wspólny pasek nawigacji na wszystkich ekranach), formatowanie pól I/O (wzorzec, zera wiodące).
- **Typy danych i konwersje:** Int / DInt / Time, przepełnienie zakresu, `INT_TO_DINT`, `DINT_TO_TIME`.
- **Programowanie w SCL:** przepisanie logiki z LAD na język tekstowy, wywołania timerów i liczników w SCL, ręczne wykrywanie zbocza, pułapki `IF` bez `ELSE` i priorytetu operatorów.
- **Przegląd własnego kodu** i wersjonowanie: eksport źródeł SCL z TIA Portal do repozytorium Git, opis zmian w historii wersji.

---

## ⚠️ Uwaga dotycząca bezpieczeństwa

Obsługa wyłącznika awaryjnego w tym projekcie ma charakter **wyłącznie sygnalizacyjny i edukacyjny**. W rzeczywistej maszynie funkcja E-Stop musi być realizowana przez certyfikowany obwód bezpieczeństwa (przekaźnik bezpieczeństwa lub sterownik bezpieczeństwa F-CPU z programem w STEP 7 Safety), a nie przez standardowy program PLC.

---

## Zawartość repozytorium

| Plik / katalog | Opis |
|---|---|
| `Tasmociag_S7-1200.zap21` | Archiwum projektu TIA Portal (otwieranie: *Project → Retrieve*) |
| `src/` | Kod źródłowy bloków SCL (`.scl`) i `DB_Ustawienia.db` – wyeksportowane z TIA Portal (*Generate source from blocks*) |
| `docs/Program_Tasmociag.pdf` | Wydruk programu – OB1, bloki SCL i archiwalne LAD z komentarzami, tabele zmiennych (do podglądu bez TIA Portal) |
| `docs/PLC_tags.xlsx` | Lista zmiennych PLC z adresami i komentarzami |
| `screenshots/` | Zrzuty ekranu programu, symulacji i panelu HMI |

## Wymagania

- TIA Portal **V21** lub nowszy (STEP 7 Professional / Basic)
- Do symulacji: S7-PLCSIM V21, WinCC Runtime (RT Simulator)

> Program skompilowany bez błędów i przetestowany w S7-PLCSIM V21 oraz WinCC RT Simulator (patrz sekcja *Uruchomienie i testy*).

---

## Zrzuty ekranu

### Program główny (OB1)
![OB1 – FC_Przyciski_SCL](screenshots/ob1.png)
![OB1 – FB_Tasma_SCL](screenshots/ob1_2.png)
![OB1 – FC_Sygnalizacja_SCL](screenshots/ob1_3.png)
![OB1 – FB_Statystyki_SCL](screenshots/ob1_4.png)

### Monitoring online – FB_Tasma_SCL w trakcie pracy taśmy
Rozruch = TRUE, Silnik = TRUE, czas nadzoru zacięcia przeliczony na `T#10S`.

![Monitoring FB_Tasma_SCL](screenshots/monitoring_fb_tasma_scl.png)

### Symulacja – tabela SIM w S7-PLCSIM V21
Wejścia NC (`S2_Stop`, `S3_E_STOP_OK`) ustawione na TRUE.

![Tabela SIM](screenshots/plcsim_sim_table.png)

### Diagnostyka – tabela obserwacji
![Watch table](screenshots/watch_table.png)

### Panel HMI – praca taśmy
![HMI praca](screenshots/hmi_praca.png)

### Panel HMI – partia zakończona (10/10)
![HMI partia](screenshots/hmi_partia.png)

### Panel HMI – awaria (E-Stop)
![HMI alarm](screenshots/hmi_alarm.png)

### Panel HMI – wprowadzanie ustawień (limity pola 1–100)
![HMI ustawienia](screenshots/hmi_ustawienia.png)

### Panel HMI – walidacja wartości spoza zakresu
![HMI walidacja – liczba sztuk](screenshots/hmi_walidacja_licznik.png)
![HMI walidacja – czas zacięcia](screenshots/hmi_walidacja_czas.png)

### DB_Ustawienia – parametry z Retain
![DB_Ustawienia](screenshots/db_ustawienia.png)

### Panel HMI – statystyki produkcji
![HMI statystyki](screenshots/hmi_statystyki.png)
