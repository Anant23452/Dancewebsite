# Dance Academy Website

A Node.js/Express and Pug website exercise with home/contact pages and a MongoDB-backed contact submission route.

## Source map

- [app.js](app.js): Express routes, MongoDB connection, and contact model.
- [views](views): Pug pages and shared layout.
- [static](static): styles and browser assets.

## Run locally

Start a local MongoDB instance, then:

~~~sh
git clone https://github.com/Anant23452/Dancewebsite.git
cd Dancewebsite
npm ci
node app.js
~~~

The checked source connects to `mongodb://127.0.0.1:27017/contactdance` and listens on http://localhost:8000. The contact form posts to `/contact`. Use sample data in a development database.

## Scope

This is a learning project for server-rendered pages and form persistence. It does not implement academy-member accounts, payments, or a production administration system.

Before exposing a real contact form, add validation, request limits, controlled error responses, configuration through environment variables, and tests. The current npm test command is a placeholder; existing ISC package-license metadata is retained.
