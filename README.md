# Solana QR generator (offline)

**[Live: sotcsa.github.io/solana-qr-wallet](https://sotcsa.github.io/solana-qr-wallet/)** · [Magyarul ↓](#magyarul)

A single HTML file that turns a Solana wallet address into a QR code. It runs fully offline: no external libraries, no network calls.

## Usage

Open `index.html` in a browser and enter the wallet address.

- **Solana Pay link** (`solana:<address>?amount=…&spl-token=…&label=…&message=…&memo=…&reference=…`): supporting wallets (Phantom, Solflare, Backpack, etc.) fill in the address and amount.
- **Address only**: the raw address goes into the code, so any wallet or exchange can scan it.

Token: SOL, USDC, USDT or a custom SPL token mint. Download as PNG or SVG, copy, print.

**Language:** English (default) and Hungarian, switchable in the top right corner. Your choice is remembered in the browser. You can also link a language directly: `?lang=hu`.

## On-chain check (optional, uses the network)

Once the address is valid, a "Check on-chain" button appears. It only sends a request to the selected Solana RPC when you press it (PublicNode by default; devnet or a custom URL are also available), and checks:

- **The address type:** regular wallet, token account, mint or program. If it's not a wallet, the QR code is dimmed; for a token account it offers the owner wallet's address.
- **Whether the address exists, its balance and last activity.** It warns about new or empty addresses.
- **Whether the wallet has a token account for the selected token,** and that it isn't frozen. For custom tokens it validates the amount using the decimals fetched from the chain.

Offline as well: the address is shown in groups of four under the QR code for easy visual comparison, and addresses without a private key (PDAs) are flagged.

Background of the decision: [ADR-0001](docs/adr/0001-onchain-ellenorzes.md) (in Hungarian).

## Details

- Own QR encoder (ISO/IEC 18004, byte mode, versions 1–40, L/M/Q/H error correction, automatic mask selection).
- Address validation: base58, exactly a 32-byte public key.

> Before displaying or printing it, scan the code with your own wallet and check the address. Solana transactions cannot be reversed.

---

## Magyarul

Egyetlen HTML-fájl, amely egy Solana wallet címből QR-kódot készít. Teljesen offline fut: nincs külső könyvtár, nincs hálózati hívás.

**Nyelv:** angol (alapértelmezett) és magyar, a jobb felső sarokban váltható. A választást a böngésző megjegyzi, linkben pedig így adható meg: `?lang=hu`.

### Használat

Nyisd meg az `index.html`-t egy böngészőben, és add meg a wallet címet.

- **Solana Pay link** (`solana:<cím>?amount=…&spl-token=…&label=…&message=…&memo=…&reference=…`): a támogató tárcák (Phantom, Solflare, Backpack stb.) kitöltik a címet és az összeget.
- **Csak a cím**: a nyers cím kerül a kódba, bármely tárca vagy tőzsde beolvassa.

Token: SOL, USDC, USDT vagy egyéni SPL token mint. Letöltés PNG/SVG formátumban, másolás, nyomtatás.

### Láncon ellenőrzés (opcionális, hálózatot használ)

Érvényes címnél megjelenik az „Ellenőrzés a láncon” gomb. Csak megnyomásra küld kérést a választott Solana RPC-nek (alapból PublicNode, választható devnet vagy saját URL), és ezt vizsgálja:

- **A cím típusa:** hagyományos wallet, token account, mint vagy program. Ha a cím nem wallet, a QR-kód elhalványul, token accountnál pedig felajánlja a tulajdonos wallet címét.
- **Létezik-e a cím, mennyi rajta az egyenleg, mikor volt utoljára aktív.** Új vagy üres címnél figyelmeztet.
- **Van-e a walletnek token accountja a választott tokenhez,** és nincs-e befagyasztva. Egyéni tokennél a láncról lekért tizedesjegyekkel ellenőrzi az összeget.

Offline is: a QR alatt a cím négyes csoportokban látszik, hogy szemmel össze lehessen vetni. A privát kulcs nélküli címeket (PDA) is jelzi.

A döntés hátteréről: [ADR-0001](docs/adr/0001-onchain-ellenorzes.md).

### Részletek

- Saját QR-kódoló (ISO/IEC 18004, byte mód, 1–40-es verzió, L/M/Q/H hibajavítás, automatikus maszkválasztás).
- Címellenőrzés: base58, pontosan 32 bájtos nyilvános kulcs.

> Kihelyezés vagy nyomtatás előtt olvasd be a kódot a saját tárcáddal, és ellenőrizd a címet. A Solana tranzakciók nem vonhatók vissza.
