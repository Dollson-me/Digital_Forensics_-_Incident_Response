# ADS, MFT extraction, file carving i magic numbers

**ADS (Alternate Data Streams)** — dodatkowe nazwane strumienie `$DATA` w NTFS; mechanizm historycznie wspierał kompatybilność Macintosh. Domyślny strumień jest nienazwany, Explorer zwykle nie pokazuje dodatkowych. ADS może przechowywać legalne metadane (Zone.Identifier) lub podejrzane dane. Odczyt i odzysk strumienia należy wykonywać na kopii.

```cmd
dir /r
```
```powershell
Get-Item -Path .\example.txt -Stream *
Get-Content -Path .\example.txt -Stream extra
Get-ForensicAlternateDataStream -Path 'C:\Users\Public\ADS.txt'
```

Dodatkowe ćwiczenie z nieszkodliwym tekstem w testowym NTFS: `Set-Content -Path .\example.txt -Stream extra -Value 'DFIR training'`. W starszym Windows `type` umożliwiał odczyt strumienia, WMIC process call umożliwiał uruchamianie plików; możliwość wykonania ukrytego kodu jest istotnym ryzykiem i wymaga sprawdzenia śladów procesów. Autopsy automatycznie parsuje MFT i ADS; prawy klik → Extract File(s).

## E01 → MFT → CSV

```cmd
pscp.exe -P 22 desktop_E01.E01 sansforensics@10.0.4.20:/tmp
```
```bash
mkdir -p /mnt/ewf_mount
sudo ewfmount desktop_E01.E01 /mnt/ewf_mount/
mmls /mnt/ewf_mount/ewf1
icat -o 128 /mnt/ewf_mount/ewf1 0 > rawMFT1.mft
analyzeMFT.py -f rawMFT1.mft -o parsed_MFT.csv
```

`ewfmount` udostępnia surowy widok E01; `mmls` wypisuje sektory start/end i długości partycji. `icat -o 128 ... 0` wydobywa rekord MFT (numer 0) z partycji zaczynającej się na sektorze 128; offset należy potwierdzić w mmls, inny przykład ma 2048. AnalyzeMFT parsuje rekordy do CSV. CSV otwórz w arkuszu, filtruj usunięte rekordy i czasy.

## Carving

Odzysk usuniętych plików na podstawie zawartości i sygnatur, także bez metadanych FS. Usunięcie nie musi nadpisać bloków. Fragmentacja, TRIM, nadpisanie i szyfrowanie mogą ograniczyć odzysk. Szybkie formatowanie i pełne formatowanie różnią się zachowaniem; nie zakładaj odzyskiwalności. **Magic number** to charakterystyczna sekwencja bajtów formatu, a nie rozszerzenie pliku. Header/footer służą do wyznaczania granic; sygnatura może wystąpić przypadkowo.

| Typ | Sygnatura hex |
|---|---|
| JPEG | `FF D8 FF` (JFIF często `FF D8 FF E0 00 10 4A 46 49 46 00 01`), koniec `FF D9` |
| ZIP, APK/JAR, DOCX/XLSX/PPTX | `50 4B 03 04` |
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| MP3 | np. `FF FB` (nie każdy plik), także ID3 |
| ISO9660 | `43 44 30 30 31` (CD001 w deskryptorze, niekoniecznie offset 0) |
| VMDK sparse | `4B 44 4D 56` |
| PE/EXE | `4D 5A` (MZ), następnie zweryfikuj PE header |
| RAR4 | `52 61 72 21 1A 07 00` |
| RAR5 | `52 61 72 21 1A 07 01 00` |

HxD / `xxd` pokazuje bajty; Binwalk wykrywa osadzone sygnatury, zsteg analizuje obrazy. Plik może zawierać dane dopisane po końcu lub osadzone w strukturze. W przykładzie szkoleniowym Binwalk znalazł PE wewnątrz PNG; sam offset nie dowodzi złośliwości.

```bash
file sample.bin
xxd -l 128 sample.bin
binwalk sample.bin
```


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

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
