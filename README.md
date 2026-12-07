# Sterowanie taśmociągiem – TIA Portal V21 / S7-1200

Projekt edukacyjny programu PLC sterującego taśmociągiem produkcyjnym, napisany w **TIA Portal V21** dla sterownika **SIMATIC S7-1200 (CPU 1214C DC/DC/DC)** w dwóch językach: **drabinkowym (LAD)** oraz **tekstowym (SCL)** – ta sama logika procesu zaimplementowana w obu wersjach.

Program realizuje sekwencję startu z ostrzeżeniem, zliczanie sztuk w partii, obsługę wyłącznika awaryjnego z kwitowaniem oraz kontrolę zacięcia taśmy. Logika jest podzielona na bloki wielokrotnego użytku (FB/FC). Układ obsługiwany jest z pulpitu (przyciski fizyczne) oraz z **panelu operatorskiego HMI KTP700 Basic PN (WinCC)**. Całość została **uruchomiona i przetestowana w symulatorach S7-PLCSIM V21 i WinCC RT Simulator**.

---

## Funkcje

- **Sekwencja startu** – po wciśnięciu Start lampka ostrzegawcza świeci przez 5 s, dopiero potem rusza silnik taśmy.
- **Start/Stop z podtrzymaniem** – układ pracuje po puszczeniu przycisku Start, Stop zatrzymuje go w dowolnym momencie.
- **Licznik partii** – zliczanie sztuk z czujnika (tylko przy pracującym silniku), automatyczne zatrzymanie po osiągnięciu zadanej liczby sztuk, reset licznika przyciskiem.
- **Ustawienia z panelu operatorskiego** – liczba sztuk w partii (1–100) i czas nadzoru zacięcia (1–600 s) zmieniane z HMI, zapamiętywane po zaniku zasilania (Retain), walidowane na panelu i w sterowniku.
- **Wyłącznik awaryjny (E-Stop)** – natychmiastowe zatrzymanie, blokada ponownego startu do czasu odblokowania grzybka i skwitowania alarmu.
- **Kontrola zacięcia taśmy** – brak nowej sztuki przez ustawiony czas (domyślnie 15 s) podczas pracy silnika powoduje alarm i zatrzymanie. Wykrywanie na **zboczu narastającym**, dzięki czemu alarm działa również przy sztuce zaklinowanej przed czujnikiem.
- **Statystyki produkcji** – liczba wszystkich sztuk, liczba zakończonych partii i czas pracy silnika (motogodziny), zachowywane po zaniku zasilania, zerowane z panelu; osobny ekran HMI.
- **Sygnalizacja stanu** – trzy lampki z rozróżnieniem stanów (światło ciągłe / miganie z zegara systemowego CPU).
- **Zasada „żadnego samoczynnego startu”** – po każdym zatrzymaniu ponowne uruchomienie wymaga świadomego wciśnięcia Start.

---

## Struktura programu

```
Main [OB1]
 ├─ Network 1: FC_Przyciski_SCL                  – obsługa przycisków (pulpit OR HMI)
 ├─ Network 2: FB_Tasma_SCL (DB_Tasma1_SCL)     – logika procesu
 │     1. Awaria – zapamiętanie zadziałania E-Stop
 │     2. Kontrola zacięcia – wykrycie nowej sztuki (zbocze narastające)
 │     3. Kontrola zacięcia – nadzór czasu między sztukami (TON, czas z ustawień)
 │     4. Kontrola zacięcia – zapamiętanie alarmu
 │     5. Rozruch układu – Start/Stop z podtrzymaniem
 │     6. Opóźniony start silnika (TON 5 s)
 │     7. Licznik sztuk – zakończenie partii (CTU, liczba z ustawień)
 ├─ Network 3: FC_Sygnalizacja_SCL               – sygnalizacja
       • Lampka 1 – rozruch / praca silnika
       • Lampka 2 – partia zakończona
       • Lampka 3 – wspólna lampka alarmowa (E-Stop, zacięcie)
 └─ Network 4: FB_Statystyki_SCL (DB_Statystyki_SCL) – statystyki produkcji
       • sztuki razem, partie razem, czas pracy silnika [s] (Retain)
       • przeliczenie czasu na godziny i minuty dla panelu
```

