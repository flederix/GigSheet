# GigSheet

Browser-App für Bands: aus Liedtexten werden Chord Sheets mit Akkorden, daraus Setlists und einseitige A4-PDFs. Kein Konto, kein Server, nach dem ersten Öffnen auch offline. Einstieg: **GigSheet Quickstart.pdf** im Hauptordner.

*English: A browser app that turns lyrics into chord sheets, setlists and one-page PDFs. No account, works offline after the first visit. Open `gigsheet.html`.*

## Was wo liegt

| Datei / Ordner | Wozu |
|---|---|
| `gigsheet.html` | die ganze App |
| `GigSheet Quickstart.pdf` | Kurzanleitung, 2 Seiten |
| `index.html` | leitet die Startadresse auf `gigsheet.html` weiter |
| `sw.js` | macht die App offline-fähig (muss im Hauptordner liegen) |
| `app/` | App-Symbol und Angaben fürs Installieren |
| `docs/` | diese Datei, ausführliches Handbuch, Design-Dokumentation |

## Online stellen (GitHub Pages)

1. Auf github.com ein Repository anlegen (Public).
2. **Add file › Upload files**, den ganzen Inhalt dieses Ordners hineinziehen, **Commit changes**.
3. **Settings › Pages**: Branch `main`, Ordner `/ (root)`, **Save**.
4. Nach 1–2 Minuten steht die Adresse oben, z. B. `https://NAME.github.io/gigsheet/`.

## Update einspielen

Wie Schritt 2: neuen Inhalt hochladen, gleichnamige Dateien werden ersetzt. Installierte Apps holen sich die neue Version beim nächsten Öffnen mit Internet. GitHub merkt sich jede frühere Version unter **Commits**.

## Installieren

- **Mac, Safari:** Ablage › Zum Dock hinzufügen
- **Windows / Mac, Chrome oder Edge:** in der Adressleiste „App installieren"
- **iPad / iPhone, Safari:** Teilen › Zum Home-Bildschirm

Einmal mit Internet öffnen, dann läuft GigSheet auch offline.

## Deine Songs

Sie liegen nur im Browser des Geräts, nicht auf GitHub. Regelmäßig in der App **Sichern › Bibliothek** und die Datei aufheben. Auf ein anderes Gerät: dort **Importieren › Hinzufügen**.

GigSheet enthält keine Songs. Eingegebene Texte und Akkorde unterliegen den Rechten der Urheber.
