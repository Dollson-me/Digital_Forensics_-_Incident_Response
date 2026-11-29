# Final Project — Investigate an Attacked Machine

## Cel i środowisko

Dochodzenie obejmuje PCAP `investigate_me.pcap`, maszynę Windows 10, SIFT Workstation/Kali i plik `Investigate_me3.bin`. Celem jest odtworzenie komunikacji, identyfikacja malware, śladu persistence i ukrytego użytkownika oraz odzyskanie flagi z uszkodzonego archiwum. Dwa udokumentowane przebiegi mają różne adresy maszyn analitycznych i daty pracy; wspólne wyniki ruchu odnoszą się do tego samego historycznego PCAP (29 stycznia 2020). Rozdziel adresy środowiska analitycznego od IP w materiale dowodowym.

## 1. Sieć VM i weryfikacja komunikacji

VirtualBox → Settings → Network → Adapter 1 → Enable Network Adapter → Attached to: NAT Network → Name: NatNetwork (obie VM). Wariant A: Windows 10 ma `10.0.2.7`, maskę `255.255.255.0`, bramę `10.0.2.1`, SIFT `10.0.2.15`. Ping z Windows do SIFT i z SIFT do Windows działał (4 wysłane/4 odebrane z Windows, 0% strat). Wariant B: Windows otrzymał `192.168.1.4`, SIFT używany pod `192.168.1.5`; raport pokazuje bramę `10.0.2.1` niepasującą do podsieci — nie traktuj jej jako potwierdzonej konfiguracji routingu. NAT Network pozwala komunikować się VM; do analizy żywego malware preferuj Internal Network bez Internetu.

```cmd
ipconfig
ipconfig /release
ipconfig /renew
ping 10.0.2.15
```
```bash
ifconfig
ip addr
ping 10.0.2.7
```

## 2. SSH na SIFT

```bash
sudo service ssh start
service ssh status
```

Oczekiwany status: `active (running)`, OpenBSD Secure Shell server, port 22, nasłuch IPv4/IPv6.

## 3. Transfer PCAP

PSCP (PuTTY Secure Copy) z Windows; przy pierwszym połączeniu porównaj fingerprint serwera z wiarygodnym odczytem. Wariant A i B:

```cmd
"C:\Program Files\PuTTY\pscp.exe" -P 22 investigate_me.pcap sansforensics@10.0.2.15:/home/sansforensics
pscp.exe -P 22 investigate_me.pcap sansforensics@192.168.1.5:/home/sansforensics/Desktop
pscp.exe -P 22 zeek-installer.sh sansforensics@192.168.1.5:/home/sansforensics/Desktop
```

Wariant A pokazuje najpierw odmowę dostępu, potem udany transfer; wariant B około 7304 kB, 100%. Przykładowy fingerprint z raportu B: `ssh-ed25519 255 87:90:20:a4:cf:f7:aa:f5:f0:87:6c:5b:56:e2:d8:81`; nie akceptuj go dla innej VM. **Uzupełnienie techniczne:** oblicz SHA256 przed/po transferze, aby potwierdzić integralność.

## 4–5. Wireshark: Protocol Hierarchy, Endpoints

Otwórz PCAP w Wireshark → Statistics → Protocol Hierarchy. W obu przebiegach zwrócono uwagę na dużą ilość TLS, multicast DNS i ICMPv6. Następnie Statistics → Endpoints → TCP, posortuj wg Packets/Bytes. Przykładowe wartości widoczne w przebiegu B:

| Endpoint | Port | Pakiety | Bajty (GUI) |
|---|---:|---:|---:|
| 204.79.197.200 | 443 | 791 | 749 kB |
| 20.45.3.193 | 443 | 628 | 639 kB |
| 13.107.21.200 | 443 | 476 | 506 kB |
| 72.246.151.66 | 443 | 469 | 848 kB |
| 192.168.23.130 | 49465 | 343 | 768 kB |
| 192.168.23.130 | 5357 | 471 | 167 kB |

Sama duża liczba pakietów lub TLS nie jest dowodem infekcji; skoreluj wolumen z innymi artefaktami. Powyższe liczby to odczyt wybranych wierszy z GUI, nie pełna tabela endpointów.

## 6. Instalacja Zeek i przejście na Kali

W obu raportach zmieniono SIFT na Kali (w jednym ze względu na czas instalacji). Wariant A pokazuje `zeek version 7.0.0-dev.380`. W B skopiowano `zeek-installer.sh`, uruchomiono go przez `bash` jako root; skrypt nie jest dostępny do inspekcji, więc nie uruchamiaj niezweryfikowanego pliku. Zależności i procedura kompilacji: [Zeek](../14-network-forensics/zeek.md).

```bash
zeek --version
mkdir -p investigation
mv investigate_me.pcap investigation/
cd investigation
```

