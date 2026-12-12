# Diagramläsaren

Diagramläsaren is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://diagramlasaren.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/diagramlasaren

> Läs tabeller och diagram med Kotten: längst/kortast, hur många fler, tabell + diagram som ska stämma. Åk 3–6.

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

Läs tabeller och diagram med Kotten: längst/kortast, hur många fler, tabell + diagram som ska stämma. Åk 3–6.

![Diagramläsaren](public/kort.png)

**Spela:** https://diagramlasaren.skolappar.org · **På Skolappar:** [skolappar.org/app/diagramlasaren](https://www.skolappar.org/app/diagramlasaren) · öppen källkod (MIT)

## Om appen

Diagramläsaren tränar att läsa stapeldiagram, ritdiagram och tabeller i matematik årskurs 3–6. Nivå ett: tryck på stapeln som är längst eller kortast. Nivå två: räkna ut hur många fler en stapel är än en annan, eller hur många tillsammans, och svara med sifferkort. Nivå tre: en tabell och ett diagram över samma data — kontrollera att de stämmer och svara på frågan. Ett fel ger ett vänligt "Nästan! Titta igen." och pulsen visar var barnet ska titta; efter två försök visas talen ovanför staplarna så uppgiften kan räknas ut. Alla instruktioner spelas in som röst på svenska och står som text för det tysta klassrummet. Gratis, utan konto och utan reklam.

Lgr22: MA.4-6.4.3, MA.4-6.1.6.

## Läroplanen

Diagramläsaren följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Taluppfattning och tals användning:** De fyra räknesätten och regler för deras användning vid beräkningar med naturliga tal. (MA.4-6.1.6)
- **Matematik, åk 4–6 – Sannolikhet och statistik:** Tabeller och diagram för att beskriva resultat från undersökningar, såväl med som utan digitala verktyg. Tolkning av data i tabeller och diagram. (MA.4-6.4.3)

## Om Skolappar

Diagramläsaren är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Diagramläsaren körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
