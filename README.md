# Solana QR generátor (offline)

Egyetlen HTML-fájl, amely egy Solana wallet címből QR-kódot készít. Teljesen offline fut: nincs külső könyvtár, nincs hálózati hívás.

## Használat

Nyisd meg az `index.html`-t egy böngészőben, és add meg a wallet címet.

- **Solana Pay link** (`solana:<cím>?amount=…&spl-token=…&label=…&message=…&memo=…&reference=…`): a támogató tárcák (Phantom, Solflare, Backpack stb.) kitöltik a címet és az összeget.
- **Csak a cím**: a nyers cím kerül a kódba, bármely tárca vagy tőzsde beolvassa.

Token: SOL, USDC, USDT vagy egyéni SPL token mint. Letöltés PNG/SVG formátumban, másolás, nyomtatás.

## Részletek

- Saját QR-kódoló (ISO/IEC 18004, byte mód, 1–40-es verzió, L/M/Q/H hibajavítás, automatikus maszkválasztás).
- Címellenőrzés: base58, pontosan 32 bájtos nyilvános kulcs.

> Kihelyezés vagy nyomtatás előtt olvasd be a kódot a saját tárcáddal, és ellenőrizd a címet. A Solana tranzakciók nem vonhatók vissza.
