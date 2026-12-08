# Solana QR generátor (offline)

Egyetlen HTML-fájl, amely egy Solana wallet címből QR-kódot készít. Teljesen offline fut: nincs külső könyvtár, nincs hálózati hívás.

## Használat

Nyisd meg az `index.html`-t egy böngészőben, és add meg a wallet címet.

- **Solana Pay link** (`solana:<cím>?amount=…&spl-token=…&label=…&message=…&memo=…&reference=…`): a támogató tárcák (Phantom, Solflare, Backpack stb.) kitöltik a címet és az összeget.
- **Csak a cím**: a nyers cím kerül a kódba, bármely tárca vagy tőzsde beolvassa.

Token: SOL, USDC, USDT vagy egyéni SPL token mint. Letöltés PNG/SVG formátumban, másolás, nyomtatás.

## Láncon ellenőrzés (opcionális, hálózatot használ)

Érvényes címnél megjelenik az „Ellenőrzés a láncon” gomb. Csak megnyomásra küld kérést a választott Solana RPC-nek (alapból PublicNode, választható devnet vagy saját URL), és ezt vizsgálja:

- **A cím típusa:** hagyományos wallet, token account, mint vagy program. Ha a cím nem wallet, a QR-kód elhalványul, token accountnál pedig felajánlja a tulajdonos wallet címét.
- **Létezik-e a cím, mennyi rajta az egyenleg, mikor volt utoljára aktív.** Új vagy üres címnél figyelmeztet.
- **Van-e a walletnek token accountja a választott tokenhez,** és nincs-e befagyasztva. Egyéni tokennél a láncról lekért tizedesjegyekkel ellenőrzi az összeget.

Offline is: a QR alatt a cím négyes csoportokban látszik, hogy szemmel össze lehessen vetni. A privát kulcs nélküli címeket (PDA) is jelzi.

A döntés hátteréről: [ADR-0001](docs/adr/0001-onchain-ellenorzes.md).

## Részletek

- Saját QR-kódoló (ISO/IEC 18004, byte mód, 1–40-es verzió, L/M/Q/H hibajavítás, automatikus maszkválasztás).
- Címellenőrzés: base58, pontosan 32 bájtos nyilvános kulcs.

> Kihelyezés vagy nyomtatás előtt olvasd be a kódot a saját tárcáddal, és ellenőrizd a címet. A Solana tranzakciók nem vonhatók vissza.
