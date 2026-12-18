# LedgerPilot: zasady dla agentów

Zasady repozytorium dla każdego agenta pracującego nad **LedgerPilot**: publicznym modułem Dolibarra podpowiadającym przypisanie linii bankowych do kont i faktur. Moduł jest uniwersalny: kod, testy i dokumentacja nie zawierają odniesień do konkretnej firmy ani jej danych.

<!-- PROCES-WSPOLNY v1.0 START: tekst identyczny we wszystkich repozytoriach projektu; wzorzec w melody-meads-ops/proces/. Nie edytuj kopii, zmień wzorzec i roześlij. -->
## Proces wspólny v1.0

Ten rozdział jest wspólny dla wszystkich repozytoriów projektu. Rozdział „Ten projekt” niżej dopisuje to, co dotyczy tylko tego repozytorium; jeśli coś w nim jest bardziej szczegółowe, ma pierwszeństwo. Zasady zmienia tylko właściciel i tylko wprost; zadanie nigdy ich nie zmienia.

### Hierarchia instrukcji

Przed zaplanowaniem lub wykonaniem zadania, które zmienia zachowanie:

1. Przeczytaj dokument stanu projektu wskazany w „Ten projekt”.
2. Znajdź właściwą specyfikację przez indeks specyfikacji i przeczytaj tę jedną, nie sąsiednie.
3. Obejrzyj istniejący kod i testy, zanim zaproponujesz nowy kod lub abstrakcję.

Stary plan sprzeczny z kodem lub z dokumentem stanu nie obowiązuje: nazwij sprzeczność i ustal zamierzone zachowanie, zanim podejmiesz istotną decyzję.

### Jedna sesja na przyrost

Jeden przyrost VSDD prowadzi jedna sesja: rozpoznanie, implementacja, testy i przegląd zostają w niej. Pracy nad jednym przyrostem nie dzieli się między agentów. Subagenci są dozwoleni wyłącznie tak, jak opisują to tryby pracy niżej i mechanika w `CLAUDE.md`. Umiejętność (skill) zachęcająca do równoległych agentów nie jest pozwoleniem.

### VSDD: Verified Spec-Driven Development

> Specyfikacja definiuje, TDD buduje, harness testowy dowodzi.

Dla każdego zadania zmieniającego zachowanie:

1. Zdefiniuj albo potwierdź zachowanie, zakres, rzeczy poza zakresem, przypadki brzegowe i kryteria akceptacji w specyfikacji.
2. Każdemu kryterium nadaj sposób weryfikacji (test jednostkowy, integracyjny, kontraktowy, end-to-end, migracyjny albo ręczny).
3. Przed implementacją wskaż brakujący harness: fikstury, buildery, atrapy (zegar, sieć, API Dolibarra), izolowane bazy, konfigurację CI.
4. Logikę nietrywialną implementuj małymi cyklami Red-Green-Refactor. Nowy test musi najpierw upaść z oczekiwanego powodu. W trybie nadzorowanym pokaż ten Red właścicielowi; w trybach bez nadzoru zapisz dowód w specyfikacji.
5. Uruchom właściwą weryfikację i podaj, które kryteria akceptacji dowodzi.

Nie zaczynaj implementacji, gdy istotne zachowanie jest niejednoznaczne. Zapytaj o decyzję, gdy różne rozsądne interpretacje zmieniają zachowanie produktu, dane trwałe, bezpieczeństwo, pieniądze lub podatki, zgodność fiskalną albo publiczne interfejsy.

Zmiany wyłącznie w dokumentacji, formatowaniu, kodzie generowanym i inne mechaniczne nie wymagają sztucznych cykli TDD, ale wymagają proporcjonalnej weryfikacji.

### Podstawowe zasady kodu

