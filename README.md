# O365 Users and Groups

Konsola w stylu „Active Directory Users and Computers” (MMC) dla Microsoft 365 / Entra ID: użytkownicy, grupy, licencje, role, urządzenia, logowania, skrzynki Exchange Online. Działa na Windows, macOS i Linuksie.

*An MMC-style console for Microsoft 365 / Entra ID users, groups, licences, devices and mailboxes - Windows, macOS and Linux.*

To repozytorium zawiera tylko **gotowe paczki** w zakładce [Releases](../../releases/latest). Zainstalowane kopie same sprawdzają tutaj, czy jest nowsza wersja.

## Pobieranie

| System | Plik | Uruchomienie |
|---|---|---|
| Windows | `O365UsersBrowser-<wersja>-windows.zip` | rozpakuj, uruchom `O365UsersBrowser.exe` (okno startowe z wyborem modułów) |
| Windows | `O365UsersBrowser.exe` | ten sam program bez dodatków |
| macOS (aplikacja) | `O365UsersBrowser-<wersja>-macos-app.zip` | rozpakuj, przenieś **O365 Users and Groups.app** do *Aplikacji*, otwórz |
| macOS (Terminal) | `O365UsersBrowser-<wersja>-macos.zip` | rozpakuj, dwuklik `O365UsersBrowser.command` |
| Linux | `O365UsersBrowser-<wersja>-linux.tar.gz` | `tar xzf …`, potem `./launch.sh` |
| Debian / Ubuntu | `o365-users-browser_<wersja>_all.deb` | `sudo apt install ./o365-users-browser_*_all.deb`, potem `o365-users-browser` |

Wymagania:

- **macOS / Linux:** PowerShell 7 (`brew install powershell/tap/powershell` na Macu). Aplikacja macOS wymaga macOS 12 lub nowszego, Apple silicon albo Intel.
- **Windows:** nic dodatkowego.
- **Moduły PowerShell:** brakujący moduł `Microsoft.Graph.Authentication` (a przy Exchange także `ExchangeOnlineManagement`) program proponuje zainstalować przy pierwszym starcie.

**Pierwsze uruchomienie:** pliki nie są podpisane certyfikatem.
- **Windows:** SmartScreen pokaże ostrzeżenie. Kliknij *Więcej informacji → Uruchom mimo to*.
- **macOS:** kliknij aplikację prawym przyciskiem → **Otwórz**. Na macOS 15 i nowszym wejdź w *Ustawienia systemowe → Prywatność i ochrona → Otwórz mimo to*.

Sumy kontrolne wszystkich plików są w `SHA256SUMS.txt` przy każdym wydaniu.

## Wypróbuj bez logowania

- **Windows:** `O365UsersBrowser.exe -Demo` albo `.\O365UsersBrowser.ps1 -Demo`
- **Aplikacja macOS:** przycisk **Try the demo** w oknie startowym
- **Terminal (macOS / Linux):** `pwsh ./O365UsersBrowser.Web.ps1 -Demo`

Tryb demo pokazuje przykładową firmę (użytkownicy, grupy, licencje, urządzenia, logowania) bez połączenia z Microsoftem.

## Co potrafi

- **Przeglądanie:**
  - użytkownicy, działy, grupy (Microsoft 365, Security, dystrybucyjne, dynamiczne),
  - licencje (bezpośrednie i grupowe, błędy, nieużywane licencje z kosztem),
  - jednostki administracyjne i role (z PIM), urządzenia, witryny SharePoint, usunięte konta.
- **Bezpieczeństwo:** ostatnie logowania i nieaktywne konta, rejestracja MFA, nieudane logowania z podpowiedzią przyczyny, audit log katalogu (kto, co i kiedy zmienił), polityki Conditional Access i to, które obejmują użytkownika, wygasające sekrety i certyfikaty aplikacji, ryzykowni użytkownicy (Entra ID P2), zgody aplikacji z uprawnieniami wysokiego ryzyka, podejrzane reguły skrzynek.
- **Tryb zapisu (helpdesk):**
  - reset hasła, blokada i wylogowanie, metody MFA, Temporary Access Pass,
  - nowy użytkownik i kopia istniejącego, edycja atrybutów, grupy, licencje,
  - kreator offboardingu, usuwanie i przywracanie kont,
  - członkowie i właściciele grup, nowe grupy, archiwizacja zespołów Teams, przegląd i usuwanie gości,
  - potwierdzanie ryzyka użytkownika, cofanie zgód aplikacji.
- **Exchange Online:** skrzynki, uprawnienia, aliasy, przekierowania, autoodpowiedzi, skrzynki współdzielone, listy dystrybucyjne, śledzenie wiadomości, rozmiary skrzynek i archiwum, przegląd reguł skrzynek.
- **Urządzenia:** hasła LAPS i klucze BitLocker, akcje Intune (Sync, Restart, Retire, Wipe).
- **Raport tenanta** (HTML + CSV), także automatycznie z Harmonogramu zadań.
- **Wygląd:** jasny i ciemny motyw.
- **Dziennik:** każda zmiana trafia do lokalnego `actions.log`, który nigdy nie zawiera haseł ani kodów.

Program używa delegowanych uprawnień Microsoft Graph aplikacji *Microsoft Graph Command Line Tools*. Działa tylko w granicach ról zalogowanego administratora. Moduły wymagające dodatkowych uprawnień (zapis, Exchange, LAPS/BitLocker, Intune, Conditional Access, ryzykowni użytkownicy, zarządzanie grupami) są domyślnie wyłączone i włącza się je osobno.

## Aktualizacje

- **Windows:** pasek statusu pokazuje *Update available*. Jest też **Help → Check for updates…**.
- **Aplikacja macOS:** program pyta przy starcie, raz na dobę. Jest też **O365 Users and Groups → Check for Updates…**.

Przed instalacją program sprawdza sumę SHA256 pobranego pliku. Sprawdzanie aktualizacji to jedno zapytanie do `api.github.com` o najnowsze wydanie tego repozytorium. Nie są wysyłane żadne dane tenanta ani konta.

## Prywatność

Program łączy się wyłącznie z Microsoftem (Graph, Exchange Online, logowanie) i z GitHubem (sprawdzanie aktualizacji). Działa lokalnie, a wersja przeglądarkowa nasłuchuje tylko na `localhost` z jednorazowym tokenem.
