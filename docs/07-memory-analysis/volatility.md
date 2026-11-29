# Memory forensics — Volatility, procesy, sieć, injection i dump

**Memory forensics** bada stan RAM w określonym momencie. Przydaje się przy fileless malware i zaszyfrowanych danych: CPU wykonuje instrukcje dostępne w pamięci, więc można odnaleźć ślady kodu, procesów lub połączeń, nawet bez pliku na dysku. Nie każdy sekret musi występować w jawnej formie. Zabezpiecz stan przed restartem.

## Metodyka sześciu kroków

1. Processes — znajdź rogue process i relacje parent/child.
2. DLL & handles — biblioteki, uchwyty, obiekty.
3. Network — sockety, połączenia, URL.
4. Code injection — podejrzane obszary pamięci.
5. Rootkits — porównaj listy i struktury kernel.
6. Dump — wydobądź wybrane obiekty do dalszej analizy.

### Volatility 2 a profile

KDBG (`_KDDEBUGGER_DATA64`) wskazuje struktury systemowe, pomaga identyfikować wersję Windows. Profile określają układ struktur (np. `WinXPSP2x86`, `Win10x64_10586`). `imageinfo` sugeruje profile, liczbę CPU, czas, adres KDBG. Błędny profil może dać fałszywy wynik. Volshell umożliwia przechodzenie między kontekstami procesów, wyświetlanie typów struktur, linked lists i disassembly. `vmwareinfo` odczytuje dodatkowe metadane VM; w obrazie występują struktury np. DBGFCOREDESCRIPTOR (zależne od hypervisora). `imagecopy` konwertuje crash dump na raw.

```bash
vol.py -f cridex.vmem imageinfo
vol.py -f cridex.vmem --profile=WinXPSP2x86 volshell
vol.py imagecopy -f MEMORY.DMP -O crashdump.raw --profile=Win10x64_17134
vol.py -f crashdump.raw imageinfo
```

### Pluginy i funkcje (Volatility 2)

| Plugin | Interpretacja |
|---|---|
| `pslist` | lista EPROCESS, może pominąć ukryte procesy |
| `pstree` | hierarchia PID/PPID |
| `psscan` | wyszukiwanie struktur procesów niezależnie od listy, także zakończonych |
| `psxview` | porównanie źródeł procesów |
| `dlllist -p PID` | DLL, base, size, path |
| `handles` | uchwyty do plików, rejestru, procesów i innych obiektów |
| `connscan` | TCP starszych Windows |
| `sockets` | lokalne porty TCP/UDP i PID, uzupełnia connscan |
| `netscan` | nowsze Windows, połączenia i sockety |
| `malfind` | potencjalna injection (np. wykonywalny, prywatny obszar bez mapowania pliku) |
| `procdump` | zapis procesu jako PE |
| `dlldump` | wydobycie DLL, opcjonalnie PID i base |
| `filescan` | obiekty plików i offsety |
| `dumpfiles` | wydobycie obiektu pod wybranym offsetem |
| `envars` | zmienne środowiskowe, COMPUTERNAME, TEMP, USERPROFILE, PATH |
| `hivelist`, `dumpregistry`, `printkey` | hive i klucze rejestru |
| `cmdscan`, `consoles` | historia poleceń, w starszych Windows również bufor ekranu |
| `evtlogs` | klasyczne logi zdarzeń z RAM |
| `getsids` | SID przypisane procesowi |
| `iehistory` | artefakty IE |
| `modscan` | sterowniki/moduły kernel |

Przykład poprawnej hierarchii: `services.exe` uruchamia `svchost.exe`. W historycznym XP `lsass.exe` ma relację z Winlogon; nowoczesne wersje różnią się. W obrazie Stuxnet zaobserwowano dwa dodatkowe procesy `lsass.exe` z nietypowym PPID `services.exe`. Wielokrotne wystąpienie `services.exe`, `wininit.exe`, `lsass.exe` lub podobna nazwa to sygnał wymagający sprawdzenia, nie samodzielny dowód. Analizuj czas, ścieżkę, podpis, PID i PPID.