- Zaczynaj od przypadku użycia: dla kogo, w jakiej sytuacji, co dostaje. Infrastruktura jest dozwolona, gdy nazywa przypadek, któremu służy. Kod jest kosztem, nie produktem.
- Nie modyfikuj rdzenia Dolibarra. Rozszerzaj go mechanizmami modułów: deskryptor, hooki, triggery, własne endpointy, strony i tabele. Potrzebę zmiany rdzenia zgłoś właścicielowi.
- Preferuj kod, którego nie trzeba utrzymywać, w tej kolejności: to, co już jest w repozytorium, Dolibarr, platforma PHP lub przeglądarki, obecna zależność, dobrze utrzymana biblioteka, własna implementacja. Nowa zależność wymaga decyzji właściciela.
- Bez wartości wpisanych na sztywno: reguły biznesowe, waluty, stawki MWST, precyzja zaokrągleń, teksty dla użytkownika, adresy usług, ścieżki, sekrety, limity czasu. Każda wartość trafia do konfiguracji Dolibarra, modelu domeny, plików językowych albo nazwanej stałej.
- Bez duplikacji: zanim dodasz pomocnika, poszukaj istniejącej implementacji. To samo zachowanie domenowe w kilku miejscach dostaje jedną wspólną implementację; przypadkowe podobieństwo nie uzasadnia abstrakcji.
- Komentarze wyjaśniają intencję, niezmienniki, kompromisy i obejścia, a nie powtarzają kod.
- Kod prosty, jawny i deterministyczny. I/O, sieć, magazyn i framework na krawędziach; logika domeny testowalna niezależnie.
- Wszystko, co przychodzi z zewnątrz (dane użytkownika, pliki bankowe, payloady, żądania), jest niezaufane i walidowane na granicy systemu.
- Pieniądze: w JavaScript liczby całkowite w jednostkach minimalnych, nigdy binarny float; w PHP funkcje cen i zaokrągleń Dolibarra. Zgodność kwot z Dolibarrem jest testowana, nie zakładana.
- Teksty widoczne dla użytkownika w plikach językowych modułu.
- Każde obliczenie pieniędzy i MWST oraz każda ścieżka zapisu ma testy zachowania.
- **Żadnych prawdziwych danych firm ani osób** w kodzie, testach, fiksturach, logach i dokumentacji. Tylko dane fikcyjne z poprawnymi sumami i powiązaniami.
- Nie edytuj plików generowanych ani dostarczonych z zewnątrz (vendor); generuj je ze źródeł.

### Weryfikacja i definicja ukończenia

Zanim uznasz zadanie zmieniające zachowanie za ukończone:

- uruchom formatery i analizę statyczną dla zmienionych plików i usuń nowe zgłoszenia;
- w cyklach TDD uruchamiaj najmniejsze właściwe testy, na koniec pełny właściwy zestaw, a pełny zestaw zawsze, gdy zmiana może dotknąć wspólnego zachowania, danych trwałych, pieniędzy, MWST, synchronizacji albo instalacji modułu;
- zainstaluj lub zaktualizuj moduł na prawdziwym Dolibarrze, gdy zmienił się deskryptor, SQL, uprawnienia albo hooki;
- sprawdź każde kryterium akceptacji i podaj dowód w raporcie;
- przejrzyj końcowy diff: niepowiązane zmiany, duplikacja, wartości na sztywno, nieaktualne komentarze, brakujące testy;
- zakończ raportem, które moduły (katalogi) się zmieniły i dlaczego, po jednym wierszu;
- zmiana widoczna dla użytkownika dodaje jeden punkt do dziennika zmian w tym samym commicie, opisany słowami użytkownika. Po ukończeniu funkcji zaproponuj najmniejsze podbicie wersji `X.Y.Z`, ale **nigdy nie podbijaj wersji bez słowa właściciela**;
- nowa specyfikacja dodaje wiersz do indeksu specyfikacji w tym samym commicie;
- **każdy commit zostawia dokumenty stanu prawdziwe**: status specyfikacji, dokument stanu projektu, indeks. Aktualizujesz je na końcu, po testach i przeglądzie. Plik przekazania opisujący ukończone zadanie przepisujesz dla następnego albo usuwasz.

Nigdy nie twierdź, że kontrola przeszła, jeśli jej nie uruchomiono. Gdy nie da się jej uruchomić, podaj polecenie, powód i pozostałe ryzyko.

### Bramki przeglądu