| Blok | Typ | Rola |
|---|---|---|
| `Main [OB1]` | OB | Program główny – tylko wywołania bloków i przypisanie wejść/wyjść |
| `FC_Przyciski_SCL` | FC (SCL) | Sumowanie sygnałów sterujących z pulpitu i panelu HMI (Start/Stop/Kwituj/Reset) |
| `FB_Tasma_SCL` | FB (SCL) | Logika procesu z pamięcią (podtrzymania, timery i licznik jako multi-instancje, pamięć zbocza) |
| `DB_Tasma1_SCL` | Instance DB | Dane instancji FB_Tasma_SCL dla taśmy nr 1 |
| `FC_Przyciski`, `FB_Tasma`, `FC_Sygnalizacja` | FC / FB (LAD) | Pierwotna wersja w języku drabinkowym – pozostawiona w projekcie do porównania |
| `FB_Statystyki_SCL` | FB (SCL) | Zliczanie sztuk i partii na zboczach, sumowanie czasu pracy silnika z taktu 1 Hz, zerowanie z panelu |
| `DB_Statystyki_SCL` | Instance DB | Dane instancji FB_Statystyki_SCL – liczniki z atrybutem Retain |
| `DB_Ustawienia` | Global DB | Parametry procesu ustawiane z HMI (Retain): `Sztuk_W_Partii`, `Czas_Zaciecia_s` |
| `FC_Sygnalizacja_SCL` | FC (SCL) | Sygnalizacja bez pamięci – stan lampek wyliczany w każdym cyklu |

Podział odpowiedzialności (wejścia → logika → wyjścia): **FC_Przyciski przygotowuje sygnały sterujące**, **FB_Tasma wyznacza stan procesu** (bity Rozruch, Partia_Gotowa, Awaria, Alarm_Zaciecie), a **FC_Sygnalizacja decyduje, jak go pokazać**. Każde wyjście fizyczne i każdy bit stanu jest przypisywany w dokładnie jednym miejscu programu.

Dzięki parametryzacji przez interfejs bloku FB_Tasma można użyć dla kolejnych taśm – wystarczy kolejne wywołanie z nową instancją DB.

---

## Wejścia i wyjścia

### Wejścia

| Adres | Zmienna | Opis |
|---|---|---|
| %I0.0 | `PB_Start` | Przycisk Start, NO |
| %I0.1 | `PB_Stop` | Przycisk Stop |
| %I0.2 | `SN_Sztuka` | Czujnik obecności sztuki na końcu taśmy |
| %I0.3 | `PB_Reset_Licznika` | Reset licznika partii, NO |
| %I0.4 | `S3_E_Stop_OK` | Wyłącznik awaryjny, styk NC (1 = odblokowany, 0 = wciśnięty / przerwany obwód) |
| %I0.5 | `S4_Kwituj` | Kwitowanie alarmów, NO |

### Wyjścia

| Adres | Zmienna | Opis |
|---|---|---|
| %Q0.0 | `H1_Lampka_Praca` | Lampka 1: ciągła – rozruch, miganie – praca silnika |
| %Q0.1 | `M1_Silnik_Tasma` | Silnik taśmy (przez przekaźnik pośredniczący) |
| %Q0.2 | `H2_Lampka_Partia` | Lampka 2: miganie – partia zakończona |
| %Q0.4 | `H3_Lampka_Awaria` | Lampka 3 (alarmowa): ciągła – E-Stop wciśnięty, miganie – alarm oczekuje na kwitowanie |

Miganie realizowane z bajtu zegarowego CPU (Clock memory, `MB100`): 1 Hz – praca, 2 Hz – partia / alarm.

---

## Panel operatorski HMI (WinCC)

Panel **KTP700 Basic PN** połączony ze sterownikiem przez PROFINET (HMI_Connection_1).

**Ekran główny:**
- przyciski **START / STOP / KWITUJ / RESET** (przyciski chwilowe: *Press → SetBit*, *Release → ResetBit*),
- lampki **PRACA / AWARIA / PARTIA** (animacja koloru tła na podstawie wyjść Q),
- pole I/O **Liczba sztuk: x / cel partii** (tryb Output, cel z `DB_Ustawienia`),
- sekcja **USTAWIENIA**: pola I/O (Input/Output) *Sztuk w partii (1–100)* i *Czas zacięcia [s] (1–600)*.

