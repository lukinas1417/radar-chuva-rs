# Rain Radar RS - Brazil

**[Versão em português](README.pt-BR.md)**

**[See it live](https://lukinas1417.github.io/radar-chuva-rs/)**

A full-screen web map of accumulated rainfall (1 h, 6 h and 24 h), rainfall forecast (next 6 h and 24 h) and river
conditions for each of the 497 municipalities of Rio Grande do Sul, Brazil. Near real-time data comes from CEMADEN
(Brazil's disaster monitoring center), the state Civil Defense and ANA (the national water agency). A model estimate and
forecast (Open-Meteo) covers the municipalities without a rain gauge. The interface opens in English; the **PT** button
(or `?lang=pt`) switches to Portuguese. News headlines stay in their original sources' Portuguese, translated in the
English view.

> Portfolio project. **It does not replace official Civil Defense alerts** (Brazil: text your postal code to 40199, or
> call 199).

![Map of Rio Grande do Sul with rainfall per municipality and outlines on rivers at risk](docs/tela-desktop.png)

<p>
  <img src="docs/tela-cartao.png" alt="Compact card of a municipality" width="62%">
  <img src="docs/tela-celular.png" alt="Mobile version" width="22%">
</p>

## Why it exists

Brazil's public rain and river data exists, but it is scattered across portals that are hard to read. This project puts
the official sources on one screen that anyone can read at a glance: "how much has it rained in my town, and how is the
river?". The map also shows where there is **no** data, because a missing rain gauge does not mean no rain.

## Engineering decisions

The requirements for trusting the system, the failure modes handled and the known limits are in
[docs/arquitetura.md](docs/arquitetura.md) (in Portuguese). In short:

- **Unstable sources are the normal case.** CEMADEN's public endpoint refuses connections intermittently, and the Civil
  Defense API once served an expired certificate. The workflow retries, reuses the last published data when collection
  fails, and the site shows an amber warning only when no rain source (gauges or model estimate) is up to date. Rivers
  have no substitute, so they have their own warning.
- **"No data" never becomes "no problem".** A station without a recent reading is `null`, not zero, and the river
  indicator never reports normal conditions when there is no reading. River status is labelled as reported by the Civil
  Defense, because the API does not expose the threshold levels and its documentation is ambiguous.
- **Measurement, estimate and forecast are never mixed.** A fresh gauge reading wins. Without one, the map shows the
  model estimate, and the forecast always comes from the model. Both are marked with "~", a badge and a translucent
  colour. With no forecast, the municipality shows "no data", never 0 mm. The model is queried every 3 hours to respect
  the free API limit.
- **No build, no dependencies, no server.** The site is static (MapLibre GL). A GitHub Actions workflow collects the
  data every 15 minutes and publishes to Pages without creating commits.
- **Shared geometry.** The same point-in-polygon code (`src/geo.js`) assigns each station to its municipality during
  collection (Node) and finds the user's town in the browser.
- **Privacy.** Location is used only in the browser and is never sent or stored. Fonts are served from the repository.
- **Accessibility.** Keyboard-operable search combobox, `aria-*` on controls and support for `prefers-reduced-motion`.

## Interface

- **Your town:** the location button finds your municipality and opens its card.
- **Time window:** 1 h, 6 h and 24 h show what has fallen; +6 h and +24 h show the forecast for the whole state.
- The card opens **compact** (rain, 24 h forecast, river status) and expands to bars, an hourly forecast chart, rivers
  and stations.
- The link keeps the municipality and time window (`#m=4314902&j=24h`), so a town can be shared.
- **ANA stations** appear as dots from a medium zoom level, with rain, river level, flow and reading time on hover or
  tap. They carry no risk colour, because ANA publishes no alert thresholds.
- **Layers:** rainfall, river risk outlines, ANA stations, the two susceptibility charts, terrain shading, news and
  legend can each be switched on or off. The choice is saved in the browser.
- **News** about the selected town, from G1 RS and Agência Brasil public RSS feeds (headline, source and link only).

## Running it

Requires Node 22+. No dependencies.

```sh
node --test   # 145 tests of the core (geometry, source normalisation, data rules and news)
```

```sh
node scripts/fetch-municipios.mjs   # municipal boundaries from IBGE (once)
node scripts/fetch-chuva.mjs        # CEMADEN rain stations (repeat to refresh)
node scripts/fetch-rios.mjs         # Civil Defense river and rain stations (optional)
node --env-file=.env scripts/fetch-ana.mjs   # ANA rivers and rain (optional; needs ANA_IDENTIFICADOR and ANA_SENHA)
node scripts/fetch-estimativa.mjs   # Open-Meteo model estimate (optional; ~20 s)
node scripts/fetch-noticias.mjs     # recent news (optional)
node scripts/serve.mjs              # http://localhost:8080
```

The source code and its comments are written in Portuguese.

## Coverage and limitations

- With CEMADEN and Civil Defense alone, 222 of the 497 municipalities have a rain gauge. ANA adds about 300 river
  stations (readings without risk classification) and about 195 up-to-date rain stations, mostly at power plants and
  dams. Many municipalities still have no gauge.
- CEMADEN's rain endpoint is not officially documented and may change. The official one uses a token that expires within
  hours and a captcha login, which rules out scheduled collection.
- The Civil Defense API states no data licence; the source is credited on the site. Stations are assigned to
  municipalities using simplified boundaries, so a station near a border may fall in the neighbouring one.
- Flood and landslide layers are the Geological Survey of Brazil (SGB) susceptibility charts, read live from their
  service and used with permission. They cover only part of the state (24 municipalities for floods, 26 for landslides)
  and show how the terrain tends to behave, not what is happening now.

## Sources

DADOS DA REDE OBSERVACIONAL DO CEMADEN/MCTIC (attribution required by CEMADEN's terms), Civil Defense RS
hydrometeorological network, ANA (HidroWebService), Open-Meteo (CC BY 4.0), SGB/CPRM susceptibility charts, IBGE
municipal boundaries and Terrarium terrain tiles (Mapzen/AWS).

## Author

Lucas de Mélo Berra, Full Stack developer. [Portfolio](https://lukinas1417.github.io/) · [GitHub](https://github.com/lukinas1417)

## Licence

The code is released under the [MIT licence](LICENSE). The **data** is not covered by it: it belongs to CEMADEN, Civil
Defense RS, ANA, SGB and IBGE and follows each agency's terms.
