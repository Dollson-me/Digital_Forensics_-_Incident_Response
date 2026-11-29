# Linux Live Forensics — statyczne binaria, netcat i akwizycja

Linux przechowuje konfiguracje i liczne artefakty w plikach tekstowych; zarówno live, jak i dead forensics korzystają z podobnych struktur. Skrypty mogą automatyzować pozyskanie. Zaufane statycznie linkowane binaria uruchamiane z nośnika RO ograniczają zależność od bibliotek i narzędzi podejrzanego systemu (nie eliminują ryzyka podmienionego kernela). BusyBox dostarcza zestaw poleceń, m.in. netstat. Przygotuj RescueCD z narzędziami poza badanym hostem.

```bash
git clone https://github.com/static-linux/static-binaries-i386
cd static-binaries-i386
# Oryginalnie usuwano *.src przy przygotowaniu nośnika; wykonuj wyłącznie w kopii katalogu narzędzi.
rm *.src
sudo apt install net-tools
sudo service ssh start
scp RescueCD.iso adam@10.0.2.15:/home/adam/Desktop
# alternatywny katalog:
scp RescueCD.iso adam@10.0.2.15:/home/adam/Pulpit
ls -al
sudo mount -o loop,ro RescueCD.iso /mnt
ls -al /mnt
```

W zapisie zajęć `sudo ssh service start` i `ls -al. /mnt` są błędne — powyżej poprawiono kolejność i spację. Statyczne binaria i386 wymagają zgodnego środowiska. Warianty netcat mają różne opcje; kurs używał netcat 0.7.1. `nc` przesyła bajty TCP/UDP bez wbudowanego uwierzytelniania; tylko izolowana sieć labowa. Odbiornik uruchom przed nadawcą, zakończ go i uruchom ponownie dla kolejnego pliku.

Odbiorca (SIFT, przykładowo 10.0.2.11):

```bash
nc -lp 1337 > net1.txt
```

Badany host:

```bash
/mnt/busybox-1.23.2/bin/netstat -ant | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
```

`netstat -ant`: all, numeric, TCP; pokazuje stan LISTEN/ESTABLISHED, adresy lokalne i zdalne. `lsof` (list open files) daje kontekst procesu, pliku, PID, socketu, deskryptora. `-n` nie rozwiązuje nazw hostów, `-P` portów, `-l` nie mapuje UID na nazwę. Uprawnienia wpływają na widoczność.

```bash
sudo /mnt/lsof-4.88/lsof -n -P -l
sudo /mnt/lsof-4.88/lsof -n -P -l | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
cat /proc/modules
cat /etc/os-release
ps aux
```

Moduł kernel to kod działający w jądrze, może ujawnić rootkit; `/proc/modules` wyświetla moduły. W przykładach adres 172.16.0.11 stosowano jako odbiornik dla `os-release`, `netstat`, `lsof`, `kernel_modules` oraz kopii `/etc/passwd` (lista kont, nie hasła). W nowoczesnym środowisku bezpieczniejszy transfer to SCP do kontrolowanego odbiornika. Zapisuj hash otrzymanych danych oraz czas; nie używaj kanału do eksportowania danych poza uprawniony zakres.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Konfiguracja sieci i SSH

```text
win: ipconfig /release
ipconfig /renew
lin: sudo su
dhclient -r
dhclient
service ssh start
```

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