**Ekran „Statystyki”** (przełączanie ekranów listą w górnym pasku – element wspólnego szablonu Template_1, przypisanego do obu ekranów):
- Sztuki razem, Partie razem, Czas pracy silnika `h` / `min` (pola I/O w trybie Output, minuty z zerami wiodącymi),
- przycisk **ZERUJ STATYSTYKI** (*Press → SetBit*, *Release → ResetBit* `HMI_Zeruj_Stat`).

**Ustawienia procesu (`DB_Ustawienia`, Global DB, Retain, dostęp symboliczny):**

| Zmienna | Typ | Domyślnie | Zakres | Opis |
|---|---|---|---|---|
| `Sztuk_W_Partii` | Int | 10 | 1–100 | Docelowa liczba sztuk w partii |
| `Czas_Zaciecia_s` | Int | 15 | 1–600 | Czas nadzoru zacięcia w sekundach |

Walidacja w dwóch warstwach:
1. **Panel HMI** – limity tagów (*Range: Upper 2 / Lower 2*); wartość spoza zakresu jest odrzucana z komunikatem systemowym.
2. **Sterownik** – FB_Tasma_SCL ogranicza wejścia funkcją `LIMIT`, bo blok nie może zakładać, że wartość zawsze przyjdzie z panelu.

**Bity sterujące z HMI (pamięć, MB30):**

| Adres | Zmienna | Opis |
|---|---|---|
| %M30.0 | `HMI_START` | Start z panelu |
| %M30.1 | `HMI_STOP` | Stop z panelu |
| %M30.2 | `HMI_Kwituj` | Kwitowanie z panelu |
| %M30.3 | `HMI_Reset` | Reset licznika z panelu |
| %M30.4–%M30.7 | `Start/Stop/Kwituj/Reset_Zbiorczy` | Wyjścia FC_Przyciski (pulpit OR HMI) → wejścia FB_Tasma |
| %M31.0 | `HMI_Zeruj_Stat` | Zerowanie statystyk z panelu |

Wyłącznik awaryjny **nie jest obsługiwany z panelu** – funkcja bezpieczeństwa wymaga fizycznego przycisku.

Przyciski HMI zapisują bity pamięci (%M), a nie wejścia (%I) – wejścia procesowe są w każdym cyklu nadpisywane obrazem wejść, więc zapis z panelu nie miałby efektu.

---

## Wersja SCL (Structured Control Language)

Logika wszystkich bloków (FC_Przyciski, FB_Tasma, FC_Sygnalizacja) została przepisana z LAD na **SCL** – język tekstowy zgodny z IEC 61131-3 (Structured Text). Interfejsy bloków są identyczne, więc w OB1 wystarczyło podmienić wywołania. Wersja SCL przeszła te same scenariusze testowe co wersja LAD.

**FB_Tasma_SCL:**

```pascal
// N1 - Awaria – zapamiętanie zadziałania wyłącznika awaryjnego
#Awaria := NOT #E_STOP_OK OR (#Awaria AND NOT #Kwituj);

// N2 - Kontrola zacięcia – wykrycie nowej sztuki (zbocze narastające)
#Nowa_Sztuka := #Czujnik AND NOT #Czujnik_Pam;
#Czujnik_Pam := #Czujnik;

// N3 - Kontrola zacięcia – nadzór czasu między sztukami (czas z ustawień)
#Czas_s_Ogr := LIMIT(MN := 1, IN := #Czas_Zaciecia_s, MX := 600);
#Timer_Zaciecie(IN := #Silnik AND NOT #Nowa_Sztuka,
                PT := DINT_TO_TIME(INT_TO_DINT(#Czas_s_Ogr) * 1000));

// N4 - Kontrola zacięcia – zapamiętanie alarmu zacięcia
#Alarm_Zaciecie := #Timer_Zaciecie.Q OR (#Alarm_Zaciecie AND NOT #Kwituj);

// N5 - Rozruch układu – Start/Stop z podtrzymaniem
#Rozruch := (#Start OR #Rozruch)
            AND NOT #Stop
            AND NOT #Partia_Gotowa
            AND NOT #Awaria
            AND NOT #Alarm_Zaciecie;

// N6 - Opóźniony start silnika taśmy (5 s)
#Timer_Rozruch(IN := #Rozruch,
               PT := T#5s,
               Q  => #Silnik);

// N7 - Licznik sztuk – zakończenie partii (liczba z ustawień)
#Sztuk_Ogr := LIMIT(MN := 1, IN := #Sztuk_W_Partii, MX := 100);
#Licznik_Sztuk(CU := #Czujnik AND #Silnik,
               R  := #Reset,
               Q  => #Partia_Gotowa,
               PV := #Sztuk_Ogr,
               CV => #Liczba_Sztuk);
```

