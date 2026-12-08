---
status: elfogadva
date: 2026-12-08
decision-makers: Csaba Soti
---

# ADR-0001: Opcionális, gombnyomásra futó láncon ellenőrzés a QR-generátorban

## Kontextus és probléma

A generátor egyetlen offline HTML-fájl: wallet címből Solana Pay linket vagy nyers címet tartalmazó QR-kódot készít. A cím formai ellenőrzése (base58, 32 bájt) offline megy, de nem véd a legdrágább hibák ellen, mert a Solana-címben nincs ellenőrzőösszeg:

- elírt vagy rossz helyről másolt, de formailag érvényes cím;
- vágólapot cserélő kártevő, amely a bemásolt címet a támadóéra cseréli;
- **token account, program vagy mint címe** a wallet címe helyett. Az ide küldött pénz jellemzően elvész.

A QR-kódot kinyomtatják, kiteszik, és sokáig használják, a Solana tranzakció pedig nem vonható vissza. Egy hibás QR-kód így minden beérkező fizetést veszélyeztet.

Kérdés: érdemes-e a láncról ellenőrizni a címet, és ha igen, hogyan, úgy, hogy az offline ígéret megmaradjon?

## Döntési szempontok

- Az offline működés maradjon teljes értékű: a QR-generálás soha ne függjön a hálózattól.
- Adatvédelem: a cím ne menjen ki a gépről a felhasználó tudta és szándéka nélkül.
- Ne legyen új függőség: egy fájl maradjon, build lépés és CDN nélkül.
- Böngészőből is működjön, akár `file://`-ból, akár GitHub Pages-ről (CORS).
- A leggyakoribb, legdrágább hibát fogja meg, és a felületen ne keltsen hamis biztonságérzetet.

## Megfontolt lehetőségek

1. **Nincs láncon ellenőrzés.** Csak formai validálás.
2. **Automatikus ellenőrzés gépelés közben.**
3. **Opcionális, gombnyomásra futó ellenőrzés, függőség nélküli JSON-RPC hívásokkal.** ← választott
4. **Ellenőrzés `@solana/web3.js` könyvtárral.**

## Döntés

A **3. lehetőség**. Az „Ellenőrzés a láncon” gomb csak érvényes címnél jelenik meg, és csak megnyomásra indít hálózati kérést. Három dolgot vizsgál:

| # | Ellenőrzés | RPC hívás | Szint |
|---|---|---|---|
| 2 | **A cím típusa:** hagyományos wallet, token account, mint, program vagy program tulajdonában álló account | `getAccountInfo` (`jsonParsed`) | Hibánál piros: a QR elhalványul, megnyitni csak tudatos kattintással lehet. Token accountnál felajánlja a tulajdonos wallet címét |
| 1 | **Létezik-e, egyenleg, utolsó aktivitás** | `getAccountInfo`, `getSignaturesForAddress` (`limit: 1`) | Új vagy üres címnél figyelmeztet (sárga), az egyenleg kiírása segít felismerni a saját walletet |
| 3 | **Associated token account a választott tokenhez**, egyéni tokennél a mint ellenőrzése és tizedesjegyei | ATA-levezetés a böngészőben, majd `getAccountInfo` | Csak tájékoztatás, hiszen a küldő tárcája létrehozza. Befagyasztott (frozen) token accountnál figyelmeztet, mert oda nem érkezhet token. Egyéni tokennél a lekért tizedesjegyekkel validálja az összeget |

Az RPC-szolgáltató alapból a PublicNode (`solana-rpc.publicnode.com`). Választható még a devnet, vagy megadható saját RPC URL. A beállítás a böngésző `localStorage`-ában marad.

A felület minden eredményt elavultnak jelöl, amint a cím, a token vagy az RPC megváltozik. Hálózati hibánál kiírja, hogy a QR-kód ettől még használható.

Ráadásként, offline: a cím négykarakteres csoportokban, kiemelt elejével és végével jelenik meg a QR alatt, hogy szemmel össze lehessen vetni a tárcában látott címmel. Ha a cím nincs rajta az ed25519 görbén (PDA, nincs hozzá privát kulcs), azt hálózat nélkül is jelzi.

## Következmények

**Jó:**
- A legdrágább hibát, a nem walletcímre szóló QR-t, a felület kiszűri és megakasztja, de nem tiltja le.
- Egyéni SPL tokennél végre pontos az összeg-validálás, mert ismertek a tizedesjegyek.
- Az offline mód és az egyfájlos, függőség nélküli felépítés megmarad.

**Rossz, vállalt kompromisszum:**
- Ellenőrzéskor a cím és az IP-cím eljut a választott RPC-szolgáltatóhoz. Ezt a gomb mellett kiírjuk.
- Az eredmény tanács, nem garancia: az RPC elvileg hamis adatot is adhat. A szövegezés ezt tükrözi.
- Az alapértelmezett végpont külső szolgáltató (PublicNode), amely változtathat a feltételein. Ezt a saját RPC megadásának lehetősége ellensúlyozza.
- Kb. 250 sor saját kód: ed25519 görbe-ellenőrzés BigInttel, PDA-levezetés és RPC-kezelés.

## Az elvetett lehetőségek indoklása

- **1. Nincs ellenőrzés:** a fő kockázatot, a nem walletcímre szóló QR-t, offline nem lehet felismerni.
- **2. Automatikus ellenőrzés:** minden leütés kimegy a hálózatra, ami adatvédelmi és offline szempontból is rossz, és a nyilvános RPC kéréskorlátjába is beleütközne.
- **4. `@solana/web3.js`:** több száz kilobájtos függőség CDN-ről vagy beágyazva. Megtörné az egyfájlos, ellenőrizhető felépítést, holott csak néhány RPC hívásra és egy PDA-levezetésre van szükség.

## Felderítés közben szerzett tapasztalatok (2026-12)

- A hivatalos `api.mainnet-beta.solana.com` a böngészős (`Origin` fejléces) kérésekre `403 Access forbidden`-t ad, ezért nem lehet az alapértelmezett végpont.
- A PublicNode engedi a böngészős kérést (`Access-Control-Allow-Origin: *`), de az indexelt hívásokat, mint a `getTokenAccountsByOwner` vagy a `getTokenLargestAccounts`, csak tokennel szolgálja ki. Ezért az associated token account címét a kliens vezeti le (SHA-256 + ed25519 görbe-ellenőrzés), és egyszerű `getAccountInfo`-val kérdezi le.
- A `getSignaturesForAddress` tokennel nem védett, így az utolsó aktivitás lekérdezhető.
