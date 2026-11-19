# Dziennik strojenia Nginksa
#	RPS = ilość obsłużonych żądań przez serwer www na sekunde (requests per second)
#	p50 = mediana czasu odpowiedzi serwera (50% żądań było szybszych, 50% wolniejszych)
#	p95 = 5% żądań odpwiedziało wolniej niż ta wartość
#	p99 = 1% żądań odpwiedziała wolniej niż ta wartość		

## Zmiana 1: Podniesienie worker_connections (768 -> 8192) i worker_rlimit_nofile (65535)
- **Dlaczego**: Domyślne 768 połączeń na worker stanowi niski sufit pod obciążeniem
- **Metryki PRZED (c=400)**: RPS = 37544.6, p50 = 5 ms, p95 = 24 ms, p99 = 28 ms, Błędy = 0
- **Metryki PO (c=400)**: RPS = 28742.24, p50 = 8 ms, p95 = 26 ms, p99 = 31 ms, Błędy = 0
- **Wniosek**: Zmiana nie przyniosla poprawy



## Zmiana 2: Włączenie multi_accept on
- **Dlaczego**: Przyspieszenie opróżniania kolejki akceptacji połączeń przez proces roboczy przy nagłych pikach.
- **Metryki PRZED (c=400)**: RPS = 28742.24, p50 = 8 ms, p95 = 26 ms, p99 = 31 ms, Błędy = 0
- **Metryki PO (c=400)**: RPS = 27692.01, p50 = 10 ms, p95 = 25 ms, p99 = 30 ms, Błędy = 0
- **Wniosek**: Zmiana nie przyniosla poprawy


## Zmiana 3: Włączenie kompresji gzip (level 4, min_length 128)
- **Dlaczego**: Redukcja rozmiaru przesyłanych zasobów tekstowych
- **Metryki PRZED (c=400)**: RPS = 27692.01, p50 = 10 ms, p95 = 25 ms, p99 = 30 ms, Błędy = 0
- **Metryki PO (c=400)**: RPS = 27916.59, p50 = 10 ms, p95 = 24 ms, p99 = 29 ms, Błędy = 0
- **Wniosek**: Zmiana nie przyniosla poprawy
