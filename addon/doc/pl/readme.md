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

### Błąd syntezatora

NVDA może wyświetlić następujący komunikat:

- **Nie można załadować syntezatora vocalizerAutomotive.**
- **Nie można załadować syntezatora vocalizerAutomotive32.**

W oknie błędu NVDA podaje wewnętrzną nazwę sterownika. Na liście syntezatorów
nadal wybierasz **Nuance Vocalizer 5.5**.

Ten błąd może wystąpić, gdy nie ma zainstalowanego głosu albo licencja nie
została zaimportowana lub jest nieważna. Sprawdź:

1. Czy masz zainstalowany i włączony co najmniej jeden dodatek z głosem
   Vocalizer Automotive. Sam sterownik nie zawiera głosów.
2. Czy została zaimportowana Twoja ważna licencja. W razie potrzeby użyj
   **Vocalizer Automotive > Wprowadź licencję** w menu NVDA i wskaż swój plik.

Po uzupełnieniu głosu lub licencji uruchom ponownie NVDA i ponownie wybierz
**Nuance Vocalizer 5.5**. Jeśli błąd nadal występuje, dołącz dokładny komunikat
i odpowiednie wpisy z logu NVDA do zgłoszenia.

### Syntezator wczytuje się, ale nie mówi

Jeśli NVDA przyjmuje wybór syntezatora bez komunikatu o błędzie, lecz nie
słychać mowy, sprawdź głośność NVDA, głośność i wyciszenie w mikserze Windows
oraz urządzenie wyjściowe wybrane w ustawieniach NVDA. Upewnij się też, że
słuchawki lub głośniki są podłączone do właściwego wyjścia.

### Głos nie zmienia się wraz z językiem

Sprawdź przypisanie głosu do danego języka oraz ustawienie automatycznego
przełączania języka w NVDA. Upewnij się, że dokument przekazuje informację
o języku tekstu i że masz zainstalowany odpowiedni głos.

### Zgłaszanie problemu

Problemy z tą wersją dodatku zgłaszaj w
[repozytorium projektu](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Podaj wersję dodatku i NVDA, używany głos oraz kroki pozwalające odtworzyć problem.
