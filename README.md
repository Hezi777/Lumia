<p align="center">
  <img src="frontend/public/Lumia-Logo.png" width="96" alt="Lumia logo">
</p>

<h1 align="center">Lumia</h1>

<p align="center">
  A photo sharing app with an infinite gallery, likes, comments and profiles.
</p>

![Scrolling through the Lumia gallery](frontend/public/Screenshots/Gallery.gif)

Lumia is a full-stack project: a React frontend, a NestJS REST API, and PostgreSQL through Prisma. Sign up, drop in a photo, and it shows up in the feed.

## Features

- **Upload** by drag and drop, with a preview and file checks.
- **Gallery** with infinite scroll.
- **Likes and comments** that update instantly.
- **Profiles** with a personal grid, post stats and an editable username.
- **Accounts** with token-based sign-in.
- **Dark mode**, and layouts for every screen size.

| Upload | Profile |
|---|---|
| ![The upload page](frontend/public/Screenshots/UploadPage.png) | ![A user profile](frontend/public/Screenshots/ProfilePage.png) |

| Sign in | Dark mode |
|---|---|
| ![The sign-in page](frontend/public/Screenshots/LoginPage.png) | ![Dark mode](frontend/public/Screenshots/DarkMode.png) |

## Getting started

You need Node.js 18 or later and PostgreSQL 14 or later.

```bash
git clone https://github.com/Hezi777/Lumia.git
cd Lumia
npm install --prefix backend
npm install --prefix frontend
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

In `backend/.env`, set `DATABASE_URL` to your database and `JWT_SECRET` to a random string.

In `frontend/.env`, leave `REACT_APP_API_URL=` empty. Requests then go through the development proxy to the API on port 3000.

Create the tables and start the API:

```bash
cd backend
npx prisma migrate dev
npm run start:dev
```

In a second terminal, start the frontend:

```bash
cd frontend
npm start
```

Open <http://localhost:3001>.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Material UI, React Router, Axios |
| Backend | NestJS 10, TypeScript, Prisma, Multer |
| Database | PostgreSQL |
| Images | Local disk, in `backend/uploads/` |

## Project structure

```
backend/src/      auth, images, database access
backend/prisma/   schema and migrations
frontend/src/     pages, components, API client
```

## License

[MIT](LICENSE)
