# Moving Levo's projects between Vercel accounts — standard runbook

Used for the Dec 2026 move off `levo14` (kibirielevis@gmail.com, Hobby). Same steps work for any future move.
Keep this file identical in every project repo (`docs/ops/VERCEL-ACCOUNT-MOVE.md`).

## Golden rule
**Transfer projects, never rebuild them.** Most secrets are stored as *Sensitive* env vars, which Vercel never shows
again. A project transfer carries env vars (Sensitive included), domains, Blob stores and Marketplace resources
(e.g. Neon). Rebuilding by hand loses them — for ProcSys that means losing PII_KEY/PII_HMAC_KEY = encrypted data gone.

## Projects (as of Dec 2026)
| Project | Repo | Custom domain | Data |
|---|---|---|---|
| makeja-homes (LIVE) | Levikib/makeja-homes | makejahomes.co.ke, www | external Neon |
| procsys | Levikib/ProcSys | — (procsys.vercel.app) | Neon (Marketplace) + private Blob |
| levo-portfolio | Levikib/levo-portfolio | levis.makejahomes.co.ke | — |
| ghostnet | Levikib/ghostnet | — | Supabase |
| elatec-web | Levikib/elatec-web | elatecsafetysystems.co.ke, www | Sanity |
| mikono-creations | Levikib/Mikono-Creations | mikonocreations.co.ke, www | — |
| noevella | Levikib/noevella | noevellagroup.com, www | Blob + Payload DB |
| mobility-hub | Levikib/mobility-hub | — | — |
DNS for custom domains lives at the registrar, not Vercel.

## Steps (about 30 minutes)
1. **Old account, in a browser:** sign in → Account → Tokens → *Create Token* (scope: the old team, expiry 1 day).
   Vercel asks for the authenticator code.
2. **Create one transfer code per project** (valid 24 h). From any page on vercel.com, run in the browser console
   (or ask Claude to run it in the built-in browser), with the token held only in the page:
   ```js
   const tok = 'vcp_…', team = 'team_…';   // old team id: Settings → General
   for (const p of ['makeja-homes','procsys','levo-portfolio','ghostnet','elatec-web','mikono-creations','noevella','mobility-hub']) {
     const r = await fetch(`https://api.vercel.com/projects/${p}/transfer-request?teamId=${team}`,
       { method: 'POST', headers: { Authorization: 'Bearer ' + tok, 'Content-Type': 'application/json' }, body: '{}' });
     console.log(p, (await r.json()).code);
   }
   ```
   Then delete the token (Tokens page, or `DELETE https://api.vercel.com/v3/user/tokens/<id>`).
   The dashboard's own *Transfer* button only lists teams the account already belongs to, so it can't do this.
   A transfer request made with the browser session alone fails with `challenge_required` — use the token.
3. **New account:** connect GitHub (Levikib) and the Vercel connector in Claude.
4. **Accept each code on the new account** — Claude: `accept_project_transfer_request` with the code; or open
   `https://vercel.com/claim-deployment?code=<code>`. Check the result for `resourceTransferErrors` and
   `partnerCalls` (Neon/Blob).
5. **Verify each project:** env var names all present (`filter_project_envs`), Blob store attached, Neon resource
   attached, domains verified (re-add TXT record at the registrar if asked), Git connection points at the repo,
   redeploy production, open the site. ProcSys: `node scripts/migrate/verify.mjs <url>`.
6. **Do the live one (Makeja) at a quiet hour**; check login, payments page and a WhatsApp notice.
7. Keep the old projects until everything is verified (a transfer moves them, so usually nothing is left).

## If a transfer can't carry something
- Neon fails to move: dump/restore with `procsys/scripts/migrate/` (see `procsys/docs/MIGRATION.md`);
  new values come from the Neon console.
- Blob fails to move: `procsys/scripts/migrate/copy-blobs.mjs` (old and new store tokens).
- A Sensitive value is needed by hand: get it from the provider (Neon, Groq, Supabase, Meta, Paystack …),
  never from Vercel. ProcSys PII_KEY/PII_HMAC_KEY exist only in Vercel — never rotate or retype them.

## Log
- 12 Dec 2026: codes created on levo14 for all 8 projects; accepted on the new account (see git history of this file).
