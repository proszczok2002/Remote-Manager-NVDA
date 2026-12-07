# Remote Manager dla NVDA

Publiczna strona projektu, miejsce pobierania gotowych wydań oraz zgłaszania problemów.
Repozytorium rozwojowe i historia robocza dodatku nie są publikowane na GitHubie.

## Najnowsza wersja

**Remote Manager 1.49** dla NVDA 2025.1 lub nowszego.

- [Pobierz z oficjalnej strony autora](https://proszczok.pl/remotemenager/remoteManager-1.49.nvda-addon)
- [Strona dodatku i instrukcja](https://proszczok.pl/remotemenager/)
- SHA-256: `1469a10398947e8cc412e716438c75413fc1dd8f6fa83b2a2c60aeb6311785eb`

Paczka obsługuje 32-bitowe NVDA 2025.x oraz 64-bitowe NVDA 2026.1–2026.3.

Gdy brakuje danych połączenia, okno pozwala zapisać profil do późniejszego uzupełnienia. W Ustawieniach wspólne akcje dotyczą kompletnych stanowisk zaznaczonych do autostartu, a w oknie `NVDA+Alt+Page Up` dotyczą jednego wolnego slotu. Połączenia zawsze używają portu 6837. Podczas pomocy przychodzącej możesz skopiować link do bieżącej sesji.

## Co potrafi dodatek?

- utrzymuje do pięciu niezależnych stanowisk NVDA Remote Access;
- automatycznie ponawia połączenia po przerwie sieciowej;
- pozwala szybko wybierać komputer i przełączać sterowanie klawiszem F11;
- obsługuje mowę, dźwięki, brajl, klawiaturę i schowek;
- przesyła pliki do 100 MiB w obu kierunkach, gdy obie strony używają wersji 1.49 lub nowszej;
- udostępnia osobne połączenie „Pomoc do tego komputera”;
- sprawdza aktualizacje przez HTTPS i weryfikuje paczki za pomocą SHA-256.

## Instalacja

1. Pobierz plik `.nvda-addon`.
2. Otwórz go i potwierdź instalację w NVDA.
3. Po ponownym uruchomieniu NVDA wybierz `NVDA > Narzędzia > Remote Manager`.

## Aktualizacje

GitHub pełni rolę strony informacyjnej, miejsca pobierania wydań i obsługi zgłoszeń.
Wbudowany aktualizator nadal korzysta wyłącznie z metadanych i paczek publikowanych na
`https://proszczok.pl/remotemenager/`. Wydanie na GitHubie nie zmienia kanału aktualizacji.

## Zgłaszanie problemów i pomysłów

Użyj zakładki **Issues** i wybierz formularz błędu albo propozycji funkcji. Przed dodaniem
logu usuń z niego klucze połączeń, adresy prywatnych serwerów i inne dane, których nie
chcesz publikować.

## Prywatność i bezpieczeństwo

- [Polityka prywatności](https://proszczok.pl/privacy.html)
- Dodatek nie wysyła danych diagnostycznych na GitHub.
- Serwer Remote Access przekazuje ruch sesji; szczegóły bezpieczeństwa są opisane w
  instrukcji dostępnej na stronie dodatku.

## Kod i licencja

To repozytorium nie zawiera osobnego drzewa rozwojowego ani historii źródeł. Paczka
`.nvda-addon` jest jednak archiwum z plikami Pythona i po pobraniu można ją rozpakować
oraz przeczytać jej zawartość. Dodatek jest rozpowszechniany na warunkach GNU GPL w
wersji 2 lub późniejszej. Nie jest to zaciemniony ani technicznie zamknięty plik binarny.

## Wsparcie autora

- [PayPal](https://paypal.me/proszczok)
- [Revolut](https://revolut.me/r_rosiejka)
- [Strona autora](https://proszczok.pl/)

