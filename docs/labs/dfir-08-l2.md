# DFIR-08-L2 — Server Investigation

## Cel ćwiczenia

Zidentyfikować usunięte lub zmienione pliki w obrazie serwera.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Rozpakuj Hacked.rar w osobnym folderze, oblicz hash Hacked.dd.
2. Sprawdź mmls i potwierdź offset partycji 2048.
3. Wypisz inodes przez ils, znajdź nazwy ffind; przeanalizuj journal jls/jcat.
4. Skoreluj z plikami serwera i timeline; nie modyfikuj oryginału.

## Polecenia

```bash
unrar x 'DFIR-08-L2 Hacked.rar'
mmls Hacked.dd
ils -f ext4 -o 2048 Hacked.dd
for inode in $(ils -f ext4 -o 2048 Hacked.dd | awk -F '|' '$1 ~ /^[0-9]+$/ {print $1}'); do
  ffind -f ext4 -o 2048 Hacked.dd "$inode"
done
for jnode in $(jls -f ext4 -o 2048 Hacked.dd | grep -v Unallocated | awk -F: '$1 ~ /^[0-9]+$/ {print $1}'); do
  jcat -f ext4 -o 2048 Hacked.dd "$jnode" | strings
  echo -e "\n----$jnode----\n"
done
```

## Wynik i weryfikacja

Lista inode i śladów modyfikacji; bez obrazu nie ma potwierdzonej odpowiedzi.

## Powiązana wiedza

- [Teoria i polecenia](../08-linux-forensics/filesystem.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Linux — analiza obrazu Hacked.dd

```text
unrar x DFIR-08-L2\ Hacked.rar
for inode in $(ils -f ext4 -o 2048 Hacked.dd | awk -F "|" '{print $1}'); do ffind -f ext4 -o 2048 Hacked.dd $inode; done
for jnode in $(jls -f ext4 -o 2048 Hacked.dd | grep -v Unallocated | awk -F: '{print $1}'); dp jcat -f ext4 -o 2048 Hacked.dd $jnode | strings; echo -e "\n----$jnode----\n"; done
```
