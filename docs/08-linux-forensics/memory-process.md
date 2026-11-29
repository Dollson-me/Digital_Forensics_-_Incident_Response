# Linux RAM, swap i /proc

Linux dzieli RAM na strony. Swap to przestrzeń dysku używana do stronicowania, odpowiednik pagefile. `swapon -s` pokazuje aktywne obszary; `swapon --show` to dodatkowy wariant. Fmem tworzy `/dev/fmem`; załadowanie modułu zmienia RAM. LiME (Linux Memory Extractor) — moduł do zrzutu pamięci, minimalizuje interakcje kernel/userspace, wymaga zgodności z wersją kernela; LiMEaide automatyzuje pozyskanie i profil Volatility. Nie ma gwarancji dopuszczalności dowodu w sądzie tylko na podstawie użytego narzędzia.

```bash
swapon -s
# przykładowe historyczne polecenia, tylko na labie z pasującym modułem:
sudo ./run.sh
sudo dd if=/dev/fmem of=/tmp/memdump.raw bs=1024 count=1024000
sudo make
sudo insmod lime-4.15.0-74-generic.ko 'path=/tmp/memdump.raw format=raw'
```

Count 1024000 × 1024 = 1000 MiB; ustal realny rozmiar i miejsce na zrzut. LiME wymaga nagłówków odpowiedniego kernela. Swap Digger analizuje kopie swap i identyfikuje m.in. URL, maile oraz pozostałości formularzy i danych uwierzytelniania. Wrażliwe wyniki przechowuj tylko w kontrolowanym zbiorze dowodów. Alternatywy Strings, Bulk Extractor. Short practice: ustal lokalizację swap, zabezpiecz kopię, porównaj wynik analizy live i offline; nie publikuj sekretów.

## /proc

Procfs to wirtualny FS udostępniający struktury kernela; nie jest zwykłym tmpfs. Dane procesów znikają po ich zakończeniu. Katalog `/proc/PID/`:

| Obiekt | Znaczenie |
|---|---|
| cmdline | argumenty rozdzielone NUL |
| comm | nazwa procesu |
| cpu (starsze systemy), stat | informacje CPU / stan |
| cwd | bieżący katalog (symlink) |
| exe | odwołanie do wykonywalnego pliku, może być `(deleted)` |
| environ | zmienne środowiskowe (mogą zawierać sekrety) |
| fd | deskryptory, 0 stdin, 1 stdout, 2 stderr, socket:[inode] |
| maps | zakresy pamięci, uprawnienia, offset, biblioteki |
| status | PID, PPID, UID, GID, stan, pamięć |
| mem | pamięć procesu, dostęp kontrolowany |

Przykład z kursu: proces `x99`, PID 3930, nasłuchujący port, ścieżka `/tmp/x99 (deleted)`. Nawet po usunięciu pliku proces może działać i odwołanie `exe` może nadal umożliwiać zabezpieczenie pliku. Notatki demonstrowały proces nazwany `bindshell` i porównanie hasha odzyskanego pliku z `/bin/nc` — celem jest rozpoznanie rzeczywistego pliku mimo zmienionej nazwy. Nie uruchamiaj odzyskanego executable.

```bash
ps aux
sudo netstat -naltp
cat /proc/3930/comm
tr '\0' ' ' < /proc/3930/cmdline
ls -la /proc/3930/fd
cat /proc/3930/maps
readlink /proc/3930/exe
sudo cp /proc/3930/exe /tmp/recovered
md5sum /tmp/recovered
md5sum /bin/nc
sudo apt install binutils
```

`strings environ` odczytuje tekst w pliku środowiska, który może zawierać poufne dane. Przechowuj je w dowodach z ograniczonym dostępem, nie w publicznym repo. PID pochodzi z przykładu i należy potwierdzić na badanym systemie.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Linux — ćwiczenie z analizą procesu

```text
cp /bin/nc /tmp/bindshell
./bindshell -lnvp 1339 > /dev/null &
cp exe /tmp/recovered
md5sum recovered
md5sum /bin/nc
sudo apt install binutils
strings environ
```
