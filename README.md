# Global food prices and agricultural trade

Explore how food prices changed across five commodity groups, then select a country on the 3D globe to inspect its import and export indices.

![Globe, Baltic Dry Index and annual food prices](docs/dashboard.png)

## Reading the dashboard

- **Left** — The Baltic Dry Index tracks changes in dry bulk shipping rates.
- **Centre** — The globe links country selections to historical trade indices for 1961–2020.
- **Right** — Compare the overall food price index with meat, dairy, cereals, oils and sugar from 1990 to 2022.

The charts cover different periods. The shipping index provides context and cannot establish what caused food prices to change.

## Run locally

Use Node.js and npm with a WebGL-capable browser. The original Vue CLI 4 build uses Webpack 4. On modern Node.js, enable the legacy OpenSSL provider for this command only.

```sh
npm install
node --openssl-legacy-provider node_modules/@vue/cli-service/bin/vue-cli-service.js serve --host 127.0.0.1
```

Open the local URL printed by the development server. Data files are in [public/assets/data](public/assets/data). The app uses Vue 3, Three.js and ECharts.

## Project context

University of Waikato · COMPX532. My work included researching the data and implementing the interactive globe.
