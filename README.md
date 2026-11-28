# Navigate: carte nautiche per la scheda SD

Carte in stile nautico, disegnate dai dati liberi di OpenStreetMap, per la scheda SD dei plotter Navigate:

- **T-Deck Plus** ([Navigate-lilygo-tdeck-plus](https://github.com/digitalimpresys/Navigate-lilygo-tdeck-plus)): le mostra sul suo schermo e le passa alla web app del telefono;
- **nodo Heltec V4 e V3** ([Navigate-heltec-node](https://github.com/digitalimpresys/Navigate-heltec-node)), con un modulo micro SD: le passa alla web app del telefono. La Heltec V2 non ha la SD: la sua web app usa le carte online.

Sulla carta: canali, bassifondi e barene distinti, moli e dighe, fari e fanali con la loro caratteristica, boe e briccole.

> **Non sono carte per la navigazione.** OpenStreetMap non contiene le profondità e i segnalamenti sono inseriti da volontari. Dati © OpenStreetMap contributors, licenza ODbL.

## Come averle sulla SD, in 4 passi

1. **Scarica** dalla pagina [Carte Adriatico](https://github.com/digitalimpresys/Navigate-carte/releases/tag/carte-adriatico) tutti i file `carte-adriatico-parteN.zip` (oggi uno solo, circa 1,8 GB). Le immagini `preview-*.png` sono solo anteprime, non servono.
2. **Prepara la scheda**: una micro SD da almeno 4 GB, formattata **FAT32** (le schede da 64 GB in su escono formattate exFAT: vanno riformattate in FAT32).
3. **Scompatta** ogni zip **nella radice della scheda**: si forma la cartella `tiles` (dentro, `tiles/8` … `tiles/16`). Non deve finire dentro un'altra cartella: il percorso giusto è `tiles/14/8812/5880.jpg`, non `carte-adriatico-parte1/tiles/…`. Sono circa mezzo milione di file piccoli: la copia sulla scheda può richiedere parecchi minuti.
4. **Inserisci la scheda** nel plotter e riaccendilo.
   - T-Deck: la mappa mostra le carte; lo zoom va solo ai livelli presenti sulla scheda.
   - Nodo Heltec: nella web app, Setup → fonte carte → **SD card on the node**.

Dove manca una tile resta lo sfondo azzurro del mare.

## Quali zone ci sono

La release `carte-adriatico` copre tutto l'Adriatico, in sette zone, dallo zoom 8 (tutto il mare in poche tile) al 16 (i dettagli dei porti):

| Zona | Da dove a dove |
|---|---|
| `alto-adriatico` | Trieste, Venezia, Ravenna, Slovenia, Istria ovest |
| `marche-abruzzo` | Ravenna, Rimini, Ancona, Pescara |
| `quarnaro` | Fiume, Cherso, Lussino, Veglia, Arbe, canale del Velebit |
| `dalmazia-nord` | Pago, Zara, Incoronate, Sebenico, Traù |
| `dalmazia-centro` | Spalato, Brazza, Lesina, Lissa, Curzola, Lagosta, Pelagosa, Neum |
| `dubrovnik-montenegro` | Meleda, Ragusa, Bocche di Cattaro, Antivari, Dulcigno |
| `albania` | Scutari, Durazzo, Valona, fino al canale d'Otranto |

Dallo zoom 14 in su vengono disegnate solo le tile vicine alla costa, e quelle di solo mare aperto non vengono scritte.

## Rifarle aggiornate (senza installare niente)

I dati di OpenStreetMap migliorano di continuo. Per ridisegnare le carte con i dati di oggi:

1. In questo repository: **Actions → Carte Adriatico → Run workflow**.
2. Nel campo "Regioni" lascia vuoto per tutte, oppure scrivi i nomi delle zone separati da spazi (per esempio `quarnaro dalmazia-nord`).
3. Dopo circa un'ora e mezza la release `carte-adriatico` viene sostituita con quella nuova: riparti dal passo 1 qui sopra.

Il lavoro lo fa `.github/workflows/carte.yml`: scarica i dati, disegna le zone in parallelo con `tools/render_charts.py`, le unisce con `tools/pack_tiles.py` in zip sotto i 2 GB e li pubblica con un'anteprima per zona.

## Disegnare una zona propria sul computer

Servono (scaricamenti liberi):

- uno o più estratti `.osm.pbf` da download.geofabrik.de (per l'alto Adriatico: `italy/nord-est`, `slovenia`, `croatia`);
- lo shapefile `land-polygons-split-4326` da osmdata.openstreetmap.de (la linea di costa come poligoni di terra);
- Python 3 con le librerie: `pip install osmium shapely pyshp pillow`.

```
python tools/render_charts.py extract --bbox 44.35,12.0,45.85,14.0 --pbf nord-est-latest.osm.pbf slovenia-latest.osm.pbf croatia-latest.osm.pbf --land land-polygons-split-4326/land_polygons.shp --cache adriatico.pkl
python tools/render_charts.py preview --cache adriatico.pkl --zoom 14 --center 45.43,12.34 --size 4x3 --png prova.png
python tools/render_charts.py render  --cache adriatico.pkl --zoom 8-16 --out nautical-tiles
```

- `--bbox` è sud,ovest,nord,est in gradi.
- `preview` disegna un'anteprima per controllare lo stile prima del lavoro lungo.
- `render` scrive `nautical-tiles/tiles/z/x/y.jpg`: copia la cartella `tiles` nella radice della SD.
- `--jobs 4` disegna con 4 processi insieme (Linux e macOS); `--coastal-from 12` porta più in basso lo zoom da cui si disegna solo la costa.

Per unire più zone disegnate separatamente e dividerle in zip: `python tools/pack_tiles.py --out packs --name mie-carte zona1/tiles zona2/tiles`.

## Formato

`tiles/z/x/y.jpg`: schema XYZ, Web Mercator, JPEG 256x256 (baseline), zoom interi. È lo stesso formato per T-Deck e nodo Heltec, quindi la stessa scheda va bene su entrambi.

## Storia

Questi file erano in `tools/` e `.github/workflows/` del repository [Navigate-lilygo-tdeck-plus](https://github.com/digitalimpresys/Navigate-lilygo-tdeck-plus): sono passati qui con la loro storia git.
