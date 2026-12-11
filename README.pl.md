# Vocalizer Automotive 2.1.6 – wersja zgodnościowa dla NVDA 2025

[English](README.md) | Polski | [Slovenčina](README.sk.md)

Ta gałąź zachowuje oryginalny, natywny 32-bitowy sterownik Vocalizer
Automotive 5.5 wydany przez Tiflotecnię jako wersja 2.1.6, z niewielką
poprawką zgodności dla NVDA 2025.x.

Jest ona celowo oddzielona od prac nad 32-bitowym mostem prowadzonych
w gałęziach `main` i `brokered-audio`.

## Przeznaczenie

Vocalizer Automotive jest natywnym 32-bitowym syntezatorem. Ta gałąź jest
przeznaczona dla użytkowników, którzy nadal korzystają z 32-bitowej wersji
NVDA i chcą zachować oryginalne działanie sterownika bez używania mostu
zgodności wymaganego przez 64-bitowe NVDA.

Pozwala to zachować oryginalną integrację i zachowanie Automotive, w tym
natywną obsługę licencji i komunikaty licencyjne.

## Zgodność

- Tylko natywne 32-bitowe NVDA
- Przeznaczona dla NVDA 2025.x
- Nie zawiera 32-bitowego mostu dla 64-bitowego NVDA
- Dla aktualnych 64-bitowych wersji NVDA należy użyć gałęzi `main` lub
  `brokered-audio`

## Instalacja

1. Zainstaluj zbudowany lub pobrany pakiet `.nvda-addon` dla tej gałęzi
   oraz własne zgodne dodatki z głosami Vocalizer Automotive.
2. W menu NVDA otwórz **Vocalizer Automotive > Wprowadź licencję** i w razie
   potrzeby zaimportuj swój plik licencji.
3. Uruchom ponownie NVDA, otwórz okno wyboru syntezatora skrótem
   **NVDA+Control+S** i wybierz **Nuance Vocalizer 5.5**.

Ten pakiet jest przeznaczony wyłącznie dla 32-bitowego NVDA.
Ustawienia głosu i języków opisuje [instrukcja obsługi](addon/doc/pl/readme.md).

## Zmiany względem Vocalizer Automotive 2.1.6

Silnik syntezy ani normalne zachowanie sterownika Vocalizer nie zostały
przebudowane.

Główna poprawka zgodności dotyczy wykrywania urządzenia wyjściowego audio:

- NVDA 2025.1 i nowsze: odczytywane jest `audio.outputDevice`
- Starsze wersje NVDA: używany jest zapasowo starszy
  `speech.outputDevice`
- Jeżeli żadna z tych wartości konfiguracji nie jest dostępna, używane
  jest domyślne urządzenie audio

Pakiet zawiera również utrzymywane tłumaczenia polskie i słowackie oraz
zamierzone aktualizacje lokalizacji zachowane w tej gałęzi archiwalnej.

Zmodyfikowany plik `_vocalizer.py` zawiera wyraźną informację wskazującą
DJ Graco jako autora poprawki zgodności dla NVDA 2025.

## Ważne

Nie jest to oficjalne wydanie Tiflotecnii. Jest to wersja zachowawcza
i zgodnościowa oparta na ostatnim sterowniku Tiflotecnii w wersji 2.1.6.

Nadal wymagane są ważna licencja Vocalizer Automotive oraz zgodne dodatki
z głosami. Przypisane do użytkownika pliki licencji ani oddzielne pakiety
głosów nie są udostępniane w tym repozytorium.

Oryginalny projekt Vocalizer Automotive nie jest już oficjalnie rozwijany
ani wspierany przez Tiflotecnię.

## Pozostałe gałęzie

- `main` – Vocalizer Automotive 2.1.8 Classic bridge
- `brokered-audio` – eksperymentalna wersja brokered audio dla współczesnego
  64-bitowego NVDA
- `legacy-2.1.6-2025` – natywna 32-bitowa wersja 2.1.6 dostosowana do
  NVDA 2025.x

## Budowanie

Budowanie jest oparte na NVDA Add-on Template. W katalogu repozytorium
wykonaj `uv sync --locked`, a następnie `uv run --locked scons`. Pomoc HTML,
pliki MO i manifesty powstają automatycznie. Pakiet z numerem wersji trafia
do `dist`. [Instrukcja budowania](docs/building.md) opisuje wymagane narzędzia,
kontrole i przygotowanie plików silnika dla poszczególnych gałęzi. Dotychczasowe
polecenie `tools/Build-PublicAddon.ps1` uruchamia teraz ten sam mechanizm.

## Licencja

Kod źródłowy sterownika NVDA jest rozpowszechniany na warunkach GNU General
Public License zgodnie z plikiem [gpl.txt](addon/gpl.txt).
