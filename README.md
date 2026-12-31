<p align="center"><img src="assets/banner.svg" width="100%" alt="Italy: 32,795 API endpoints for AI agents. agentpopulation.com."></p>

# Italy API endpoints

**32,795 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 164 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Italy_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 32,795.

Selection rule: rows where `country` is `IT` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Italy_API_Endpoints_AgentPopulation_part01.csv.gz` | 32,795 |
| `data/Italy_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Italy_API_Services_AgentPopulation.csv` | 164 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| www.cartografia.servizirl.it | www.cartografia.servizirl.it | 5,396 |
| esploradati.istat.it | esploradati.istat.it | 4,750 |
| Politecnico di Torino (ArcGIS Online) | services3.arcgis.com | 2,588 |
| dati.puglia.it | dati.puglia.it | 1,828 |
| Scuola nazionale patrimonio e attività culturali (Roma) (ArcGIS Online) | services-eu1.arcgis.com | 1,368 |
| Provincia di Forlì (ArcGIS Online) | services-eu1.arcgis.com | 1,150 |
| I.D.T. della Lombardia (ArcGIS Online) | services1.arcgis.com | 1,037 |
| UNISTRAPG Water and Smart Urban Planning LAB (ArcGIS Online) | services7.arcgis.com | 1,013 |
| sinacloud.isprambiente.it | sinacloud.isprambiente.it | 906 |
| Environment Geo Services (ArcGIS Online) | services-eu1.arcgis.com | 826 |

## Examples

- [Marine Protected Areas (indicative data)](https://webgis.regione.sardegna.it/geoserver/ows?service=WFS&version=1.1.0&request=GetCapabilities) · webgis.regione.sardegna.it · 2026-12-16
- [gpt/rilevanze / aree golenali](https://www.cartografia.servizirl.it/expo/rest/services/gpt/rilevanze/MapServer/25/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · www.cartografia.servizirl.it · 2026-12-16
- [CartaGeologica ValRendena WFL1](https://services3.arcgis.com/zhmVWeFi3qKWY2Y8/arcgis/rest/services/CartaGeologica_ValRendena_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Politecnico di Torino (ArcGIS Online) · 2026-12-17
- [Valore aggiunto delle UL ^delle imprese 2021 (migliaia di euro)](https://services-eu1.arcgis.com/YYmuFBUGl8bUatK2/arcgis/rest/services/ET_GIS_CRESME_WFL1/FeatureServer/52/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Università di Roma Sapienza Laboratory ET-3Glab (ArcGIS Online) · 2026-12-19
- [opendata/ctr\_vett / Nodi delle metropolitane](https://www.cartografia.servizirl.it/arcgis/rest/services/opendata/ctr_vett/MapServer/35/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · www.cartografia.servizirl.it · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 27,131, xml 5,482, geojson 178, csv 4.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
