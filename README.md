# Elyxir

| Start here | Guidance |
| --- | --- |
| Purpose | Elyxir is the Mythical Beings alchemy interface. Players combine ingredients, follow crafting jobs and review outcomes. |
| Maintenance | The Mythical Beings team maintains this client. Route technical corrections through a focused pull request for the relevant branch. |
| Related systems | [Workbench](src/components/Pages/ElyxirPage/) · [Elyxir service](src/services/Elyxir/) · [Lifecycle rules](src/utils/elyxirLifecycle.js) |
| Environment | This repository opens on [ElyxirComplete](https://github.com/Tarasca-DAO/elyxir/tree/ElyxirComplete). Compare [real-implementation](https://github.com/Tarasca-DAO/elyxir/tree/real-implementation) when checking behavior. Confirm each release separately. |
| Quick start | Use Node.js and npm from the repository root. Start the development client with `npm start` after installing the locked dependencies. |

## Local checks

```sh
npm ci
npm test -- --watch=false --runInBand src/utils/elyxirLifecycle.test.js
npm start
```

The test checks the lifecycle helpers without a live account. The frontend uses React and `react-app-rewired`. The install step applies the patches in [patches/](patches/). The start and build scripts also run the [version script](scripts/version.js). Inspect generated changes before committing.

Use `npm run build` for a local production build. Keep credentials and recovery information out of reports, logs and examples. A local test result does not establish a deployed game rule.

## Contributing

Include the branch, steps to reproduce, expected result and the check you ran. State whether the change affects player guidance. Keep player text, service behavior and test evidence aligned.

This client shares wallet components and earlier package naming. Its scope here is Elyxir. Thanks to the Mythical Beings team, the Ardor community, Chakra UI and project contributors.

The previous README identifies the license as MIT. This revision has no root license file to link to. No licensing terms are changed here.
