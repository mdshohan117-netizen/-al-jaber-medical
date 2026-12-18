# Al Jaber Medical Checkup Center website

This version supports public report lookup using passport number only.
The public result shows the person's name and FIT / UNFIT / PENDING status.
Admin users can add, update, and delete records.

## Run locally
1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env`.
3. Change `SESSION_SECRET`, `DATA_HMAC_SECRET`, and `ADMIN_PASSWORD` to long, unique secrets.
4. Run `npm install`
5. Run `npm start`
6. Open http://localhost:3000

## Important
This is a starter project, not a certified medical-record system. Because lookup is passport-number-only, anyone who knows a passport number may be able to see that person's name and status. Obtain proper consent and approval before publishing real records. Consider adding a second verification factor for sensitive real-world use.
Before production: deploy behind HTTPS; replace Express MemoryStore with Redis or another persistent session store; add CSRF protection, audit logging, encrypted backups, MFA/admin network restrictions, monitoring, and legal/privacy review. Set unique strong secrets and an admin password.
