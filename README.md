# PlantHome Privacy Publishing

Statische HTML-Seiten für GitHub Pages.

- `index.html` — Hauptdatenschutzerklärung (Verlinkung in Play Console)
- `ai-privacy.html` — KI-Analyse-Datenschutz (in der App verlinkt, optional separat)

## Push-Workflow

```powershell
cd D:/claude/Obsidian/planthome/privacy-publish
git init
git branch -M main
git remote add origin https://github.com/<DEIN-USER>/planthome-privacy.git
git add index.html ai-privacy.html README.md
git commit -m "feat: publish privacy and ai-privacy pages"
git push -u origin main
```

Danach auf github.com/<user>/planthome-privacy → Settings → Pages:
- Source: Deploy from a branch
- Branch: `main` / Folder: `/ (root)`
- Save

Nach ~1 Min ist die URL aktiv: `https://<user>.github.io/planthome-privacy/`

## Anbieter-Konsistenz

Stand 2026-05-13: Alle Datenschutz-Quellen einheitlich auf **SolutionWorx / info@solutionworx.eu** umgestellt.
- `release/PRIVACY.md` Sektion 9 → SolutionWorx
- `privacy-publish/index.html` Sektion 9 → SolutionWorx
- `privacy-publish/ai-privacy.html` Verantwortlicher → SolutionWorx (unverändert)
- `app/src/main/res/raw/ai_privacy.md` → SolutionWorx (unverändert)
