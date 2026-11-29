# DFIR-04-L4 — Built-in Memory Capture

## Cel ćwiczenia

Utworzyć zrzut pamięci przez ręczne wywołanie awarii systemu.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Użyj wyłącznie disposable VM i wykonaj snapshot.
2. Otwórz sysdm.cpl → Advanced → Startup and Recovery → Settings i sprawdź rodzaj zrzutu oraz lokalizację.
3. Po kontrolowanym zrzucie zabezpiecz MEMORY.DMP; sposób wymuszenia awarii zależy od konfiguracji i nie został podany w pełnej instrukcji.
4. Porównaj obraz z Volatility, oblicz hash.

## Wynik i weryfikacja

Oczekiwany MEMORY.DMP; brak oryginalnego mechanizmu wywołania crash.

## Powiązana wiedza

- [Teoria i polecenia](../04-data-acquisition/memory-capture.md)
- [Wszystkie laboratoria](index.md)
