# Seeable website

Seeable Figma plugin-க்கான one-page website. Build step இல்லை, `index.html` + `assets/` மட்டும்.

## Publish-க்கு முன் மாற்ற வேண்டியவை
`index.html` கடைசியில் உள்ள `<script>`-ல் இரண்டு link:
- `INSTALL_URL`: Figma Community plugin link (இப்போ manifest ID வெச்சு போட்டிருக்கு)
- `SUPPORT_URL`: உங்க GitHub repo-வோட issues link (`prakashdesignx`-ஐ மாற்றவும்)

## GitHub Pages-ல் host பண்ண
1. GitHub-ல் `seeable` என்று புது public repo உருவாக்கவும்.
2. இந்த folder-ல் உள்ள எல்லா files-ஐயும் அந்த repo-வில் upload / push பண்ணவும்.
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → Save.
4. 1–2 நிமிடத்தில் site `https://prakashdesignx.github.io/seeable/`-ல் வரும்.