W A błędna komenda `mdir` dała command not found, a ponowne `mkdir` — File exists; `mkdir -p` jest poprawką.

## 7. Odczyt PCAP

```bash
zeek -r investigate_me.pcap
```

Komunikat z `find-checksum-offloading.zeek` wskazał nieprawidłowe checksumy, które Zeek domyślnie odrzuca. Offload może powodować taki efekt, lecz nie należy automatycznie zakładać przyczyny. Zapisz ostrzeżenie i świadomą decyzję o użyciu `-C`.

## 8. Hashowanie plików

```bash
zeek -Cr investigate_me.pcap /home/hakka/zeek/scripts/policy/frameworks/files/hash-all-files.zeek
```

Wariant A używa ścieżki pod `/home/kali/zeek/scripts/…`. Przy instalacji z poprawnym ZEEKPATH można użyć nazwy policy `policy/frameworks/files/hash-all-files.zeek`. `-C` ignoruje checksum, `-r` odczytuje plik.

## 9. Analiza tunnel.log i files.log

Otwórz `tunnel.log`; występują nagłówki Zeek TSV oraz akcje `Tunnel::DISCOVER` i `Tunnel::CLOSE`, typ `Tunnel::TEREDO`. `id.orig_h` = `192.168.23.130`, `id.resp_h` = `40.81.120.44` lub `40.81.120.45`, port docelowy 3544, źródłowy 54801. Teredo kapsułkuje IPv6 w UDP; jego występowanie nie dowodzi DNS tunnelingu.

```bash
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5 | sort -uk3,3
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5 | sort -uk3,3 | grep dos
```

W wynikach wiele `application/soap+xml`, `application/ocsp-response`, `application/xml`, a także `application/x-dosexec` (PE). Oryginalne sortowanie po 3. polu może usuwać różne pliki tego samego nadawcy, dlatego dodatkowo uruchom filtr bez deduplikacji. Odczyt rekordu PE: data `2020-01-29T11:24:43+0100`, MD5 `01f2fdc2e7024a774f9a94d75c0f9985` (odczyt ze zrzutu; zweryfikuj na PCAP).

## 10. VirusTotal

Wyszukaj hash, nie przesyłaj wrażliwej próbki. Historyczny wynik w obu raportach: **53/72** silników (oraz 1 sandbox) oznaczyło plik jako złośliwy; nazwa `dnscat2-v0.07-client-win32.exe`, rozmiar około 139 kB. SHA-256 widoczny w raporcie: `0db0a02cd3a96550d4490d7537c5d7d75291121604b2172123fa72fc7e397eb5`. Tagi: peexe, runtime-modules, detect-debug-environment, checks-network-adapters, spreader, direct-cpu-clock-access, checks-user-input. Wynik może zmieniać się w czasie. DNSCat2 umożliwia tunelowanie komunikacji przez DNS; jego obecność i transfer są istotnym tropem, nie same w sobie dowodem konkretnej zawartości tunelu.

## 11. ICMPv6 / Teredo w Wireshark

```text
ip.addr == 40.81.120.45 or ip.addr == 40.81.120.44
```

Widoczne Router Solicitation i Router Advertisement (m.in. do `ff02::2`), adresy link-local IPv6. Wireshark może dekodować protokoły wewnątrz tunelu. Porównaj timestampy z tunnel.log i nie myl komunikatów ICMPv6 z DNS.

## 12. Transfer pliku i wskazówka hasła

Wireshark → File → Export Objects → HTTP. W jednym raporcie obiekt ma packet 10191, hostname `192.168.23.129`, MIME `application/x-msdos-program`, około 142 kB (różne jednostki GUI). Nazwa `dnscat2-v0.07-client-win32.exe`. Przebieg HTTP/TCP wskazuje transfer **z 192.168.23.129 do 192.168.23.130**. Wyeksportuj do izolowanego katalogu, oblicz hash i nie uruchamiaj.

```text
ip.addr == 192.168.23.129 && ip.addr == 192.168.23.130
http
ip.src == 192.168.23.130 && dns
```

Drugi zrzut Wireshark dokumentuje dalszą obserwację DNS; odpowiedź zadania brzmi **11900**. Nie jest potwierdzone, że to hasło konta Windows ani hasło końcowego archiwum; traktuj jako odrębną wskazówkę labową.

## 13. Artefakt na dysku

Windows Explorer → Downloads: `dnscat2-v0.07-client-win32` (Application, około 139 KB, modyfikacja 1/29/2020 12:28 PM). Potwierdź zgodność pliku z HTTP export poprzez hash, nie samą nazwę.

## 14–15. Persistence — Autoruns i Startup

