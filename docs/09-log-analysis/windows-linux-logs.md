# Log Analysis — Windows, Linux i timeline

Log to automatyczny rekord zdarzenia OS, aplikacji lub urządzenia. Może stanowić unikalny materiał dowodowy i pomagać w troubleshootingu. Kategorie: informational (normalne), debug (diagnostyka), warning (ostrzeżenie), error (błąd), alert (wymaga działania). Źródła: Syslog TCP/UDP 514 (TLS często 6514), SNMP trap (UDP 162), bazy danych, Check Point LEA, Cisco SDEE. Wspólne pola: timestamp i źródło. NTP (UDP 123) synchronizuje zegary; timeline wymaga normalizacji do UTC, zachowania oryginalnej strefy i oceny clock skew.

Windows Event Viewer (`eventvwr.msc`): Windows Logs (Application, Security, Setup, System, Forwarded Events), Applications and Services Logs; logi `.evtx` w `%SystemRoot%\System32\winevt\Logs`. Filter Current Log pozwala ustawić czas, level, source, ID/ranges, wykluczenia (np. `1,3,5-99,-76`); XML pozwala filtrować pola. `EventID` to identyfikator typu zdarzenia, interpretuj z provider/channel.

| ID | Znaczenie |
|---|---|
| 4720 | utworzenie konta |
| 4726 | usunięcie konta |
| 4727 | utworzenie globalnej grupy security-enabled |
| 4624 | logon success |
| 4625 | logon failure |
| 1102 | wyczyszczenie audit log |
| 4732 | dodanie członka do lokalnej grupy security-enabled |
| 4725 | wyłączenie konta |

| LogonType | Znaczenie |
|---|---|
| 2 | Interactive |
| 3 | Network, np. SMB |
| 4 | Batch (scheduled task) |
| 5 | Service |
| 7 | Unlock |
| 8 | NetworkCleartext (poświadczenia przekazane w formie jawnej do pakietu uwierzytelniania; nie musi oznaczać jawnego transportu) |
| 10 | RemoteInteractive (RDP) |
| 11 | CachedInteractive |

PowerShell: historia bieżącej sesji i PSReadLine (`%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine`), logi PowerShell w Event Viewer. Przy fileless attacks pomocne są logi PowerShell (np. dodatkowo 4104, jeśli włączono). `Get-EventLog` jest poleceniem starszym, `Get-WinEvent` wspiera EVTX i filter hashtable.

```powershell
Get-EventLog -LogName Security | Where-Object {$_.Message -like '*failure*'} | Select-Object -Property TimeGenerated
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}
Get-WinEvent -Path .\Security.evtx -FilterXPath '*[System[EventID=4624]]'
```

Microsoft Log Parser 2.2 pozwala zapytać SQL o EVT/EVTX/XML/text, Log Parser Lizard udostępnia GUI, wykresy i wyniki. Przykład zajęciowy:

```cmd
LogParser.exe -i:EVT -o:csv "SELECT * FROM Security.evtx WHERE EventID = '4624' and Message like '%Logon Type: 3%'" > success_logins_net.csv
```

Pole `Message` bywa lokalizowane i formatowane inaczej (tabulatory); niezależne pole `LogonType` w XML jest pewniejsze. Ustal cel, poznaj strukturę danych, dobierz narzędzia; nie czytaj ogromnych logów linia po linii.

## Linux

| `/var/log/` | Dane |
|---|---|
| messages / syslog | sieć, system, shutdown, boot |
| kern.log | kernel warnings/errors |
| auth.log (Debian/Ubuntu), secure (RHEL/CentOS) | logowania, PAM, sudo |
| cron | zadania, czas, host, user i cmd |
| dpkg.log / yum.log | instalacja/usuwanie pakietów |
| boot.log | startup |

```bash
head -n 5 flavours.txt
tail -n 10 /var/log/auth.log
less /var/log/auth.log
grep -i 'failed' /var/log/auth.log
awk '{print $1,$2,$3}' /var/log/auth.log
journalctl --utc --since '2024-05-11 00:00:00'
```

`head`/`tail` domyślnie 10 linii, `more` i `less` stronicują, `grep` dopasowuje, `awk` przetwarza pola. W systemd journal logi mogą nie być zwykłym plikiem tekstowym. Dostęp zależy od uprawnień.

## Statystyka i anti-forensics

Frequency analysis grupuje podobne zdarzenia i liczy częstość; baseline określa normalne zachowanie (np. liczba `su` na godzinę); anomaly detection wykrywa odchylenia. UBA (User Behavior Analytics) stosuje analizę zachowania użytkowników. Cichy atak może wywołać tylko pojedyncze zdarzenie, więc łącz statystykę z kontekstem.

Ataki na logi mogą obejmować host, transmisję, agentów i bazę; cel: ukrywanie zdarzeń, opóźnienie dochodzenia lub zakłócenie monitoringu. Windows ma narzędzie `wevtutil`, czyszczenie Security może pozostawić Event 1102; w Linux pliki mogą być zmieniane przez użytkownika z odpowiednimi prawami. Badaj nieciągłości, wyłączenie agentów, rozbieżności z SIEM, zdarzenia 1102/104 i brak heartbeat. Chroń logi centralnie, kontroluj dostęp, retencję i czas. Oryginalny cel ćwiczenia 09-L3 obejmuje modyfikację i usuwanie logów; operacyjnej sekwencji usuwania śladów systemowych tutaj nie odtwarzamy.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Analiza zdarzeń Windows

```text
Get-EventLog -LogName Security | Where-Object {$_.Message -like "*failure*"} | Select-Object -Property TimeGenerated
LogParser.exe -i:EVT -o:csv "SELECT * FROM Security.evtx WHERE EventID = '4624'and Message like '%Logon Type: 3%'" > success_logins_net.csv
```
