# DFIR-06-L1 — PowerForensics

## Cel ćwiczenia

Zbadać obraz web servera i ustalić pochodzenie włamania.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zamontuj obraz RO, zidentyfikuj partycje.
2. Zainstaluj i zaimportuj PowerForensics.
3. Odczytaj MFT i rekordy usunięte.
4. Przefiltruj `E:\xampp\*`, policz i grupuj według FNModifiedTime; wybierz 2015-09-03.
5. Porównaj logi Apache i metadane z timeline.

## Polecenia

```powershell
Install-Module -Name PowerForensics
Import-Module PowerForensics
Get-ForensicPartitionTable -Path '\\.\PHYSICALDRIVE1'
$mft = Get-ForensicFileRecord -VolumeName '\\.\E:'
$deleted = $mft | Where-Object {$_.Deleted -like 'True'}
$xampp = $mft | Where-Object {$_.FullName -like 'E:\xampp\*'}
$xampp.Count
$xampp | Group-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd')}
$xampp_filtered = $xampp | Where-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd') -eq '2015-09-03'}
```

## Wynik i weryfikacja

Liczby plików i IP napastnika nie zostały potwierdzone.

## Powiązana wiedza

- [Teoria i polecenia](../06-windows-dead/ntfs-mft.md)
- [Wszystkie laboratoria](index.md)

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
