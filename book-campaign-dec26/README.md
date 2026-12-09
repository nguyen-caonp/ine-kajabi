# Du er rå! – julekampanje (9.–15. desember 2026)

Source: Ine's document «Kampanje Du er rå! – e-poster (9.–15. desember)», dated 8 Dec 2026.
Eight Kajabi **draft** broadcasts, one per day at 09:00 Oslo time (two on 15 Dec: 09:00 and 20:00).
HTML in this folder is the exact body used in Kajabi, built on the branded template in `../webinar-emails/` (plum #6b2d4e, cream header, Georgia wordmark). It is generated, so edit copy in Kajabi and mirror it here.

**Status 9 Dec:** Dag 1 was sent at 09:00 Oslo; Dag 2 to 7b are scheduled in Kajabi. `1-dag1-ons-9des.html` is synced to the version as sent: the accident paragraph was lengthened in Kajabi (the man who helps, «Snakk om å ha englevakt»). Wording fix 9 Dec: «frakten sparer jeg» → «frakten spanderer jeg» in Dag 2 to 7b here in the repo; the Kajabi drafts for Dag 2 to 7b are scheduled and must be corrected in the Kajabi admin. Dag 1 keeps «sparer» because that is what was sent.

## Offer (same in every email)
Order by 15 Dec → the book «Du er rå!» delivered before Christmas + digital workbook (value 199 kr) + a seat at the live workshop Thu 14 Jan 2027 at 19:00. All for 349 kr, shipping included. Gift: buyer replies to the email after purchase and Ine writes a personal greeting.
Button → `https://www.ineroyert.no/bok/mentaltrening` with `utm_source=kajabi&utm_medium=email&utm_campaign=bok-des26&utm_content=<dag>`.

## Broadcasts
Recipients: segment `BW26 – har ikke boka` (2148757311) = subscribed contacts without tag `8. TAG.bokkjøp`. It is dynamic, so people who buy during the week drop out of the next send (as long as the edpay → Kajabi grant and automation 442007 tag them). 1 155 recipients on 9 Dec.

| # | Send | Kajabi ID | Subject (option 1) | Alt. subject for A/B (option 2) |
|---|---|---|---|---|
| 1 | Wed 9 Dec 09:00 | 2159097052 | Til deg som vil starte 2027 sterkere 🎁 | Jeg skulle ønske jeg hadde hatt denne boka for 28 år siden |
| 2 | Thu 10 Dec 09:00 | 2159097058 | Kjenner du på bedragersyndromet? Du er ikke alene | Imposter syndrome: Når som helst blir jeg avslørt … |
| 3 | Fri 11 Dec 09:00 | 2159097059 | Hva skjedde egentlig med målene dine for 2026? | «Trene mer» er ikke et mål |
| 4 | Sat 12 Dec 09:00 | 2159097060 | Husker du hva du fikk til jul i fjor? | Hvem heier på deg? |
| 5 | Sun 13 Dec 09:00 | 2159097062 | Jeg har mistet begge mine, men de lever med meg | God tredje søndag i advent 🕯️ |
| 6 | Mon 14 Dec 09:00 | 2159097064 | Når investerte du sist i ditt eget hode? | Kunnskap er ikke det samme som endring |
| 7a | Tue 15 Dec 09:00 | 2159097065 | Siste dag: bok, arbeidsbok og workshop for 349 kr | I kveld stenger det (og 2027 starter snart) |
| 7b | Tue 15 Dec 20:00 | 2159097066 | Siste sjanse | Stenger kl. 23:59 |

Preview texts are the «Forhåndsvisning» lines from the document. Dag 4's button reads «Ja, jeg vil gi boka i julegave» (the email's own wording; the document's summary line says «Gi "Du er rå!" i julegave»).
A/B tests can only be set up in the Kajabi UI; all drafts use option 1.

## Proofreading changes vs. the document
The PDF had garbled words; fixed to the obvious reading: «dte» → «det», «inevstrt» → «investert», «mloppneøse» → «måloppnåelse», «Ogsp viktg» → «Også viktig», «ska» → «skal», stray «D» / «P» lines around the offer list on Dag 1 removed, missing full stop after «halvfullt fremfor halvtomt» (Dag 5). Wording is otherwise Ine's own.

## Before sending / things to check
See the hand-off notes in the session summary; the open points are also listed under «Jule-kampanje» in `../CLAUDE.md`.

## After 15 Dec 23:59
- Unpublish the Treningsboka grant automation (see CLAUDE.md) and anything else that gives the workbook with the book, so the price claims stay true («Etter 15. desember koster arbeidsboka 199 kr»).
- Record books sold and workbook grants for next year.
