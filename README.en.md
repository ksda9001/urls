# Short Links · Cloudflare Pages URL Shortener

[简体中文](README.md)

A URL shortener with a Fluent Design 2-inspired interface. Static frontend assets are served by Cloudflare Pages, Pages Functions handle link creation and redirection, and Cloudflare D1 stores link records.

Original demo: [shortlinks.dpdns.org](https://shortlinks.dpdns.org/) (not accessed or availability-tested during this documentation review).

## Features

- Generate a short link with a random or custom slug.
- Redirect from a short path to its target URL.
- Store links and certain access logs in D1.
- The repository contains middleware for management routes; its security has not been tested.

## Layout

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Static link creation page |
| [functions/create.js](functions/create.js) | Link creation endpoint |
| [functions/](functions/) | Dynamic redirect and management paths |
| [short.sql](short.sql) | D1 schema and recreation script |
| [package.json](package.json) | Wrangler development configuration |

## Safe local development and deployment preparation

The project declares Wrangler in the 3.5.1 version range. Review the old code for compatibility and security first.

1. Install dependencies in your own test project with `npm install`.
2. Create a new, empty D1 test database and bind it as `DB`. Its tables are links and logs.
3. **Important:** [short.sql](short.sql) contains statements that drop existing tables. `npm run d1` also executes that script. Never run it against an existing database; initialize only a fresh isolated database after confirming the target and backups. Existing data does not require reinitialization.
4. [package.json](package.json) supplies a `npm run dev` Wrangler Pages entry. Verify that the local database emulation matches the expected `DB` binding.
5. To deploy your own Cloudflare Pages instance, import its Git repository through the [Cloudflare Dashboard](https://dash.cloudflare.com/), configure the root static site and Pages Functions, and bind the appropriate D1 database. Verify the correct database before switching traffic; do not change an existing binding just to deploy documentation.

## API overview

`POST /create` receives a JSON `url` and optional `slug`. An example response shape is:

```json
{
  "slug": "<slug>",
  "link": "https://example.com/<slug>"
}
```

`GET /<slug>` looks up and redirects a link. The example describes the API only; do not send write requests to an instance you do not operate.

## Verify one short link in an isolated local instance

```bash
git clone https://github.com/ksda9001/urls.git
cd urls
npm install
```

Compare the Wrangler binding script in [package.json](package.json) with the `DB` variable used by the Functions. Initialize only a fresh isolated test database after checking that it has no existing data. Do not execute `npm run d1` on a deployed database.

Try `npm run dev` for local emulation. Open the local address printed by Wrangler, then submit `https://example.com/` on your own test instance. The expected result is a clickable short link; opening it should redirect to example.com. If the DB binding is missing, inspect the local emulation and variable name, rather than connecting production D1 as a temporary workaround.

A public-deployment security review is outstanding. Do not use sign-in links, password-reset links or private user information as test data.

## Privacy and status

The existing implementation records some network access metadata, including IP addresses, user agents and referrers. Operators should review disclosure, retention and data-access permissions; avoid submitting sensitive URLs to a public shortening service. Input validation, management authentication, abuse defenses and database operations need security review before any public production use. No deployment, database recreation or live API write test was performed in this documentation pass.

## License

[MIT](LICENSE). Cicero is retained as the original package author; the license contains Norns Interactive attribution.