**FC_Przyciski_SCL:**

```pascal
#Start  := #PB_Start  OR #HMI_Start;
#Stop   := #PB_Stop   OR #HMI_Stop;
#Kwituj := #PB_Kwituj OR #HMI_Kwituj;
#Reset  := #PB_Reset  OR #HMI_Reset;
```

**FC_Sygnalizacja_SCL:**

```pascal
// N1 - Lampka 1 (H1): ciągła – rozruch (ostrzeżenie 5 s), miga 1 Hz – praca silnika
#Lampka_Praca := ((#Rozruch AND NOT #Silnik)
                  OR (#Silnik AND #Miganie_Wolne))
                 AND NOT #Partia_Gotowa;

// N2 - Lampka 2 (H2): partia zakończona – miga 2 Hz
#Lampka_Partia := #Partia_Gotowa AND #Miganie_Szybkie;

// N3 - Lampka 3 (H3): ciągła – E-Stop wciśnięty, miga 2 Hz – alarm czeka na skwitowanie
#Lampka_Awaria := (#Awaria AND NOT #E_STOP_OK)
                  OR (((#Awaria AND #E_STOP_OK) OR #Alarm_Zaciecie)
                      AND #Miganie_Szybkie);
```

FC_Sygnalizacja jest blokiem FC, bo nie potrzebuje pamięci – stan lampek wynika wyłącznie z bieżących wejść (odpowiednik metody statycznej). FB_Tasma musi być blokiem FB, ponieważ podtrzymania, timery, licznik i pamięć zbocza muszą przetrwać między cyklami (instancja DB ≈ obiekt, sekcja Static ≈ pola obiektu).

### LAD → SCL – odpowiedniki

| LAD | SCL |
|---|---|
| Styk NO `-\| \|-` | `#Zmienna` |
| Styk NC `-\|/\|-` | `NOT #Zmienna` |
| Połączenie szeregowe / równoległe | `AND` / `OR` |
| Cewka `-( )-` | przypisanie `:=` |
| Podtrzymanie (gałąź równoległa) | `(#Start OR #Rozruch) AND NOT ...` |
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
9. **Nigdy nie używać surowej wartości od operatora.** Zero lub liczba ujemna w PV licznika oznacza partię „gotową” przed startem, a zero w czasie zacięcia – alarm natychmiast po rozruchu. Każda wartość z zewnątrz przechodzi przez `LIMIT` do zmiennej Temp, a dopiero ta trafia do timera i licznika.
10. **Ustawienia wracały do wartości domyślnych po zaniku zasilania.** Test wyłączenia CPU pokazał, że statystyki przetrwały, ale liczba sztuk i czas zacięcia wracały do 10 i 15. Przyczyna: w `DB_Ustawienia` nie był zaznaczony atrybut **Retain** – zmienna bez Retain po restarcie dostaje wartość startową (*Start value*). Wniosek: *Start value* to wartość na pierwsze uruchomienie, a *Retain* decyduje, czy wartość zmieniona później przetrwa wyłączenie zasilania. Każdy parametr ustawiany przez operatora powinien być Retain.
11. **Typowe pułapki symulacji:** CPU w trybie STOP po wgraniu (brak zaznaczenia *Start module*) – monitoring pokazuje szare linie; *Start simulation* niedostępne, gdy TIA jest w trybie online – kolejność: offline → symulacja → wgranie → online.