Każdy commit zmieniający zachowanie przechodzi **dwa** przeglądy, po zielonym zestawie testów i czystej analizie statycznej, przed dodaniem do indeksu Git. Każde zgłoszenie oceń, popraw to, co jest prawdziwe, uruchom bramki ponownie i zapisz zgłoszenia ze statusem w specyfikacji przyrostu.

1. **Przegląd w sesji: poprawność, pieniądze, synchronizacja, bezpieczeństwo.** Prowadzi go sesja, która pisała kod, bo tylko ona zna niezmienniki przyrostu. Pracuj od repozytorium na zewnątrz (szukaj zachowania, zanim uznasz je za nowe), nie czytaj diffu od góry, przytakując mu.
2. **Niezależny przegląd jakości: świeży kontekst, tylko odczyt.** Recenzent bez historii sesji czyta niezatwierdzony diff pod kątem jakości, wartości na sztywno, duplikacji w całym repozytorium, martwego kodu, komentarzy powtarzających kod i wydajności.

Nieudane uruchomienie recenzenta można powtórzyć raz. Jeśli nadal się nie da, przejdź na przegląd w sesji **i powiedz to wprost**. Bramki nigdy nie pomija się po cichu.

### Git

- Push tylko na wyraźne polecenie właściciela albo na podstawie jego stałej decyzji zapisanej w „Ten projekt” (np. push na `main` po każdym zamkniętym przyroście). Bez wydań, bez podbicia wersji i bez force push bez słowa właściciela.
- Jeden deweloper: ukończona praca trafia na `main` przez fast-forward, bez pull requestów; ich rolę pełnią bramki.
- Commit, gdy przyrost jest zamknięty, a bramki zielone; nigdy w połowie kroku i nigdy na czerwonym zestawie.
- Nie pomijaj hooków (`--no-verify`).
- Push raz na zamknięty przyrost, nie po każdym commicie pośrednim; gdy jest CI, sprawdź jego wynik po pushu.
- Przed poleceniem, które może skasować niezatwierdzoną pracę, przeczytaj `git status` i zachowaj to, co tam jest.

### Tryby pracy

Tryb uruchamia właściciel, podając jego nazwę. Bez nazwy obowiązuje tryb nadzorowany. W każdym trybie bramki jakości są identyczne: VSDD z zaobserwowanym Red, oba przeglądy, formatowanie, analiza statyczna, pełny zestaw testów i reguła dziennika zmian. Brak obserwatora to powód, żeby być bardziej rygorystycznym, a nie szybszym.

| | Nadzorowany | Nocny | Nocny plus | Max |
| --- | --- | --- | --- | --- |
| Uruchomienie | domyślny | „tryb nocny” | „tryb nocny plus” | „tryb max” |
| Kto patrzy | właściciel | nikt | nikt | nikt albo właściciel z doskoku |
| Praca | zadanie po zadaniu | kolejka bez przerw do pauzy | jak nocny | do końca kolejki lub budżetu |
| Subagenci | tylko recenzent | tylko recenzent | wykonawca, potem recenzent, kolejno | wykonawcy, gdy opłaca się to tokenowo; recenzent |
| Model wykonawcy | według poziomu zadania | według poziomu zadania | Opus | Haiku, Sonnet, Opus albo Fable według trudności |
| Decyzje bez właściciela | brak | brak | odwracalne, oznaczone | odwracalne, oznaczone |
| Raport | stan w specyfikacji | stan w specyfikacji | raport poranny | raport końcowy |

#### Tryb nocny

- **Pracuj bez przerw** przez uzgodnioną kolejkę. Nie pytaj o to, co rozstrzygają kolejka i plany. Prawdziwe blokady (decyzja o schemacie, istotna niejednoznaczność produktu, pieniądze, MWST lub podatki z dwiema rozsądnymi interpretacjami) zapisz w specyfikacji i zgłoś, a najpierw zrób wszystko, co może iść bez odpowiedzi.
- **Pauzuj przed wyczerpaniem budżetu tokenów, nigdy w połowie kroku.** Przed każdą pauzą stan musi być bezpieczny: zielony zestaw, ukończona praca przejrzana i zatwierdzona, stan i następny krok zapisane w specyfikacji.
- **Długość pierwszej pauzy** uzgadniasz z właścicielem na starcie. Potem każde wybudzenie wznawia pracę, jeśli kolejka nie jest pusta. Zatrzymaj się i czekaj tylko wtedy, gdy następny element naprawdę wymaga odpowiedzi właściciela, i powiedz której.
- **Push** tylko tak, jak pozwala rozdział Git i „Ten projekt”. Kolejka bez nadzoru nigdy nie zawiera wydania.

