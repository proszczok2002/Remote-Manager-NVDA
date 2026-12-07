# Historia wydań

## 1.49 — 2026-12-07

- Jeśli brakuje hosta lub klucza, główny przycisk zmienia się od razu na „Zapisz”. W Ustawieniach przyciski połączenia dotyczą kompletnych stanowisk zaznaczonych do autostartu.
- Połączenia używają stałego portu 6837. Pole portu zniknęło z konfiguracji.
- Pliki do 100 MiB można przesyłać w obu kierunkach, gdy obie strony mają wersję 1.49 lub nowszą. Przy starszej wersji obowiązuje limit odbiorcy lub nadawcy, zależnie od tego, który jest niższy.
- Podczas pomocy przychodzącej „Kopiuj link” kopiuje dane bieżącej sesji.

### English

- If the host or key is missing, the primary button changes to Save immediately. In Settings, connection actions apply to complete stations selected for automatic connection.
- Connections use the fixed port 6837. The port field was removed from configuration.
- Send files up to 100 MiB in either direction when both sides use version 1.49 or later. With an older version, the lower limit applies.
- While receiving help, Copy link uses the current session details.

## 1.48 — 2026-12-07

- Ustawienia mają trzy przyciski dla całego okna. „Połącz teraz” zapisuje ustawienia i uruchamia stanowiska zaznaczone do automatycznego łączenia. „Połącz przy ponownym uruchomieniu NVDA” zapisuje ustawienia na kolejny start. „Anuluj” odrzuca zmiany.
- W oknie `NVDA+Alt+Page Up` te same trzy przyciski działają na wybranym wolnym slocie. Wybranie połączenia przy restarcie włącza autostart tylko tego slotu.

## 1.47 — 2026-12-03

- Remote Manager sam ponawia połączenie, gdy serwer milczy, nie potwierdzi przyłączenia do kanału lub zamknie łącze w połowie wiadomości.
- Przywrócono zgodność połączeń dodatku z NVDA 2025.x i 2026.1.
- Jeśli stan slotu nie zgadza się z odpowiedzią serwera, dodatek odświeża listę uczestników. Po powrocie zdalnego NVDA sterowanie wznawia się w dotychczasowym trybie F11.
- Przy pracy bez nadzoru włącz automatyczne łączenie po stronie zdalnego NVDA. Jeżeli używasz tam wbudowanego Remote Access z NVDA 2026.1, zaktualizuj NVDA do wersji co najmniej 2026.2. [Poprawka NV Access](https://github.com/nvaccess/nvda/pull/20131)

## 1.46 — 2026-11-25

- Na komputerze korzystającym z pomocy zdalnej wybierz `NVDA > Narzędzia > Remote Manager > Schowek > Wyślij do komputera kontrolującego`, aby wysłać tekst ze schowka do pomocnika.
- Polecenie jest też w podmenu `Pomoc do tego komputera`. Obie pozycje są dostępne po połączeniu pomocnika. Tę samą akcję wykonuje `NVDA+Shift+K`.
- Oficjalna strona pokazuje oba odnośniki pobierania oraz opis wydania po polsku i po angielsku.

## 1.45 — 2026-11-18

- Dodano podmenu `NVDA > Narzędzia > Remote Manager > Wsparcie`.
- Dodano odnośniki do PayPal, Revolut i strony autora.
- Niepowodzenie uruchomienia domyślnej przeglądarki jest zgłaszane w dostępnym oknie.
- Zachowano kanał aktualizacji i oficjalne pliki na `proszczok.pl`.

Pełna historia zmian jest dołączona do projektu i kolejnych wydań.

