# Offcut — Report QA premium redesign

- Generato: 2026-11-26T08:18:28.984Z
- Base URL: http://127.0.0.1:3100
- Browser: Playwright Chromium (/root/.npm/_npx/e41f203b7505f1fb/node_modules/playwright/index.mjs)
- Modalità: full
- Dominio atteso: apple-all.vercel.app

## Sintesi

| Severità | Finding |
| --- | ---: |
| critical | 0 |
| high | 15 |
| medium | 45 |
| low | 11 |
| info | 0 |

Route validate: 66 combinazioni route × viewport.

## Copertura

| Route | Viewport | HTTP | H1 | Overflow px | Console err | HTTP err | Immagini rotte | EN residue |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| / | mobile-390 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | mobile-390 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | mobile-390 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | mobile-390 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | mobile-390 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | mobile-390 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | mobile-390 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | mobile-390 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | mobile-390 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | mobile-390 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | mobile-390 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| / | mobile-430 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | mobile-430 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | mobile-430 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | mobile-430 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | mobile-430 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | mobile-430 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | mobile-430 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | mobile-430 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | mobile-430 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | mobile-430 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | mobile-430 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| / | tablet-768 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | tablet-768 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | tablet-768 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | tablet-768 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | tablet-768 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | tablet-768 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | tablet-768 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | tablet-768 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | tablet-768 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | tablet-768 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | tablet-768 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| / | tablet-1024 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | tablet-1024 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | tablet-1024 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | tablet-1024 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | tablet-1024 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | tablet-1024 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | tablet-1024 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | tablet-1024 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | tablet-1024 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | tablet-1024 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | tablet-1024 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| / | desktop-1440 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | desktop-1440 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | desktop-1440 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | desktop-1440 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | desktop-1440 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | desktop-1440 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | desktop-1440 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | desktop-1440 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | desktop-1440 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | desktop-1440 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | desktop-1440 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| / | wide-1920 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /chi-siamo | wide-1920 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /impatto | wide-1920 | 200 | 0 | 0 | 0 | 0 | 0 | 0 |
| /preventivo | wide-1920 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /login | wide-1920 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /signup | wide-1920 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /privacy | wide-1920 | 200 | 1 | 0 | 0 | 0 | 0 | 1 |
| /terms | wide-1920 | 200 | 1 | 0 | 0 | 0 | 0 | 0 |
| /app/dashboard | wide-1920 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/marketplace | wide-1920 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |
| /app/orders | wide-1920 | 200 | 2 | 0 | 0 | 0 | 0 | 0 |

## Verifiche mirate

| Check | Esito | Dettaglio |
| --- | --- | --- |
| Link interni | PASS | 12 URL interni unici verificati; 0 rotti. |
| Dark/light + persistenza | FAIL | iniziale=light, dopo toggle=dark, dopo reload=null, bodyBg=rgb(0, 0, 0) |
| Toggle EN/IT | FAIL | lang=it, aria-pressed=true, testo cambiato=false |
| App bar link + pill attiva | FAIL | 3 route app; mobile active pill visibile=false; - |
| Focus visibile da tastiera | FAIL | 7 tab stop, 1 senza indicatore; skip-link=true |
| prefers-reduced-motion | PASS | media query=true; elementi con animazione/transizione attiva=0 |
| Chatbot mobile | PASS | apertura iniziale=true, chiusura=true, riapertura=true, overlap header=0px², nav=0px² |
| Onboarding 2 passi / no scelta buyer-seller | PASS | campi steps iniziali=5, radio=0 |
| Condizioni multi-select + upload foto | FAIL | checkbox=0, file multipli=0, testi chiave=false/false |
| Ricorrenza settimanale + data consegna | FAIL | weekly=false, date=0, checkbox=0 |
| Select allineate | PASS | left selettori=, spread=0px |
| Trasporto ordine e data consegna acquirente | FAIL | dettaglio materiale: data=false, trasporto=false |
| Buy e sell entrambi attivi | FAIL | Modalità non trovata. |
| Form preventivo breve | PASS | 9 campi nel form. |
| Metadata dominio | FAIL | canonical=, og:url=https://apple-all.vercel.app, hreflang=0, sitemap=5 URL, app indicizzato=true |

## Finding concreti

### [HIGH] link navigazione — / @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /chi-siamo @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /impatto @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /preventivo @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /login @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /signup @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /privacy @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /terms @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /app/dashboard @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] link navigazione — /app/marketplace @ tablet-768

1 link in #nav-links non raggiungibili con hit-test.
- Evidenza: /app/inbox

### [HIGH] tema — /

