# Fine management

| Folder        | What it is                                             |
| ------------- | ------------------------------------------------------ |
| `apps/portal` | React + Vite app.                                      |
| `apps/api`    | Express + PostgreSQL API (`apps/api/server.js`).       |

Each app has its own `package.json` and lock file. No npm workspaces.

## Run

```sh
npm run install:all
npm run dev        # API (port 5000) and portal together
```

`npm run dev:api` and `npm run dev:portal` run one at a time.

## Environment

`apps/api/.env` is git-ignored and needs:

`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `SECRET_KEY`, `EMAIL_USER`, `EMAIL_PASS`, and optionally `PORT`.

The portal calls `http://localhost:5000` (`apps/portal/src/config.js`).

`apps/api/all_fines_table.txt` holds the SQL for the `all_fines` table.
