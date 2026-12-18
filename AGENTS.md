# AGENTS.md

Grievance Map: a map of BBMP civic complaints across Bengaluru wards. A Node and Express server on Render, a React and Vite client on Vercel.

Read [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) first: the commands, how the pieces fit and the deploy. [CLAUDE.md](CLAUDE.md) holds the architecture notes. The docs hold the rest:

- [docs/frustration-score.md](docs/frustration-score.md): how the code builds the score
- [docs/accuracy.md](docs/accuracy.md): ideas for improvement and known limitations
- [docs/api.md](docs/api.md): the server endpoints
- [docs/changelog.md](docs/changelog.md): changes by date

## Rules

- Run `npx tsc --noEmit` in `server` and in `client` before you hand work back. No test runner exists.
- Keep the time windows anchored to the latest date in the dataset, not today's date.
- Add a manual ward name pair to `client/public/ward_name_map.json` before you change the fuzzy matcher.
- Add no key and no analytics. The server reads only public open data.
