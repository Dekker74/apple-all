# Offcut 2.0 — UX / Copy Review (IT / EN)

Data: 30 novembre 2026  
Branch: `t3/ux-copy-brand-review`  
Ambito: audit in sola lettura di testi, tono, chiarezza delle CTA, placeholder onesti, ownership del brand e gerarchia del messaggio. Nessun file sorgente modificato.

## Sintesi

Il progetto ha una base di copy coerente e un buon livello di completezza strutturale: i due dizionari IT/EN contengono entrambi 247 chiavi, senza chiavi mancanti da una parte all’altra, e diverse invarianti sono rispettate (commissione 6%, form brevi, upload foto, condizioni multi-selezione, data di consegna lato acquirente, download preventivo basato su dati reali).

Le criticità principali non sono quindi di “quantità” di traduzioni, ma di **provenienza del testo**:

1. un indirizzo di un altro brand (`hello@circularlink.app`) è esposto in flussi critici e pagine legali;
2. circa 23 stringhe italiane passate a `t()` non hanno traduzione e quindi restano italiane anche in EN;
3. il chatbot usa il nome sbagliato (`Offcut Bot`) e una knowledge base con prezzi, tracking e formule inventate;
4. alcune viste mostrano certificati, partner e statistiche demo come se fossero evidenze reali;
5. la copertura viene presentata come “Emilia-Romagna” mentre il perimetro attuato è l’area di Bologna.

Livello complessivo: **Alto**. Le correzioni sono però circoscritte a copy, prompt e mapping delle traduzioni; non richiedono modifiche alla logica dei prezzi.

## Metodo e limiti

- Esaminati: `src/lib/i18n.tsx`, pagine pubbliche e app, shell/header/footer, form preventivo, onboarding, listing/request, dettaglio ordine, chatbot, API chat, template email, metadata SEO e dati demo rilevanti.
- Verificati i testi effettivamente montati: la home e `/chi-siamo` renderizzano `AboutPage`; molte chiavi marketing in `i18n.tsx` (`hero.*`, `pricing.*`, `faq.*`, `how.*`, `audience.*`) **non sono più usate dalla UI** e vanno trattate come debito tecnico, non come copy visibile.
- Verifica live non riuscita: una richiesta a `https://apple-all.vercel.app` ha restituito 404 al momento del controllo. L’audit è quindi basato sul sorgente del branch e non su una sessione browser live.
- Nessun deploy, push o PR eseguito.

---

## Finding 1 — Alta — Indirizzo di un altro brand nei flussi visibili

**Dove**

- `src/lib/i18n.tsx:250`, `:260-262` (IT) e `:525`, `:535-537` (EN): errori e messaggi di successo del preventivo.
- `src/app/preventivo/page.tsx:178`, `:445-448`: link `mailto` nel flusso reale.
- `src/app/terms/page.tsx:18`, `:32`; `src/app/privacy/page.tsx:35`, `:37`, `:68`, `:70`: pagine legali.
- `src/components/auth/auth-shell.tsx:96`; `src/components/marketing/simple-shell.tsx:48`.
- `src/lib/quotes/email.ts:32`: indirizzo di default delle notifiche.

**Problema**  
`hello@circularlink.app` appare in conferme, errori, termini, privacy e footer auth. È un brand estraneo a Offcut e genera una rottura di fiducia proprio nei momenti di maggiore attrito (invio preventivo, errore, contatto legale).

**Raccomandazione**  
Usare in modo uniforme un indirizzo Offcut già approvato (ad esempio uno degli indirizzi team già presenti in `src/components/offcut/about-page.tsx`) oppure un valore configurato via env. Non acquistare domini. Allineare anche il default di `QUOTE_NOTIFICATION_EMAIL`.

**Riscrittura suggerita**

- IT: `Se il problema continua, scrivi al team Offcut citando il riferimento.`
- EN: `If the problem persists, contact the Offcut team quoting the reference.`

---

## Finding 2 — Alta — Italiano che resta visibile in inglese

**Dove**  
Stringhe letterali passate a `t()` ma assenti da dizionari e phrase map. Esempi verificati:

