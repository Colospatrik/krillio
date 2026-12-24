# Krillió

Magyar ritka-válasz kvízjáték a Krillion ötlete alapján. Játssz: https://colospatrik.github.io/krillio/

- kb. 5800 kérdés (600 kézzel írt + betűs változatok) (`kerdesek*.js`)
- AI-ellenőrzés és közös ranglista: `worker/worker.js` (Cloudflare Worker + Groq)

Beállítás és szerkesztés: [UTMUTATO.md](UTMUTATO.md)


## AI-ellenőrzés és közös ranglista bekapcsolása

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Colospatrik/krillio/tree/main/worker)

Kattints a gombra, lépj be Cloudflare-be (ingyenes), nyomd meg a Deploy gombot, és a kapott `https://krillio.….workers.dev` címet küldd el.
