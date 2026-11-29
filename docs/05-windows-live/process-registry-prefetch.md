# Procesy, Prefetch, MRU, Shimcache i Jump Lists

**Process** — działająca instancja programu. Dowody: PID, PPID, połączenia, modyfikacje FS i rejestru, DLL, ścieżka, argumenty. Prefetch (Windows XP+) optymalizuje uruchamianie; pliki `.pf` w `%SystemRoot%\Prefetch`, nazwa zawiera executable i hash ścieżki, np. `CALCULATOR.EXE-ABBF6B23.pf`. Historyczny limit Windows 10: 1024 pliki. Ta sama nazwa z innej ścieżki może mieć inny hash. WinPrefetchView pokazuje czas, run count i ścieżki.

`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters`, `EnablePrefetcher`: 0 off, 1 application, 2 boot, 3 oba. Uwaga: w materiale wartość 1 opisana jako wyłączona, to błąd. Brak pliku nie dowodzi braku wykonania.

**Registry** — hierarchiczna baza konfiguracji systemu i aplikacji (keys/subkeys/values), np. HKLM\Software\Microsoft\Windows. Regedit (Win+R → `regedit`) umożliwia odczyt. Wartości mogą ujawniać persistence, ustawienia i aktywność. **MRU** (Most Recently Used) — listy ostatnich obiektów. `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer`: `RunMRU`, `Doc Find Spec MRU`, `PrnPortsMRU`, `StreamMRU` (zależne od wersji). RunMRU przechowuje wpisy Run dialog, nie jest kompletną listą wykonanych poleceń.

**AppCompatCache / Shimcache** — mechanizm kompatybilności, ścieżki i czasy modyfikacji plików, w starszych wersjach dodatkowe flagi/czasy. Obecność wpisu nie zawsze dowodzi wykonania. `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache\AppCompatCache`.

**Jump Lists** (Windows 7+) — ostatnie i często używane obiekty danej aplikacji. `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations` i `CustomDestinations`. Koreluj z LNK, Prefetch i MRU; Windows menu Start może pokazywać ostatnie obiekty.

```powershell
Get-Process
Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,ExecutablePath,CommandLine
Get-NetTCPConnection
Get-ChildItem "$env:SystemRoot\Prefetch" -ErrorAction SilentlyContinue
```
Powyższe polecenia PowerShell stanowią dodatkowy przykład odczytu na autoryzowanym hoście.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
