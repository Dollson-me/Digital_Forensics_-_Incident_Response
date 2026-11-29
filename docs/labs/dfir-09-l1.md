# DFIR-09-L1 — Event Viewer Investigation

## Cel ćwiczenia

Wyszukiwać zdarzenia i rozumieć ich strukturę.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Otwórz Event Viewer → Security.
2. Ustaw Filter Current Log i identyfikatory 4624, 4625, 4720, 1102.
3. Sprawdź General i Details/XML, EventID, timestamp, SID i LogonType.
4. Wyeksportuj wyniki, zestaw chronologicznie.

## Polecenia

```powershell
Get-EventLog -LogName Security | Where-Object {$_.Message -like '*failure*'} | Select-Object -Property TimeGenerated
```

## Wynik i weryfikacja

Lista zdarzeń i interpretacja pól.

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
