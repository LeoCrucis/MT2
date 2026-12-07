# MT2 – Oppervlakte & Volume (GitHub Pages)

Eenvoudige website met:
- **MT2/cursus** → de PDF-cursus
- **MT2/simulatie** → de interactieve 3D-simulatie

## Bestanden

```
mt2-site/
├── index.html                          ← startpagina
├── README.md
└── MT2/
    ├── cursus/
    │   ├── index.html                  ← toont de PDF
    │   └── Cursus_Oppervlakte_Volume_Ruimtefiguren.pdf
    └── simulatie/
        └── index.html                  ← 3D-simulatie
```

## Instellen op GitHub Pages

### 1. Nieuw repository maken
1. Ga naar [github.com/new](https://github.com/new)
2. Geef een naam, bijvoorbeeld `mt2-oppervlakte-volume`
3. Kies **Public**
4. Klik **Create repository**

### 2. Bestanden uploaden
**Optie A – via de website (eenvoudigst)**
1. Open je nieuwe repository
2. Klik **Add file → Upload files**
3. Sleep alle bestanden en mappen uit de zip hierheen (of de hele inhoud van de map `mt2-site`)
4. Commit

**Optie B – via Git (command line)**
```bash
# Unzip eerst de zip
unzip mt2-site.zip
cd mt2-site

git init
git add .
git commit -m "Eerste versie MT2 cursus + simulatie"
git branch -M main
git remote add origin https://github.com/JOUW-GEBRUIKERSNAAM/mt2-oppervlakte-volume.git
git push -u origin main
```

### 3. GitHub Pages inschakelen
1. Ga in je repository naar **Settings → Pages**
2. Bij **Source** kies **Deploy from a branch**
3. Branch: **main**  ·  Folder: **/ (root)**
4. Klik **Save**

Na 1–2 minuten is de site live op:
```
https://JOUW-GEBRUIKERSNAAM.github.io/mt2-oppervlakte-volume/
```

De pagina’s zijn dan bereikbaar via:
- Startpagina: `https://...github.io/mt2-oppervlakte-volume/`
- Cursus:     `https://...github.io/mt2-oppervlakte-volume/MT2/cursus/`
- Simulatie:  `https://...github.io/mt2-oppervlakte-volume/MT2/simulatie/`

## Lokaal testen
Open gewoon `index.html` in je browser, of start een lokale server:
```bash
# Python
python -m http.server 8000

# of Node
npx serve .
```
Daarna open je http://localhost:8000
