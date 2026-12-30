# Optima ERP — Operations

Approvals, reports and workflow queues with accountable owners and states.

## Run it

Open `index.html` directly in a browser, or serve this folder locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## What a tester can do

- Search records and filter by status.
- Add a workflow with a category.
- Advance progress in measured steps until completion.
- Remove a record, reset to the seed data, or export the current state as JSON.
- Reload the page and confirm local persistence.

## Engineering decisions

- **No build step:** semantic HTML, modern CSS and vanilla JavaScript keep the source portable and easy to inspect.
- **Local-first state:** versioned browser storage preserves tester changes without accounts or a server.
- **Deterministic seed data:** every fresh run starts from the same representative records, making manual checks repeatable.
- **Defensive rendering:** user-entered text is escaped before insertion into the page.
- **Accessible controls:** labelled inputs, live result region, visible progress values and responsive layout support keyboard and mobile testing.
- **Portable export:** JSON export gives testers a clean handoff format for inspection or import into another tool.

## Structure

- `index.html` contains the complete runnable program: markup, styles, seed data and interaction logic.

## Entry point and configuration

Start immediately with `npm start`, or open `index.html` directly. `package.json` pins the project version and declares no dependencies. `.env.example` shows the only optional setting, `PORT`; no API keys, secrets, databases, binaries or machine paths are required.
