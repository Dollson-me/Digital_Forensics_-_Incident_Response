# DFIR-10-L1 — CTF: DFIR Investigation

## Cel ćwiczenia

Przeprowadzić serię czynności forensic i odzyskać flagę.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zbadaj memdump.mem, pagefile.sys i hackerWindows.ova.
2. Sprawdź hash OVA; importuj kopię do izolowanej VM.
3. Zbadaj ślady aktywności i usunięte pliki w Autopsy.
4. Rozpoznaj format odzyskanych danych i plik wewnętrzny.
5. Znajdź wskazówkę do hasła archiwum w logach zadania, otwórz i odnotuj flagę.

## Wynik i weryfikacja

Brak pełnego zestawu artefaktów CTF i oryginalnej flagi; nie mylić z Final Project.

## Powiązana wiedza

- [Teoria i polecenia](../10-dfir-simulation/investigation-ctf.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Bulk Extractor

```text
bulk_extractor MEMORY.DMP -o Results
cd bulk_extractor MEMORY.DMP -o Results
```
