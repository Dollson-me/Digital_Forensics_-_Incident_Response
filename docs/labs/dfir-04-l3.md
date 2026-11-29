# DFIR-04-L3 — Memory Capture

## Cel ćwiczenia

Wykonać zrzut RAM FTK i zweryfikować go Volatility.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. FTK Imager → Capture Memory, wybierz folder i nazwę, opcjonalnie pagefile.
2. Zapisz hash na źródle; sprawdź IP SIFT, uruchom SSH i zweryfikuj fingerprint.
3. Prześlij plik PSCP, porównaj hash.
4. Uruchom imageinfo i zweryfikuj sugerowany profil, a następnie pslist.

## Polecenia

```cmd
pscp.exe -P 22 memdump.mem sansforensics@10.0.4.20:/tmp
```
```bash
sha256sum /tmp/memdump.mem
vol.py imageinfo -f memdump.mem
```

## Wynik i weryfikacja

Zrzut RAM, zgodne hashe i rozpoznany profil.

## Powiązana wiedza

- [Teoria i polecenia](../04-data-acquisition/memory-capture.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Transfer zrzutu RAM i identyfikacja obrazu

```text
pscp.exe -P 22 memdump.mem sansforensics@10.0.4.20:/tmp
vol.py imageinfo -f memdump.mem
sysdm.cpl
```
