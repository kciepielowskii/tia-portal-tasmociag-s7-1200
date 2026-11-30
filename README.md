# Sterowanie taśmociągiem – TIA Portal V21 / S7-1200

Projekt edukacyjny programu PLC sterującego taśmociągiem produkcyjnym, napisany w **TIA Portal V21** dla sterownika **SIMATIC S7-1200 (CPU 1214C DC/DC/DC)** w języku drabinkowym (LAD).

Program realizuje sekwencję startu z ostrzeżeniem, zliczanie sztuk w partii, obsługę wyłącznika awaryjnego z kwitowaniem oraz kontrolę zacięcia taśmy. Logika jest podzielona na bloki wielokrotnego użytku (FB/FC). Układ obsługiwany jest z pulpitu (przyciski fizyczne) oraz z **panelu operatorskiego HMI KTP700 Basic PN (WinCC)**. Całość została **uruchomiona i przetestowana w symulatorach S7-PLCSIM V21 i WinCC RT Simulator**.

---

## Funkcje

- **Sekwencja startu** – po wciśnięciu Start lampka ostrzegawcza świeci przez 5 s, dopiero potem rusza silnik taśmy.
- **Start/Stop z podtrzymaniem** – układ pracuje po puszczeniu przycisku Start, Stop zatrzymuje go w dowolnym momencie.
- **Licznik partii** – zliczanie sztuk z czujnika (tylko przy pracującym silniku), automatyczne zatrzymanie po 10 sztukach, reset licznika przyciskiem.
- **Wyłącznik awaryjny (E-Stop)** – natychmiastowe zatrzymanie, blokada ponownego startu do czasu odblokowania grzybka i skwitowania alarmu.
- **Kontrola zacięcia taśmy** – brak nowej sztuki przez 15 s podczas pracy silnika powoduje alarm i zatrzymanie. Wykrywanie na **zboczu narastającym**, dzięki czemu alarm działa również przy sztuce zaklinowanej przed czujnikiem.
- **Sygnalizacja stanu** – trzy lampki z rozróżnieniem stanów (światło ciągłe / miganie z zegara systemowego CPU).
- **Zasada „żadnego samoczynnego startu”** – po każdym zatrzymaniu ponowne uruchomienie wymaga świadomego wciśnięcia Start.

---

## Struktura programu

```
Main [OB1]
 ├─ Network 1: FC_Przyciski                      – obsługa przycisków (pulpit OR HMI)
 ├─ Network 2: FB_Tasma (instancja DB_Tasma1)   – logika procesu
 │     1. Awaria – zapamiętanie zadziałania E-Stop
 │     2. Kontrola zacięcia – wykrycie nowej sztuki (zbocze narastające)
 │     3. Kontrola zacięcia – nadzór czasu między sztukami (TON 15 s)
 │     4. Kontrola zacięcia – zapamiętanie alarmu
 │     5. Rozruch układu – Start/Stop z podtrzymaniem
 │     6. Opóźniony start silnika (TON 5 s)
 │     7. Licznik sztuk – zakończenie partii (CTU, 10 szt.)
 └─ Network 3: FC_Sygnalizacja                   – sygnalizacja
       • Lampka 1 – rozruch / praca silnika
       • Lampka 2 – partia zakończona
       • Lampka 3 – wspólna lampka alarmowa (E-Stop, zacięcie)
```

| Blok | Typ | Rola |
|---|---|---|
| `Main [OB1]` | OB | Program główny – tylko wywołania bloków i przypisanie wejść/wyjść |
| `FC_Przyciski` | FC | Sumowanie sygnałów sterujących z pulpitu i panelu HMI (Start/Stop/Kwituj/Reset) |
| `FB_Tasma` | FB | Logika procesu z pamięcią (podtrzymania, timery i licznik jako multi-instancje, pamięć zbocza) |
| `DB_Tasma1` | Instance DB | Dane instancji FB_Tasma dla taśmy nr 1 |
| `FC_Sygnalizacja` | FC | Sygnalizacja bez pamięci – stan lampek wyliczany w każdym cyklu |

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
- pole I/O **Liczba sztuk: x / 10** (tryb Output).

**Bity sterujące z HMI (pamięć, MB30):**

| Adres | Zmienna | Opis |
|---|---|---|
| %M30.0 | `HMI_START` | Start z panelu |
| %M30.1 | `HMI_STOP` | Stop z panelu |
| %M30.2 | `HMI_Kwituj` | Kwitowanie z panelu |
| %M30.3 | `HMI_Reset` | Reset licznika z panelu |
| %M30.4–%M30.7 | `Start/Stop/Kwituj/Reset_Zbiorczy` | Wyjścia FC_Przyciski (pulpit OR HMI) → wejścia FB_Tasma |

Wyłącznik awaryjny **nie jest obsługiwany z panelu** – funkcja bezpieczeństwa wymaga fizycznego przycisku.

Przyciski HMI zapisują bity pamięci (%M), a nie wejścia (%I) – wejścia procesowe są w każdym cyklu nadpisywane obrazem wejść, więc zapis z panelu nie miałby efektu.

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
![OB1 – FC_Przyciski](screenshots/ob1.png)
![OB1 – FB_Tasma](screenshots/ob1_2.png)
![OB1 – FC_Sygnalizacja](screenshots/ob1_3.png)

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

### Diagnostyka – tabela obserwacji
![Watch table](screenshots/watch_table.png)

### FC_Przyciski – połączenie sygnałów z pulpitu i panelu HMI

Blok FC bez pamięci. Każdy sygnał sterujący (Start, Stop, Kwituj, Reset) to suma logiczna (OR) przycisku fizycznego (`#PB_...`) i przycisku z panelu (`#HMI_...`). Wewnątrz bloku są wyłącznie zmienne z interfejsu (#), a adresy globalne (%I, %M) przypisuje się dopiero przy wywołaniu w OB1. Wyjścia `..._Zbiorczy` sterują FB_Tasma, więc taśmę można obsługiwać z obu miejsc bez zmian w logice taśmy.

![FC_Przyciski – Start, Stop](screenshots/fc_przyciski_1.png)
![FC_Przyciski – Kwituj, Reset](screenshots/fc_przyciski_2.png)
