# Krillió – így teszed ki ingyen a netre

A játék egyetlen fájl: `index.html`. Bármilyen ingyenes statikus tárhelyen működik, szerver és fizetés nélkül.

## 1. Kitétel a netre (kb. 5 perc, ingyenes)

**Netlify (a legegyszerűbb)**
1. Csinálj egy mappát, pl. `krillio`, és tedd bele az `index.html`-t.
2. Nyisd meg: https://app.netlify.com/drop
3. Húzd rá a mappát az oldalra.
4. Regisztrálj ingyen (Google-fiókkal is lehet), hogy az oldal megmaradjon. Regisztráció nélkül a feltöltött oldal kb. egy óra múlva eltűnik.
5. Kapsz egy linket, pl. `valami-nev.netlify.app`. A *Site settings → Change site name* alatt átírhatod, pl. `krillio.netlify.app`-ra.

Ha frissíteni akarod: Netlify → a site → *Deploys* → húzd rá újra a mappát.

(Alternatíva: GitHub Pages vagy Cloudflare Pages, szintén ingyenes.)

## 2. Többjátékos online szoba

Ehhez nem kell semmit beállítanod. A szobák a PeerJS ingyenes kapcsolódási szolgáltatásával működnek: a házigazda böngészője „a szerver”, a többiek kóddal csatlakoznak hozzá.
- A házigazda maradjon az oldalon, amíg tart a játék. Ha bezárja, a szoba megszűnik.
- Néhány céges vagy iskolai wifi blokkolhatja a közvetlen kapcsolatot. Mobilneten szinte mindig működik.

## 3. Közös online ranglista (opcionális, ingyenes)

Beállítás nélkül a ranglista **csak az adott eszközön** tárolódik. Ha azt akarod, hogy mindenki ugyanazt a ranglistát lássa:

1. Menj ide: https://console.firebase.google.com → *Projekt létrehozása* (ingyenes Spark csomag, bankkártya nem kell).
2. Bal oldalt: *Build → Realtime Database → Create database* → válassz európai helyet → *Start in locked mode*.
3. A *Rules* fülön cseréld le a szabályokat erre, majd *Publish*:

```json
{
  "rules": {
    "scores": {
      ".read": true,
      "$board": {
        "$id": {
          ".write": "!data.exists()",
          ".validate": "newData.hasChildren(['name','score','date']) && newData.child('name').isString() && newData.child('name').val().length <= 18 && newData.child('score').isNumber() && newData.child('score').val() >= 0 && newData.child('score').val() <= 100000"
        }
      }
    }
  }
}
```

4. A *Data* fülön fent látod az adatbázis címét, pl. `https://krillio-12345-default-rtdb.europe-west1.firebasedatabase.app`
5. Nyisd meg az `index.html`-t egy szövegszerkesztőben, keresd meg ezt a sort:
   `const CFG={LEADERBOARD_URL:""};`
   és írd az idézőjelek közé a címet.
6. Töltsd fel újra a Netlify-ra (1. pont).

Megjegyzés: így bárki írhat eredményt a ranglistára, tehát egy ügyes ember be tud írni kamu pontszámot. A szabály ezt korlátozza (max. 100 000 m, már meglévőt nem írhat felül), de teljesen kizárni csak szerveroldali ellenőrzéssel lehetne.

## 4. Kérdések szerkesztése

Az `index.html`-ben a `const Q=[` résznél van az összes kérdés. Egy kérdés így néz ki:

```js
{d:1,q:"Nevezz meg egy gyümölcsöt!",t:["Alma|Banán", "Cseresznye|Meggy", "Ribizli", "Naspolya", "Durián"]}
```

- `d`: nehézség (1 könnyű, 2 közepes, 3 nehéz). Egy körben 2 könnyű, 2 közepes és 1 nehéz kérdés jön.
- `t`: öt csoport a gyakoritól a legritkábbig: Gyakori (100 m), Rajban úszó (300 m), Ritka (600 m), Mélyvízi (850 m), Egy a krillióból (1000 m).
- `|` választja el a válaszokat, `/` a más írásmódokat: `Krumpli/burgonya`.
- `np:1`: a kérdés nem kerül be a többjátékos körbe (kevés válasz van rá).
