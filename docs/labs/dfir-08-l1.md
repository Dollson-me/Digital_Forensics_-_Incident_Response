# DFIR-08-L1 — Forensic Acquisition

## Cel ćwiczenia

Oryginalny opis celu: poznać carving i ukrywanie plików. Kontekst rozdziału: akwizycja danych live Linux.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Przygotuj statyczne binaria na RescueCD i zamontuj RO.
2. Uruchom odbiornik netcat w odizolowanej sieci.
3. Prześlij netstat, lsof, moduły i informacje o OS; odrębne pliki wynikowe.
4. Zapisz hash, przeanalizuj sockety, procesy i pliki.

## Polecenia

```bash
sudo mount -o loop,ro RescueCD.iso /mnt
# Odbiornik:
nc -lp 1337 > net1.txt
# Badany host:
/mnt/busybox-1.23.2/bin/netstat -ant | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
```

## Wynik i weryfikacja

Zebrany zestaw artefaktów; opis celu wygląda na powtórzenie Image Carving, nie rozstrzygamy niespójności.

## Powiązana wiedza

- [Teoria i polecenia](../08-linux-forensics/live-acquisition.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Linux — pozyskiwanie danych przez statyczne binaria

```text
git clone [https://github.com/static-linux/static-binaries-i386](https://github.com/static-linux/static-binaries-i386)
cd static-binaries-i386
rm *.src
sudo apt install net-tools
sudo ssh service start
scp RescueCD.iso adam@10.0.2.15:/home/adam/Desktop
scp RescueCD.iso adam@10.0.2.15:/home/adam/Pulpit
ls -al
sudo mount -o loop,ro RescueCD.iso /mnt
ls -al. /mnt
nc -lp 1337 > net1.txt
/mnt/busybox-1.23.2/bin/netstat -ant | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
/mnt/lsof-4.88/lsof -n -P -l
sudo /mnt/lsof-4.88/lsof -n -P -l
sudo /mnt/lsof-4.88/lsof -n -P -l | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
```
