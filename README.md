# Pop-up-Karten-Designer

Papier-Pop-up-Karten entwerfen, in 3D auf- und zuklappen und die Schnitt- und Faltvorlage in Originalgröße als PDF oder SVG speichern.

Eine statische Seite ohne Build-Schritt: `index.html` im Browser öffnen genügt. Der Entwurf bleibt im Browser (localStorage), es wird nichts an einen Server geschickt.

## Aufbau

- `index.html`: Oberfläche, Faltgeometrie, 3D-Ansicht, PDF- und SVG-Export
- `vendor/`: Three.js r147 (MIT) und die Schriften Figtree und Gabarito (OFL), jeweils mit Lizenztext

## GitHub Pages

Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

## Lizenz

[MIT](LICENSE). Three.js und die Schriften in `vendor/` behalten ihre eigenen Lizenzen.
