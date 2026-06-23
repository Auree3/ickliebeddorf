# i love düsseldorf. — webshop

Dark nightlife streetwear storefront. Next.js (App Router) + React + TypeScript +
Tailwind v4, ready for Vercel. Built to the `ild-web` skill spec.

## lokal starten

```bash
npm install
npm run dev
# http://localhost:3000
```

## build

```bash
npm run build && npm start
```

## deploy (vercel)

1. Repo zu GitHub pushen.
2. Auf vercel.com importieren — Framework wird als Next.js erkannt, keine extra
   config nötig.
3. Deploy. Domain verbinden (z. B. über easyname wie bei speti.at).

## was schon drin ist

- Hero mit animierter Line-Art-Figur (zeichnet sich ein, „atmet")
- Ticker, Manifest, Values
- Produktkarten: Farbvarianten, Größen, Vorne/Hinten-Print-Toggle
- Warenkorb (Context, Drawer, Mengen, Summe)
- Mehrstufiger Checkout mit Validierung + Bestätigung (**Demo**)
- Age-Gate (18+) und Legal-Stub-Seiten: /impressum /agb /widerruf /datenschutz

## noch zu tun vor go-live

- **Echte Zahlung**: Checkout-Demo durch Stripe ersetzen.
  - `npm i stripe @stripe/stripe-js`
  - Server: `/app/api/checkout/route.ts` → Stripe Checkout Session erstellen,
    `sessionId` zurückgeben. Niemals Kartendaten selbst in den State nehmen —
    das übernimmt Stripe (Hosted Checkout oder Payment Element).
  - Keys als Vercel Env Vars (`STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PK`).
- **Legal-Texte**: die Platzhalter in den vier Rechtsseiten durch echte,
  rechtssichere Texte ersetzen (idealerweise anwaltlich / über einen Generator
  geprüft). Impressumspflicht + Widerruf + DSGVO sind in DE Pflicht.
- **Produktbilder**: aktuell sind die Garments als SVG gezeichnet. Sobald saubere
  Produktfotos da sind, `components/Garment.tsx` durch `<Image>` ersetzen.
- **Newsletter / Bestellungen**: an ein Backend / einen Anbieter hängen.
- Cookie-/Consent-Banner ergänzen.

## struktur

```
app/            layout, page, globals.css, legal-seiten
components/     Nav, Hero, Figure, Garment, ProductCard, Collection,
                Sections (Ticker/Manifest/Values), Drop, Footer,
                CartDrawer, Checkout, AgeGate (+Toast), Reveal (+ScrollProgress)
context/        CartContext (state + ui)
lib/            products, palette
```

Design-Tokens liegen in `app/globals.css` unter `@theme`. Farben/Fonts/Animationen
zentral dort ändern.
