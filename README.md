# Node Course — Simple Express + EJS App

Small demo app used while following a Node/Express course. Uses Express with EJS views and includes example routes and templates in the `views/` folder.

Prerequisites

- Node.js (v16+ recommended)

Install

```bash
npm install
```

Run

- For a simple run with Node:

```bash
node app.js
```

- To use the `start` script defined in `package.json` (requires `nodemon` if you want auto-restart):

```bash
npm start
```

Project layout

- `app.js`, `server.js` — application entry points
- `views/` — EJS templates (see `index.ejs`, `about.ejs`, `create.ejs`, `404.ejs`)

Notes

- If you don't have `nodemon` installed globally and want the convenience of auto-reload, install it as a dev dependency:

```bash
npm install --save-dev nodemon
```

License

- ISC (see `package.json`)
