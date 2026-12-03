# Ex.06 Book Front Cover Page Design
## Date:05-12-2026
## Name:Tejaswini T
## Reg: 26000807

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>The Last Lighthouse — Book Cover</title>
  <style>
    :root {
      --ink: #101b2a;
      --paper: #f8edda;
      --coral: #f47f68;
      --gold: #efbd70;
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 48px 24px;
      display: grid;
      place-items: center;
      background: #e9e5dc;
      color: var(--ink);
      font-family: Georgia, "Times New Roman", serif;
    }

    .layout {
      width: min(100%, 1000px);
      display: grid;
      grid-template-columns: minmax(280px, 400px) minmax(260px, 1fr);
      align-items: center;
      gap: clamp(36px, 8vw, 88px);
    }

    .book {
      position: relative;
      width: 100%;
      aspect-ratio: 2 / 3;
      overflow: hidden;
      color: var(--paper);
      background: var(--ink);
      box-shadow: 0 28px 60px #19233338;
    }

    .art {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
    }

    .cover-copy {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 10% 8% 8%;
      text-align: center;
    }

    .eyebrow,
    .author {
      margin: 0;
      font-family: Arial, sans-serif;
      font-size: clamp(9px, 1.1vw, 11px);
      font-weight: bold;
      letter-spacing: .25em;
      text-transform: uppercase;
    }

    .eyebrow { color: var(--gold); }

    h1 {
      margin: 10% 0 0;
      font-size: clamp(43px, 8vw, 76px);
      font-weight: normal;
      line-height: .9;
      letter-spacing: -.05em;
      text-shadow: 0 2px 16px #101b2a77;
    }

    h1 span { display: block; }

    .subtitle {
      margin: 6% 0 0;
      color: var(--coral);
      font-size: clamp(14px, 2vw, 20px);
      font-style: italic;
    }

    .author {
      margin-top: auto;
      color: var(--paper);
      letter-spacing: .3em;
    }

    .details {
      max-width: 380px;
      font-family: Arial, sans-serif;
    }

    .details-label {
      color: #a25541;
      font-size: 11px;
      font-weight: bold;
      letter-spacing: .2em;
      text-transform: uppercase;
    }

    .details h2 {
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(30px, 4vw, 46px);
      font-weight: normal;
      line-height: 1.08;
    }

    .details p {
      color: #46505a;
      font-size: 15px;
      line-height: 1.7;
    }

    @media (max-width: 700px) {
      body { padding: 28px 20px 44px; }

      .layout {
        grid-template-columns: minmax(0, 390px);
        justify-content: center;
        gap: 32px;
      }

      .book { justify-self: center; }

      h1 { font-size: clamp(50px, 14vw, 72px); }
    }
  </style>
</head>
<body>
  <main class="layout">
    <article class="book" aria-label="The Last Lighthouse by A. R. Willow">
      <svg class="art" viewBox="0 0 600 900" role="img"
           aria-label="A lighthouse shining over a moonlit sea">
        <defs>
          <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#142237"/>
            <stop offset=".65" stop-color="#37566a"/>
            <stop offset="1" stop-color="#d47768"/>
          </linearGradient>
          <linearGradient id="water" x1="0" y1="0" x2="0" y2="1">
            <stop stop-color="#e58e73"/>
            <stop offset=".35" stop-color="#557286"/>
            <stop offset="1" stop-color="#172b3d"/>
          </linearGradient>
          <linearGradient id="beam" x1="0" x2="1">
            <stop stop-color="#f4c67e" stop-opacity="0"/>
            <stop offset="1" stop-color="#ffe5a9" stop-opacity=".8"/>
          </linearGradient>
        </defs>

        <!-- Night sky and moon -->
        <rect width="600" height="900" fill="url(#sky)"/>
        <circle cx="443" cy="272" r="66" fill="#f5d9a3"/>
        <circle cx="468" cy="248" r="67" fill="#253e55"/>

        <!-- Stars -->
        <g fill="#f8edda" opacity=".8">
          <circle cx="82" cy="187" r="2"/>
          <circle cx="175" cy="261" r="1.7"/>
          <circle cx="305" cy="203" r="1.6"/>
          <circle cx="528" cy="147" r="2"/>
          <circle cx="117" cy="328" r="1.6"/>
          <circle cx="384" cy="147" r="1.3"/>
          <circle cx="244" cy="143" r="1.5"/>
          <circle cx="508" cy="359" r="1.4"/>
        </g>

        <!-- Sea and lighthouse beam -->
        <path d="M0 447 Q115 407 226 447 T450 438 T700 444
                 L700 900 L0 900Z" fill="url(#water)"/>
        <path d="M0 445 Q105 427 193 446 T375 442 T600 439"
              fill="none" stroke="#f7c58e" stroke-width="3" opacity=".6"/>
        <path d="M389 357 L600 444 L600 518 L378 392Z" fill="url(#beam)"/>

        <!-- Dark coastal cliffs -->
        <path d="M0 543 Q85 494 176 538 Q212 558 252 541
                 L252 900 L0 900Z" fill="#15283a"/>
        <path d="M0 612 Q89 563 184 604 Q227 624 274 588
                 L290 900 L0 900Z" fill="#101f30"/>
        <path d="M600 530 Q513 493 453 548 Q426 568 400 549
                 L400 900 L600 900Z" fill="#182a3a"/>

        <!-- Lighthouse -->
        <path d="M351 479 L407 479 L421 681 L338 681Z" fill="#f1dfc5"/>
        <path d="M379 479 L407 479 L421 681 L380 681Z" fill="#d6bfa3"/>
        <path d="M344 477 L414 477 L406 459 L352 459Z" fill="#23374a"/>
        <rect x="354" y="438" width="48" height="22" rx="2" fill="#efbd70"/>
        <path d="M350 438 L406 438 L396 421 L360 421Z" fill="#e9d3b4"/>
        <path d="M358 420 L398 420 L378 403Z" fill="#f47f68"/>
        <rect x="367" y="444" width="21" height="12" fill="#ffe9b0"/>
        <path d="M369 444v12 M386 444v12" stroke="#253e55" stroke-width="2"/>
        <rect x="370" y="516" width="18" height="29" rx="8" fill="#547185"/>
        <path d="M338 681h84v12h-84z" fill="#d4bfa4"/>
        <path d="M303 694 Q376 675 451 694 L461 715 L290 715Z" fill="#172b3d"/>
      </svg>

      <div class="cover-copy">
        <p class="eyebrow">A Novel</p>
        <h1><span>The Last</span><span>Lighthouse</span></h1>
        <p class="subtitle">Where the sea keeps its secrets</p>
        <p class="author">A. R. Willow</p>
      </div>
    </article>

    <section class="details">
      <p class="details-label">Cover concept · Literary fiction</p>
      <h2>A story lit from the edge of the world.</h2>
      <p>
        A moonlit lighthouse, a quiet stretch of coast, and a beam cutting
        through the dark. The cover uses deep ocean blues with warm coral
        and parchment tones.
      </p>
    </section>
  </main>
</body>
</html>
```

## OUTPUT:

![alt text](image.png)
## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
