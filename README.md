# Kantine

Kantinen-App für die Freiwillige Feuerwehr: Anschreiben über die Mitgliederliste, Abzugsliste für die Verrechnung mit der
Aufwandsentschädigung, Einsatzverpflegung über FF- oder JF-Kasse, Runden, Lager mit Pfand, MHD, Inventur und Ausbuchen,
Kassenbuch mit Belegen und Kassensturz, Termine, Rezepte mit Umrechnung auf beliebige Personenzahl, Statistik,
Änderungsprotokoll und Jahresabschluss als PDF.
Bedient wird mit eigenen Benutzern und Rollen (Admin, Kantinenchef, HBM, Kantinenteam). Kameraden sehen ihr
eigenes Konto über einen persönlichen QR-Code, ohne Anmeldung.

- **Einrichtung:** siehe [ANLEITUNG.md](ANLEITUNG.md)
- **Für das Kantinenteam:** [Spickzettel](Spickzettel-Kantinenteam.pdf) (eine Seite A4)
- **Technik:** statische Seite (GitHub Pages). Die Daten liegen Ende-zu-Ende-verschlüsselt (AES-256-GCM,
  Schlüssel aus dem Kantinen-Passwort via PBKDF2) in einem privaten Repository und werden über die GitHub-API
  zwischen den Geräten abgeglichen. Kontoauszüge der Kameraden liegen einzeln verschlüsselt im Zweig `konten`.
- **Konfiguration:** [`config.js`](config.js)

In diesem Repository liegen keine lesbaren personenbezogenen Daten.

Mitgelieferte Bibliotheken: qrcode-generator (MIT), jsPDF (MIT), Schriften Barlow / Barlow Condensed (SIL OFL).