---

## Statystyki produkcji (FB_Statystyki_SCL)

| Zmienna (Static, Retain) | Typ | Jak liczona |
|---|---|---|
| `Sztuki_Razem` | DInt | +1 na zboczu narastającym czujnika, tylko przy pracującym silniku |
| `Partie_Razem` | DInt | +1 na zboczu narastającym `Partia_Gotowa` |
| `Czas_Pracy_s` | DInt | +1 na zboczu bitu zegarowego 1 Hz (Clock memory), tylko przy pracującym silniku |

Wyjścia dla panelu: `Godziny := Czas_Pracy_s / 3600` (DInt) oraz `Minuty := DINT_TO_INT((Czas_Pracy_s MOD 3600) / 60)`. Zerowanie wejściem `Zeruj` wykonywane jest przed przeliczeniem, dzięki czemu panel pokazuje 0 w tym samym cyklu.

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

Program został wgrany do symulowanego CPU 1214C i przetestowany przy użyciu **tabeli SIM w S7-PLCSIM V21** (ustawianie wejść I0.0–I0.5, obserwacja wyjść) oraz **monitoringu online w TIA Portal** (stan styków i zmiennych w blokach FB_Tasma i Main).

### Scenariusze testowe

| # | Test | Oczekiwany wynik | Wynik |
|---|---|---|---|
| 1 | Start po uruchomieniu CPU (E-Stop odblokowany) | Start zablokowany do czasu skwitowania awarii z rozruchu | ✅ |
| 2 | Kwitowanie + impuls Start | Lampka H1 ciągła 5 s, potem silnik Q0.1 i miganie H1 | ✅ |
| 3 | Puszczenie przycisku Start | Układ pracuje dalej (podtrzymanie bitu Rozruch) | ✅ |
| 4 | Impuls Stop | Natychmiastowe zatrzymanie silnika | ✅ |
| 5 | 10 impulsów czujnika SN_Sztuka | Partia_Gotowa = 1, zatrzymanie taśmy, miganie H2 | ✅ |
| 6 | Start przy zakończonej partii | Brak startu do czasu resetu licznika | ✅ |
| 7 | Reset licznika + Start | Licznik = 0, nowa partia | ✅ |
| 8 | Praca bez nowej sztuki przez 15 s | Alarm_Zaciecie = 1, zatrzymanie, miganie H3 | ✅ |
| 9 | Nowa sztuka w trakcie odliczania | Timer nadzoru zeruje się i liczy od nowa | ✅ |
| 10 | Kwitowanie alarmu zacięcia + Start | Alarm skasowany, ponowny start taśmy | ✅ |
| 11 | Start / Stop / Kwituj / Reset z panelu HMI | Takie same reakcje jak z pulpitu | ✅ |
| 12 | Liczba sztuk na panelu | Aktualizacja na żywo, 10/10 → lampka PARTIA | ✅ |
| 13 | Lampki na panelu | Miganie zgodne z wyjściami sterownika | ✅ |
| 14 | Testy 1–13 dla wersji SCL (FC_Przyciski_SCL, FB_Tasma_SCL, FC_Sygnalizacja_SCL) | Zachowanie identyczne jak w wersji LAD | ✅ |
| 15 | Zmiana liczby sztuk w partii z HMI na 3 | Partia zakończona po 3 sztukach, panel pokazuje „x / 3” | ✅ |
| 16 | Zmiana czasu zacięcia z HMI na 5 s | Alarm zacięcia po 5 s bez nowej sztuki | ✅ |
| 17 | Wpisanie 0 lub wartości > 100 na panelu | Panel odrzuca wartość z komunikatem | ✅ |
| 18 | Wartość spoza zakresu wpisana z tabeli obserwacji (z pominięciem panelu) | Blok ogranicza ją funkcją LIMIT (np. −5 → 1) | ✅ |
| 19 | Start i 5 impulsów czujnika | Sztuki razem = 5 | ✅ |
| 20 | Impulsy czujnika przy zatrzymanej taśmie | Sztuki razem nie rośnie | ✅ |
| 21 | Zakończenie partii | Partie razem +1 (jednorazowo, na zboczu) | ✅ |
| 22 | Praca taśmy ok. 2 min | Czas pracy 0 h 02 min | ✅ |
| 23 | Postój taśmy | Czas pracy nie rośnie | ✅ |
| 24 | ZERUJ STATYSTYKI z panelu | Wszystkie liczniki = 0, dalsze zliczanie od 0 | ✅ |
| 25 | Wyłączenie i ponowne włączenie CPU w PLCSIM | Statystyki zachowane (Retain) | ✅ |
| 26 | Zmiana ustawień z panelu (np. 7 szt., 20 s), wyłączenie i włączenie CPU | Ustawienia zachowane (Retain w DB_Ustawienia) | ✅ |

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
6. **STOP z panelu „nie zatrzymywał” taśmy.** Tabela obserwacji pokazała `HMI_START = 1` na stałe (brak *Release → ResetBit* na przycisku START). Stop przerywał podtrzymanie, ale po jego puszczeniu wiszący Start od razu uruchamiał taśmę ponownie. Poprawka: ResetBit przy puszczeniu przycisku START. Wniosek: sygnał startu musi być impulsem, a zawieszony start to w realnej maszynie ryzyko niekontrolowanego ponownego rozruchu.