- `src/app/app/orders/[id]/page.tsx`: `Annulla`, `Conferma ritiro`, `Fine fascia`, `Inizio fascia`, `Istruzioni per la sede`, `Partner QC`, `Partner di trasporto`, `QC-2026-8891 · superato`.
- `src/app/app/marketplace/[id]/page.tsx`: `Crea un ordine abbinato e un preventivo bozza...`, `· IVA inclusa`.
- `src/app/app/listings/new/page.tsx`: `Mostra il materiale reale...`, `Quattro passaggi. In questa versione MVP...`.
- `src/app/app/requests/new/page.tsx`: `Seleziona le fasi che il materiale deve attraversare...`.
- `src/components/chat-widget.tsx`: `Invia`.
- `src/app/onboarding/page.tsx:33-36`, `:143-144`, `:215`, `:278`, `:342`, `:404`, `:474`: onboarding interamente in italiano hardcoded.
- `src/components/city-selector.tsx:13`, `:31`: placeholder `Cerca città...` e label di default `Città`.
- `src/app/not-found.tsx:19-26`: pagina 404 che mostra IT e EN affiancati, invece di scegliere la lingua attiva.

**Impatto**  
In EN l’utente vede interfacce miste. Inoltre `src/lib/i18n.tsx:1748` imposta `lang = "en"` come default, mentre `src/app/layout.tsx:48` dichiara `<html lang="it">`: lingua iniziale, attributo documento e contenuto possono discordare.

**Raccomandazione**

- Portare tutte le stringhe letterali in `it`, `en`, `appLabels` o `appPhrases`; aggiungere un controllo CI che fallisca se una chiave `t("...")` non è risolta.
- Allineare default a `it` (coerente con `<html lang="it">` e con il contesto italiano), mantenendo il selettore IT/EN.
- Localizzare onboarding e `CitySelector`, e rendere la 404 monolingua in base a `lang`.

---

## Finding 3 — Alta — Chatbot: nome, prompt e conoscenza non affidabile

**Dove**

- `src/components/chat-widget.tsx:19-29`, `:202`, `:215`, `:221`, `:285-286`: `Offcut Bot`.
- `src/components/chat-widget.tsx:151-183`: riconoscimento e sintesi vocale forzati a `it-IT` anche in EN.
- `src/app/api/chat/route.ts:6`, `:17-60`: system prompt con claims inventati.
- `src/components/marketing/assistant-bot.tsx:15`, `:35` e `:22-25`: copy diversa (`Assistente Offcut`), attualmente non montata perché `SimpleShell` non è usata.

**Problema**  
Il brief richiede esplicitamente il nome **Offcut AI**. La knowledge base inoltre:

- dichiara trasporto fisso `~€120`, servizio `€45` e lavorazione `€5/€15/€30` per tonnellata;
- usa la formula `lordo - 6% + ...`, mentre `src/lib/pricing.ts:60-63` somma la commissione (`materiale + lavorazione + trasporto + commissione`, poi IVA);
- promette `Tracciamento in tempo reale`, non implementato;
- indica raggio default `120 km`, mentre la copy hero storica parla di `100 km`;
- dice “Emilia-Romagna” ed elenca materiali oltre ai tre di lancio.

**Raccomandazione**

- Rinominare tutti i riferimenti UI, greeting, ARIA label e system prompt in `Offcut AI`.
- Sostituire la knowledge base con fatti verificabili dal codice: tre materiali di lancio, area di Bologna, commissione 6% solo sugli affari conclusi, trasporto/lavorazione/IVA come voci separate del preventivo, nessun tracking promesso.
- Usare `lang` per impostare `recognition.lang` e `utterance.lang` (`it-IT` / `en-GB`).
- Conservare un solo assistente attivo per evitare due naming diversi nel codebase.

**Riscrittura suggerita del prompt**

> Sei Offcut AI, l’assistente di Offcut per materiali industriali in eccedenza. Rispondi nella lingua dell’utente. Spiega matching, voci del preventivo e impatto usando solo dati presenti nella piattaforma. La commissione è del 6% sugli affari conclusi; trasporto, lavorazione e IVA sono voci separate mostrate nel preventivo. L’area operativa attuale è Bologna e dintorni. Se una funzione non è disponibile o un prezzo non è noto, dichiaralo esplicitamente: non inventare tariffe, partner, certificati o tracciamenti.

---

## Finding 4 — Alta — Evidenze e certificati demo presentati come reali

**Dove**

