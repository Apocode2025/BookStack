# CLAUDE.md – BookStack (Apotheken-Fork)

## Zweck
Fork von BookStack (Wiki/Dokumentationsplattform, MIT) zur späteren **internen Nutzung in einer Apotheke**.
Datenschutz (DSGVO, Art. 9 Gesundheitsdaten) hat oberste Priorität. Upstream: codeberg.org/bookstack/bookstack.
Default-Branch: `development`.

## Stack
- PHP ≥ 8.3, Laravel 13, MySQL/MariaDB (Tests nutzen eine eigene DB `bookstack-test`)
- Frontend: TypeScript/JS (esbuild), Sass, Jest (jsdom); Quellen in `resources/`, Build-Ausgabe `public/dist/` (nicht committen)
- Code: `app/` (Namespace `BookStack\`), Konfiguration `app/Config/*.php` (nur über `.env` ändern), Tests `tests/`, Doku `dev/docs/`

## Build & Test
Funktioniert in der Claude-Cloud-Umgebung (verifiziert):
```bash
npm ci                 # JS-Abhängigkeiten
npm run build          # CSS + JS (dev) nach public/dist
npm run test:ci        # Jest: 52 Suites, 906 Tests grün
npm run lint           # ESLint
npm run ts:lint        # tsc --noEmit
```
PHP (Standardweg laut `dev/docs/php-testing.md`, in der Cloud-Umgebung **nicht** verifiziert):
```bash
composer install
# Test-DB: Host 127.0.0.1, User/Passwort/DB jeweils "bookstack-test" (nur lokal!)
# oder TEST_DATABASE_URL="mysql://user:pass@host:port/db" in der Umgebung setzen
composer refresh-test-database               # Test-DB migrieren + mit Dummy-Daten seeden
composer test                              # bzw. php vendor/bin/phpunit tests/HomepageTest.php
composer lint / composer format / composer check-static   # phpcs / phpcbf / phpstan
```
**Bekannte Blockade in der Cloud-Umgebung:** `composer install` scheitert, weil
`ssddanbrown/htmldiff` und `ssddanbrown/asserthtml` nur von `codeberg.org` geladen werden können
(Host nicht freigegeben) und GitHub-Zip-Downloads (`api.github.com/.../zipball`) für nicht
angehängte Repos gesperrt sind. `composer install --prefer-source` holt alle GitHub-Pakete per git;
offen bleiben die zwei Codeberg-Pakete und `phpstan/phpstan` (nur dist). Lösung: `codeberg.org`
im Environment freigeben. Danach braucht es noch eine lokale MariaDB für die PHP-Tests.

## Code-Konventionen
- PHP: PSR-12 (`phpcs.xml`), Methoden camelCase; Testmethoden `test_snake_case`, Klassen enden auf `Test`, erben `Tests\TestCase`.
- JS/TS: ESLint-Config `eslint.config.mjs`; nur Quellen in `resources/` bearbeiten, nie `public/dist`.
- Konfigurationsoptionen gehören in `.env` (siehe `.env.example.complete`), nicht in `app/Config`.
- Upstream-Code möglichst nicht umbauen (Merge-Fähigkeit mit Upstream erhalten); Anpassungen über `.env`/Themes (`themes/`).

## Datenschutz-Regeln (verbindlich)
1. **Niemals echte Personen-, Patienten-, Kunden- oder Mitarbeiterdaten** anlegen, committen oder in Tests/Seeds/Screenshots/Logs verwenden. Nur synthetische Testdaten (z. B. Faker, `example.com`, „Max Mustermann“).
2. **Keine Secrets** (Passwörter, Tokens, API-Keys, `APP_KEY`, Zertifikate/Schlüssel) und **keine echten Hostnamen/IPs** der Apotheke ins Repo. `.env` bleibt lokal; Beispiele nur mit Platzhaltern.
3. **Keine Issues, PRs oder Kommentare im Upstream-Projekt.** PRs nur an den Fork, immer explizit:
   `gh pr create --repo Apocode2025/BookStack --base development` (ohne `--repo` zielt gh auf Upstream!).
4. **Nie direkt auf `development` pushen**; Arbeit auf `claude/*`-Branches.
5. Keine Datenbank-Dumps, Uploads (`public/uploads`, `storage/uploads`), Backups oder Logs committen – sie können Gesundheitsdaten enthalten (siehe `.gitignore`).
6. Secret-Scan: `.github/workflows/secret-scan.yml` (gitleaks-CLI, Regeln in `.gitleaks.toml`). Funde nie per Allowlist „wegkonfigurieren“, ohne zu prüfen, dass es ein reines Test-Fixture ist.
7. Keine neuen externen Dienste/CDNs/Fonts/Tracker einbauen; Software muss offline im Apothekennetz laufen können.

### Externe Verbindungen („Nach-Hause-Telefonieren“) – Befund & Abschaltung
BookStack hat **keine Telemetrie, Analytics oder automatische Update-Prüfung** (nur statische Links auf
die Codeberg-Release-Seite in Einstellungen/Fehlerseite). Keine externen CDNs/Webfonts im Frontend.
Externe Aufrufe per Default, für den Apothekenbetrieb in `.env` setzen:

| Default-Verhalten | Abschalten |
|---|---|
| **Gravatar**: Avatare werden mit MD5-Hash der E-Mail von `gravatar.com` geladen (Leak von Mitarbeiter-E-Mails) | `DISABLE_EXTERNAL_SERVICES=true` und `AVATAR_URL=false` (leer lassen reicht nur zusammen mit dem ersten) |
| **draw.io/diagrams.net**: Editor als iframe von `embed.diagrams.net` | `DRAWIO=false` (oder `DISABLE_EXTERNAL_SERVICES=true`) bzw. eigene interne Instanz als URL |
| **iframe-Quellen** erlaubt: `*.draw.io`, YouTube, Vimeo | `ALLOWED_IFRAME_SOURCES=""` (bzw. nur interne Hosts) |
| **Serverseitige Requests (Webhooks etc.)** an beliebige Hosts (`ALLOWED_SSR_HOSTS="*"`) | `ALLOWED_SSR_HOSTS="https://intern.example"` – nur interne Ziele; Webhooks senden Inhalte/Benutzernamen nach außen |
| Social-Login (GitHub/Google/Azure…), OIDC/SAML/LDAP | nur aktiv, wenn konfiguriert – nicht setzen bzw. nur internen IdP verwenden |
| E-Mail-Versand | `MAIL_*` auf internen Mailserver |

### Default-Einstellungen mit Datenschutzrelevanz
- **Standard-Admin `admin@admin.com` / `password`** (Migration `2014_10_12_000000_create_users_table.php`): sofort nach Installation ändern bzw. löschen.
- **Bilder liegen öffentlich** unter `public/uploads` (`STORAGE_TYPE=local`: ohne Login abrufbar, sobald die URL bekannt ist): `STORAGE_TYPE=local_secure` setzen. Anhänge sind per Default `local_secure`.
- **Volle IP-Adressen** werden im Audit-Log gespeichert (`IP_ADDRESS_PRECISION=4`): auf `2` oder `0` reduzieren; Audit-Log und Seitenaufrufe werden nicht automatisch gelöscht (kein Scheduler) – Löschkonzept festlegen, manuell: `php artisan bookstack:clear-activity`, `php artisan bookstack:clear-views`.
- **Fehlgeschlagene Logins** loggen ggf. Benutzername/E-Mail (`LOG_FAILED_LOGIN_MESSAGE` mit `%u`): Default `false` – so lassen oder ohne `%u`.
- **Debug-Modus** `APP_DEBUG=false` beibehalten (Debug-Seite zeigt Umgebungsdetails); `APP_ENV=production`.
- `LDAP_DUMP_USER_DETAILS` / `LDAP_DUMP_USER_GROUPS` geben Benutzerdaten aus – nur kurzzeitig zum Debuggen.
- `SESSION_SECURE_COOKIE=true` (HTTPS), `SESSION_LIFETIME` (120 min) prüfen.
- Papierkorb (`RECYCLE_BIN_LIFETIME=30` Tage) und Revisionen (`REVISION_LIMIT=100`) behalten gelöschte/alte Inhalte – bei Löschpflichten berücksichtigen.
- Dev-Compose (`docker-compose.yml`) nutzt feste Test-Passwörter `bookstack-test` – nur für lokale Entwicklung, nie produktiv.
- Dev-Abhängigkeit Clockwork (`storage/clockwork`) zeichnet Requests auf – nicht in Produktion installieren (`composer install --no-dev`).
