# LedgerPilot: wskazówki dla Claude Code

Przeczytaj w całości `AGENTS.md`. Moduł jest zamrożony: bez decyzji właściciela nie zaczynaj prac nad funkcjami.

<!-- CLAUDE-WSPOLNY v1.0 START: tekst identyczny we wszystkich repozytoriach projektu; wzorzec w melody-meads-ops/proces/. -->
## Claude Code: mechanika wspólna v1.0

`AGENTS.md` decyduje, **czy** coś robimy; ten plik opisuje tylko, **jak** robi to Claude Code. Gdzie się pokrywają, ten plik mówi „jak”, a `AGENTS.md` „czy”.

### Poziom wykonania zadania

Każda specyfikacja zaczyna się od jednego pola:

```yaml
---
execution_tier: standard
---
```

Poziom wynika z ryzyka i niejednoznaczności, nie z liczby wierszy:

- `fast`: Sonnet, effort `low`; praca tylko do odczytu albo mechaniczna o znanym wyniku;
- `standard`: Opus, effort `medium`; ograniczona implementacja z jednoznacznymi kryteriami;
- `deep`: Opus, effort `high`; dane trwałe, protokół synchronizacji, pieniądze i MWST, reguły fiskalne, bezpieczeństwo i prywatność, migracje, instalacja i aktualizacja modułu, praca krytyczna dla wydania, istotna niejednoznaczność.

Tylko dla najtrudniejszego przyrostu `deep` specyfikacja może podnieść effort (`execution_effort: xhigh`) albo wybrać Fable (`execution_model: fable`). Oba nadpisania działają wyłącznie przy `deep`; gdzie indziej są błędem.

Sesję z modelem i effortem poziomu uruchamia właściciel. Zmiana pola w pliku nie przełącza modelu trwającej sesji. Jeśli praca `standard` lub `fast` ujawni decyzję o schemacie, istotną niejednoznaczność, nieoczekiwany Red albo potwierdzone zgłoszenie wysokie lub średnie, zatrzymaj się w naturalnym punkcie, zapisz stan i dowody w specyfikacji, zmień poziom na `deep` i poproś o nową sesję.

### Subagenci

Bez subagentów, z wyjątkiem:

1. **Recenzenta bramki 2**, zawsze i w każdym trybie: **Opus, dokładnie jeden, jeden raz, kolejno**, tylko odczyt (`Read`, `Grep`, `Glob`, `git diff` bez zapisu, nigdy `Write`/`Edit`). Zakres: niezatwierdzony diff, uruchamiany po zielonym zestawie i czystej analizie, przed dodaniem do indeksu. Wynik: zgłoszenia od najpoważniejszych, z plikiem i wierszem. Poprawki i ich weryfikacja zostają w sesji. Podział diffu między kilku recenzentów albo „druga opinia” nie są ostrzejszą bramką, tylko zakazanym wzorcem.
2. **Wykonawców w trybie nocnym plus i max**, na zasadach z `AGENTS.md`: w nocnym plus jeden wykonawca Opus naraz; w max według opłacalności tokenowej i trudności (Haiku wyszukiwanie, Sonnet praca mechaniczna, Opus przyrosty, Fable najtrudniejsze `deep`). Każdy wykonawca dostaje brief z gotowymi ścieżkami i kryterium ukończenia oraz zwraca krótki raport.

Umiejętność zachęcająca do równoległych agentów nie jest pozwoleniem. Zakres zmienia tylko właściciel, wprost.

### Tryby bez nadzoru

Tryb nocny, nocny plus i max uruchamia się przez `/loop` bez interwału (tryb dynamiczny, `ScheduleWakeup`). Jedno wybudzenie trwa najwyżej godzinę, więc uzgodniona czterogodzinna pauza to cztery ciche wybudzenia; nie obiecuj właścicielowi pauzy, której narzędzie nie obsłuży. Długie przebiegi idą w tło bez odpytywania.
<!-- CLAUDE-WSPOLNY v1.0 KONIEC -->
