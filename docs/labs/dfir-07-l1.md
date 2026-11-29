# DFIR-07-L1 — WannaCry

## Cel ćwiczenia

Zbadać obraz RAM i odnaleźć IOC wskazujące infekcję WannaCry.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Sprawdź hash i imageinfo.
2. Uruchom pslist/pstree/psxview/psscan, porównaj procesy.
3. Sprawdź connscan i sockets, połącz z PID.
4. Wyodrębnij URL przy pomocy strings, skoreluj z połączeniami.
5. Zapisz IOC i przesłanki infekcji.

## Polecenia

```bash
vol.py imageinfo -f wcry.vmem
vol.py pslist -f wcry.vmem --profile=WinXPSP2x86
vol.py pstree -f wcry.vmem --profile=WinXPSP2x86
vol.py psxview -f wcry.vmem --profile=WinXPSP2x86
vol.py psscan -f wcry.vmem --profile=WinXPSP2x86
vol.py connscan -f wcry.vmem --profile=WinXPSP2x86
vol.py sockets -f wcry.vmem --profile=WinXPSP2x86
strings wcry.vmem | grep -E '^http://'
```

## Wynik i weryfikacja

Nie podano pełnego wyniku analizy konkretnego wcry.vmem.

## Powiązana wiedza

- [Teoria i polecenia](../07-memory-analysis/volatility.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### WannaCry — analiza RAM

```text
vol.py imageinfo -f wcry.vmem
vol.py pslilt -f wcry.vmem --profile=WinXPSP2x86
vol.py pstree -f wcry.vmem --profile=WinXPSP2x86
vol.py psxview -f wcry.vmem --profile=WinXPSP2x86
vol.py psscan -f wcry.vmem --profile=WinXPSP2x86
vol.py connscan -f wcry.vmem --profile=WinXPSP2x86
vol.py sockets -f wcry.vmem --profile=WinXPSP2x86
strings wcry.vmem | egrep -e ^http://
```
