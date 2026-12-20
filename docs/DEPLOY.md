# Deploying HisaabKitab (free): MongoDB Atlas + Render

One web service runs Express **and** serves the built React app, so there is one URL and no CORS setup.

## 1. MongoDB Atlas
1. https://www.mongodb.com/cloud/atlas → sign up → create a free **M0** cluster.
2. *Database Access* → add a database user (username + strong password).
3. *Network Access* → add IP `0.0.0.0/0` (needed because Render's IPs change; fine for a coursework app with a strong password).
4. *Connect → Drivers* → copy the string, replace `<password>`, and add a database name:
   `mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/hisaabkitab?retryWrites=true&w=majority`

## 2. Seed demo data (from your computer)
```bash
cd server
cp .env.example .env     # put the Atlas string in MONGODB_URI, any 32+ char JWT_SECRET
npm install
SEED_PASSWORD=pick-a-password npm run seed
```

## 3. Render
1. Push the repo to GitHub (see GIT_GUIDE.md). Make sure `.env` is NOT in it.
2. https://render.com → *New → Blueprint* (uses `render.yaml`) or *New → Web Service* with:
   - Root directory: `assignment-3-mern` (if the repo holds all three stages)
   - Build: `npm --prefix client ci && npm --prefix client run build && npm --prefix server ci`
   - Start: `npm --prefix server start`
3. Environment: `NODE_ENV=production`, `MONGODB_URI=<atlas string>`, `JWT_SECRET=<long random>`.
4. Open the URL. First request after idle takes ~30 s (free tier sleeps). Check `/api/health`.

## If you cannot deploy
The brief allows a complete local demo: `npm run install:all && npm run demo` (no database) and record a short video or screenshots.
