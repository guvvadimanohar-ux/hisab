# Hisab AI

Hisab AI is a digital cashbook and credit ledger for kirana shops and other small retailers. Record sales and expenses, see who owes the shop money (udhaar), and compare the cash you expected with the cash you counted at closing.

[Open the web app](https://hisab-2rmh.onrender.com/) · [Service health](https://hisab-2rmh.onrender.com/api/health)

## What’s in the repository

| Area | What the code supports |
| --- | --- |
| Shop ledger | Enter sales and expenses, categorize transactions, import a CSV statement and review cash flow and spending. |
| Customers and credit | Maintain customer records, issue credit, record repayments, and review balances and due items. |
| Daily workflow | See action items and save a cash closing. A counted-cash difference requires an explanation. |
| Business tools | Track stock and purchases, prepare bills and share selected views through revocable access links. Server-side receipt OCR requires macOS; review extracted text before saving. |
| Assistant | Ask about your records or explicitly request a supported ledger entry. The assistant does not initiate payments or deletions. Browser/local and hosted features depend on the edition and configured providers. |
| Integrations | The backend includes mock adapters plus Razorpay/Cashfree payments and Setu/Finvu Account Aggregator adapters. Live operations require separate provider accounts, credentials and setup; their presence in code does not mean they are enabled in the demo. |

## Run the web app locally

Install Node.js 22.13 or newer (the server uses the built-in `node:sqlite` module) and Git. The web app and REST API share one Node server; there is no frontend build step.

```sh
git clone https://github.com/guvvadimanohar-ux/hisab.git
cd hisab
npm ci
cp -n .env.example .env
```

For local development, change `AUTH_SECRET` in `.env` to a unique value and set `AA_MOCK_MODE=true` if you want to exercise bank integration without credentials. Leave `PAYMENT_GATEWAY=mock` for simulated payments and `COOKIE_SECURE=false` for local HTTP. Do not put real bank or payment credentials in a shared demo.

```sh
npm start
```

Open [localhost:8099](http://localhost:8099/) and create a test shop account. The dashboard is at [/app.html](http://localhost:8099/app.html). Try recording a sale and an expense, adding a test customer, recording credit and a partial repayment, and checking the balance and cash closing. Run `npm run dev` instead to restart automatically on server changes.

| Setting | Purpose |
| --- | --- |
| `PORT`, `HISAB_DB_PATH` | Server port (8099 by default) and SQLite database path. The default database is `hisab_financial.db` in the repository root. |
| `AUTH_SECRET`, `COOKIE_SECURE` | Private signing secret and HTTPS-only cookie setting. Set a strong unique secret and enable secure cookies for HTTPS deployment. |
| `AA_MOCK_MODE`, `AA_PROVIDER` | Select the mock adapter explicitly or configure Setu/Finvu with credentials and callbacks. |
| `PAYMENT_GATEWAY` | Select `mock`, `razorpay` or `cashfree`. Review the relevant keys and webhook settings in the template. |
| `AI_PROVIDER`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL` | Use the local provider with a separately running Ollama instance and the exact installed model name. The checked-in template sets `qwen2.5:7b`. |
| `AI_PROVIDER=groq`, `GROQ_API_KEY`, `GROQ_MODEL` | Enable the hosted assistant. Keep credentials server-side; review provider handling before using real shop records. |
| `AI_READ_ONLY_MODE`, `VOICE_PROVIDER` | Use `AI_READ_ONLY_MODE=true` to disable assistant recording. The server voice adapter defaults to mock; selecting `cloud` requires separate configuration. |

Use [the environment template](.env.example) for additional settings. Set a persistent database path and back it up for a hosted install; the SQLite file is not part of the repository. The app does not require a seeded ledger for normal use.

## Android and macOS editions

- **Android:** the [Gradle project](android/) is a Kotlin WebView wrapper with **offline** and **online** flavors. Open `android/` in Android Studio using JDK 17 and Android SDK 34, then select the desired build variant. The offline flavor bundles web assets and keeps ledger data on the device; the online flavor connects to a Hisab server.
- **macOS:** [the build script](scripts/build-macos.sh) uses Swift, Cocoa and WebKit to produce separate offline and online disk images under `dist/`. On Apple Silicon, with Xcode command-line tools and Python 3 installed, run `bash scripts/build-macos.sh`. These are locally signed builds, not a claim of store distribution or notarization. The online edition needs a running server.

## Source map

| Path | Responsibility |
| --- | --- |
| [`backend/server.js`](backend/server.js) | HTTP entry point, static assets and API dispatch |
| [`backend/api/`](backend/api/) | Auth, transactions, credit, customers, CSV, analytics, payments, voice and shop routes |
| [`backend/services/`](backend/services/) | SQLite schema, bookkeeping and assistant logic |
| [`backend/providers/`](backend/providers/) | Adapter implementations for payments, bank connections and speech |
| [`frontend/`](frontend/) | HTML/CSS/JavaScript screens, browser assets and PWA files |
| [`android/`](android/) · [`macos/`](macos/) | Native wrapper source and bundled-app setup |

## Verify a local install

```sh
curl -fsS http://localhost:8099/api/health
```

The health route checks that the server responds; it does not establish that live providers, payment settlement or account linking are configured. The `test` scripts still listed in [`package.json`](package.json) refer to test files removed from this checkout, so `npm test` is not a working root verification command. Use the health check and the manual test-shop workflow above.

Built by [Guvvadi Manohar](https://github.com/guvvadimanohar-ux). For bugs, please [open an issue](https://github.com/guvvadimanohar-ux/hisab/issues) with steps to reproduce, without sharing real account data or credentials.
