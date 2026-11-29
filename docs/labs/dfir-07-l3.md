# DFIR-07-L3 — Zeus

## Cel ćwiczenia

Samodzielnie zbadać obraz pamięci i zlokalizować złośliwy program.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Rozpoznaj profil i procesy.
2. Zbadaj połączenia, DLL, injection i pliki.
3. Sprawdź envars, klucze Winlogon, cmdscan i consoles.
4. Wyeksportuj podejrzane pliki do analizy statycznej i zestaw IOC.

## Polecenia

```bash
vol.py -f zeus.vmem --profile=WinXPSP2x86 dlllist -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 envars -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 filescan
vol.py -f zeus.vmem --profile=WinXPSP2x86 printkey -K 'Microsoft\Windows NT\CurrentVersion\Winlogon'
```

## Wynik i weryfikacja

Przykład Winlogon zawiera dodatkowy `sdra64.exe` w Userinit; brak pełnej odpowiedzi do ćwiczenia.

## Powiązana wiedza

- [Teoria i polecenia](../07-memory-analysis/volatility.md)
- [Wszystkie laboratoria](index.md)
