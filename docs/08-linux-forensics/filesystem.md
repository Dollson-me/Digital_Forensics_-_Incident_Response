# Linux FS — ext4, inodes, journal i TSK

| FS | Architektura i cechy |
|---|---|
| XFS (1994) | B+ tree, wielkie woluminy, journaling, rozbudowana alokacja |
| ext4 (2006) | extents, hashed B-tree dla katalogów, journaling; inodes zamiast MFT |
| Btrfs (2009) | copy-on-write, extents, kompresja, snapshoty |

Historyczne teoretyczne limity tabeli: XFS 8 EB wolumin/plik, ext4 1 EB wolumin / 16 TB plik, Btrfs 16 EB/16 EB; faktyczne limity zależą od formatu i implementacji. Linux może używać tmpfs (ulotny), devtmpfs, SquashFS (RO), ISO9660 i wielu FS naraz; `df -T` pokazuje typy.

**Loop device** mapuje plik na urządzenie blokowe. `losetup -P` skanuje partycje. Ustaw read-only od początku; dla ext4 `noload` ogranicza ryzyko odtwarzania journal. Pracuj na kopii.

```bash
sudo losetup --find --show --read-only --partscan Web_Server.dd
sudo mount -o ro,noload -t ext4 /dev/loop0p1 /mnt/dd
ls -la /mnt/dd
df -T
```

**Inode** — struktura metadanych pliku, zawiera m.in. UID/GID, rozmiar, uprawnienia, czasy, flagi, wskaźniki/extent do danych, link count; nazwa jest przechowywana w wpisie katalogowym. **Journal** zapisuje transakcje metadanych; ext3 wprowadził, ext4 rozwinął. Może zachować ślady tworzenia i usuwania. `fsstat` pokazuje superblock, bloki i inodes; `ils` domyślnie wypisuje usunięte rekordy; `ffind` szuka nazw powiązanych z inode; `jls` wypisuje bloki journal, `jcat` ich zawartość.

```bash
unrar x 'DFIR-08-L2 Hacked.rar'
mmls Hacked.dd
fsstat -f ext4 -o 2048 Hacked.dd
ils -f ext4 -o 2048 Hacked.dd
jls -f ext4 -o 2048 Hacked.dd
jcat -f ext4 -o 2048 Web_Server.dd 4009 | strings
```

Oryginalna pętla z notatek (uzupełniona o filtrowanie nagłówków i poprawkę `dp` → `do`):

```bash
for inode in $(ils -f ext4 -o 2048 Hacked.dd | awk -F '|' '$1 ~ /^[0-9]+$/ {print $1}'); do
  ffind -f ext4 -o 2048 Hacked.dd "$inode"
done
for jnode in $(jls -f ext4 -o 2048 Hacked.dd | grep -v Unallocated | awk -F: '$1 ~ /^[0-9]+$/ {print $1}'); do
  jcat -f ext4 -o 2048 Hacked.dd "$jnode" | strings
  echo -e "\n----$jnode----\n"
done
```

Offset 2048 jest sektorem początkowym w przykładzie, sprawdź `mmls`. Przykład journal serwera WordPress: wpisy `xmlrpc.php`, `wp-blog-header.php`, `wp-signup.php`, `index.php`, `readme.html`, `wp-cron.php`, `wp-login.php`, `wp-settings.php`, `license.txt`, `wp-content`, `wp-mail.php`, `wp-links-opml.php`, `wp-config.php`. Wystąpienie nazwy w journal nie oznacza automatycznie infekcji.

**debugfs** — debugger ext2/ext3/ext4. `lsdel` pokazuje usunięte inodes, `logdump -i <inode>` journal związany z inode; `undel` odzyskuje, wymaga zapisu w FS (tylko na roboczej kopii, ograniczenia ext4). Oryginał otwieraj bez `-w`.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Linux — analiza obrazu Hacked.dd

```text
unrar x DFIR-08-L2\ Hacked.rar
for inode in $(ils -f ext4 -o 2048 Hacked.dd | awk -F "|" '{print $1}'); do ffind -f ext4 -o 2048 Hacked.dd $inode; done
for jnode in $(jls -f ext4 -o 2048 Hacked.dd | grep -v Unallocated | awk -F: '{print $1}'); dp jcat -f ext4 -o 2048 Hacked.dd $jnode | strings; echo -e "\n----$jnode----\n"; done
```
