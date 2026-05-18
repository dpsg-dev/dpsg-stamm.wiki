# Datenschutz & DSGVO

Das DPSG Stamm Theme wurde von Grund auf **datenschutzfreundlich** entwickelt. Folgende Punkte sind bereits ab Werk aktiv.

## ✅ Was das Theme bereits abdeckt

### Keine Google Fonts
Die Schrift **Roboto** wird **lokal** aus dem Theme-Ordner ausgeliefert. Es werden **keine Anfragen an Google-Server** gestellt – ein häufiger Grund für DSGVO-Abmahnungen entfällt damit.

### Emojis deaktiviert
WordPress sendet normalerweise bei jedem Seitenaufruf eine Anfrage an `s.w.org`, um Emoji-Unterstützung zu prüfen. Das Theme schaltet diese Funktion ab.

### Kein Tracking
Das Theme selbst setzt **keine Cookies** und lädt **keine externen Ressourcen** (kein Google Analytics, kein Facebook Pixel, keine externen CDNs).

### Keine Pingbacks/Trackbacks im Theme
Das Theme nutzt keine Funktionen, die externe Server kontaktieren.

## ⚠️ Was zusätzlich beachtet werden muss

Sobald **Plugins** oder **eingebettete Inhalte** hinzukommen, können DSGVO-Pflichten entstehen:

| Hinzugefügte Funktion        | DSGVO-Maßnahme                                  |
|------------------------------|--------------------------------------------------|
| Contact Form 7               | Datenschutz-Checkbox, Hinweis in Datenschutzerklärung |
| YouTube/Vimeo-Einbettungen   | Zustimmung per Cookie-Banner, „2-Klick-Lösung"  |
| Google Maps                  | Zustimmung, Hinweis, ggf. Alternative (OSM)     |
| Newsletter (Mailchimp etc.)  | AVV, Double-Opt-In, Datenschutzhinweis          |
| Statistik-Plugins            | Konfiguration ohne Personenbezug (z. B. Matomo) |

## 📜 Pflicht-Seiten

Jede DPSG-Website **muss** enthalten:

1. **Impressum** mit Angaben zum Stamm, Vorstand und Kontaktdaten
2. **Datenschutzerklärung** mit Hinweisen zu Hosting, Cookies, Formularen, eingebetteten Inhalten

Der Setup-Assistent legt beide Seiten als **Entwürfe** an – sie müssen vor dem Veröffentlichen mit den echten Stammes-Daten befüllt werden.

## 🤝 Auftragsverarbeitungsverträge (AVV)

Mit folgenden Dienstleistern werden i. d. R. AVVs benötigt:

- Webhoster
- Newsletter-Anbieter (Mailchimp, Brevo, CleverReach …)
- Backup-Dienste (Google Drive, Dropbox – über UpdraftPlus)
- Statistik-Tools (sofern eingesetzt)

## 🆘 Hilfe von der Diözese

Im Zweifel: **Diözesanbüro oder Datenschutzbeauftragten der Diözese kontaktieren.** Viele Diözesen stellen Mustertexte für Impressum und Datenschutzerklärung bereit.
