# Architecture

> Derived from the code (routes, dependencies, migrations). Not reviewed by the owner. ATAM, ADRs and sequence diagrams for behaviour are NOT DOCUMENTED here unless listed in the README.

## 1. Context (C4 level 1)

```mermaid
flowchart LR
  U[User / staff] --> P[ web app]
  P --> D[(Database)]
```

## 2. Containers (C4 level 2)

```mermaid
flowchart TB
  subgraph App[Next.js app]
    UI[Pages: none]
    API[API routes: 0]
    UI --> API
  end
  API --> DB[(Database)]
```

## 3. Components found

- Pages: 0; API routes: 0
- Migrations: 20151009115505_create_users.js, 20151009155020_create_authentication.js, 20160502122351_create_listings.js, 20160503144357_create_photos.js
- Dependencies: async, babel-core, babel-preset-es2015, babel-preset-react, babelify, backbone, bcrypt, body-parser, bookshelf, bookshelf-api, browserify, bunyan, bunyan-prettystream, config-loader, config-template, connect-redis, cookie-parser, copy-paste, debug, ejs, eslint, eslint-plugin-react, express, express-session, fb, filepicker-js, gulp, gulp-clean-css, gulp-rename, gulp-sass, gulp-sourcemaps, gulp-uglify, gulp-util, hoek, howhap-middleware, include-all, inquirer, jquery, knex, lodash, morgan, node-gcm, nodemailer, normalize.css, passport, passport-facebook, passport-google-oauth2, passport-local, passport-oauth1, passport-trello, pg, progress, pushpin, rayon, react, react-dom, react-router, request, sequest, serve-favicon, simple-ssh, skeleton-css, ssh-fingerprint, strictify, tosource, underscore, validator, vinyl-buffer, vinyl-source-stream, watchify

## 4. Data flow

No API routes found.

## 5. Decisions and risks

- ADRs / ATAM: NOT DOCUMENTED
- Runtime verification of this document: NOT RUN