#### Tryb nocny plus

Tryb nocny z dwoma dodatkami: niewielka pomoc agentów i odwracalne decyzje bez właściciela. Obowiązuje każda zasada trybu nocnego, chyba że ten punkt mówi inaczej.

- **Start (właściciel przy komputerze):** sesja pokazuje kolejkę z zależnościami i zadaje naraz wszystkie otwarte pytania, każde z rekomendacją; uzgadnia budżet (godzina końca albo liczba przyrostów) i pierwszą pauzę; sprawdza listę uprawnień, bo jedno okno zgody zatrzymuje całą noc.
- **Wariant oszczędny jest domyślny:** najwyżej jeden subagent naraz, najpierw wykonawca (Opus, we własnym worktree, prowadzi bramkę 1 i swoje testy celowane), potem recenzent bramki 2. Szerszą równoległość właściciel włącza wprost albo przez tryb max.
- **Sesja główna integruje:** pełny zestaw, testy end-to-end, analiza statyczna zintegrowanego drzewa, wszystko, co dotyka prawdziwego Dolibarra, dokumenty stanu, commit i push.
- **Decyzje odwracalne** (UX, nazewnictwo, wariant w obrębie specyfikacji) sesja podejmuje sama i oznacza w specyfikacji jako **[do potwierdzenia]**, z powodem i odrzuconą alternatywą; trafiają też do dziennika decyzji w raporcie.
- **Warunki zatrzymania:** przy blokadzie przejdź do następnego niezależnego zadania; dwa niepowodzenia tego samego testu z niejasnego powodu odkładają zadanie; gdy wszystko jest zablokowane albo budżet wyczerpany, napisz raport i zakończ w stanie bezpiecznym.
- **Raport poranny** w katalogu raportów wskazanym w „Ten projekt”, zatwierdzony z ostatnim commitem nocy: commity, kontrole uruchomione i nieuruchomione z wynikami, dziennik decyzji [do potwierdzenia], odłożone zadania z powodem, prompt startowy następnej sesji.

#### Tryb max

Tryb do pracy bez przerw aż do zakończenia kolejki. Obowiązują wszystkie zasady trybu nocnego plus, z tymi zmianami:

- **Praca do końca:** sesja kończy, gdy kolejka jest pusta, budżet wyczerpany albo wszystkie pozostałe zadania czekają na decyzję właściciela.
- **Agenci tylko wtedy, gdy to się opłaca tokenowo:** zadanie dostaje osobnego agenta, gdy brief i raport kosztują mniej niż wykonanie go w sesji głównej. Brief zawiera gotowe ścieżki i kryterium ukończenia, raport agenta ma najwyżej kilkanaście wierszy.
- **Model według trudności:** Haiku do wyszukiwania, Sonnet do pracy mechanicznej, Opus do zwykłych przyrostów, Fable do najtrudniejszych zadań poziomu `deep` (schemat, pieniądze i MWST, synchronizacja, bezpieczeństwo, istotna niejednoznaczność), gdy wyższy koszt jest uzasadniony.
- **Równoległość tylko dla zadań niezależnych,** każde we własnym worktree, na rozłącznych plikach. Zadania dotykające schematu, protokołu synchronizacji lub kodu decydującego o kwocie, stawce, zaokrągleniu, płatności czy numerze dokumentu idą kolejno, z jednym wykonawcą naraz.
- **Recenzent bramki 2** pozostaje jeden: Opus, tylko odczyt, jeden naraz.
- **Raport końcowy** jak poranny, plus lista zadań przekazanych agentom (model i uzasadnienie) oraz zużycie budżetu.

#### Nigdy bez właściciela (w żadnym trybie bez nadzoru)

