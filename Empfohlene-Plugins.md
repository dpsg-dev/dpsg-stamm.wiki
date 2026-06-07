# Empfohlene Plugins

Das Theme liefert das **Design** – für häufige Funktionen auf Vereinswebsites sind zusätzliche Plugins nötig. Alle hier genannten Plugins sind in der Basisversion **kostenlos**.

## 📧 Kontaktformular: Contact Form 7

Das Theme enthält **kein eingebautes Kontaktformular**.

**Empfehlung:** [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) – das meistgenutzte WordPress-Kontaktformular-Plugin, kostenlos und DSGVO-freundlich konfigurierbar.

**Einrichtung:**
1. Plugin installieren und aktivieren
2. Unter **Formulare** ein neues Formular anlegen
3. Shortcode `[contact-form-7 ...]` in die Kontaktseite einbetten
4. **DSGVO-Pflicht:** Datenschutz-Checkbox als Pflichtfeld ergänzen

## Auslagenerstattung: Scout Reimbursement Pro

Für Stämme, die Auslagen und Belege digital über die Website erfassen möchten.

Empfehlung: [Scout Reimbursement Pro](https://wordpress.org/plugins/scout-reimbursement-pro/) – digitales Erstattungssystem mit Beleg-Upload, Freigabe-Workflow per E-Mail und Benachrichtigungen für Vorstand, Kasse und Antragstellende.

Voraussetzung: Contact Form 7.

## 📅 Kalender & Termine: ICS Calendar

Für die Anzeige von Terminen aus externen Kalendern (z. B. Google Calendar, Nextcloud, Outlook).

**Empfehlung:** [ICS Calendar](https://wordpress.org/plugins/ics-calendar/) – lädt `.ics`-Kalenderdateien von einer URL und stellt sie übersichtlich dar.

**Anwendungsbeispiele:**
- Stammeskalender aus Nextcloud
- Diözesankalender per iCal-Feed
- Google Calendar des Vorstands

## 🖼️ Galerie: FooGallery

Der eingebaute WordPress-Galerie-Block reicht für einfache Galerien. Für größere Lager- und Aktionsfotos mit Lightbox-Funktion:

**Empfehlung:** [FooGallery](https://wordpress.org/plugins/foogallery/) oder alternativ Envira Gallery (kostenlose Version).

## 🍪 Cookie-Hinweis (DSGVO)

Sobald Cookies gesetzt werden (z. B. durch Kontaktformulare oder eingebettete Karten), ist ein Cookie-Hinweis rechtlich erforderlich.

**Empfehlungen:**
- [Complianz](https://wordpress.org/plugins/complianz-gdpr/) – sehr ausführliche Konfiguration
- [Real Cookie Banner](https://wordpress.org/plugins/real-cookie-banner/) – kostenlose Basisversion

## ⚡ Caching & Performance

Das Theme ist bereits schlank (keine externen Schrift-Anfragen, keine Emojis). Ein Caching-Plugin verbessert die Performance trotzdem spürbar.

**Empfehlungen:**
- [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/) – universell
- [LiteSpeed Cache](https://wordpress.org/plugins/litespeed-cache/) – wenn der Hoster LiteSpeed nutzt

## 💾 Backup: UpdraftPlus

**Kein Plugin ist wichtiger als ein Backup-Plugin.**

**Empfehlung:** [UpdraftPlus](https://wordpress.org/plugins/updraftplus/) – automatische Backups auf Google Drive, Dropbox oder per FTP. Sollte auf **jeder** DPSG-Website aktiv sein.

## Plugin-Übersicht

| Funktion          | Plugin            | Pflicht? |
|-------------------|-------------------|----------|
| Kontaktformular   | Contact Form 7    | bei Kontaktseite |
| Kalender          | ICS Calendar      | optional |
| Galerie           | FooGallery        | optional |
| Cookie-Hinweis    | Complianz / RCB   | bei Cookies |
| Caching           | WP Super Cache    | empfohlen |
| Backup            | UpdraftPlus       | **dringend empfohlen** |