- `src/app/app/orders/[id]/page.tsx:339-347`: `QC superato e fattura saldata. I certificati sono allegati a questo ordine.` + `Certificato QC QC-2026-8891 · superato`.
- `src/app/app/orders/[id]/page.tsx:904-931`: card `Certificato QC`, `Nota di consegna`, `Fattura commissione` con stato “pronto” dedotto solo dallo stato ordine; nessun file scaricabile.
- `src/app/app/orders/[id]/page.tsx:823-828`: partner di trasporto con `% puntualità`.
- `src/lib/seed.ts:784-828`, `:973`, `:1050`, `:1067-1068`: nomi reali di terze parti (`TransItalia Logistics`, `Bureau Veritas`, `SGS Materials`) e IDs QC inventati.

**Problema**  
L’utente vede un certificato con numero preciso e l’affermazione che i documenti siano allegati, ma non esiste un allegato. Le percentuali di puntualità e i partner sono dati demo mostrati senza etichetta “demo”. Questo urta il requisito “placeholder onesti”.

**Raccomandazione**

- Dire `Certificato QC — non disponibile in questa versione demo` finché non esiste un file reale.
- Rimuovere o etichettare `Esempio demo` i nomi di partner terzi e le percentuali di puntualità.
- Mantenere invece il download del preventivo: `downloadQuote()` a `src/app/app/orders/[id]/page.tsx:261-280` genera un testo dal `breakdown` reale ed è un esempio di comportamento onesto.

---

## Finding 5 — Media — Perimetro: Bologna vs “Emilia-Romagna”

**Dove**

- `src/components/offcut/footprint-page.tsx:32-33`, `:51-52`: `In tutta l'Emilia-Romagna` / `Across Emilia-Romagna`, con statistica `oltre l'80%` senza fonte.
- `src/lib/i18n.tsx:172`, `:446`: disclaimer auth `Progetto in fase di validazione · Emilia-Romagna`.
- `src/lib/i18n.tsx:155-156`, `:429-430`: FAQ storica `Altre zone su richiesta` (chiave non montata).
- `src/lib/emilia-romagna-cities.ts:6-19`: la selezione effettiva è Bologna e dintorni.

**Problema**  
Il copy allarga il raggio operativo rispetto all’MVP reale e introduce una statistica non documentata.

**Raccomandazione**  
Uniformare a `Area di Bologna (Emilia-Romagna)` / `Bologna area (Emilia-Romagna)`. Rimuovere l’`80%` o citare una fonte verificabile. Anche le chiavi storiche non usate dovrebbero essere aggiornate per evitare reintroduzioni.

---

## Finding 6 — Media — Registrazione: gerarchia dei passi e residui di scelta di ruolo

**Dove**

- `src/lib/i18n.tsx:214-216`, `:488-490`: `Ultimo passo` / `Last step`.
- `src/app/onboarding/page.tsx:33-36`: due step (`Tipo di account`, `Azienda e sedi`), ma tutto il testo è hardcoded italiano.
- `src/app/onboarding/page.tsx:52`, `:92-96`: scelta `Azienda` / `Individuale`, con quest’ultima bloccata da messaggio hardcoded.
- `src/lib/i18n.tsx:685-687`: stringhe dormienti `Fornitore — ...`, `Acquirente — ...`, `Entrambi — ...`.
- `src/app/app/settings/page.tsx:258-260`: `Modalità di mercato` con descrizione `Acquirente e fornitore...`.
- `src/components/auth/login-form.tsx:196`, `:208`: demo etichettate `Acquirente · Bologna` / `Fornitore · Bologna`.

**Problema**  
Non esiste un selettore buyer/seller attivo nell’onboarding: l’invariante è rispettato. Tuttavia “Ultimo passo” è seguito da un ulteriore onboarding, e il vocabolario ruolistico resta diffuso in settings, demo e dizionario.

**Raccomandazione**

- Sostituire `Ultimo passo` con `Passo 2 di 2 — completa i dati aziendali dopo l’accesso` / `Step 2 of 2 — company details come after sign-in`.
- Tradurre onboarding e rinominare il primo step `Dati dell'account` invece di `Tipo di account`, mantenendo solo il percorso aziendale.
- Conservare “acquirente/fornitore” solo come descrizione delle due attività disponibili, non come scelta di profilo. Le card demo possono diventare `Demo — materiale da vendere` / `Demo — materiale da acquistare`.

