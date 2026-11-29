# DFIR-09-L2 — Event Viewer Tools

## Cel ćwiczenia

Analizować zdarzenia poprzez zapytania SQL.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zabezpiecz Security.evtx.
2. Otwórz Log Parser 2.2 lub Log Parser Lizard.
3. Wybierz format EVT i zapytaj o 4624 Logon Type 3.
4. Wyeksportuj CSV, porównaj z Event Viewer; sprawdź lokalizację tekstu.

## Polecenia

```cmd
LogParser.exe -i:EVT -o:csv "SELECT * FROM Security.evtx WHERE EventID = '4624' and Message like '%Logon Type: 3%'" > success_logins_net.csv
```

## Wynik i weryfikacja

success_logins_net.csv; liczba wyników zależy od EVTX.

## Powiązana wiedza

- [Teoria i polecenia](../09-log-analysis/windows-linux-logs.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Analiza zdarzeń Windows

```text
Get-EventLog -LogName Security | Where-Object {$_.Message -like "*failure*"} | Select-Object -Property TimeGenerated
LogParser.exe -i:EVT -o:csv "SELECT * FROM Security.evtx WHERE EventID = '4624'and Message like '%Logon Type: 3%'" > success_logins_net.csv
```
