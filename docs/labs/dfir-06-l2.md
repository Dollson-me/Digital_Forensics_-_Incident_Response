# DFIR-06-L2 — Alternate Data Stream (ADS) Forensics

## Cel ćwiczenia

Utworzyć alternatywny strumień i odzyskać go narzędziami dead analysis.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Na testowym NTFS utwórz plik i nazwany strumień z nieszkodliwym tekstem.
2. Wyświetl dir /r i Get-Item -Stream *.
3. Zabezpiecz E01, zamontuj ewfmount, ustal offset mmls, wyodrębnij MFT icat.
4. Przeanalizuj CSV i ADS w Autopsy/PowerForensics.
5. Wyeksportuj strumień i porównaj z tekstem kontrolnym.

## Polecenia

```powershell
Set-Content .\example.txt 'main'
Set-Content -Path .\example.txt -Stream extra -Value 'DFIR training'
Get-Item .\example.txt -Stream *
Get-Content .\example.txt -Stream extra
```
```bash
ewfmount desktop_E01.E01 /mnt/ewf_mount/
mmls /mnt/ewf_mount/ewf1
icat -o 128 /mnt/ewf_mount/ewf1 0 > rawMFT1.mft
analyzeMFT.py -f rawMFT1.mft -o parsed_MFT.csv
```

## Wynik i weryfikacja

Odzysk strumienia i poprawna identyfikacja jego nazwy.

## Powiązana wiedza

- [Teoria i polecenia](../06-windows-dead/ads-carving.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### E01, EWF, TSK i ekstrakcja MFT

```text
pscp.exe -P 22 desktop_E01.E01 sansforensics@10.0.4.20:\tmp
pscp.exe -P 22 desktop_E01.E01 sansforensics@10.0.4.20:/tmp
ewfmount desktop_E01.E01 /mnt/ewf_mount/
mmls /mnt/ewf_mount/ewf1
icat -o 128 /mnt/ewf_mount/ewf1 0 > rawMFT1.mft
analyzeMFT.py -f rawMFT1.mft -o parsed_MFT.csv
```