Migracje opublikowanych danych, zmiany opublikowanego protokołu lub formatu, zachowanie pieniędzy, MWST lub podatków z dwiema rozsądnymi interpretacjami, wydanie i podbicie wersji, nowa zależność, usuwanie danych, zmiana licencji, wpisy `git stash`. Takie zadanie się odkłada, nie zgaduje. „Ten projekt” może dopisać kolejne pozycje.

### Przegląd kodu na życzenie

„Zrób code review”, `/code-review` i podobne oznaczają systematyczny przegląd bieżącego diffu lub gałęzi. Wynik to lista zgłoszeń od najpoważniejszych, z plikiem i wierszem, bez zmian w kodzie, chyba że właściciel prosi o poprawki (`--fix`). Osie: poprawność (przypadki brzegowe, pieniądze), bezpieczeństwo (uprawnienia Dolibarra, CSRF, SQL, XSS, wycieki danych), czytelność i utrzymanie, testy, architektura (bez zmian rdzenia, granice modułów). „Ten projekt” może dodać osie. `/code-review ultra` (płatny przegląd w chmurze) uruchamia tylko właściciel.
<!-- PROCES-WSPOLNY v1.0 KONIEC -->

## Ten projekt

### Stan: zamrożone archiwum

Repozytorium nie jest rozwijane ani uruchamiane. Według ADR-0003 w `melody-meads-ops` (do akceptacji) wybrane, sprawdzone elementy (`OwnTransferFilter`, `ProcessorClearingMap`, `IbanAccountLookup`, `AccountMatcher`) przechodzą do modułu propozycji razem z testami i informacją o pochodzeniu; kolejka i obsługa płatności nie. Decyzja F2 jest zastąpiona pomiarem jakości H5 i nie warunkuje podpowiedzi kont. Do tego czasu w repozytorium nie ma prac nad funkcjami. Dozwolone są tylko poprawki bezpieczeństwa i dokumentacja, w trybie nadzorowanym. Wznowienie repozytorium wymagałoby nowej decyzji właściciela. (Wcześniejsza ścieżka wznowienia — same propozycje, poprawki dzierżawy kolejki — jest w historii git.)

### Dokumenty

- Specyfikacja: `docs/categorization-module-spec.md`. Notatki techniczne: `docs/spikes/`.
- Polecenia: `composer install`, testy jednostkowe `vendor/bin/phpunit`.
- Dziennik zmian: `ChangeLog.md`.

### Tryby bez nadzoru

- Nie dotyczą tego repozytorium, dopóki jest zamrożone.
- Nigdy bez właściciela, dodatkowo: wznowienie prac; każda ścieżka tworząca lub cofająca płatności w Dolibarrze.

### Decyzje właściciela

| Data | Decyzja |
| --- | --- |
| 2026-12-16 | Moduł zamrożony do decyzji po pierwszym kwartale pracy z BankImport. |
| 2026-12-16 | Wspólny proces v1.0 dla wszystkich repozytoriów projektu, tryb max, zasady po polsku. |
| 2026-12-16 | Push na `main` po każdym zamkniętym przyroście. Bez wydań, bez podbicia wersji, bez force push. |
| 2026-12-18 | Częściowe odmrożenie: tylko ścieżka „dokumenty → faktury dostawców” (faktury i paragony, wszystkie pozycje, MWST na pozycji bez wartości domyślnej, kurs z daty faktury, bez płatności i bez automatycznego zatwierdzania). Kod od nowa; UpInvoice (GPLv3) tylko jako materiał porównawczy, z zachowaniem informacji o autorach użytego kodu. Do modelu AI tylko dokumenty firm; dostawca wymienny, domyślnie wyłączony. ADR-0002 w `melody-meads-ops`. |
| 2026-12-18 | Częściowe odmrożenie wstrzymane i cofnięte: odczyt dokumentów dostawców powstaje jako osobne narzędzie H1 poza LedgerPilot (ADR-0003 w `melody-meads-ops`, zastępuje ADR-0002 z chwilą akceptacji). LedgerPilot zamrożony w całości do F2. |
| 2026-12-18 | (do akceptacji, ADR-0003 wersja ostateczna po R4) Repozytorium jako zamrożone archiwum; wybrane elementy przechodzą do modułu propozycji z testami i pochodzeniem; F2 zastąpione przez H5. |
