# Vocalizer Automotive 5.5

Vocalizer Automotive udostępnia głosy Nuance Vocalizer w NVDA.

## Wybór syntezatora i głosu

1. Otwórz okno wyboru syntezatora skrótem **NVDA+Control+S**.
2. Wybierz **Nuance Vocalizer 5.5** i zatwierdź przyciskiem **OK**.
3. W ustawieniach NVDA otwórz kategorię **Głos**, aby wybrać głos i wariant
   oraz dostosować szybkość, wysokość i głośność mowy.

Na liście syntezatorów widnieje ta sama nazwa w 32- i 64-bitowym NVDA.
Ten wariant jest eksperymentalny i może mieć problemy z przerywaniem
oraz kolejnością wypowiedzi.

## Licencja

Do korzystania z głosów potrzebna jest własna ważna licencja Vocalizer Automotive.

Jeśli musisz wprowadzić licencję, w menu NVDA otwórz **Vocalizer Automotive**
i wybierz **Wprowadź licencję**. Wskaż swój plik licencji i uruchom ponownie NVDA
po zakończeniu importu.

Gdy licencja jest już obecna, w menu może być dostępna pozycja **Usuń licencję**
zamiast **Wprowadź licencję**. Usuwa ona licencję z tej kopii NVDA.

## Automatyczne przełączanie języka

Ta funkcja pozwala przypisać głosy do języków:

1. W menu NVDA otwórz **Vocalizer Automotive > Ustawienia automatycznego
   przełączania języka**.
2. Wybierz język na liście **Nazwa języka**.
3. Na liście **Nazwa głosu** wybierz głos, który ma czytać tekst w tym języku.
4. Powtórz wybór dla pozostałych języków i zatwierdź przyciskiem **OK**.

Dostępne są języki i głosy zainstalowane w tej kopii NVDA. W ustawieniach
**Głos** w NVDA włącz automatyczne przełączanie języka. Zmiana głosu zależy
od informacji o języku przekazywanych przez czytany dokument lub aplikację.

## Przyciszanie dźwięku i SonicPitch

W 64-bitowym NVDA 2026.2 i nowszym możesz korzystać z przyciszania dźwięku
innych aplikacji podczas mówienia NVDA. Skrót **NVDA+Shift+D** przełącza
tryby przyciszania.

W tym wariancie SonicPitch może zmieniać wysokość mowy w 64-bitowym NVDA.
W 32-bitowym NVDA SonicPitch nie przetwarza mowy tego syntezatora.

## Rozwiązywanie problemów

### Syntezator nie jest dostępny lub nie mówi

Sprawdź, czy dodatki z głosami Vocalizer Automotive są zainstalowane i włączone
oraz czy licencja jest ważna. Po zmianie głosów lub licencji uruchom ponownie
NVDA. Na liście syntezatorów szukaj nazwy **Nuance Vocalizer 5.5**.

Jeśli nadal nie słychać mowy, sprawdź głośność i wybrane urządzenie wyjściowe NVDA.

### Głos nie zmienia się wraz z językiem

Sprawdź przypisanie głosu do danego języka oraz ustawienie automatycznego
przełączania języka w NVDA. Upewnij się, że dokument przekazuje informację
o języku tekstu i że masz zainstalowany odpowiedni głos.

### Zgłaszanie problemu

Problemy z tą wersją dodatku zgłaszaj w
[repozytorium projektu](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Podaj wersję dodatku i NVDA, używany głos oraz kroki pozwalające odtworzyć problem.