## WannaCry i Stuxnet — polecenia ćwiczeniowe

```bash
vol.py imageinfo -f wcry.vmem
vol.py pslist -f wcry.vmem --profile=WinXPSP2x86
vol.py pstree -f wcry.vmem --profile=WinXPSP2x86
vol.py psxview -f wcry.vmem --profile=WinXPSP2x86
vol.py psscan -f wcry.vmem --profile=WinXPSP2x86
vol.py connscan -f wcry.vmem --profile=WinXPSP2x86
vol.py sockets -f wcry.vmem --profile=WinXPSP2x86
strings wcry.vmem | grep -E '^http://' | sort -u
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86 | grep -E 'lsass\.exe' --color
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86 | wc -l
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868
mkdir -p stux
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868 --dump-dir stux
md5sum stux/*.dmp
```

`pslilt` i `pstre` to literówki; wzorzec `lsass.exe|` miał pustą alternatywę i dopasowywał wszystkie linie. PID 680 i 868 odnoszą się do konkretnej próbki. `wc -l` liczy linie, nie dokładną liczbę DLL (nagłówki też są liczone). URL z RAM może nie oznaczać faktycznego połączenia. Koreluj porty, IP, PID, DNS i logi, sprawdź reputację w TIP. Przykład Cridex: URL `http://188.40.0.138:8080/zb/v_01_a/in/cp.php` traktuj wyłącznie jako nieaktywny wskaźnik historyczny, nie odwiedzaj.

**Code injection** — kod w przestrzeni innego procesu, np. DLL injection lub process hollowing. Trop: wykonywalny obszar `PAGE_EXECUTE_READWRITE`, brak file backing, instrukcje. `malfind` generuje false positives (JIT i legalne aplikacje). DLL spoza oczekiwanych lokalizacji to trop, nie dowód. Rootkit może modyfikować struktury systemowe; porównuj wyniki pslist i psscan.

## Zeus — samodzielna analiza

```bash
vol.py -f zeus.vmem --profile=WinXPSP2x86 dlllist -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 filescan | head -n 40
vol.py -f zeus.vmem --profile=WinXPSP2x86 envars -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 printkey -K 'Microsoft\Windows NT\CurrentVersion\Winlogon'
```

Przykład artefaktu: `Userinit` zawiera standardowy `userinit.exe` i podejrzany `sdra64.exe`. Eksportuj podejrzane procesy i pliki do osobnego katalogu (nie wykonuj): `procdump -p PID -D out`, `dlldump -p PID -D out`, `dumpfiles -Q OFFSET -D out` po ustaleniu parametrów. Hash i analiza statyczna pozwalają korelować artefakty. [Volatility 2 Command Reference](https://github.com/volatilityfoundation/volatility/wiki/Command-Reference).

**Uzupełnienie techniczne:** Volatility 3 nie używa `--profile`; np. `vol -f memory.raw windows.info`, `windows.pslist`, `windows.pstree`, `windows.netscan`, `windows.malfind` (nazwy zależne od wydania). Nie mieszaj składni wersji 2 i 3.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### WannaCry — analiza RAM

```text
vol.py imageinfo -f wcry.vmem
vol.py pslilt -f wcry.vmem --profile=WinXPSP2x86
vol.py pstree -f wcry.vmem --profile=WinXPSP2x86
vol.py psxview -f wcry.vmem --profile=WinXPSP2x86
vol.py psscan -f wcry.vmem --profile=WinXPSP2x86
vol.py connscan -f wcry.vmem --profile=WinXPSP2x86
vol.py sockets -f wcry.vmem --profile=WinXPSP2x86
strings wcry.vmem | egrep -e ^http://
```

### Stuxnet — analiza RAM

```text
apt update
apt install firefox
vol.py pstre -f stuxnet.vmem --profile=WinXPSP2x86
vol.py pstre -f stuxnet.vmem --profile=WinXPSP2x86 | grep -P "lsass.exe|" --color
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86 | wc -l
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868 --dump-dir stux
md5sum stux/*.dmp
```
