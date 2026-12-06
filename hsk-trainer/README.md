# HSK Trainer

Statische Webapp (HSK 2.0, Level 1–6, ~4.990 Wörter). Kein Build-Schritt.

- `index.html` – die App
- `vocab.json` – Vokabeln als `[Zeichen, Pinyin, Bedeutung]` pro Level
- Quelle der Daten: github.com/drkameleon/complete-hsk-vocabulary (Bedeutungen auf Englisch, Lizenz dort prüfen)

## Deployment
1. Neues GitHub-Repo anlegen, die drei Dateien ins Root pushen.
2. Netlify: "Add new site" → "Import from Git" → Repo wählen. Build command leer, Publish directory `.`
3. Fertig. Fortschritt liegt im localStorage pro Gerät/Browser; Export/Import-Buttons in der App für den Gerätewechsel.
