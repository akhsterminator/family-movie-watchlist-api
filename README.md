# Family Movie Watchlist API

freeCodeCamp Back End Development and APIs certification project: an Express API with JWT login and role-based access.

- `POST /api/auth/login` returns a JWT for valid credentials
- `GET /api/watchlist/:userId` (any logged-in user)
- `POST /api/watchlist/:userId/movies`, `PUT` and `DELETE /api/watchlist/:userId/movies/:movieId` (parents for anyone, children only for themselves)

```bash
cp .env.example .env   # then set JWT_SECRET
npm install
npm start
```
