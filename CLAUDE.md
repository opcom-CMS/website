# oliver-paulus.com (www)

Hauptseite von https://www.oliver-paulus.com. Alte, einfache Seite (HTML 4), kein Build-Schritt.
Rein statisch: kein PHP, keine Server-Logik. Neue Seiten nur als `.html`.

## Aufbau

- `public/` – wird 1:1 als Website ausgeliefert (Caddy-Root). Alles hier ist öffentlich abrufbar.
  - `index.html` – Startseite (seit 26.11.2026 die frühere `j_index1.html`). Enthält das AdSense-Meta-Tag
    `google-adsense-account`, das nicht entfernt werden darf. Aufbau (seit 12.12.2026):
    - Einstieg: schwarze Fläche mit `x_start1.png` („oliver-paulus.com“) und
      `x_start2.gif` („come in“). Der Klick darauf startet `v_background.mp4` **mit Ton** – Browser erlauben Ton erst nach
      einer Nutzeraktion, deshalb der Einstieg.
    - Danach: Film als Vollbild-Hintergrund (läuft einmal, bleibt dann auf einem Standbild 2 s vor Schluss stehen),
      Tabelle mit den Einträgen blendet nach ca. 5 s ein, auf halbtransparenter dunkler Fläche (ohne Weichzeichner,
      der wurde in Firefox erst verzögert sichtbar), unten rechts dezent Lautsprecher und Lautstärkeregler
      (auf iPhone/iPad nur Lautsprecher, dort regelt Apple die Lautstärke nur über die Gerätetasten).
    - Die E-Mail-Adresse steht nur verschlüsselt im Quelltext (XOR in JavaScript), nie im Klartext.
  - `v_background.mp4` – Hintergrundfilm: H.264/AAC, 1280×720, ca. 27 MB. Neue Fassungen ebenfalls H.264 (nicht
    HEVC) und möglichst unter 30 MB; GitHub lehnt Dateien über 100 MB ab.
  - `beta/index.html` – „Weitere Projekte (Beta)“ (seit 28.12.2026), verlinkt aus der Startseiten-Zeile
    „weitere projekte (beta)“. Die Karten entstehen aus dem Array `PROJEKTE` oben in der Datei (`name`, `status`,
    `beschreibung`, `datum` als JJJJ-MM-TT, `link` optional). Neues Projekt: Vorlage im Kommentar darüber
    kopieren und anhängen. Leeres Array → „Demnächst mehr“. UTF-8, anders als die Startseite (ISO-8859-1, dort
    Umlaute als `&uuml;` usw.).
  - `j_index1.html` – nur noch Weiterleitung auf `/` für alte Links und Lesezeichen
  - `keepass/` – KeePass-Downloads inkl. `Oli.kdbx` (Passwortdatenbank, vom Nutzer bewusst öffentlich gemacht) und `index.html` (statische Dateiliste im Stil der früheren PHP-Verzeichnisliste; Größe und Datum sind feste Werte und müssen beim Austausch einer Datei von Hand angepasst werden)
- `deploy/website-github-sync.sh` – Sync-Skript, läuft auf dem Server

## Deploy

- Der A21 holt alle 5 Minuten per `git fetch` und `git merge --ff-only` den Branch `main` von GitHub. Er schreibt
  nie zurück. Ein Deploy ist daher: committen und auf `main` pushen.
- Wird auf einem anderen Branch gearbeitet (z. B. `changes_from_pc`), gehört zum Deploy auch, dass `main`
  denselben Stand bekommt: Fast-Forward, kein Force-Push, kein Rebase eines bereits gepushten Verlaufs.
- Abschluss jedes Deploys, ohne Nachfrage: `git status -sb` muss sauber sein (kein „ahead“, kein „behind“, keine
  offenen Änderungen, kein vergessener Stash). Danach `git fetch` und prüfen, dass lokaler `HEAD` und
  `origin/main` gleich sind. Am Ende den Commit-Hash melden, mit dem Satz „Der A21 holt ihn spätestens in
  5 Minuten.“
