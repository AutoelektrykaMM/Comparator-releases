# Pliki baz dla HEX COMPARE by AMM

[English version below](#base-files-for-hex-compare-by-amm)

"Analiza pliku" pokazuje, gdzie we wsadzie sterownika leży wybrany kod błędu: jego numer, klasa i maska. Miejsca te zależą od bazy programu sterownika,
dlatego program czyta je z osobnych plików. **Gotowych baz nie dołączamy, każdy tworzy własne.** Program tylko odczytuje wsad, niczego w nim nie zmienia.

## Jak dodać bazę

1. Wczytaj wsad i włącz pasek identyfikacji (ikona etykiety). Zapisz sobie **sterownik** i **bazę programu**.
2. W menu Akcje wybierz "Znane bazy programu", potem "Otwórz katalog baz". Katalog `Bazy` leży obok `HexCompare.exe`.
3. Utwórz w nim plik tekstowy z rozszerzeniem `.json`, jeden na bazę, zapisany jako UTF-8.
4. Kliknij "Odśwież". Plik z błędem będzie na czerwono, z podanym powodem.
5. Uruchom "Analizę pliku". Programu nie trzeba włączać ponownie.

## Przykład

Sterownik, baza i adresy są zmyślone, pokazują tylko zapis:

```json
{
  "sterownik": "MED17.X.X",
  "baza": "X000X",
  "sprawdzone_na": "opis auta",
  "kody": { "adres": "200000", "ile": 500 },
  "listy": [
    { "nazwa": "klasa", "adres": "180000", "bajtow": 1 },
    { "nazwa": "maska", "adres": "190000", "bajtow": 2 },
    { "nazwa": "parametr", "adres": "1A0000", "bajtow": 1 }
  ],
  "kontrola": { "kod": "P0420", "adres": "200320" }
}
```

| Pole | Znaczenie |
|---|---|
| `sterownik`, `baza` | dokładnie tak, jak pokazuje pasek identyfikacji |
| `sprawdzone_na` | dowolny opis, można pominąć |
| `kody` | początek listy numerów błędów (2 bajty na błąd) i liczba błędów na liście |
| `listy` | listy w tej samej kolejności co kody; `nazwa`: `klasa`, `maska` albo `parametr`; `bajtow`: 1 albo 2 |
| `kontrola` | błąd, którego adres numeru znasz na pewno |

Nazwy pól muszą zostać po polsku. Adresy podaje się szesnastkowo, w cudzysłowie, licząc od początku pliku.

## Plik bazy z pomocą sztucznej inteligencji

Masz dwa wsady tego samego sterownika, oryginał i plik z wyłączonym błędem? Plik bazy może z nich zrobić Claude ze skillem `hexcompare-plik-bazy`:

1. Pobierz `hexcompare-plik-bazy.zip` ze strony wydania.
2. Dodaj go w Claude jako skill (musi być włączone uruchamianie kodu). W Claude Code rozpakuj go do katalogu `.claude/skills` w swoim profilu.
3. Daj mu oba pliki, podaj kod wyłączonego błędu i napisz: "zrób plik bazy do HEX COMPARE".

Skill tylko czyta wsady. Gdy para nie pozwala ustalić adresów pewnie, odmawia i podaje powód. W Claude przez przeglądarkę wsady są wysyłane na serwer
usługi. Bez AI wystarczy sam Python 3.10 lub nowszy: `python zrob_baze.py ORYGINAL ZMIENIONY --kod P0420`.

## Jak liczyć adresy

Wszystkie listy mają tę samą kolejność błędów, więc błąd ma na każdej z nich ten sam numer pozycji (pierwsza pozycja = 0):

- adres błędu = początek listy + pozycja × liczba bajtów
- początek listy = adres błędu − pozycja × liczba bajtów

W przykładzie P0420 ma pozycję 400 (szesnastkowo `190`): jego numer jest pod `200000` + 2 × `190` = `200320`, a klasa pod `180000` + `190` = `180190`.

## Co program sprawdza

- Pod adresem z `kontrola` musi być podany kod (albo `0000` / `FFFF`, jeśli numer wymazano).
- Pod adresem z `kody` musi być lista kodów błędów.
- Każda lista musi pasować do kodów, i to lepiej niż po przesunięciu o kilka bajtów. Wykrywa to większość literówek.

Gdy coś się nie zgadza, program pisze "Baza nie pasuje do pliku", podaje powód i nie pokazuje adresów.

## MG1

Wiele wsadów MG1 zawiera spis adresów i program odczytuje listy sam. Plik bazy służy wtedy tylko do oznaczenia, że baza jest sprawdzona, i wystarczą
w nim `sterownik`, `baza` i `sprawdzone_na`.

## Ograniczenia

- Funkcję sprawdzono na wsadach Bosch MED17.4.4 i MG1CS042 do silników benzynowych. Na innych może nie zadziałać.
- Lista kodów musi mieć co najmniej około 200 pozycji i zawierać typowe kody silnika benzynowego, inaczej program jej nie rozpozna.
- Nazwy klasa i maska są zwyczajowe, nie pochodzą z dokumentacji sterownika.

---

# Base files for HEX COMPARE by AMM

"File analysis" shows where a chosen fault code is in an ECU file: its number, class and mask. These places depend on the ECU program base, so the program
reads them from separate files. **No ready bases are included, everyone makes their own.** The program only reads the ECU file, it does not change it.

## How to add a base

1. Load the ECU file and turn on the identification strip (tag icon). Note the **ECU** and the **program base**.
2. In the Actions menu choose "Known Program Bases", then "Open bases folder". The `Bazy` folder is next to `HexCompare.exe`.
3. Create a text file there with the `.json` extension, one per base, saved as UTF-8. Use the example above.
4. Click "Refresh". A file with an error is shown in red, with the reason.
5. Run "File analysis". There is no need to restart the program.

| Field | Meaning |
|---|---|
| `sterownik`, `baza` | ECU and program base, exactly as the identification strip shows them |
| `sprawdzone_na` | "tested on": any description, optional |
| `kody` | start (`adres`) of the list of fault numbers (2 bytes per fault) and the number of faults (`ile`) |
| `listy` | lists in the same order as the codes; `nazwa`: `klasa` (class), `maska` (mask) or `parametr` (parameter); `bajtow`: 1 or 2 bytes per fault |
| `kontrola` | check: a fault (`kod`) whose number address (`adres`) you know for sure |

The field names and the names `klasa`, `maska`, `parametr` must stay in Polish. Addresses are hexadecimal, in quotes, counted from the start of the file.

## Making a base file with AI

Do you have two files of the same ECU, the original and one with a fault disabled? Claude with the `hexcompare-plik-bazy` skill can make the base file:

1. Download `hexcompare-plik-bazy.zip` from the release page.
2. Add it to Claude as a skill (code execution must be on). In Claude Code extract it to the `.claude/skills` folder in your profile.
3. Give it both files and the code of the disabled fault, and write: "make a base file for HEX COMPARE".

The skill only reads the ECU files. If the pair is not enough to find the addresses reliably, it refuses and gives the reason. In Claude in a browser the
files are sent to the service's server. Without AI, Python 3.10 or newer is enough: `python zrob_baze.py ORIGINAL MODIFIED --kod P0420`.

## Calculating addresses

All lists have the faults in the same order, so a fault has the same item number in each of them (the first item = 0):

- fault address = list start + item × bytes per fault
- list start = fault address − item × bytes per fault

In the example P0420 is item 400 (hex `190`): its number is at `200000` + 2 × `190` = `200320` and its class at `180000` + `190` = `180190`.

## What the program checks

- The given code must be at the `kontrola` address (or `0000` / `FFFF` if the number was erased).
- There must be a list of fault codes at the `kody` address.
- Every list must match the codes, and better than when shifted by a few bytes. This catches most typing errors.

If something does not match, the program says "Base does not match the file", gives the reason and shows no addresses.

## MG1

Many MG1 files contain an address directory and the program finds the lists by itself. A base file then only marks the base as tested, and `sterownik`,
`baza` and `sprawdzone_na` are enough.

## Limitations

- Tested on Bosch MED17.4.4 and MG1CS042 files for petrol engines. It may not work on others.
- The list of codes must have at least about 200 items and contain typical petrol engine codes, otherwise the program does not recognise it.
- The names class and mask are customary, they do not come from the ECU documentation.

(c) 2026 Autoelektryka Marcin Misiorowski
