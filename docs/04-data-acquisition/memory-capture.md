# Pozyskiwanie pamięci RAM i maszyn wirtualnych

RAM zawiera procesy, kod, struktury i bieżące dane. Memory mapping przypisuje obszary pamięci urządzeniom i aplikacjom; MMIO pozwala komunikować się ze sprzętem przez adresy pamięci. Raw dump może obejmować pamięć aplikacji i BIOS, ale odczyt MMIO jest trudny ze względu na zmiany; brak nagłówków i magic values utrudnia identyfikację. Crash dump Windows / core dump Linux (ELF32/ELF64) nie obejmuje automatycznie całego firmware. Pamięć zmienia się w czasie, konwersja może zmienić format, a akwizycja sprzętowa kosztuje i może być ograniczona przez granice dostawcy cloud.

| Format | Znaczenie |
|---|---|
| RAW | surowe dane, padding dla luk |
| MEMORY.DMP | zrzut awarii Windows, rozmiar wg ustawień |
| hiberfil.sys | zapis stanu hibernacji Windows |
| pagefile.sys | plik stronicowania na dysku |
| EWF | format obrazów z metadanymi |
| AFF4 | kontener wykorzystywany m.in. przez WinPmem/Rekall |
| HPak | format FastDump |

AFF4 może łączyć powiązane strumienie RAM, dysku i plików, przechowuje metadane oraz obsługuje luki i nieczytelne obszary.

Narzędzia: Comae DumpIt, FastDump, FTK Imager, WinPmem; analiza Volatility i Rekall. FTK Imager: wybierz ikonę RAM/Capture Memory, katalog docelowy, nazwę pliku i opcjonalne pozyskanie pagefile, następnie Capture Memory. Oblicz skrót i sprawdź rozpoznawanie obrazu.

## Drzewo decyzji

```mermaid
flowchart TD
 A{VM?} -->|Tak| B[Snapshot ze stanem RAM / kopia plików VM]
 A -->|Nie| C{Włączony?}
 C -->|Tak| D[Akwizycja RAM + stan sieci i procesów]
 C -->|Nie| E[Pagefile, hiberfil, crash dump, dysk]
 B --> F[Hash i analiza kopii]
 D --> F
 E --> F
```

W VM hypervisor może zapisać metadane i stan pamięci, który jest mapowany do plików hosta. VMware: `.vmem` — backing pamięci VM, `.vmsn` — stan snapshotu, `.vmsd` — metadane snapshotów, `.vmss` — stan suspend. Snapshot bez RAM nie jest dumpem RAM. VirtualBox (historyczny przykład): `VirtualBoxVM.exe --dbg --startvm [VM]` uruchamia konsolę debug, polecenie `.pgmphystofile` pozwala zrzucić pamięć. Składnia i dostępność zależą od wersji.

Windows: `sysdm.cpl` → Advanced → Startup and Recovery → Settings → Write debugging information pozwala sprawdzić konfigurację zrzutu. Domyślna lokalizacja `%SystemRoot%\MEMORY.DMP`; hibernacja zwykle `C:\hiberfil.sys`. Wymuszanie awarii ma wpływ na system i może utracić dane; wyłącznie na disposable VM z zachowaną kopią. W stanie wyłączonym nie uruchamiaj dowodu tylko po to, aby pozyskać RAM.

## Transfer do SIFT

Historyczne ustawienia sieci labowej: Windows `ipconfig /release`, `ipconfig /renew`; Linux `sudo dhclient -r`, `sudo dhclient`; `sudo service ssh start`. Zweryfikuj IP i fingerprint SSH. Konto laboratoryjne `sansforensics` (w notatkach literówka `sansforesics`).

```cmd
pscp.exe -P 22 memdump.mem sansforensics@10.0.4.20:/tmp
```

```bash
sha256sum /tmp/memdump.mem
vol.py -f /tmp/memdump.mem imageinfo
```

Volatility 2: `imageinfo` identyfikuje profil, nie jest samodzielnym testem integralności. Porównaj hash przed i po transferze.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Transfer zrzutu RAM i identyfikacja obrazu

```text
pscp.exe -P 22 memdump.mem sansforensics@10.0.4.20:/tmp
vol.py imageinfo -f memdump.mem
sysdm.cpl
```
