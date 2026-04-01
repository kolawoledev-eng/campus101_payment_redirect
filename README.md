# Payment success page (Flutterwave redirect)

Static page for **`FLUTTERWAVE_REDIRECT_URL`**: after checkout, Flutterwave sends the user’s browser here.

## Deploy on Vercel

1. Push this repo (or only the `payment-redirect/` folder) to GitHub.
2. [Vercel](https://vercel.com) → **Add New** → **Project** → import the repo.
3. **Root Directory**: set to `payment-redirect` (if the repo root is `grade9` / monorepo).
4. Framework preset: **Other** (static). No build command needed.
5. Deploy. Copy the production URL, e.g. `https://your-project.vercel.app`.

## Render

Set on the `grade99_engine` service:

```text
FLUTTERWAVE_REDIRECT_URL=https://your-project.vercel.app/
```

Use the exact URL Vercel shows (with or without trailing slash; match what Flutterwave accepts—usually include `/` at the end only if your page is at `/`).

## Local preview

```bash
cd payment-redirect && python3 -m http.server 8080
```

Open `http://localhost:8080`.
