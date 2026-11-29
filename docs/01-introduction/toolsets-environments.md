# Narzędzia i środowiska forensic

| Kategoria | Narzędzia i zastosowanie |
|---|---|
| Acquisition | `dd` — kopia blokowa; FTK Imager — obrazy dysku/RAM i dysków VM; DumpIt (win32dd/win64dd) — pamięć Windows |
| Drive inspection | Autopsy — GUI The Sleuth Kit, analiza bloków, woluminów i systemu plików; FTK — komercyjna analiza; EnCase — obrazy, deszyfrowanie i raporty |
| Memory | Volatility — framework Python, pluginy, profile w wersji 2; Rekall — analiza struktur pamięci z wykorzystaniem informacji debugowania |
| Carving | PhotoRec — odzysk na poziomie bloków niezależnie od FS; Bulk Extractor — wydobywanie artefaktów równolegle; HxD — edytor hex, wyszukiwanie, checksum, wzorce |
| Process | Sysinternals Process Explorer i Process Monitor — procesy, moduły, operacje; podpis producenta nie jest gwarancją, że AV nigdy nie zablokuje narzędzia |
| Network | Wireshark — pakiety i protokoły; NetworkMiner — ekstrakcja obiektów; specjalistyczne narzędzia do np. DVR |

## Dystrybucje i zestawy

**REMnux** — zestaw narzędzi oparty na Ubuntu, analiza statyczna/dynamiczna, reverse engineering, threat intelligence. OVA można importować do hypervisora. **FLARE VM** — Windows z narzędziami malware analysis; historyczna konfiguracja kursowa Windows 7 SP1 lub nowszy, w zajęciach używano także Windows 10. **SIFT Workstation** — środowisko SANS oparte na Ubuntu, dostępne jako OVA lub zestaw narzędzi; disk/memory/network forensics. **CAINE (Computer Aided INvestigative Environment)** — dystrybucja forensic uruchamiana z live USB, wspierająca pracę z obrazami Windows i Linux. **NirSoft Launcher** — przenośne programy Windows pogrupowane w pakiety, można przygotować USB z narzędziami.

## Data leak, metadata i hashing

Wyciek może być zamierzony lub przypadkowy. Źródła: obraz nośnika, pliki odzyskane, metadane, logi, historia USB, RAM. Łącząc je można wykazać pochodzenie danych i sposób ich kopiowania. PhotoRec obsługuje wiele formatów, w historycznym zestawie około 300 typów i 480 rozszerzeń; odzysk jest możliwy nawet po usunięciu lub uszkodzeniu FS, o ile bloki nie zostały nadpisane. W GUI wybierz dysk, typ FS, obszar Free/Whole, formaty i osobny cel odzysku.

**Metadata** — dane opisujące inne dane, np. autor, czas, identyfikator, urządzenie, współrzędne GPS. **EXIF** — metadane obrazów (np. JPEG), mogą zawierać model, numer seryjny, czas i lokalizację zdjęcia. **ExifTool** odczytuje i edytuje metadane wielu formatów. Analizuj kopię.

```bash
exiftool photo.jpg
sha256sum photo.jpg
```

**Hashing** — jednokierunkowa funkcja skrótu; nie jest szyfrowaniem. Umożliwia porównanie plików i weryfikację integralności. **Hash-based carving** porównuje skróty bloków, gdy cały plik nie istnieje, metadane wyczyszczono lub fragmenty usunięto. MD5/SHA-1 występują w starszych narzędziach; dla integralności preferuj SHA-256.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
