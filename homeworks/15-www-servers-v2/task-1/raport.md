# Raport wydajności serwera WWW

nginx version: nginx/1.24.0 (Ubuntu)
This is ApacheBench, Version 2.3 <$Revision: 1903618 $>
Liczba rdzeni CPU: 8
Mem:           7.7Gi       488Mi       7.0Gi       3.5Mi       338Mi       7.2Gi
Połączenie: lokalnie w WSL2 przez http://localhost/

# Raport z testu wydajności serwera WWW

- **Data wykonania**: 2026-11-19 11:58:03
- **Maszyna testowa**: sinus-hp-830-g6, 8 rdzeni, 7.7Gi RAM
- **Plik danych**: `wyniki-20261119-113817.csv`
- **Kryterium zaliczenia**: p95 poniżej 400 ms przy zerowej liczbie błędów

## Wyniki pomiarów

| Konkurencja | RPS | p50 [ms] | p95 [ms] | p99 [ms] | Błędy | Ocena |
|---|---|---|---|---|---|---|
| 10 | 48569.6 | 0 | 0 | 1 | 0 | zaliczony |
| 25 | 61921.4 | 0 | 1 | 2 | 0 | zaliczony |
| 50 | 60488.8 | 1 | 1 | 4 | 0 | zaliczony |
| 100 | 43861.6 | 2 | 5 | 10 | 0 | zaliczony |
| 200 | 36995.9 | 3 | 13 | 16 | 0 | zaliczony |
| 400 | 32068.8 | 6 | 27 | 33 | 0 | zaliczony |

## Wnioski automatyczne

- Maksymalna zmierzona przepustowość: **61921.4 RPS** przy konkurencji 25.
- Najwyższa konkurencja spełniająca kryterium (p95 < 400 ms, 0 błędów): **400**.
- W całym zakresie testu nie wystąpił ani jeden błąd.
- Przepustowość przy najwyższej konkurencji spadła o 48% względem maksimum - system jest za punktem załamania.

## Zalecenia

1. Za pojemność operacyjną przyjmij konkurencję o jeden poziom niższą od najwyższej zaliczonej.
2. Powtórz pomiar trzykrotnie i porównaj mediany, zanim uznasz wynik za wiążący.
3. Przed zmianą konfiguracji zapisz obecne wartości jako punkt odniesienia (baseline).
# Raport z testu wydajności serwera WWW

- **Data wykonania**: 2026-11-19 11:58:16
- **Maszyna testowa**: sinus-hp-830-g6, 8 rdzeni, 7.7Gi RAM
- **Plik danych**: `wyniki-20261119-114036.csv`
- **Kryterium zaliczenia**: p95 poniżej 400 ms przy zerowej liczbie błędów

## Wyniki pomiarów

| Konkurencja | RPS | p50 [ms] | p95 [ms] | p99 [ms] | Błędy | Ocena |
|---|---|---|---|---|---|---|
| 10 | 50565.1 | 0 | 0 | 1 | 0 | zaliczony |
| 25 | 46677.7 | 0 | 1 | 2 | 0 | zaliczony |
| 50 | 62582.1 | 1 | 2 | 3 | 0 | zaliczony |
| 100 | 49794.6 | 1 | 5 | 7 | 0 | zaliczony |
| 200 | 51182.3 | 3 | 10 | 14 | 0 | zaliczony |
| 400 | 37544.6 | 5 | 24 | 28 | 0 | zaliczony |

## Wnioski automatyczne

- Maksymalna zmierzona przepustowość: **62582.1 RPS** przy konkurencji 50.
- Najwyższa konkurencja spełniająca kryterium (p95 < 400 ms, 0 błędów): **400**.
- W całym zakresie testu nie wystąpił ani jeden błąd.
- Przepustowość przy najwyższej konkurencji spadła o 40% względem maksimum - system jest za punktem załamania.

## Zalecenia

1. Za pojemność operacyjną przyjmij konkurencję o jeden poziom niższą od najwyższej zaliczonej.
2. Powtórz pomiar trzykrotnie i porównaj mediany, zanim uznasz wynik za wiążący.
3. Przed zmianą konfiguracji zapisz obecne wartości jako punkt odniesienia (baseline).
# Raport z testu wydajności serwera WWW

- **Data wykonania**: 2026-11-19 11:58:26
- **Maszyna testowa**: sinus-hp-830-g6, 8 rdzeni, 7.7Gi RAM
- **Plik danych**: `wyniki-20261119-114423.csv`
- **Kryterium zaliczenia**: p95 poniżej 400 ms przy zerowej liczbie błędów

## Wyniki pomiarów

| Konkurencja | RPS | p50 [ms] | p95 [ms] | p99 [ms] | Błędy | Ocena |
|---|---|---|---|---|---|---|
| 10 | 47197.6 | 0 | 0 | 0 | 0 | zaliczony |
| 25 | 66584.6 | 0 | 1 | 2 | 0 | zaliczony |
| 50 | 62680.2 | 1 | 1 | 6 | 0 | zaliczony |
| 100 | 57615.3 | 1 | 4 | 8 | 0 | zaliczony |
| 200 | 46494.3 | 2 | 11 | 16 | 0 | zaliczony |
| 400 | 34642.2 | 5 | 26 | 28 | 0 | zaliczony |

## Wnioski automatyczne

- Maksymalna zmierzona przepustowość: **66584.6 RPS** przy konkurencji 25.
- Najwyższa konkurencja spełniająca kryterium (p95 < 400 ms, 0 błędów): **400**.
- W całym zakresie testu nie wystąpił ani jeden błąd.
- Przepustowość przy najwyższej konkurencji spadła o 48% względem maksimum - system jest za punktem załamania.

## Zalecenia

1. Za pojemność operacyjną przyjmij konkurencję o jeden poziom niższą od najwyższej zaliczonej.
2. Powtórz pomiar trzykrotnie i porównaj mediany, zanim uznasz wynik za wiążący.
3. Przed zmianą konfiguracji zapisz obecne wartości jako punkt odniesienia (baseline).