Toggle dark/light non coerente o preferenza non persistita.
- Evidenza: iniziale=light, toggle=dark, reload=null

### [HIGH] EN/IT — /

Toggle lingua non aggiorna lang/aria-pressed/testo.
- Evidenza: {"lang":"it","pressed":"true","text":"Vai al contenuto / Skip to content\nOffcut\nWho we are\nLog in / Sign up\nKnow your footprint\nMy profile\nMatches\nInbox\nIT\nEN\nDark\nOffcut\n\nMATERIALS IN MOTION · WHO WE ARE\n\nWe believe that what is left over should not be left behind.\n\nOffcut helps businesses see industrial surplus as a resource. We connect companies that have reusable or recoverable materials with companies that can put those materials"}

### [HIGH] navigazione app — globale

6 anomalie nella navigazione app bar.
- Evidenza: /app/dashboard: 0 link app bar | /app/dashboard: click fallito (page.click: Timeout 30000ms exceeded. Call log: [2m - waiting for locator('.offcut-app-links a[href="/app/dashboard"]')[22m ) | /app/marketplace: 0 link app bar | /app/marketplace: click fallito (page.click: Timeout 30000ms exceeded. Call log: [2m - waiting for locator('.offcut-app-links a[href="/app/marketplace"]')[22m ) | /app/orders: 0 link app bar | /app/orders: click fallito (page.click: Timeout 30000ms exceeded. Call log: [2m - waiting for locator('.offcut-app-links a[href="/app/orders"]')[22m )

### [HIGH] vincoli prodotto — /app/settings

Non risulta la modalità acquirente e fornitore attiva.

### [HIGH] dominio — globale

5 URL canonical/sitemap non usano il dominio atteso apple-all.vercel.app.
- Evidenza: https://all-1-2026.vercel.app | https://all-1-2026.vercel.app/preventivo | https://all-1-2026.vercel.app/chi-siamo | https://all-1-2026.vercel.app/privacy | https://all-1-2026.vercel.app/terms

### [MEDIUM] EN/IT — / @ mobile-390

1 parole italiane residue con lingua EN attiva.
- Evidenza: port? Calculate my CO₂ impact 🎤 🔊 Invia ✕

### [MEDIUM] contrasto — / @ mobile-390

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"linda.battaglia@steamschoolemilia.it"},{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"andrea.greco@steamschoolemilia.it"},{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"dario.felice@steamschoolemilia.it"},{"sel":"p","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"© 2026 Offcut — Materials in motion."},{"sel":"p","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text…

### [MEDIUM] contrasto — /chi-siamo @ mobile-390

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"linda.battaglia@steamschoolemilia.it"},{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"andrea.greco@steamschoolemilia.it"},{"sel":"span.apple-person-email","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"dario.felice@steamschoolemilia.it"},{"sel":"p","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"© 2026 Offcut — Materials in motion."},{"sel":"p","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text…

### [MEDIUM] contrasto — /impatto @ mobile-390

6 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mut","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Pick a material and your monthly volume to see what your business can "},{"sel":"p.mut.small","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"In avoided disposal costs"},{"sel":"p.mut.small","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Kept out of landfill & incineration"},{"sel":"p.mut","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Regional businesses already sort over 80% of municipal waste—Offcut tu"},{"sel":"p","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"r…

### [MEDIUM] EN/IT — /preventivo @ mobile-390

1 parole italiane residue con lingua EN attiva.
- Evidenza: he privacy policy and the use of my data to be contacted about this request.

### [MEDIUM] contrasto — /preventivo @ mobile-390

8 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-3.max-w-[560px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"A few fields, no password. We reply within 48 hours."},{"sel":"button.min-h-[48px].rounded-lg","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"I'm looking for material"},{"sel":"p#quantity-hint.mt-1.5.text-[13px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"kg"},{"sel":"p.text-center.text-[13px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Fields marked * are required."},{"sel":"li.flex.gap-2.5","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb…

### [MEDIUM] contrasto — /login @ mobile-390

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-3.text-[15px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Access your matches, quotes and logistics pipeline."},{"sel":"a.text-[12px].text-muted","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Forgot password?"},{"sel":"p.font-mono.text-[12px]","ratio":4.22,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(253, 253, 254)","text":"TRY THE DEMO"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Buyer · Bologna"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Sup…

### [MEDIUM] contrasto — /signup @ mobile-390

6 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.offcut-form-desc","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Only your workspace is needed here: you can add materials and requests"},{"sel":"p.offcut-hint","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"At least 8 characters."},{"sel":"label.offcut-terms","ratio":4.12,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(250, 250, 252)","text":"I agree to the Terms and Privacy Policy, and confirm I am authorised t"},{"sel":"span","ratio":4.12,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(250, 250, 252)","text":"I agree to the Terms and Privacy Policy, and confirm I am authorised t"},{"sel":"p.offcut-…

### [MEDIUM] EN/IT — /privacy @ mobile-390

1 parole italiane residue con lingua EN attiva.
- Evidenza: oject in validation. We process the data you send only to answer your reques | s and to manage platform accounts. Data collected When you request a quote | es email and password; organization data stays in the project database. Pur | database. Purpose and legal basis Data is used to prepare your quote, cont | for email delivery. We do not sell data to third parties and do not use it | you ask us to delete them. Account data is kept while the account is active | ess, correction or deletion of your data by writing to hello@circularlink.ap

### [MEDIUM] contrasto — /privacy @ mobile-390

8 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-2.text-[13px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Last updated: 23 November 2026"},{"sel":"p.mt-6.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Offcut is a project in validation. We process the data you send only t"},{"sel":"p.mt-2.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"When you request a quote we store material, approximate quantity, pick"},{"sel":"p.mt-2.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Data is used to prepare your quote, contact you and manag…

### [MEDIUM] contrasto — /terms @ mobile-390

8 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-2.text-[13px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Last updated: 20 November 2026"},{"sel":"p.mt-6.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"These terms apply to the demonstration version of Offcut. They do not "},{"sel":"p.mt-2.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Offcut is a demonstration project, not a registered company. Offers, p"},{"sel":"p.mt-2.max-w-[760px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"Creating an account is free. The 6% commission applies on…

### [MEDIUM] active pill — /app/dashboard @ mobile-390

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] struttura — /app/dashboard @ mobile-390

Landmark <main> assente.

### [MEDIUM] contrasto — /app/dashboard @ mobile-390

1 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.font-mono.text-[12px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"REDIRECTING TO SIGN IN"}]

### [MEDIUM] active pill — /app/marketplace @ mobile-390

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] contrasto — /app/marketplace @ mobile-390

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-3.text-[15px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Access your matches, quotes and logistics pipeline."},{"sel":"a.text-[12px].text-muted","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Forgot password?"},{"sel":"p.font-mono.text-[12px]","ratio":4.22,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(253, 253, 254)","text":"TRY THE DEMO"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Buyer · Bologna"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Sup…

### [MEDIUM] active pill — /app/orders @ mobile-390

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] contrasto — /app/orders @ mobile-390

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-3.text-[15px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Access your matches, quotes and logistics pipeline."},{"sel":"a.text-[12px].text-muted","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Forgot password?"},{"sel":"p.font-mono.text-[12px]","ratio":4.22,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(253, 253, 254)","text":"TRY THE DEMO"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Buyer · Bologna"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Sup…

### [MEDIUM] active pill — /app/dashboard @ mobile-430

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] contrasto — /app/dashboard @ mobile-430

5 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.mt-3.text-[15px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Access your matches, quotes and logistics pipeline."},{"sel":"a.text-[12px].text-muted","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Forgot password?"},{"sel":"p.font-mono.text-[12px]","ratio":4.22,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(253, 253, 254)","text":"TRY THE DEMO"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Buyer · Bologna"},{"sel":"span.block.text-[12px]","ratio":4.29,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(255, 255, 255)","text":"Sup…

### [MEDIUM] active pill — /app/marketplace @ mobile-430

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/orders @ mobile-430

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/dashboard @ tablet-768

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/marketplace @ tablet-768

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/orders @ tablet-768

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] struttura — /app/orders @ tablet-768

Landmark <main> assente.

### [MEDIUM] contrasto — /app/orders @ tablet-768

1 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.font-mono.text-[12px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"REDIRECTING TO SIGN IN"}]

### [MEDIUM] active pill — /app/dashboard @ tablet-1024

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/marketplace @ tablet-1024

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] struttura — /app/marketplace @ tablet-1024

Landmark <main> assente.

### [MEDIUM] contrasto — /app/marketplace @ tablet-1024

1 coppie testo/sfondo sotto la soglia WCAG AA stimata.
- Evidenza: [{"sel":"p.font-mono.text-[12px]","ratio":3.94,"min":4.5,"color":"rgb(122, 122, 122)","bg":"rgb(245, 245, 247)","text":"REDIRECTING TO SIGN IN"}]

### [MEDIUM] active pill — /app/orders @ tablet-1024

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/dashboard @ desktop-1440

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/marketplace @ desktop-1440

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] struttura — /app/marketplace @ desktop-1440

Landmark <main> assente.

### [MEDIUM] active pill — /app/orders @ desktop-1440

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/dashboard @ wide-1920

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/marketplace @ wide-1920

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill — /app/orders @ wide-1920

Nessuna pill attiva nella app bar.
- Evidenza: Nessun `.offcut-app-links a.on` visibile.

### [MEDIUM] active pill mobile — /app/dashboard @ mobile-390

Pill attiva non visibile nel run orizzontale della app bar.
- Evidenza: {"ok":false}

### [MEDIUM] accessibilità — /

1 tab stop senza outline/box-shadow visibile.
- Evidenza: [{"tag":"nextjs-portal","text":"","focusVisible":false,"skip":false}]

### [MEDIUM] vincoli prodotto — /app/listings/new

Mancano condizioni multi-select o upload foto venditore.
- Evidenza: checkbox=0, file=0, multiple=0

### [MEDIUM] vincoli prodotto — /app/requests/new

Mancano ricorrenza settimanale, data consegna o condizioni multi-select.
- Evidenza: {"text":"Vai al contenuto / Skip to content\nOffcut\nChi siamo\nAccedi / Registrati\nCalcola la tua impronta\nIl mio profilo\nAbbinamenti\nPosta in arrivo\nIT\nEN\nScuro\nLo scarto di un'azienda è la materia prima di un'altra.\n\nOffcut abbina aziende che hanno materiale in eccesso con aziende che ne hanno bisogno, poi ritira, lavora e consegna. Il ritiro è gratuito.\n\nIndica cosa hai o cosa cerchi\n→\nRicevi gli abbinamenti\n→\nConcludi lo scambio\nRegistrati\nAccedi\n\nBENTORNATO\n\nAccedi a Offcut\n\nRitrova i tuoi abbinamenti, preventivi e ritiri.\n\nEmail di lavoro\nPassword\nPassword dimenticata?\nAccedi\n\nPROVA LA DEMO\n\nNorthwind Packaging\nAcquirente · Bologna\nGreenLoop Fibres\…

### [MEDIUM] vincoli prodotto — /app/marketplace/lst_occ

Dettaglio materiale non espone data consegna scelta dall'acquirente o trasporto.
- Evidenza: Vai al contenuto / Skip to content Offcut Chi siamo Accedi / Registrati Calcola la tua impronta Il mio profilo Abbinamenti Posta in arrivo IT EN Scuro Lo scarto di un'azienda è la…

### [MEDIUM] SEO — globale

robots.txt consente l'indicizzazione di /app.
- Evidenza: User-Agent: * Allow: / Disallow: /app Disallow: /api Disallow: /auth Disallow: /login Disallow: /signup Disallow: /onboarding Disallow: /forgot-password Sitemap: https://all-1-2026.vercel.app/sitemap.xml

### [LOW] struttura — /impatto @ mobile-390

Nessun H1 presente nella pagina.

### [LOW] struttura — /app/dashboard @ mobile-390

Nessun H1 presente nella pagina.

### [LOW] struttura — /impatto @ mobile-430

Nessun H1 presente nella pagina.

### [LOW] struttura — /impatto @ tablet-768

Nessun H1 presente nella pagina.

### [LOW] struttura — /app/orders @ tablet-768

Nessun H1 presente nella pagina.

### [LOW] struttura — /impatto @ tablet-1024

Nessun H1 presente nella pagina.

### [LOW] struttura — /app/marketplace @ tablet-1024

Nessun H1 presente nella pagina.

### [LOW] struttura — /impatto @ desktop-1440

Nessun H1 presente nella pagina.

### [LOW] struttura — /app/marketplace @ desktop-1440

Nessun H1 presente nella pagina.

### [LOW] struttura — /impatto @ wide-1920

Nessun H1 presente nella pagina.

### [LOW] SEO — globale

Solo 0 annotazioni hreflang rilevate.

## Artefatti

- qa/screenshots/home-390-en-light.png
- qa/screenshots/home-1440-it-dark.png
- qa/screenshots/dashboard-390-it-light.png
- qa/screenshots/marketplace-1440-en-light.png

## Limiti e non eseguiti

- Verifica eseguita sul worktree locale, non sulla preview Vercel (SSO non richiesto).
- Contrasto calcolato dai colori CSS compositi: non sostituisce un audit WCAG con screen reader.
- Download preventivo e pagamento non eseguiti: flusso richiede creazione ordine; nessuna azione irreversibile avviata.
- Lighthouse non eseguito: fuori dal perimetro dello script QA proporzionato; usare browser tool lighthouse separatamente.

## Riesecuzione

```bash
npm ci
npx playwright install chromium
npm run dev -- --port 3100
node qa/verify.mjs --base=http://127.0.0.1:3100
npm run typecheck && npm run build
```

