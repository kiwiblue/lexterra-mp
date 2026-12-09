# Lexterra MP

- **Deploys with `cfp`** (Chris's personal Cloudflare account; `wrangler.jsonc` pins the account id).
  Use `cfp deploy` / `cfp deploy --env dev` (or `npm run deploy` / `npm run deploy:dev`), and `cfp`
  for any other Wrangler command that talks to Cloudflare (`cfp secret put`, `cfp rollback`, …).
  Each run asks Chris for Touch ID — tell him in one line just before. Never `wrangler login`, never
  `cfw` (that's the church account). Local commands (`wrangler dev`, `--local`) need no token.
- Commit to `dev`; push to `main` only when Chris says so for that change ("push live").
- Production is live (lexterragame.com / api.lexterragame.com). Never send state-changing test
  requests to production — test on dev (`npm run test:bots` refuses production).
