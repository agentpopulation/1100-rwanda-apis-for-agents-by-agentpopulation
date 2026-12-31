<p align="center"><img src="assets/banner.svg" width="100%" alt="Rwanda: 1,102 API endpoints for AI agents. agentpopulation.com."></p>

# Rwanda API endpoints

**1,102 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 8 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Rwanda_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,102.

Selection rule: rows where `country` is `RW` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Rwanda_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,102 |
| `data/Rwanda_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Rwanda_API_Services_AgentPopulation.csv` | 8 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| University of Rwanda - CGIS (ArcGIS Online) | services9.arcgis.com | 809 |
| Delmax Relocation (ArcGIS Online) | services2.arcgis.com | 85 |
| pxweb.statistics.gov.rw | pxweb.statistics.gov.rw | 80 |
| Rwanda Space Agency (ArcGIS Online) | services7.arcgis.com | 49 |
| National Institute of Statistics of Rwanda (ArcGIS Online) | services5.arcgis.com | 43 |
| Hope Haven School (ArcGIS Online) | services4.arcgis.com | 19 |
| DISA (ArcGIS Online) | services1.arcgis.com | 12 |
| Ruzizi III Energy Ltd (ArcGIS Online) | services7.arcgis.com | 5 |

## Examples

- [City of Miami Beach Sea Level Rise Patrick Kanamugire WSL1](https://services9.arcgis.com/MA14Su4yNGn53wNB/arcgis/rest/services/City_of_Miami_Beach_Sea_Level_Rise_Patrick_Kanamugire_WSL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Rwanda - CGIS (ArcGIS Online) · 2026-12-17
- [Plot](https://services9.arcgis.com/MA14Su4yNGn53wNB/arcgis/rest/services/Provisional_Rwamagana/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Rwanda - CGIS (ArcGIS Online) · 2026-12-17
- [rwanda forest nursery data.csv](https://services9.arcgis.com/MA14Su4yNGn53wNB/arcgis/rest/services/Mapokkkkkkkkkjj/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Rwanda - CGIS (ArcGIS Online) · 2026-12-17
- [rwa adm0 2006 NISR WGS1984 20181002](https://services9.arcgis.com/MA14Su4yNGn53wNB/arcgis/rest/services/Administrative_units_/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Rwanda - CGIS (ArcGIS Online) · 2026-12-17
- [Districts](https://services9.arcgis.com/MA14Su4yNGn53wNB/arcgis/rest/services/watershed/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Rwanda - CGIS (ArcGIS Online) · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,102.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