Uruchom Sysinternals Autoruns (odczyt), sprawdź Logon/Startup. W raporcie widoczny podejrzany `malicious.exe`, brak weryfikacji wydawcy. Ścieżka: katalog użytkownika `AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`. Explorer pokazuje `malicious` (Application, 1,107 KB, 1/29/2020 12:06 PM) i `strings64` (narzędzie analityczne; wersje 439/467 KB w zrzutach). Nie utożsamiaj dwóch plików malware bez hasha. Oddziel pliki narzędzi dołączonych przez analityka od dowodów.

## 16. Strings i ukryty użytkownik

```cmd
strings64.exe malicious.exe > Malware.txt
net user
```

W pliku strings: `This program cannot be run in DOS mode.`, `Rich`, `UPX0`, `UPX1`, `.rsrc`, `3.08`, `UPX!`. UPX0/UPX1 sugerują pakowanie UPX; końcowa wskazówka `Find The Hidden User Pass`. Tekst Malware.txt ma około 199 KB.

`net user` pokazał Administrator, Daniel, DefaultAccount i Guest; okno User Accounts (`netplwiz`) pokazuje dodatkowo `attacker$` w Users oraz Daniel w Administrators/Users. Rejestr wskazuje `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList`, wartość `attacker$` typu REG_DWORD = 0. To artefakt ukrywania konta w ekranie logowania. Nazwa z `$` nie jest sama dowodem złośliwości. Odczyt:

```powershell
Get-LocalUser
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList'
```

## 17–18. Ustalenie hasła labowego konta

Udokumentowany przebieg używał Mimikatz 2.2.0 x64 na Windows, zrzuty pokazują wyłączone real-time i cloud protection oraz token `NT AUTHORITY\SYSTEM`, a następnie odczyt SAM. Nie zamieszczono operacyjnych komend wyłączania ochrony, elevacji tokenu ani dumpowania poświadczeń. Artefakty dowodowe: RID Administrator 500, Guest 501, DefaultAccount 503, Daniel 1000, attacker$ 1002. W raporcie wskazano dopasowanie testowego skrótu konta attacker$ do wyniku **123123**. Nie publikujemy pełnych hashy innych kont, kluczy SAM/SysKey ani danych SID maszyny. Ten wynik to hasło ćwiczeniowe potrzebne w następnym kroku, nie hasło do rzeczywistej usługi.

## 19. Naprawa nagłówka RAR, odzyskanie flagi

`Investigate_me3.bin` otwarto w HxD. Rozpoznano podobieństwo nagłówka do RAR, ale niezgodność początkowych bajtów. W kopii zmieniono pierwszy bajt na offsecie 0 z `72` na `52`; pierwotne `72 61 72 21` (`rar!`) stało się `52 61 72 21` (`Rar!`), a dalsza sekwencja `1A 07 01 00` wskazuje RAR5. Pracuj wyłącznie na kopii, zapisz hash oryginału i zmodyfikowanego pliku oraz dokładny offset zmian. Zmień rozszerzenie na `.rar` jeśli potrzebne; samo rozszerzenie nie naprawia magic number. WinRAR otworzył zaszyfrowane archiwum po podaniu hasła ćwiczeniowego `123123`. Wewnątrz znajduje się `flag.txt` (w jednym widoku 11 604 B), pokazujący ASCII art. Raport kończy się potwierdzeniem zdobycia flagi; dosłowny tekst grafiki nie jest dostatecznie czytelny, aby go wiernie przepisać.

## IOC i wnioski

| Artefakt | Znaczenie |
|---|---|
| 192.168.23.129 → 192.168.23.130 | kierunek transferu HTTP |
| 40.81.120.44, 40.81.120.45:3544/UDP | endpointy Teredo; nie klasyfikuj automatycznie jako C2 |
| dnscat2-v0.07-client-win32.exe | pobrany plik, detekcja 53/72 w historycznym raporcie |
| malicious.exe w Startup | podejrzany mechanizm autostartu |
| UPX0/UPX1, UPX! | poszlaka pakowania |
| attacker$, RID 1002, UserList=0 | ukryte konto w labie |
| Investigate_me3.bin | archiwum z uszkodzonym nagłówkiem |

Nie dostarczono PCAP, OVA, binariów ani archiwum, więc wyniki są odczytem z dwóch raportów, nie odtworzeniem eksperymentu. Zalecana reakcja (uzupełnienie): izolacja, zabezpieczenie dowodów, sprawdzenie zakresu IOC, usunięcie nieautoryzowanego autostartu i kont dopiero po akwizycji, rotacja poświadczeń i recovery z czystej kopii.

[Zeek](../14-network-forensics/zeek.md) · [Windows Live](../05-windows-live/process-registry-prefetch.md) · [Carving](../06-windows-dead/ads-carving.md) · [Laboratoria](../labs/index.md)
