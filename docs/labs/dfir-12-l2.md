# DFIR-12-L2 — Malware Sample Investigation

## Cel ćwiczenia

Przeprowadzić podstawową analizę statyczną lab2.exe.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zabezpiecz hash, typ i rozmiar pliku.
2. Odczytaj strings i podpis, przejrzyj PE i zasoby.
3. Wyszukaj hash w VirusTotal bez wysyłania poufnego pliku.
4. Zapisz silniki, klasyfikację, datę i IOC.

## Polecenia

```bash
file lab2.exe
sha256sum lab2.exe
strings -a lab2.exe
```

## Wynik i weryfikacja

Brak lab2.exe, więc nie podano hashy ani detekcji.

## Powiązana wiedza

- [Teoria i polecenia](../12-static-malware/static-analysis.md)
- [Wszystkie laboratoria](index.md)
