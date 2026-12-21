# Krillió – útmutató

> **Legegyszerűbb út (Groq-kulcs nem kell):** nyisd meg ezt a linket: https://deploy.workers.cloudflare.com/?url=https://github.com/Colospatrik/krillio/tree/main/worker – lépj be Cloudflare-be (ingyenes, GitHubbal is lehet), nyomd meg a **Deploy** gombot, és a kapott `https://krillio.….workers.dev` címet küldd el Claude-nak. A tárhelyet (KV) és az AI-t a gomb magától beállítja. Az alábbi kézi lépések csak akkor kellenek, ha ez nem működik.


A játék itt fut: https://colospatrik.github.io/krillio/

Fájlok:
- `index.html` – maga a játék
- `kerdesek1.js` … `kerdesek14.js` – a kérdések (kb. 500)
- `worker/worker.js` – a szerver az AI-ellenőrzéshez és a közös ranglistához (Cloudflare-en fut)

## AI-ellenőrzés és közös ranglista bekapcsolása (ingyenes, kb. 15 perc)

Ha a játékos válasza nincs a kérdés listáján, a játék megkérdezi az AI-t. Az AI szükség esetén rákeres a weben, eldönti, hogy helyes-e a válasz, és besorolja ritkaság szerint. Pl. „híres festő: Hitler” → nem fogadja el, mert nem festőként híres. Amíg az AI dolgozik, az óra áll. Minden egyszer már ellenőrzött választ megjegyez, így a következő játékosnál azonnal jön az eredmény, és nem fogy a keret.

Az AI-kulcs nem kerülhet a nyilvános játékba, mert bárki ellophatná. Ezért egy ingyenes Cloudflare Workerben fut, ami a kulcsot titokban tartja.

### 1. Groq AI-kulcs (ingyenes, bankkártya nem kell)
1. Menj ide: https://console.groq.com – regisztrálj (Google-fiókkal is lehet).
2. Bal oldalt *API Keys* → *Create API Key* → adj neki nevet (pl. `krillio`) → másold ki a kulcsot (`gsk_...`). Most mentsd el valahova, később nem látod újra.
3. Ingyenes kerettel nem tud pénzt levonni: ha elfogy a napi keret, egyszerűen hibát ad, a játék ilyenkor „Az AI most nem érhető el” üzenetet ír, és lehet tovább próbálkozni.

### 2. Cloudflare Worker (ingyenes)
1. Regisztrálj: https://dash.cloudflare.com/sign-up
2. **KV-tár létrehozása:** bal oldalt *Storage & Databases* → *KV* → *Create* (*Create namespace*) → név: `krillio` → *Create*.
3. **Worker létrehozása:** bal oldalt *Compute (Workers)* → *Workers & Pages* → *Create* → *Start with Hello World!* → név: `krillio` → *Deploy*.
4. *Edit code* → töröld ki a benne lévő kódot, másold be a `worker/worker.js` teljes tartalmát → *Deploy*.
5. Vissza a Workerhez → *Settings* (Beállítások) → *Bindings* → *Add binding* → *KV namespace* → **Variable name: `KRILLIO`** (nagybetűvel!), namespace: `krillio` → *Add binding*.
6. *Settings* → *Variables and Secrets* → *Add* → Type: **Secret**, név: **`GROQ_API_KEY`**, érték: a Groq-kulcsod → *Deploy*.
7. A Worker oldalán fent látod a címét, pl. `https://krillio.valami.workers.dev`. Ha megnyitod, ezt kell látnod: `{"ok":true,"name":"krillio"}`.

### 3. Bekötés a játékba
Küldd el Claude-nak a Worker címét, és beállítja. Vagy kézzel: az `index.html`-ben keresd meg ezt a sort:

`const CFG={API_URL:""};`

és írd az idézőjelek közé a Worker címét, majd töltsd fel a GitHubra.

Ha más címen is futtatod a játékot (nem a colospatrik.github.io-n), a Workernél adj hozzá egy `ALLOWED_ORIGINS` nevű sima (nem titkos) változót, vesszővel elválasztva, pl.: `https://colospatrik.github.io,https://krillio.netlify.app`

### Keretek (2026 végén)
- Groq ingyenes: a webes keresést futtató `groq/compound` modell nagyjából napi 250 kérésig ingyenes. Ha elfogy, a Worker automatikusan a `groq/compound-mini`, majd az `openai/gpt-oss-120b` modellt próbálja (ez utóbbi nem keres a weben, a saját tudásából dönt).
- Cloudflare ingyenes: napi 100 000 kérés és 1000 KV-írás, ami bőven elég.
- A Worker IP-címenként percenként 12 AI-ellenőrzést enged, hogy valaki ne tudja egyedül elhasználni a keretet.

## Többjátékos online szoba
Ehhez nem kell semmit beállítani. A szobák a PeerJS ingyenes kapcsolódási szolgáltatásával működnek. A házigazda maradjon az oldalon, amíg tart a játék. Néhány céges vagy iskolai wifi blokkolhatja a közvetlen kapcsolatot, mobilneten szinte mindig működik.

## Kérdések szerkesztése
A kérdések a `kerdesek*.js` fájlokban vannak. Egy kérdés így néz ki:

```js
{d:1,q:"Nevezz meg egy gyümölcsöt!",t:["Alma|Banán", "Cseresznye|Meggy", "Ribizli", "Naspolya", "Durián"]}
```

- `d`: nehézség (1 könnyű, 2 közepes, 3 nehéz). Egy körben 2 könnyű, 2 közepes és 1 nehéz kérdés jön.
- `t`: öt csoport a gyakoritól a legritkábbig: Gyakori (100 m), Rajban úszó (300 m), Ritka (600 m), Mélyvízi (850 m), Egy a krillióból (1000 m).
- `|` választja el a válaszokat, `/` a más írásmódokat: `Krumpli/burgonya`.
- `np:1`: a kérdés nem kerül be a többjátékos körbe (kevés válasz van rá).
- Ami nincs a listán, azt az AI ellenőrzi (ha be van kötve), és a listán lévő példák alapján sorolja be.
