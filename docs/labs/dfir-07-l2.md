# DFIR-07-L2 — Stuxnet

## Cel ćwiczenia

Zlokalizować malware w dostarczonym obrazie RAM.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zweryfikuj profil XP SP2 x86.
2. Przejrzyj drzewo, szczególnie lsass.exe i jego parent.
3. Sprawdź DLL PID 680, malfind PID 868.
4. Wyeksportuj podejrzane regiony do stux, oblicz MD5 i wykonaj statyczną analizę.
5. Zapisz proces, PPID i IOC.

## Polecenia

```bash
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86 | grep -E 'lsass\.exe' --color
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86 | wc -l
mkdir -p stux
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868 --dump-dir stux
md5sum stux/*.dmp
```

## Wynik i weryfikacja

W przykładzie dwa dodatkowe lsass.exe mają nieoczekiwany parent; brak pełnego zbioru hashy.

## Powiązana wiedza

- [Teoria i polecenia](../07-memory-analysis/volatility.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Stuxnet — analiza RAM

```text
apt update
apt install firefox
vol.py pstre -f stuxnet.vmem --profile=WinXPSP2x86
vol.py pstre -f stuxnet.vmem --profile=WinXPSP2x86 | grep -P "lsass.exe|" --color
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86 | wc -l
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868 --dump-dir stux
md5sum stux/*.dmp
```