---

## Czego się nauczyłem

- Podtrzymanie (self-hold) i projektowanie warunków zatrzymania w gałęzi podtrzymania, a nie bezpośrednio przed wyjściem.
- Timery IEC (TON) i liczniki (CTU) jako **multi-instancje** wewnątrz FB.
- Różnica między **FB (z pamięcią)** a **FC (bez pamięci)** oraz sekcje interfejsu: Input, Output, Static, Temp.
- **Wykrywanie zbocza narastającego** (styk P) – reagowanie na zdarzenie zamiast na stan.
- Zasada **fail-safe**: przyciski zatrzymujące podłączone fizycznie jako NC; różnica między fizycznym typem styku a stykiem w programie.
- Alarmy z zapamiętaniem i **kwitowaniem**.
- Zasada „jedna cewka – jedno przypisanie” – również dla bitów stanu, nie tylko wyjść fizycznych (błąd znaleziony podczas testów).
- Oddzielenie logiki procesu od sygnalizacji.
- Adresowanie pamięci (bit / bajt / słowo / podwójne słowo) i unikanie nakładania się obszarów.
- Konfiguracja CPU: Clock memory, ustawienia ochrony i dostępu (Users and roles).
- **Uruchomienie w symulatorze:** wgrywanie programu do S7-PLCSIM, praca online, monitoring bloków, tabele SIM do symulacji wejść.
- **Diagnostyka programu online** – szukanie przyczyny niedziałania po przebiegu sygnału (stan styków w monitoringu).
- Unikanie konfliktu adresów IP przy kilku instancjach sterowników w symulatorze.
- **Panel HMI w WinCC:** konfiguracja KTP700, połączenie z PLC, przyciski chwilowe (Press/Release), animacje, pola I/O, symulacja RT.
- **Tabele obserwacji (Watch tables)** i modyfikacja zmiennych online do diagnostyki.
- Warstwowa budowa programu: wejścia (FC_Przyciski) → logika (FB_Tasma) → wyjścia (FC_Sygnalizacja).
- Dokumentowanie programu: tytuły i komentarze sieci, bloków i zmiennych.
- **Parametry procesu z panelu:** globalny DB z dostępem symbolicznym, zmienne Retain, pola wprowadzania na HMI, walidacja na panelu i w sterowniku (`LIMIT`).
- **Statystyki i motogodziny:** zliczanie zdarzeń na zboczach, sumowanie czasu z bitu zegarowego, dzielenie całkowite i `MOD`, zmienne Retain w sekcji Static bloku FB.
- **Kilka ekranów HMI:** szablon ekranów (wspólny pasek nawigacji na wszystkich ekranach), formatowanie pól I/O (wzorzec, zera wiodące).
- **Typy danych i konwersje:** Int / DInt / Time, przepełnienie zakresu, `INT_TO_DINT`, `DINT_TO_TIME`.
- **Programowanie w SCL:** przepisanie logiki z LAD na język tekstowy, wywołania timerów i liczników w SCL, ręczne wykrywanie zbocza, pułapki `IF` bez `ELSE` i priorytetu operatorów.

