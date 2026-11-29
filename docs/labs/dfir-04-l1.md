# DFIR-04-L1 — Drive Capture

## Cel ćwiczenia

Wykonać obraz dysku przez dd z live media.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Uruchom live media, zabezpiecz źródło przed zapisem.
2. Zidentyfikuj dyski przez lsblk, zweryfikuj osobny cel i jego pojemność.
3. Zamontuj cel i wykonaj kopię blokową z bs 4096 i conv sync,noerror.
4. Zapisz rozmiar, błędy i hash, zabezpiecz oryginał.

## Polecenia

```bash
lsblk
mkdir -p /mnt/F
sudo mount /dev/sdc1 /mnt/F
sudo dd if=/dev/sdb of=/mnt/F/capture.dd bs=4096 conv=sync,noerror
sha256sum /mnt/F/capture.dd
```

## Wynik i weryfikacja

capture.dd i hash; konkretna wartość skrótu zależy od nośnika.

## Powiązana wiedza

- [Teoria i polecenia](../04-data-acquisition/disk-imaging.md)
- [Wszystkie laboratoria](index.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Akwizycja dysku

```text
lsblk
mkdir /mnt/F
sudo su
mount /dev/sdc1 /mnt/F
dd if=/dev/sdb of=/mnt/F/capture.dd bs=4096 cpnv=sync,noerror
```
