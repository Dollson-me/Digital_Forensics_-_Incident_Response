# Windows Live — USB, DNS i przeglądarki

Live forensics zbiera ulotne dane zanim znikną. Rejestr, logi, MFT, historia browsera i Bash mogą pozostać na dysku. DNS cache, aktualny stan USB i historia bieżącej sesji mogą zniknąć po restarcie; Prefetch i PSReadLine często są trwałe (nie należy traktować ich zawsze jako ulotnych).

| USB class | Urządzenia |
|---|---|
| 01h | audio |
| 02h/0Ah | komunikacja / modem / sieć |
| 03h | HID: klawiatura, mysz |
| 06h | transfer obrazów PTP/MTP |
| 08h | mass storage |
| 09h | hub |

USB może być wektorem malware i wycieku. Windows Event Viewer → Applications and Services Logs → Microsoft → Windows → DriverFrameworks-UserMode → Operational (jeśli włączone); USBDeview (NirSoft) wyświetla historię/identyfikatory urządzeń. Koreluj serial, czasy, wolumin i użytkownika; sam fakt podłączenia nie dowodzi skopiowania danych.

**DNS cache** przechowuje niedawne odpowiedzi DNS w OS w celu przyspieszenia rozwiązywania nazw. Nie jest historią stron, może obejmować tło i nieudane próby; private mode nie gwarantuje braku śladów systemowych.

```cmd
ipconfig /displaydns
```

## Browser Forensics

History: odwiedzane URL i czasy; bookmarks: zakładki; cache: obrazy, skrypty i inne zasoby, mogą pochodzić z podzasobów; cookies: stan sesji i analityka. Historia/cached data różnią się formatem między przeglądarkami, tryb prywatny ogranicza zapis ale nie zapewnia anonimowości. Google Analytics cookies mogą zawierać identyfikatory i dane sesji; Firefox `moz_formhistory` przechowuje wyrażenia z formularzy, frazy mogą też znajdować się w URL.

| Artefakt | Przykładowa lokalizacja Windows |
|---|---|
| Chrome History | `%LOCALAPPDATA%\Google\Chrome\User Data\Default\History` |
| Chrome Bookmarks | `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Bookmarks` |
| Chrome Cookies | w starszych wersjach `Default\Cookies`; nowsze `Default\Network\Cookies` |
| Firefox cookies | `%APPDATA%\Mozilla\Firefox\Profiles\<profile>\cookies.sqlite` |
| Chrome cache | `User Data\Profile 1\Cache` (zależne od profilu) |
| Firefox cache | `about:cache` |

BrowsingHistoryView (NirSoft) agreguje historię IE, Firefox i Chrome, nie wyświetla cached credentials ani preferencji. Magnet AXIOM obsługuje carving usuniętych artefaktów. Zabezpiecz kopie baz wraz z WAL/SHM, analizuj czasy i profil. Widok autocomplete może pochodzić z lokalnej historii lub synchronizacji; ustal źródło.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
