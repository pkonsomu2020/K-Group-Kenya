# K Group Kenya website

Website for K Group Kenya and its brands: KachSound Media, KBR Radio, KBR TV, Breakout Events,
Breakout Bible Fellowship, KBR Academy, Links Auto Motors and COVNT.

DJ KACH has a separate website: https://dj-kach.netlify.app/

## Stack

- Frontend: Vite, React, TypeScript, Tailwind CSS, shadcn/ui, React Router
- Backend (`backend/`): Node.js, Express, MySQL, Nodemailer. It saves enquiries and bookings and emails a notification.

## Run it locally

```sh
npm install
npm run dev          # http://localhost:8080

cd backend
npm install
cp .env.example .env # fill in MySQL and email settings
npm run dev          # http://localhost:4000
```

## Settings

- Frontend: `VITE_API_BASE`, the backend address without a trailing slash. Live builds take it from `.env.production`; a value set on the host overrides it.
- Backend: see `backend/.env.example`. Add the website address to `CORS_ORIGINS` when it changes.

## Where to edit content

- Group pages: `src/data/group.ts`
- Brand pages: `src/data/companyPages.ts` and `src/data/subsidiaries.ts`

## Hosting on Vercel

Make two Vercel projects from this repository:

1. **Website**: root directory `.` (`vercel.json` sets it up).
2. **Backend**: root directory `backend`. Set the `MYSQL_*` and `SMTP_*` variables, and `CORS_ORIGINS` to the website's address.

Then put the backend's address in `.env.production` and redeploy the website.
