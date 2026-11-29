# Windows Dead — MBR, GPT, NTFS, MFT i PowerForensics

**Partition** — zakres bloków na dysku, **volume** — logiczny obszar dostępny dla OS, często z FS i literą. Przykład: dysk 1 partycja NTFS C: i FAT32 D:, dysk 2 partycja FAT32 E:. Wolumin nie zawsze odpowiada jednej partycji.

| MBR | GPT |
|---|---|
| pierwszy sektor: boot i tablica partycji | GUID Partition Table; kopie nagłówków i tablic |
| zwykle 2 TiB przy sektorach 512 B | teoretycznie ok. 9,4 ZB przy 512 B, limity OS niższe |
| 4 partycje podstawowe (lub rozszerzona) | typowo 128 w Windows |
| klasyczne BIOS boot | zwykle UEFI boot |
| brak wbudowanych CRC tablicy | CRC i możliwość odzysku kopii |

FAT32: prosty FS, pojedynczy plik do 4 GiB minus 1 B, brak natywnego NTFS EFS, ADS i journalingu. NTFS: duże pliki, journaling metadanych (`$LogFile`), indeksowanie, kompresja, uprawnienia, ADS. VSS (Volume Shadow Copy Service) może udostępnić wcześniejsze wersje bloków/plików, nie jest gwarantowaną pełną kopią zapasową. NTFS jest typowy dla Windows, także inne OS mają sterowniki.

**MFT ($MFT)** — baza rekordów każdego pliku/katalogu; zawiera metadane (timestamps, nazwa, rozmiar, rodzic, atrybuty), niewielkie dane mogą być resident w rekordzie. Po usunięciu rekord i klastry mogą być ponownie użyte; odzysk jest możliwy do nadpisania. `$AttrDef` opisuje typy atrybutów.

| Atrybut | Zawartość |
|---|---|
| `$STANDARD_INFORMATION` | timestamps, flagi, linki/metadane |
| `$ATTRIBUTE_LIST` | odwołania do dodatkowych atrybutów |
| `$FILE_NAME` | nazwa do 255 znaków, rodzic, czasy |
| `$SECURITY_DESCRIPTOR` | informacje bezpieczeństwa |
| `$DATA` | dane lub mapowanie klastrów |
| `$OBJECT_ID` | identyfikator obiektu |
| `$INDEX_ROOT`, `$INDEX_ALLOCATION`, `$BITMAP` | indeksy i alokacja |
| `$VOLUME_NAME`, `$VOLUME_INFORMATION` | metadane woluminu |
| `$REPARSE_POINT`, `$EA`, `$LOGGED_UTILITY_STREAM` | dodatkowe struktury |

MACE: Modified (treść), Accessed (odczyt), Created (utworzenie), Entry Modified (zmiana rekordu). Porównuj `$STANDARD_INFORMATION` (SI) i `$FILE_NAME` (FN); zwykłe API pozwala łatwiej modyfikować SI, rozbieżności nie muszą oznaczać ataku. `$UsnJrnl`, `$LogFile` mogą zachować ślady.

## PowerForensics (Windows PowerShell, historyczne narzędzie)

```powershell
Find-Module PowerForensics
Install-Module -Name PowerForensics
Import-Module PowerForensics
Get-ForensicPartitionTable -Path '\\.\PHYSICALDRIVE1'
Get-ForensicAttrDef -VolumeName '\\.\F:'
$mft = Get-ForensicFileRecord -VolumeName '\\.\E:'
$deleted = $mft | Where-Object {$_.Deleted -like 'True'}
$xampp = $mft | Where-Object {$_.FullName -like 'E:\xampp\*'}
$xampp.Count
$xampp | Group-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd')}
$xampp_filtered = $xampp | Where-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd') -eq '2015-09-03'}
```

PowerShell Gallery może wymagać NuGet; alternatywnie rozpakuj PowerForensics.zip z GitHub do katalogu `$env:PSModulePath`, np. `C:\Program Files\WindowsPowerShell\Modules`, i importuj. `PowerForensicsv2` odnosi się do zgodności ze starszym PowerShell. Funkcje: `Get-ForensicChildItem` — wpisy katalogu, `Copy-ForensicFile` — kopia surowego pliku, `Get-ForensicRegistryKey` — klucze hive, `Get-ForensicPrefetch` — parser Prefetch, `Get-ForensicAlternateDataStream` — ADS. `Set-AuthenticodeSignature` podpisuje skrypt za pomocą certyfikatu, nie gwarantuje nieszkodliwości kodu. [Dokumentacja](https://powerforensics.readthedocs.io/en/latest/). Pracuj na kopii obrazu; wyniki i wsparcie zależą od wersji.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### NTFS, MFT, PowerForensics i podpis skryptu

```text
dir /r
install-module -Name PowerForensics
get-forensicalternatedatastream
get-forensicpartitiontable -path \\.\PHYSICALDRIVE1
$mft = get-forensicfilerecord -volumename \\.\E:
$deleted = $mft | where-object {$_.Deleted -like 'True'}
$xampp = $mft | where-object {$_.FullName -like 'E:\xampp\*'}
$xampp.count
$xampp | group-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd')}
$xampp_filtered = $xampp | where-object {$_.FNModifiedTime.ToString('yyyy-MM-dd') -eq '2015-09-03'}
Set-AuthenticodeSignature
```
