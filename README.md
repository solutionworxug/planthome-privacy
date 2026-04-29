# docs-site — PlantHome GitHub Pages

Statische Website mit Landing-Page und Datenschutzerklärung für den Play Store.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Landing-Page mit App-Kurzbeschreibung + Link zur Privacy |
| `privacy.html` | Vollständige DSGVO-Datenschutzerklärung (DE) |

Nur eine Sprache (DE) — PlantHome ist DE-first, EN-Übersetzung kann bei Bedarf als `privacy.en.html` ergänzt werden.

## GitHub Pages aktivieren

1. Repository auf GitHub öffnen (github.com/DEIN-USER/planthome)
2. **Settings** → **Pages**
3. Source: **Deploy from a branch**
4. Branch: `main` | Folder: `/docs-site`
5. **Save** klicken
6. Nach ca. 1–2 Minuten ist die Seite live

## Erwartete URLs nach Aktivierung

```
https://DEIN-GITHUB-USERNAME.github.io/planthome/
https://DEIN-GITHUB-USERNAME.github.io/planthome/privacy.html
```

Ersetze `DEIN-GITHUB-USERNAME` durch deinen GitHub-Nutzernamen.

Die Privacy-URL `https://DEIN-GITHUB-USERNAME.github.io/planthome/privacy.html`
trägst du im Play Store unter **Store-Einstellungen → Datenschutzrichtlinie** ein.

## Kein Build-Schritt erforderlich

Alle Styles sind inline/CDN. Die Seite funktioniert direkt nach dem Push ohne Build-Pipeline.