---

## ⚠️ Uwaga dotycząca bezpieczeństwa

Obsługa wyłącznika awaryjnego w tym projekcie ma charakter **wyłącznie sygnalizacyjny i edukacyjny**. W rzeczywistej maszynie funkcja E-Stop musi być realizowana przez certyfikowany obwód bezpieczeństwa (przekaźnik bezpieczeństwa lub sterownik bezpieczeństwa F-CPU z programem w STEP 7 Safety), a nie przez standardowy program PLC.

---

## Zawartość repozytorium

| Plik | Opis |
|---|---|
| `Tasmociag_S7-1200.zap21` | Archiwum projektu TIA Portal (otwieranie: *Project → Retrieve*) |
| `Program_Tasmociag.pdf` | Wydruk programu – drabinki z komentarzami i tabele zmiennych (do podglądu bez TIA Portal) |
| `screenshots/` | Zrzuty ekranu wybranych sieci i testów w symulatorze |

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

### Kontrola zacięcia – zbocze narastające i nadzór czasu
![Zacięcie](screenshots/zaciecie.png)

### Wspólna lampka alarmowa
![Lampka alarmowa](screenshots/lampka_alarm.png)

### Symulacja – tabela SIM w S7-PLCSIM V21
![Tabela SIM](screenshots/plcsim_sim_table.png)

### Monitoring online – rozruch z podtrzymaniem
![Monitoring rozruchu](screenshots/monitoring_rozruch.png)

### Test – zakończenie partii (10 sztuk)
![Partia gotowa](screenshots/partia_gotowa.png)

### Test – alarm zacięcia po 15 s
![Alarm zacięcia](screenshots/alarm_zaciecie.png)

### Panel HMI – praca taśmy
![HMI praca](screenshots/hmi_praca.png)

### Panel HMI – partia zakończona (10/10)
![HMI partia](screenshots/hmi_partia.png)

### Panel HMI – alarm zacięcia
![HMI alarm](screenshots/hmi_alarm.png)

### Panel HMI – ustawienia procesu
![HMI ustawienia](screenshots/hmi_ustawienia.png)

### Panel HMI – walidacja wartości spoza zakresu
![HMI walidacja – liczba sztuk](screenshots/hmi_walidacja_licznik.png)
![HMI walidacja – czas zacięcia](screenshots/hmi_walidacja_czas.png)

### DB_Ustawienia – parametry z Retain
![DB_Ustawienia](screenshots/db_ustawienia.png)

### Panel HMI – statystyki produkcji
![HMI statystyki](screenshots/hmi_statystyki.png)

### FB_Statystyki_SCL – kod SCL
![FB_Statystyki_SCL](screenshots/fb_statystyki_scl.png)

### Diagnostyka – tabela obserwacji
![Watch table](screenshots/watch_table.png)

### FB_Tasma_SCL – logika procesu w SCL
![FB_Tasma_SCL](screenshots/fb_tasma_scl.png)

### FC_Przyciski_SCL
![FC_Przyciski_SCL](screenshots/fc_przyciski_scl.png)

### FC_Sygnalizacja_SCL
![FC_Sygnalizacja_SCL](screenshots/fc_sygnalizacja_scl.png)

### FC_Przyciski (wersja LAD) – połączenie sygnałów z pulpitu i panelu HMI

Blok FC bez pamięci. Każdy sygnał sterujący (Start, Stop, Kwituj, Reset) to suma logiczna (OR) przycisku fizycznego (`#PB_...`) i przycisku z panelu (`#HMI_...`). Wewnątrz bloku są wyłącznie zmienne z interfejsu (#), a adresy globalne (%I, %M) przypisuje się dopiero przy wywołaniu w OB1. Wyjścia `..._Zbiorczy` sterują FB_Tasma, więc taśmę można obsługiwać z obu miejsc bez zmian w logice taśmy.

![FC_Przyciski – Start, Stop](screenshots/fc_przyciski_1.png)
![FC_Przyciski – Kwituj, Reset](screenshots/fc_przyciski_2.png)