---

## Finding 7 — Media — Ricorrenza non settimanale e data di consegna

**Dove**

- `src/app/app/requests/new/page.tsx:66`: default `monthly`.
- `src/app/app/requests/new/page.tsx:401-410`: opzioni `Una tantum`, `Settimanale`, `Mensile`, `Trimestrale`.
- `src/lib/i18n.tsx:852-855`, `:1114-1116`: label corrispondenti.
- `src/app/app/requests/page.tsx:157`: lista che mostra mensile/trimestrale.
- `src/app/app/requests/new/page.tsx:435-441` e `src/app/app/marketplace/[id]/page.tsx:423-435`: data di consegna lato acquirente.

**Problema**  
L’invariante richiede ricorrenza settimanale; UI e stato iniziale offrono invece mensile e trimestrale. La data di consegna esiste, ma la.label cambia tra `Data di consegna richiesta` e `Data di consegna desiderata`, e il `min={todayInput()}` ammette oggi mentre la validazione (`i18n.tsx:1143`) chiede una data futura.

**Raccomandazione**

- Mantenere solo `Una tantum` e `Settimanale`; impostare il default su `weekly` (o `one_off`, ma coerentemente con la copy).
- Uniformare la label a `Data di consegna richiesta` / `Required delivery date` in entrambi i punti, con `min` pari a domani.

---

## Finding 8 — Media — Home: CTA e promessa di ritiro poco precise

**Dove**

- `src/components/offcut/about-page.tsx:13-15`, `:43-45`: lead generica e CTA `Inizia — accedi o registrati` / `Get started — Log in or Sign up` che punta a `/login`.
- `src/components/offcut/about-page.tsx:22`, `:52`: `La raccolta dello scarto è gratuita` / `Collecting scrap is free`.
- `src/lib/pricing.ts:53-63`: trasporto e lavorazione sono voci reali del totale.

**Problema**  
La home non mette in primo piano i due flussi attivi (vendere e cercare materiale). Inoltre “gratuita” è un’affermazione assoluta: il servizio è gestito, ma il trasporto compare nel prezzo consegnato.

**Raccomandazione**

- CTA primarie parallele: `Vendi il tuo materiale` → `/preventivo` e `Cerca materiale` → `/preventivo?role=buyer`; `Scopri come funziona` resta secondaria.
- Riscrivere la promessa: `Ritiro coordinato da Offcut: trasporto e lavorazione sono indicati nel preventivo.` / `Offcut coordinates collection: transport and processing are shown in the quote.`

---

## Finding 9 — Media — Tempi di risposta non uniformi

**Dove**  
`src/lib/i18n.tsx:232`, `:240`, `:260`, `:264`, `:418`, `:434`, `:501`, `:507`, `:515`, `:535`, `:539`; `src/lib/quotes/email.ts:51`, `:67`; `src/components/marketing/assistant-bot.tsx:25`, `:45`.

**Problema**  
Convivono `entro 48 ore` e `entro 48 ore lavorative`. Le e-mail usano “working hours”; la UI alterna le due forme.

**Raccomandazione**  
Scegliere una sola formula, preferibilmente `entro 2 giorni lavorativi` / `within 2 working days`, e usarla in UI, email e assistente.

---

## Finding 10 — Bassa — Terminologia e micro-copy non coerenti

**Esempi**

- `Cliente` → `Customer` in dashboard/ordini (`src/app/app/dashboard/page.tsx:616`, `src/app/app/orders/page.tsx:266`) mentre altrove si usa `Acquirente` → `Buyer`.
- `Domanda · i miei requisiti` → `Demand · my requirements` (`src/lib/i18n.tsx:848`) vs `Richiesta materiale` → `Material request`.
- `Candidato forte` / `Da verificare` / `Affidabilità bassa` in chiavi marketing inusate (`i18n.tsx:118-120`) vs `Candidato solido` / `Richiede revisione tecnica` / `Bassa affidabilità` usate da `src/lib/constants.ts:199-209`.
- Emoji nel copy pro `💡 Hai trovato qualcuno interessante?` e `💡 Consiglio` (`i18n.tsx:828`, `:843`).

