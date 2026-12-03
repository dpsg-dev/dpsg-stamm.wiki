# Einrichtungs-Assistent

Seit Version 1.2.0 führt ein Assistent unter **Design → DPSG-Einrichtung** durch die Einrichtung. Nach der Theme-Aktivierung erscheint im Dashboard ein Hinweis mit dem Knopf **„Einrichtungs-Assistent starten“**. Wer lieber leer startet, wählt **„Nein danke, ich starte leer“**; Block Patterns, Farben und Schriften bleiben trotzdem verfügbar.

Jeder Schritt lässt sich überspringen. Den Assistenten kannst du jederzeit erneut aufrufen, um Angaben zu ändern. Er merkt sich den zuletzt besuchten Schritt.

## Die Schritte

### 1. Stamm

* **Name des Stammes** und **Untertitel**: Titel der Website (Browser-Tab, Footer, Text zum Logo) und Kurzbeschreibung.
* **Logo**: eigenes Logo aus der Mediathek oder das mitgelieferte DPSG-Logo. Am besten ein Querformat mit transparentem Hintergrund.
* **Diözesanverband, Bezirk, Kirchengemeinde** (jeweils Name und Website): erscheinen auf der Startseite unter „Wir gehören dazu“. Leere Felder werden nicht angezeigt.

### 2. Kontakt & Impressum

Anbieter der Website, Vertretung, Anschrift, E-Mail, Telefon, Registereintrag (nur bei eingetragenen Vereinen) und die inhaltlich verantwortliche Person nach § 18 Abs. 2 MStV.

Daraus entstehen der **Impressum-Entwurf** und die **Kontaktseite**. Die E-Mail-Adresse erscheint auch im Footer und ist Empfänger des Kontaktformulars.

> ⚠️ Das Impressum bleibt ein **Entwurf** mit gelbem Prüfhinweis. Fehlende Angaben sind mit „[bitte ergänzen]“ markiert. Vor dem Veröffentlichen prüfen und den Hinweis löschen. Der Assistent ersetzt keine Rechtsberatung; im Zweifel helfen Vorstand oder Diözese.

### 3. Stufen & Gruppenstunden

Welche Stufen es im Stamm gibt (Biber, Wölflinge, Jungpfadfinder*innen, Pfadfinder*innen, Rover*innen), jeweils mit Gruppenstunde (freier Text, z. B. „Dienstag, 17:00–18:30 Uhr“ oder „alle zwei Wochen samstags“), dazu der Ort.

* Die **Startseite** zeigt nur diese Stufen mit ihrer Gruppenstunde, dazu immer „Leiter*innen“.
* Die Seite **„Gruppenstunden“** listet die Zeiten als Tabelle.

### 4. Social Media

Links zu Instagram, Facebook, YouTube, TikTok und Mastodon. Nur eingetragene Profile erscheinen als Symbol auf der Startseite; ohne Links entfällt der Bereich.

### 5. Plugins

Der Assistent bietet die [empfohlenen Plugins](Empfohlene-Plugins) zur Installation an:

| Plugin | Wofür |
| --- | --- |
| Contact Form 7 | Kontaktformular auf der Kontaktseite |
| Scout Reimbursement Pro | Auslagenerstattung mit Beleg-Upload und Freigabe per E-Mail (bringt Contact Form 7 automatisch mit) |
| FooGallery | Fotogalerien mit Lightbox |

Ankreuzen und **„Ausgewählte installieren und aktivieren“** klicken. Der Assistent nutzt dafür den Installer von WordPress, wie unter Plugins → Installieren.

* Passt die PHP- oder WordPress-Version nicht, ist das Plugin gesperrt und der Grund steht daneben. **Contact Form 7 6.2 verlangt PHP 8.3 und WordPress 7.1**; das gilt damit auch für Scout Reimbursement Pro.
* Wer keine Plugins installieren darf oder wessen Hoster das sperrt, sieht stattdessen Links zu wordpress.org.
* Manche Plugins zeigen nach der Aktivierung eine eigene Begrüßungsseite. Danach geht es unter Design → DPSG-Einrichtung weiter.
* Für jedes Plugin muss die Datenschutzerklärung ergänzt werden.

### 6. Abschluss

* **Datenschutz-Einstellungen**: Gravatar-Profilbilder ausschalten und Pingbacks/Trackbacks ausschalten (beim ersten Durchlauf vorausgewählt), auf Wunsch Kommentare für neue Beiträge ausschalten.
* **Beispielinhalte**: Seiten, Demo-Beiträge und Menüs anlegen bzw. ergänzen (siehe unten).
* Ist Contact Form 7 aktiv, legt der Assistent das Formular **„DPSG Kontaktformular“** an (Name, E-Mail, Betreff, Nachricht, Bestätigung der Datenschutzerklärung) und bindet es auf der Kontaktseite ein.

Danach zeigt der Assistent, was angelegt oder aktualisiert wurde, und verlinkt die nächsten Schritte: Impressum und Datenschutzerklärung prüfen und veröffentlichen, Kontaktformular ansehen, eigene Fotos auf der Startseite einsetzen.

## Was der Assistent anlegt

### Seiten

* **Startseite** – Hero-Bild, Stufen, aktuelle Meldungen, Verbände, Social Media
* **Unser Stamm**, **Die Stufen**, **Gruppenstunden**, **Aktuelles** (Beitragsseite), **Kontakt & Mitmachen**
* **Impressum** und **Datenschutzerklärung** als *Entwurf*

Die Beispielseiten werden sofort veröffentlicht. Die Seite „Startseite“ wird als statische Startseite eingestellt, sofern noch keine veröffentlichte Startseite eingestellt ist.

### Beiträge und Navigation

* 2 Demo-Beiträge
* **DPSG Hauptnavigation** (Header) und **DPSG Footer Navigation** (Impressum, Datenschutz)

## Vorhandene Inhalte bleiben geschützt

* Seiten, Beiträge und Menüs mit gleichem Namen legt der Assistent nicht noch einmal an und ändert sie nicht.
* **Impressum, Kontakt und Gruppenstunden** füllt er mit deinen Angaben nur, solange sie noch genau so sind, wie das Theme sie angelegt hat. Was du selbst bearbeitet hast, bleibt unverändert; das Ergebnis nennt diese Seiten.
* Jede Änderung an einer Seite ist als Revision wiederherstellbar.
* Startseite und Gruppenstunden-Seite lesen die Angaben bei jedem Aufruf. Wer sie im Editor bearbeitet und speichert, macht daraus feste Blöcke; danach folgen sie den Angaben nicht mehr.
* Ohne Angaben im Assistenten zeigt das Theme die Beispielinhalte wie in Version 1.1.5.

## Update von Version 1.1.5

Nach dem Update unter **Design → DPSG-Einrichtung** den Assistenten durchgehen. Die Startseite übernimmt die Angaben sofort. Impressum, Kontakt- und Gruppenstunden-Seite werden beim Abschluss aktualisiert, sofern sie noch unverändert sind. Das gilt auch für Seiten aus älteren Versionen (ab 1.0.0).