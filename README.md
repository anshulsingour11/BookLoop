# RE:READ

**We don't sell books. We pass on perspectives.**

An editorial-style book exchange app with a React frontend and Express API. It includes account registration and login, community book listings, search, listing creation, exchange requests, a reader dashboard, Google Books lookup, and a reading companion with optional Gemini AI.

## Run in Visual Studio Code

1. Open this folder in VS Code.
2. Install Node.js 20 or newer.
3. Open **Terminal → New Terminal** and run `npm install`.
4. Copy `.env.example` to `.env` and set a long random `JWT_SECRET`.
5. (Optional) Add a MongoDB connection string as `MONGODB_URI`. Without it, the app uses a temporary in-memory store so you can try the flows immediately. Data in memory resets when the server stops.
6. (Optional) Add your Gemini API key to `GEMINI_API_KEY`. The app keeps it on the server. Without a key, the analyzer uses its built-in reflection guide.
7. Run `npm run dev` and visit **http://localhost:5173**.

The API runs at **http://localhost:4000**. For a production build, use `npm run build` followed by `npm start`; the Express server serves the built frontend.

## Environment variables

```env
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017/reread
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
```

Get a Gemini key from [Google AI Studio](https://aistudio.google.com/app/apikey). Never commit `.env` or put the key in frontend code. Free access and quotas depend on Google's current account and model eligibility.

## API routes

- `POST /api/auth/register`, `POST /api/auth/login`
- `GET /api/books`, `GET /api/books/:id`, `POST /api/books`, `DELETE /api/books/:id`
- `POST /api/exchanges`, `GET /api/exchanges`, `PATCH /api/exchanges/:id`
- `GET /api/dashboard`
- `GET /api/google-books?q=...`
- `POST /api/ai/analyze` and companion prompt routes `/api/ai/questions`, `/api/ai/perspectives`, `/api/ai/recommend`
- `GET /api/health`

## Notes

- The starter shelf is sample data. Without MongoDB, newly registered users, listings, and requests are held in memory and are cleared when the server exits.
- Purchase listings are request-only; this project does not collect payments or transfer money.
- Add an appropriate privacy notice, rate limiting, email verification, deployment secrets, and production database before public deployment.

