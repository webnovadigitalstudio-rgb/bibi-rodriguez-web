# Perruqueria Bibi Rodríguez · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/bibi-rodriguez-web/

## Dades del negoci
Carrer de la Riera Blanca, 9, 08028. Tel. 93 760 78 36. IG @peluqueriabibi (741 seguidors, 504 publicacions). 4,9 a Google.

## D'on surt cada cosa
- Horari: Fresha (fitxa sense reclamar: dl–dv 9:30–14:00) i Google Maps (dissabte 9:30–13:30)
- Serveis: els destacats del seu Instagram (balayage, allisat, recollits, talls, núvies, formacions)
- Galeria: 12 publicacions del seu Instagram + foto de portada de Google Maps
- Núvies i formacions: destacats del seu Instagram («Bodas», «Formaciones»)
- Transport (metro, bus i Bicing): parades d'OpenStreetMap; els minuts a peu són aproximats (80 m per minut)

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Horari de tardes (les fonts només donen matins)
- [ ] Llista de serveis i preus
- [ ] Permís per fer servir les fotos de les clientes
- [ ] Si fan formacions, afegir-hi un apartat
- [ ] Avís legal i privacitat
- [ ] Confirmar com fan les proves de núvia i si fan formacions
- [ ] Els consells per cuidar el color són informació general

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
