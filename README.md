# Termino Hotel API OpenAPI Definition

Published at https://api.termino.eu (draft at https://api.termino.eu/draft/).

## Working on your OpenAPI Definition

### Install

1. Install [Node JS](https://nodejs.org/).
2. Clone this repo and run `npm install` in the repo root.

### Usage

#### `npm start`
Starts the reference docs preview server.

#### `npm test`
Validates the definition.

#### `npm run build-pages`
Builds the reference docs into the `dist` folder (for local inspection only, `dist` is not committed).

## Deployment

GitHub Actions build and deploy the docs to GitHub Pages on every push to `master` or `draft`:

- `/` is built from `openapi.yaml` on `master`.
- `/draft/` is built from `openapi.yaml` on the `draft` branch, with a "development draft" banner.
  When the `draft` branch does not exist, `/draft/` redirects to `/`.

To publish a draft of upcoming API changes, push them to the `draft` branch.
Once released, merge them to `master` and delete the `draft` branch.

Pull requests and pushes to other branches are only linted.