- Nicht auf den A21 warten und nichts am Server nachprüfen, außer der Nutzer bittet darum.

## Deploy im Einzelnen

1. Lokal ändern (Windows, `d:\Webpages\1_Webserver\Repository website oliver-paulus.com`)
2. Commit + Push nach GitHub `opcom-CMS/website`, Branch `main`
3. Der Server holt den Stand automatisch per `deploy/website-github-sync.sh` (`git fetch`, dann `git pull --ff-only` nach `~/apps/website`, nur Fast-Forward). Kein Build, kein Neustart nötig.
   Sofort auslösen auf dem Server: `bash ~/apps/website/deploy/website-github-sync.sh`

Wenn der Nutzer sagt „nach GitHub syncen/deployen“: Änderungen ansehen, committen, pushen.

## Server (Samsung A21, Termux, ohne Root)

- Webserver: **Caddy**, Konfiguration `~/opdepot-runtime/Caddyfile`
  - Bedient mehrere Seiten (Abgleich mit der Vorlage `deploy/notfall/konfig/runtime/Caddyfile` im op-Depot-Repo, Stand 22.12.2026):
    - `www.oliver-paulus.com` – diese Website, statisch aus `~/apps/website/public`
    - `depot.oliver-paulus.com` (op-Depot) – über den lokalen Block `127.0.0.1:8001` (Frontend), Backend `127.0.0.1:8002`
    - `rom.oliver-paulus.com` (Verborgene Kleinode in Rom) – statisch aus `~/rom-runtime/web`, Backend `127.0.0.1:8003`
    - `stammbaum.oliver-paulus.com` (op-FamilyTree) – statisch aus `~/familytree-runtime/web`, Backend `127.0.0.1:8005`
    - lokal `127.0.0.1:8004` – diese Website noch einmal ohne HTTPS (gleiches `public/`, gleiche no-cache-Regel)
  - Jede Subdomain hat zusätzlich einen `http://`-Block, der mit 308 auf `https://` umleitet.
  - Alle öffentlichen Seiten schreiben in dasselbe Zugriffsprotokoll `~/opdepot-runtime/access.log`.
  - Ports 8080 (HTTP) / 8443 (HTTPS)
  - `admin off` → `caddy reload` funktioniert **nicht**. Neustart nötig:
    ```
    caddy validate --config ~/opdepot-runtime/Caddyfile
    pkill -x caddy; sleep 2
    nohup caddy run --config ~/opdepot-runtime/Caddyfile > /dev/null 2>&1 &
    ```
    Kurz alle Seiten weg. Vor Änderungen Sicherung anlegen (`Caddyfile.bak` existiert).
- **Kein PHP** (seit 16.11.2026): Der www-Block liefert nur statische Dateien aus `public/` mit `file_server`, ohne
  `php_fastcgi`. `index.html` wird für Verzeichnisse direkt ausgeliefert (Caddy-Standard), auch für `/keepass/`.
  `php-fpm` wird für die Website nicht gebraucht und muss nicht laufen.
- **Kein Cache für HTML** (seit 26.11.2026): Im www-Block unter `root` stehen
  ```
  @html path / *.html */
  header @html Cache-Control "no-cache"
  ```
  Browser fragen bei jeder HTML-Seite nach (unverändert → 304), Änderungen sind sofort sichtbar.
  Grafiken und Downloads werden weiter normal zwischengespeichert.
- Bei „library … not found“ nach `pkg install`: `pkg update && pkg upgrade` (Teil-Upgrade-Problem in Termux).

## Hinweise

- Zeilenenden: Git wandelt CRLF → LF (Warnungen beim Commit sind normal).
- Dateien unter `public/` sind öffentlich; vor dem Hinzufügen sensibler Dateien nachfragen.
