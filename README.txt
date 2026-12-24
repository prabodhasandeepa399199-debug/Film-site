Film Reviews site (Cloudflare Worker with static assets)
public/index.html, public/admin.html : the website
src/worker.js                        : AI search at /api/ai-find (needs the secret GEMINI_API_KEY)
wrangler.jsonc                       : Cloudflare settings
Build command: leave EMPTY. Deploy command: npx wrangler deploy
