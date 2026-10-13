# escrow-hardhat

escrow hardhat is an application containing JavaScript, HTML, CSS. The checked-in dependency manifests use React. The repository layout and entry points below describe the checked-in implementation.

## Repository layout

- `public/` — 6 tracked file(s); source examples: `public/index.html`.
- `src/` — 14 tracked file(s); source examples: `src/App.js`, `src/Escrow.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/escrow-hardhat.git
cd escrow-hardhat
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run start` — runs the declared `start` script (`react-scripts start`).
- `npm run build` — runs the declared `build` script (`react-scripts build`).
- `npm run test` — runs the declared `test` script (`react-scripts test`).

## Source entry points

- [public/index.html](public/index.html)
- [src/App.js](src/App.js)
- [src/Escrow.js](src/Escrow.js)
- [src/addContract.js](src/addContract.js)
- [src/components/new-contract-form.js](src/components/new-contract-form.js)
- [src/deploy.js](src/deploy.js)
- [src/index.js](src/index.js)
- [src/reportWebVitals.js](src/reportWebVitals.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
