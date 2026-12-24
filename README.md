# Ludara · Game Vault

A video game catalogue for searching titles and keeping your own collection, available offline. No accounts, no ads, no tracking.

[Download on the App Store](https://apps.apple.com/app/ludara-game-vault/id6811673364) · [Privacy policy](https://ludara.alfonsogarcia.dev/privacy/) · Android coming soon

| Your vault | Search | Game details | Profile |
| --- | --- | --- | --- |
| ![Vault with collection statistics and a grid of covers](docs/screenshots/vault.jpg) | ![Search results with genre filters](docs/screenshots/search.jpg) | ![Game details with description, ratings and platforms](docs/screenshots/game-details.jpg) | ![Profile screen with theme selector and privacy notice](docs/screenshots/profile.jpg) |

> The source code is private. This repository describes what the app does and the main engineering decisions behind it.

## What it does

- Search the IGDB catalogue, browse trending games by genre and sort the results.
- Open any game: description, story, ratings, genres, platforms, screenshots and store links.
- Save games to a vault that works offline, with statistics about your collection.
- Light and dark themes.

Your vault, name and picture stay on your device. The app has no server of its own for user data.

## Architecture

```mermaid
flowchart LR
  app["Flutter app<br/>Riverpod · Drift"] -->|"3 read-only routes<br/>+ App Check token"| worker["Cloudflare Worker"]
  worker --> limiter["Durable Object<br/>global rate limiter"]
  worker -->|"Twitch client secret"| igdb["IGDB API"]
  app -->|"covers and screenshots"| images["images.igdb.com"]
  app --- db[("Local database<br/>the vault")]
```

| Area | Technology |
| --- | --- |
| App | Flutter, Dart, Riverpod |
| Local storage | Drift (SQLite) |
| Backend | Cloudflare Workers and Durable Objects |
| App integrity | Firebase App Check |
| Game data | IGDB |

## Engineering decisions

### 1. The IGDB secret never ships in the app

IGDB authenticates with a Twitch client secret. Anything bundled with a Flutter app, `.env` files included, can be read by unpacking the binary. So the secret lives in a Cloudflare Worker, and the app only knows the Worker's address.

- **Not an open gateway.** The Worker exposes three read-only routes (search, game details and popular games) and builds the IGDB queries itself. Knowing the address does not let anyone ask for anything else.
- **The rate limit has to be global.** IGDB allows 4 requests per second per client id, and every installation shares the same id. Neither the app nor a single Worker instance sees all the traffic, so neither can respect that limit. A token bucket inside a Durable Object solves it: every region reaches the same instance. The bucket lives in memory on purpose. Persisting it would cost a storage access on every request, only to prevent a burst that refills within a second.
- **What it does not solve, said openly.** The Worker's address also ships in the app, so the endpoint is not private. The proxy limits the damage: in the worst case someone spends the quota, but nobody gets the credentials. Firebase App Check in enforce mode came later to close that gap.

### 2. The vault works offline because it stores the whole game

At first, saved games kept only what the grid displays. In version 3 of the database schema they started storing the complete game, so the details screen opens without a connection.

- **Mixed-shape data.** Fields used for sorting and filtering are real columns. Genres, platforms and screenshots are stored as JSON, because they are only ever read whole on the details screen. Three more tables with cascading deletes were too high a price for a cache.
- **Cache first, and no silent refreshes.** A saved game is served straight from the database. It is not fetched again in the background, because the screen would change in front of the user for no visible reason. There is an explicit refresh action, and a timestamp says how old the saved copy is.
- **Migrations keep user data.** Version 2 rescales the old ratings from a previous data provider (0 to 5) to 0 to 100. Rows from version 3 without a timestamp are marked as pending refresh instead of breaking.

### 3. "No internet" is not the same as "I cannot reach my server"

In Spain, some internet providers occasionally block the Cloudflare address range where the proxy lives, while the rest of the network works. A generic "check your connection" message would send users to restart a router that is not to blame.

After a failed request, and only then, the app checks whether it can still reach `images.igdb.com`:

- It is hosted on AWS, not Cloudflare, so it keeps answering during those blocks.
- The app already downloads every cover from there, so the check adds no new third party and nothing new to declare in the privacy policy.

The normal case pays nothing for it.

## Author

Luis Alfonso García Prieto, Software Engineer.
[alfonsogarcia.dev](https://alfonsogarcia.dev/en/projects/ludara/) · [Engineering Playbook](https://github.com/lagp/engineering-playbook)
