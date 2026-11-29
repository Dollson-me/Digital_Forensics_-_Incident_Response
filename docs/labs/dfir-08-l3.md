# DFIR-08-L3 — Process Investigation

## Cel ćwiczenia

Zasymulować zachowanie bind shell i zbadać /proc live.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Na dostarczonym obrazie lub przygotowanej VM z procesem testowym ustal PID i socket.
2. Odczytaj comm, cmdline, fd, maps i exe.
3. Zabezpiecz plik procesu, jeśli nadal jest dostępny.
4. Porównaj hash z /bin/nc i wskaż znaczenie `(deleted)`.

## Polecenia

```bash
ps aux
sudo netstat -naltp
cat /proc/3930/comm
cat /proc/3930/cmdline
ls -la /proc/3930/fd
cat /proc/3930/maps
sudo cp /proc/3930/exe /tmp/recovered
md5sum /tmp/recovered /bin/nc
```

## Wynik i weryfikacja

W przykładzie nazwa procesu nie odpowiada faktycznej funkcji; pominięto polecenia uruchamiające bind shell.

## Powiązana wiedza

- [Teoria i polecenia](../08-linux-forensics/memory-process.md)
- [Wszystkie laboratoria](index.md)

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
