# Regression report and acceptance checklist

## Executed
Run `npm test` (Node 20+; no package install required for these tests). Tests cover integer pence; leap/month-end dates; recurring schedule anchoring; linked debt cash and debt changes; fee split; editing/reversal; invalid payment rollback; transfer conservation; child gifts and deposits; repayment and savings projections; UK tax year; malformed import; regular payments replacing scheduled entries; future date guard; adult pot transfer; AES-GCM wrong passphrase and tamper rejection; random salts/nonces; static schema security assertions; all 25 page templates for demo and empty data; debt calculator rendering.

The render test uses a mocked DOM, so it does not test actual browser event handling or screen rendering. The supplied Playwright browser test was attempted, but the Chromium executable was absent. No live database was configured; the SQL regression is provided but not executed.

## Before using real data
1. Install Node 20+; `npm install`; `npx playwright install chromium`; `npm run test:browser`. If using a system browser set CHROMIUM_PATH to its executable. Inspect desktop/mobile screenshots in /tmp if the test passes.
2. In a disposable Supabase project use schema.sql, create three test auth users, substitute UUIDs in security-regression.sql, run in SQL Editor. Verify unauthorized read/write and invitation attempts fail, two partners can access, stale writes rejected. Separately test anonymous REST reads and direct PATCH/DELETE attempts are denied, expired and guessed codes rejected, and service key never included in site.
3. Test two real devices using dummy data: same household names, concurrent changes, network loss while editing, reconnect with an encrypted vault, conflict backup/restore, no stale overwrite, auth refresh, logout, no unauthorized access. Verify realtime and polling behavior. Verify service worker offline loading and safe update.
4. Validate per-debt £100 payment from correct account, edit to £50, delete/reverse, date and amount across payday boundary, fee portion, scheduled regular payment replacement, overpayment allowance, £10 monthly calculator versus lender statement. Verify account transfer doesn't add income or expense.
5. Child savings: £50 monthly plan and £25 extra, gift not debited from parents, child-owned assets excluded, JISA allowance tax year and withdrawals, interest.
6. Emergency fund: verify only designated existing pots counted, essential expenses, different scopes, contribution/withdrawal and income loss projection.
7. Add a recurring weekly/annual bill, month-end/repeat dates, budgets, profile and joint split, negatives, empty states, names with HTML characters, print/export/backup, keyboard and screenreader checks, desktop/tablet/phone navigation.
8. Verify password recovery path, admin MFA, provider backup policy and terms; arrange independent review if storing genuine financial records.

No test here establishes FCA authorization, UK GDPR compliance or security certification.
