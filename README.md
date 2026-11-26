# Sterowanie taśmociągiem – TIA Portal V21 / S7-1200

Projekt edukacyjny programu PLC sterującego taśmociągiem produkcyjnym, napisany w **TIA Portal V21** dla sterownika **SIMATIC S7-1200 (CPU 1214C DC/DC/DC)** w języku drabinkowym (LAD).

Program realizuje sekwencję startu z ostrzeżeniem, zliczanie sztuk w partii, obsługę wyłącznika awaryjnego z kwitowaniem oraz kontrolę zacięcia taśmy. Logika jest podzielona na bloki wielokrotnego użytku (FB/FC).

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
 ├─ Network 1: FB_Tasma (instancja DB_Tasma1)   – logika procesu
 │     1. Awaria – zapamiętanie zadziałania E-Stop
 │     2. Kontrola zacięcia – wykrycie nowej sztuki (zbocze narastające)
 │     3. Kontrola zacięcia – nadzór czasu między sztukami (TON 15 s)
 │     4. Kontrola zacięcia – zapamiętanie alarmu
 │     5. Rozruch układu – Start/Stop z podtrzymaniem
 │     6. Opóźniony start silnika (TON 5 s)
 │     7. Licznik sztuk – zakończenie partii (CTU, 10 szt.)
 └─ Network 2: FC_Sygnalizacja                   – sygnalizacja
       • Lampka 1 – rozruch / praca silnika
       • Lampka 2 – partia zakończona
       • Lampka 3 – wspólna lampka alarmowa (E-Stop, zacięcie)
```

| Blok | Typ | Rola |
|---|---|---|
| `Main [OB1]` | OB | Program główny – tylko wywołania bloków i przypisanie wejść/wyjść |
| `FB_Tasma` | FB | Logika procesu z pamięcią (podtrzymania, timery i licznik jako multi-instancje, pamięć zbocza) |
| `DB_Tasma1` | Instance DB | Dane instancji FB_Tasma dla taśmy nr 1 |
| `FC_Sygnalizacja` | FC | Sygnalizacja bez pamięci – stan lampek wyliczany w każdym cyklu |

Podział odpowiedzialności: **FB_Tasma wyznacza stan procesu** (bity Rozruch, Partia_Gotowa, Awaria, Alarm_Zaciecie), a **FC_Sygnalizacja decyduje, jak go pokazać**. Każde wyjście fizyczne sterowane jest z dokładnie jednego miejsca w programie.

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
| %Q0.3 | `H2_Lampka_Partia` | Lampka 2: miganie – partia zakończona |
| %Q0.4 | `H3_Lampka_Awaria` | Lampka 3 (alarmowa): ciągła – E-Stop wciśnięty, miganie – alarm oczekuje na kwitowanie |

Miganie realizowane z bajtu zegarowego CPU (Clock memory, `MB100`): 1 Hz – praca, 2 Hz – partia / alarm.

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

## Czego się nauczyłem

- Podtrzymanie (self-hold) i projektowanie warunków zatrzymania w gałęzi podtrzymania, a nie bezpośrednio przed wyjściem.
- Timery IEC (TON) i liczniki (CTU) jako **multi-instancje** wewnątrz FB.
- Różnica między **FB (z pamięcią)** a **FC (bez pamięci)** oraz sekcje interfejsu: Input, Output, Static, Temp.
- **Wykrywanie zbocza narastającego** (styk P) – reagowanie na zdarzenie zamiast na stan.
- Zasada **fail-safe**: przyciski zatrzymujące podłączone fizycznie jako NC; różnica między fizycznym typem styku a stykiem w programie.
- Alarmy z zapamiętaniem i **kwitowaniem**.
- Zasada „jedna cewka – jedno wyjście” i oddzielenie logiki procesu od sygnalizacji.
- Adresowanie pamięci (bit / bajt / słowo / podwójne słowo) i unikanie nakładania się obszarów.
- Konfiguracja CPU: Clock memory, ustawienia ochrony i dostępu (Users and roles).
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
| `screenshots/` | Zrzuty ekranu wybranych sieci |

## Wymagania

- TIA Portal **V21** lub nowszy (STEP 7 Professional / Basic)
- Do symulacji: S7-PLCSIM V21

> Program skompilowany bez błędów. Testy w symulatorze S7-PLCSIM – w przygotowaniu.

---

## Zrzuty ekranu

### Program główny (OB1)
![OB1](screenshots/ob1.png)

### Rozruch układu z warunkami zatrzymania
![Podtrzymanie](screenshots/podtrzymanie.png)

### Kontrola zacięcia – zbocze narastające i nadzór czasu
![Zacięcie](screenshots/zaciecie.png)

### Wspólna lampka alarmowa
![Lampka alarmowa](screenshots/lampka_alarm.png)