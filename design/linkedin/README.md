# LinkedIn-Titelbilder

Titelbilder für die Unternehmensseite der Seleos GmbH und das persönliche Profil von Andreas Gallien. Beide nutzen denselben Stil wie seleos.de: dunkelblauer Verlauf, Linienmuster aus `assets/images/background.svg` und Poppins.

| Datei | Zweck | Format |
| --- | --- | --- |
| `seleos-cover.png` | Unternehmensseite | 1128 × 191 |
| `andreas-gallien-cover.png` | Persönliches Profil | 1584 × 396 |

Die `@2x`-Dateien sind die Renderings in doppelter Auflösung. Hochgeladen wird jeweils die PNG-Datei in Originalgröße, kein JPG, damit die Schrift scharf bleibt.

Der Text steht rechts von der Mitte, weil LinkedIn Logo und Profilfoto links unten über das Bild legt und das Bild in der Seitenleiste seitlich beschneidet.

## Neu erzeugen

Die HTML-Dateien sind die Quellen. Gerendert wird mit Chrome in doppelter Auflösung und danach mit ImageMagick verkleinert:

```bash
cd design/linkedin
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=2 --window-size=1584,396 --screenshot="$PWD/andreas-gallien-cover@2x.png" "file://$PWD/andreas-gallien-cover.html"
magick andreas-gallien-cover@2x.png -filter Lanczos -resize 1584x396 andreas-gallien-cover.png
```

Für die Unternehmensseite entsprechend `seleos-cover.html` mit `--window-size=1128,191` und `-resize 1128x191`.

Der Ordner `design/` wird nicht auf GitHub Pages veröffentlicht.
