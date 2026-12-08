# Bahrain — OpenStreetMap places and cities

The named places and the cities of **Bahrain** (BH), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 10,493 places in 1 part(s) of this repository
- 118 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **6 cities**, **11 towns** and 101 smaller settlements, 118 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| الرفاع | city | 26.1315 | 50.5503 |
| المحرق | city | 26.2466 | 50.6164 |
| المدينة الشمالية | city | 26.2331 | 50.4541 |
| المنامة | city | 26.2235 | 50.5822 |
| جِدحفص | city | 26.2163 | 50.5407 |
| عالي | city | 26.1545 | 50.5274 |
| البديع | town | 26.2156 | 50.4524 |
| الحد | town | 26.2441 | 50.6529 |
| الزلاق | town | 26.0485 | 50.4870 |
| بسيتين | town | 26.2719 | 50.6028 |
| جزر أمواج | town | 26.2947 | 50.6664 |
| جو | town | 26.0013 | 50.6177 |
| دار كليب | town | 26.0651 | 50.5122 |
| عراد | town | 26.2536 | 50.6388 |
| عوالي | town | 26.0834 | 50.5489 |
| مدينة حمد | town | 26.1268 | 50.4983 |
| مدينة عيسى | town | 26.1742 | 50.5472 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
