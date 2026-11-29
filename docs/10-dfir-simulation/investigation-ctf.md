# DFIR Simulation — Capture the Flag

## Scenariusz i zasoby

Policja podejrzewa, że właściciel komputera uzyskał bezprawnie wrażliwe dane. Analityk otrzymuje `memdump.mem` (RAM), `pagefile.sys` (stronicowanie) oraz `hackerWindows.ova` (appliance VM). Zadaniem jest odzyskanie flagi, przy zachowaniu dowodów. Znany SHA-256 OVA: `11da8cdb7b4823a9b4b92d8c220cdfbf5661adf1e46f6ea99f054219517c9890`.

1. Zidentyfikuj formaty, oblicz hash i skopiuj materiał do katalogu roboczego.
2. Importuj kopię OVA do VirtualBox, ustaw sieć izolowaną; nie uruchamiaj oryginału.
3. Zidentyfikuj potencjalne artefakty uwierzytelniania w dostarczonym obrazie (Bulk Extractor). Nie publikuj danych uwierzytelniania. Użyj autoryzowanego dostępu do labowej kopii systemu.
4. Zbadaj pulpit i ślady odinstalowanych aplikacji; Autopsy pozwala wyszukiwać usunięte pliki. Ustal, jakie pliki wyglądają podejrzanie, odzyskaj je do osobnego katalogu.
5. Określ typ i zawartość odzyskanego pliku, wybierz program odczytujący format. Po otwarciu poszukaj pliku wewnętrznego, określ jego typ po magic number, na kopii zmień rozszerzenie.
6. Szukaj wskazówki do hasła archiwum w logach dostarczonego wyzwania; otwórz archiwum i zapisz flagę oraz przebieg analizy.

```bash
sha256sum hackerWindows.ova
file memdump.mem pagefile.sys hackerWindows.ova
bulk_extractor MEMORY.DMP -o Results
```

Bulk Extractor generuje katalog wyników, m.in. pliki tekstowe z artefaktami i histogramami. W notatkach występował też zapis `cd bulk_extractor MEMORY.DMP -o Results`, który nie jest poprawnym wywołaniem `cd`. Właściwe nazwy plików zależą od paczki. **Wynik:** konkretna flaga tej symulacji nie jest ustalona; to osobne ćwiczenie od Final Project z PCAP. Nie należy przenosić odpowiedzi między nimi.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Bulk Extractor

```text
bulk_extractor MEMORY.DMP -o Results
cd bulk_extractor MEMORY.DMP -o Results
```
