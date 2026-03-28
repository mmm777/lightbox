# LightboxV

## Descriptio

LightboxV est bibliotheca JavaScript levis quae imagines in fenestra superposita ostendit. Haec bibliotheca sine ullis dependentiis operatur et imagines in coetibus ordinare potest.

## Structura Fasciculorum

- `lightboxV.js` — Fons principalis JavaScript (non compressus)
- `lightboxV-min.js` — Fons JavaScript compressus ad productionem
- `lightboxV.min.css` — Styli CSS compressi ad productionem
- `style.css` — Styli CSS exemplares

## Optiones Configurationis

- `maxWidth` — Latitudo maxima imaginis
- `imageCount` — Ostendit numerum imaginum (verum/falsum)
- `fadeDuration` — Duratio transitus evanescentis
- `border` — Addit limbum circa imaginem (verum/falsum)
- `noLoop` — Prohibet circulationem imaginum (verum/falsum)
- `expand` — Expandit imaginem ad plenam magnitudinem (verum/falsum)
- `arrowsSm` — Ostendit sagittas parvas (verum/falsum)

## Usus

Adde classem `lightbox-v` ad elementa tua et attributum `data-lightbox-v` ad imagines coetuum ordinandas. Attributum `data-title` titulum imaginis definit et `data-alt` textum alternativum praebet.

## Praecepta Aedificandi

Nulla aedificatio necessaria est. Fasciculos JavaScript et CSS directe in paginam HTML tuam include.

## Praecepta Stili

- Functiones et variabiles in stilo camelCase scribantur
- Selectores CSS methodologiam BEM sequuntur (e.g. `lightboxv__arrows`, `lightboxv__next`)
- Bibliotheca in functione involuta statim invocata (IIFE) continetur
