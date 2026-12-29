<p align="center">
  <img src="images/opening.gif" alt="Black and white portrait of a woman whose head turns to follow the mouse" width="760">
</p>

<h1 align="center">Enfants Pauvres Heureux</h1>

<p align="center">
  The website of a fashion house that does not exist.<br>
  A store, a runway archive and customer accounts.
</p>

<p align="center">
  <a href="https://enfants-pauvres-heureux.vercel.app"><strong>Open the website</strong></a> ·
  <a href="#store">Store</a> ·
  <a href="#archive">Archive</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#notice">Notice</a>
</p>

It is inspired by [Enfants Riches Déprimés](https://www.enfantsrichesdeprimes.com), whose name means
"depressed rich kids". Mine are poor and happy.

I studied how the brand's website moves, spaces its pages and shows clothes. This is a new house, with
its own name, pieces, people and places. On the opening page, she turns her head and follows the mouse.

![Home page, with two black and white portraits](images/home.jpg)

## Store

25 pieces, from a wool coat to a candle that was never lit. You can filter, search, zoom in on the photo,
choose a size and go through the whole checkout. No card is asked for, and nothing is charged.

![Product page of the Mourning Coat](images/product.jpg)

## Archive

One collection per season, each with its own place: a drained swimming pool, a cloister at night, a glasshouse,
an opera house, an old hotel room. The strips keep moving, and a click opens the collection in full screen.

![Archive, with one moving strip per season](images/archive.jpg)

![Fall Winter 2025, in an empty opera house](images/collection.jpg)

## On the phone

<p align="center">
  <img src="images/phone-opening.jpg" alt="Opening page on a phone" width="32%">
  <img src="images/phone-product.jpg" alt="Product page on a phone" width="32%">
  <img src="images/phone-collection.jpg" alt="Collection in full screen on a phone" width="32%">
</p>

## How it works

The path of a visitor, from the opening page to where the order is kept:

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
  A[Opening] --> B[Shop]
  A --> C[Archive]
  A --> D[Stores]
  B --> E[Product] --> F[Cart] --> G[Checkout]
  G --> H{Signed in?}
  H -->|Yes| I[(Account)]
  H -->|No| J[This browser]
```

And what runs behind it:

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
  R[Private repository] -->|each push| V[Vercel]
  V -->|ready-made pages| N[Browser]
  N <-->|sign up and log in| S[Supabase Auth]
  S -->|6-digit code| M[Email]
  N <-->|own orders only| P[(Supabase database)]
```

## Details worth a look

- **The head that follows you.** It is a video that never plays. The position of the mouse, or of the scroll,
  chooses which frame is on the screen. Every frame is a keyframe, so she can turn both ways without a delay.
- **Private orders.** Each person only reads their own orders. That rule lives in the database, not in the
  page, so changing the page in the browser does not open anyone else's data.
- **Accounts from start to finish.** Email confirmed with a code, password reset, and a button that deletes the
  account with all its orders.
- **For everyone.** It works with the keyboard, on small screens, and with less motion for those who ask their
  system for it.

## Tools

| | |
|---|---|
| Site | Next.js, React and JavaScript |
| Style | Plain CSS, with no library |
| Accounts and database | Supabase (PostgreSQL, with row level security) |
| Hosting | Vercel, with a new version at each push |
| Images | Google Gemini |

The code is in a private repository. If you want to see it, [write to me](https://github.com/cavinatto).

## Next

Photos for the four stores and for the two oldest seasons of the Archive.

## Notice

This is a study project by [Cavinato](https://github.com/cavinatto). It is not affiliated with
Enfants Riches Déprimés, and nothing here is for sale. The people and the clothes in the pictures do not
exist: the images were made with AI.