**Raccomandazione**  
Definire un piccolo glossario: **Fornitore/Supplier**, **Acquirente/Buyer**, **Richiesta/Request**, **Abbinamento/Match**, **Ritiro/Pick-up**. Rimuovere le emoji dalle label funzionali e allineare le chiavi inusate al glossario.

---

## Finding 11 — Bassa — Copy marketing storico non più montato ma rischioso

**Dove**  
`src/lib/i18n.tsx:22-188` e `:296-462`: `hero.*`, `stat.*`, `problem.*`, `how.*`, `audience.*`, `materials.*`, `pricing.*`, `faq.*`, `final.*`, `footer.*`.

**Problema**  
Queste chiavi non sono referenziate dalle pagine attuali (la home usa `AboutPage`), ma contengono ancora:

- `GreenLoop Fibres · Bologna`, `€4.046,74`, `18,5 t`, `CL-2026-0146`, `€7.401,74`;
- `Partner verificati`, `Aziende con P.IVA verificata`, `Evidenze QC allegate a ogni ordine`;
- `Altre zone su richiesta`.

Se ripristinate, reintrodurrebbero prove inventate e uno scope errato.

**Raccomandazione**  
Eliminare le chiavi obsolete oppure riscriverle come `Esempio dimostrativo` con dati evidentemente fittizi e coerenti con Bologna. Non etichettare aziende demo come “verificate” senza processo reale.

---

## Finding 12 — Bassa — Dominio di deployment non allineato

**Dove**

- Current: `src/app/layout.tsx:11` → `https://apple-all.vercel.app`.
- Stale: `src/app/{chi-siamo,impatto,privacy,preventivo,terms}/layout.tsx:3`, `src/app/sitemap.ts:3`, `src/app/robots.ts:3`, `src/lib/quotes/email.ts:36` → `https://all-1-2026.vercel.app`.

**Problema**  
Tutti i domini sono `vercel.app`, quindi non violano il vincolo “solo vercel.app”, ma canonical, Open Graph, sitemap, robots e link nelle email puntano a un hostname diverso da quello indicato nel brief.

**Raccomandazione**  
Uniformare il default di `NEXT_PUBLIC_SITE_URL` a `https://apple-all.vercel.app` in un’unica costante condivisa.

---

## Invarianti verificati come rispettati

- **Commissione 6%**: `src/lib/constants.ts:111` e copy allineati; nessun nuovo piano o paywall nel testo.
- **Prezzi trasparenti**: `src/lib/pricing.ts:43-63` mostra materiale, lavorazione, trasporto, commissione, IVA e totale; il download preventivo usa il breakdown reale.
- **Onboarding 2 step**: `src/app/onboarding/page.tsx:33-36`; nessun selettore buyer/seller attivo.
- **Buy e sell attivi**: flussi acquisto/vendita presenti in marketplace, richieste e annunci.
- **Form brevi**: preventivo con pochi campi e consenso.
- **Condizioni multiple e foto**: `src/app/app/listings/new/page.tsx:127`, `:382-392`, `:626-668`.
- **Data di consegna lato acquirente**: presente sia nella creazione richiesta sia nel dettaglio annuncio.
- **Dizionari IT/EN completi**: 247 chiavi ciascuno, nessuna chiave mancante; il problema è il testo letterale non mappato (Finding 2).
- **Chatbot presente**: widget globale con suggerimenti, voce e chiamata API; da rinominare e correggere (Finding 3).

## Ordine di intervento consigliato

1. Sostituire `hello@circularlink.app` e allineare il dominio current.
2. Centralizzare le 23 stringhe mancanti e default lingua.
3. Rinominare `Offcut Bot` → `Offcut AI` e riscrivere la knowledge base.
4. Rimuovere certificati/partner/percentuali demo presentati come reali.
5. Allineare perimetro Bologna, ricorrenza settimanale, tempi di risposta e CTA home.
6. Pulire glossario, emoji e chiavi marketing obsolete.

## Verifiche eseguite

```text
npm ci --ignore-scripts --no-audit --no-fund   # dipendenze inizialmente assenti
npm run typecheck                              # PASS
npm run build                                  # PASS (28 pagine generate)
git status                                     # solo docs/UX_COPY_REVIEW.md
```

Il build ha emesso solo warning di performance del cache webpack, senza errori di type checking o generazione pagine.
