# Dateprikker

Een kaartspel in de stijl van Polderprikker, met eigen locaties: de plekken waar wij hebben afgesproken (lunches, diners, ijsjes). Je krijgt vijf willekeurige plekken, klikt op de satellietkaart van Nederland waar je denkt dat het was, en scoort punten naar afstand.

## Spelregels

- Elke ronde bestaat uit 5 willekeurige plekken. Je kunt zo vaak opnieuw spelen als je wilt.
- Je begint elke ronde met 1000 punten. Per kilometer afstand gaan er 3 punten af (minimaal 0).
- Met de knop "Hint: plaats" zie je de plaats, maar dan krijg je de helft van de punten.
- Op de kaart staan geen plaatsnamen.

## Gebruiken

Het spel is één statische pagina zonder build-stap: `index.html` en `map.jpg` (de kaart) moeten naast elkaar staan.

- Lokaal: open `index.html` in een browser.
- Online: zet GitHub Pages aan (Settings → Pages → Deploy from a branch → `main`, map `/`).

## Eigen locaties aanpassen

Bovenaan het script in `index.html` staat de lijst `LOCS`. Elke regel heeft een naam, plaats, soort afspraak en coördinaten:

```js
{name:"Plein7", town:"Raalte", what:["Lunch"], lat:52.385915, lon:6.275556},
```

Met `approx:true` markeer je een plek waarvan de coördinaten bij benadering zijn.

## Kaart

`map.jpg` is een satellietbeeld van Nederland (lengte 3,10°–7,50° oost, breedte 50,78°–53,48° noord), omgezet naar een eenvoudig raster. Als je de kaart vervangt, pas dan ook de constanten `LON0`, `LON1`, `LAT0` en `LAT1` in `index.html` aan.

Imagery © Esri, Vantor, Earthstar Geographics, and the GIS User Community
