# Revolutionernas tid

Revolutionernas tid is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://revolutionerna.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/revolutionerna

> Historia 1700–1900 för åk 7–9: ordna tidslinjen, bygg orsakskedjor, tolka källor och jämför då och nu – från revolutionerna till Amerika.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Historia 1700–1900 för åk 7–9: ordna tidslinjen, bygg orsakskedjor, tolka källor och jämför då och nu – från revolutionerna till Amerika.

![Revolutionernas tid](https://www.skolappar.org/images/6b19a899964a4c3cfb7b27e5d175baf2.png)

**Spela:** https://revolutionerna.skolappar.org · **På Skolappar:** [skolappar.org/app/revolutionerna](https://www.skolappar.org/app/revolutionerna) · öppen källkod (MIT)

## Om appen

Revolutionernas tid tar eleven genom upplysningen, den amerikanska och den franska revolutionen, industrialiseringen i Storbritannien och Sverige, emigrationen till Amerika och folkrörelsernas framväxt. Eleven drar händelser i kronologisk ordning, bygger kedjor från orsak till konsekvens och tolkar verkliga källor som självständighetsförklaringen, Olympe de Gouges och Kommunistiska manifestet. Källkritiken tränas med äkthet, tidssamband, beroende, tendens och relevans. Eleven sorterar också skäl att utvandra (push/pull) och jämför Sverige omkring 1800, 1900 och i dag – förändring och kontinuitet. Efter varje svar förklarar appen varför, och omgångarna dras ur stora uppgiftsbanker.

Lgr22: HI.7-9.1.3, HI.7-9.1.4, HI.7-9.1.5, HI.7-9.3.3. Gratis, utan konto och utan reklam.

## Läroplanen

Revolutionernas tid följer Lgr22 och tränar det här centrala innehållet:

- **Historia, åk 7–9 – Samhällsomvandlingar: framväxten av civilisationer och industrisamhällen:** Industrialiseringen i Europa och Sverige. Olika orsaker till industrialiseringen och konsekvenser av denna för människor och miljö. (HI.7-9.1.3)
- **Historia, åk 7–9 – Samhällsomvandlingar: framväxten av civilisationer och industrisamhällen:** Revolutioner och framväxten av nya idéer, samhällsklasser och politiska ideologier. (HI.7-9.1.4)
- **Historia, åk 7–9 – Samhällsomvandlingar: framväxten av civilisationer och industrisamhällen:** Tolkning av historiska källor från någon tidsperiod och granskning utifrån källkritiska kriterier. Värdering av källornas relevans utifrån historiska frågor. (HI.7-9.1.5)
- **Historia, åk 7–9 – Demokratisering och ökad globalisering, cirka 1900 till nutid:** Kontinuitet och förändring med utgångspunkt i långa historiska linjer kring levnadsvillkor, migration och makt. (HI.7-9.3.3)

## Om Skolappar

Revolutionernas tid är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Revolutionernas tid körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationerna

1. **Tidslinjen** – dra fyra eller fem händelser i rätt ordning (eller flytta med pilarna). Årtal och
   sammanhang visas efteråt. Närmare årtal ju längre omgången går.
2. **Orsak och följd** – bygg en kedja från orsak till konsekvens, till exempel från Watts ångmaskin
   till flytten från landet till staden.
3. **Källan** – läs en källa och tryck på rätt del av texten, eller välj en tolkning. Äkthet,
   tidssamband, beroende, tendens, kvarleva och relevans.
4. **Till Amerika** – sortera skäl att utvandra: bort från Sverige (push) eller till Amerika (pull).
5. **Då och nu** – hör det till Sverige omkring 1800, omkring 1900 eller i dag?
6. **Slutprovet** – åtta frågor från hela perioden, med förklaring efter varje svar.

Varje omgång har ett slut och ett resultat, och uppgifterna dras ur en bank som är minst tre gånger
så stor som omgången. Efter ett fel svar visas varför.

## Källorna

Källor märkta "översatt" är verkliga texter i egen svensk översättning (självständighetsförklaringen
1776, deklarationen 1789, Olympe de Gouges 1791, Kant 1784, Adam Smith 1776, Kommunistiska
manifestet 1848). Källor märkta "övningskälla" är skrivna för appen efter förebild av tidens brev,
annonser, regler och kyrkböcker, och appen säger det vid källan.

## Integritet

Ingen inloggning, ingen reklam, ingen talsyntes. Stjärnor och ljudval sparas bara på enheten.
Skolappars kodsnutt (`kotten.js`) räknar anonymt `round_start`, `level`, `hint`, `round_done` och
`sound_off`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
