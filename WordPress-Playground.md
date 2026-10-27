# WordPress Playground

Mit **[WordPress Playground](https://playground.wordpress.net/)** lässt sich das DPSG Stamm Theme **direkt im Browser** ausprobieren – ohne eigenes Hosting, ohne Installation, ohne Anmeldung. Playground startet eine vollständige WordPress-Instanz, die ausschließlich lokal im Browser läuft.

## 👉 Direkt-Link

**[Live-Demo öffnen](https://playground.wordpress.net/#%7B%22landingPage%22%3A%22%2F%22%2C%22steps%22%3A%5B%7B%22step%22%3A%22installTheme%22%2C%22themeZipFile%22%3A%7B%22resource%22%3A%22url%22%2C%22url%22%3A%22https%3A%2F%2Fdownloads.wordpress.org%2Ftheme%2Ftwentytwentyfour.1.4.zip%22%7D%2C%22options%22%3A%7B%22activate%22%3Afalse%7D%7D%2C%7B%22step%22%3A%22installTheme%22%2C%22themeZipFile%22%3A%7B%22resource%22%3A%22url%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fdpsg-dev%2Fdpsg-stamm%2Freleases%2Flatest%2Fdownload%2Fdpsg-stamm-theme.zip%22%7D%2C%22options%22%3A%7B%22activate%22%3Atrue%7D%7D%5D%7D)**

> 💡 **Tipp:** Um die Beispielinhalte zu sehen, im Playground-Backend einmal den **Setup-Assistenten** durchlaufen lassen.

## Verwendete Blueprint

```json
{
  "landingPage": "/",
  "steps": [
    {
      "step": "installTheme",
      "themeZipFile": {
        "resource": "url",
        "url": "https://github.com/dpsg-dev/dpsg-stamm/releases/latest/download/dpsg-stamm-theme.zip"
      },
      "options": { "activate": true }
    }
  ]
}
```

## Was Playground eignet sich für

- ✅ Schneller Eindruck vom Design vor der echten Installation
- ✅ Vorstellung im Stammesvorstand oder bei Sitzungen
- ✅ Test von Block Patterns und Setup-Assistent
- ✅ Schulungen und Workshops

## Was Playground **nicht** kann

- ❌ Daten dauerhaft speichern (alles geht beim Schließen des Tabs verloren)
- ❌ Echte Domain / öffentliche Erreichbarkeit
- ❌ E-Mails versenden (z. B. aus Kontaktformularen)

## Eigene Blueprint anpassen

Falls zusätzliche Plugins (z. B. Contact Form 7) automatisch installiert werden sollen, kann die Blueprint erweitert werden:

```json
{
  "landingPage": "/",
  "steps": [
    {
      "step": "installTheme",
      "themeZipFile": {
        "resource": "url",
        "url": "https://github.com/ahobitt/dpsg-stamm/releases/latest/download/dpsg-stamm-theme.zip"
      },
      "options": { "activate": true }
    },
    {
      "step": "installPlugin",
      "pluginZipFile": {
        "resource": "wordpress.org/plugins",
        "slug": "contact-form-7"
      }
    }
  ]
}
```

Mehr zu Blueprints: [WordPress Playground Blueprints Dokumentation](https://wordpress.github.io/wordpress-playground/blueprints/)
