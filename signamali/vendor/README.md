# Bibliothèques embarquées

Chargées par `../index.html` seulement quand un PDF est utilisé. Aucun appel réseau externe.

| Fichier | Source | Licence |
|---|---|---|
| `pdf-lib.min.js` | npm `pdf-lib@1.17.1`, `dist/pdf-lib.min.js` (ligne sourceMappingURL retirée) | MIT |
| `pdfjs.bundle.min.js` | npm `pdfjs-dist@4.10.38`, `legacy/build` | Apache-2.0 |

`pdfjs.bundle.min.js` réunit pdf.js et son worker dans un script classique, pour que la page
fonctionne aussi ouverte directement depuis le disque. Pour le reconstruire :

```
npm i pdfjs-dist@4.10.38 esbuild@0.28.2
cat > entry.mjs <<'EOF'
import * as pdfjsLib from './node_modules/pdfjs-dist/legacy/build/pdf.mjs';
import './node_modules/pdfjs-dist/legacy/build/pdf.worker.mjs';
globalThis.pdfjsLib = pdfjsLib;
EOF
npx esbuild entry.mjs --bundle --minify --format=iife --target=es2020 --legal-comments=inline --outfile=pdfjs.bundle.min.js
```
