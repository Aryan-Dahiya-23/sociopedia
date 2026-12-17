# Sociopedia

Sociopedia is a social feed built with React, Vite, Express and MongoDB. Users can create profiles, find friends, publish posts, view notifications and revisit liked or saved posts.

## Local setup

Use Node.js, npm, MongoDB and an ImgBB API key for profile image uploads. Install the two applications from the repository root.

```sh
npm ci --prefix server
npm ci --prefix client
```

Create `server/.env` with the following values. Set the lowercase `secret` to a random local signing secret.

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017/sociopedia
PORT=4000
secret=
```

Create `client/.env.local` and fill in the ImgBB key. Vite exposes both values to the browser, so use a dedicated development upload key.

```dotenv
VITE_URL=http://localhost:4000
VITE_BB_SECRET_KEY=
```

Start the API in one terminal and the client in another, both from the root.

```sh
npm start --prefix server
```

```sh
npm run dev --prefix client -- --port 3000 --strictPort
```

Open [localhost:3000/signup](http://localhost:3000/signup). The server allows credentials from this exact origin. Registration requires a profile picture. See [Check signup, profiles and the feed](docs/feed-walkthrough.md) for a two-account walkthrough.

## Development

- [Client routes](client/src/App.jsx) cover the feed, authentication, profiles and notifications.
- [Server entry point](server/index.js) registers the endpoints and serves files under `/uploads`.
- [Controllers](server/contollers) implement authentication, user updates and posts. The directory is spelled `contollers` in this repository.

Run `npm run lint --prefix client` and `npm run build --prefix client` to check the frontend. The server’s `npm test` command starts Nodemon.
