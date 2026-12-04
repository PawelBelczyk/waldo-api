# Where's Waldo? — API

A JSON API for the Where's Waldo? hidden-object game. The service manages game sessions, validates character-location guesses, and stores scores used by the React client.

This repository contains the **backend**. The browser interface is maintained separately in [waldo-client](https://github.com/PawelBelczyk/waldo-client).

## Responsibilities

- Create game sessions;
- Provide the character data used by the game;
- Receive and validate player guesses;
- Return game progress and completion information;
- Store and expose leaderboard scores.

## Tech stack

- Ruby 3.3.5;
- Ruby on Rails 8.1;
- PostgreSQL;
- Puma;
- Rack CORS;
- Minitest and Rails testing tools;
- Brakeman, Bundler Audit and RuboCop in CI.

## API routes

The current API is namespaced under `/api`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/games` | Create a game session |
| POST | `/api/games/:game_id/guesses` | Submit a guess |
| GET | `/api/characters` | Retrieve available characters |
| GET | `/api/scores` | Retrieve leaderboard entries |
| POST | `/api/scores` | Submit a score |

Request and response payloads are defined by the controllers. See `config/routes.rb` and `app/controllers/api` for the current implementation.

## Local development

### Requirements

- Ruby 3.3.5;
- Bundler;
- PostgreSQL;
- Node.js only if you also plan to run the separate frontend.

### Setup

```bash
git clone https://github.com/PawelBelczyk/waldo-api.git
cd waldo-api
bundle install
bin/rails db:prepare
```

Start the Rails server:

```bash
bin/rails server
```

By default, the API is expected to be available at `http://localhost:3000`. The React client should use this API base with the `/api` prefix:

```env
VITE_API_URL=http://localhost:3000/api
```

If PostgreSQL uses non-default credentials or a non-local host, configure the connection using Rails database settings or `DATABASE_URL`. Do not commit credentials.

## Tests and quality checks

```bash
bin/rails test
bin/brakeman --no-pager
bin/bundler-audit
bin/rubocop
```

The GitHub Actions workflow runs security scans, linting and the Rails test suite on pushes to `main` and pull requests.

## Project structure

- `app/controllers/api` — JSON endpoints for games, guesses, characters and scores;
- `app/models` — game domain models;
- `db` — PostgreSQL schema and migrations;
- `test` — model and application tests;
- `.github/workflows/ci.yml` — automated quality checks.

## Project status

Portfolio project. The API is designed to support the companion game client; it is not presented as a general-purpose game platform.

## Author

Paweł Belczyk — [GitHub](https://github.com/PawelBelczyk).