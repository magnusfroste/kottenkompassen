# Kotten och kompassen

Sväng och gå framåt till nöten – stegvisa instruktioner med symboler.

![Kotten och kompassen](public/kort.png)

**Spela:** https://kottenkompassen.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenkompassen](https://www.skolappar.org/app/kottenkompassen) · öppen källkod (MIT)

## Om appen

Kotten och kompassen är ett litet programmeringsspel i matematik för åk 1–3. Kotten står på en rutad skogsplan med en pil under fötterna som visar precis åt vilket håll hon tittar. En nöt ligger någonstans på planen, och tre stora knappar finns längst ned: sväng vänster, gå framåt och sväng höger. Varje tryck är en instruktion – pilen vrider ett kvarts varv, eller Kotten tar ett steg i pilens riktning – och målet är att samla alla nötter.

Spelet tränar det momentet i det centrala innehållet för matematik åk 1–3: ”Entydiga stegvisa instruktioner och hur de konstrueras, beskrivs och följs som grund för programmering. Hur symboler används vid stegvisa instruktioner.” (Skolverket, Lgr22.) Barnet bygger en följd av symboler och ser omedelbart vad följden gör, och lär sig att fyra svängar åt samma håll blir ett helt varv.

Ingenting behöver läsas. Målet syns som en nöt som glöder, och den knapp som är nästa instruktion pulserar – först efter en dryg sekund, och igen om barnet står stilla länge. Nivåerna lägger bara till längre väg, två eller tre nötter och stubbar som står i vägen; aldrig en kortare tid, aldrig fler val och aldrig ett liv som tar slut. Ett steg in i en stubbe kostar ingenting: Kotten stöter emot och får en ny chans. Åtta nivåer, en stjärna per nivå, ungefär 3–5 minuter för en hel runda.

Allt ritas i koden – inga bildfiler, inga anrop till andra webbplatser förutom appens egen besöksräknare. Det som sägs spelas upp på svenska med inspelade repliker och kan stängas av med ljudknappen. Gratis, ingen inloggning, inga annonser, inga länkar ut.

## Läroplanen

Kotten och kompassen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Algebra:** Entydiga stegvisa instruktioner och hur de konstrueras, beskrivs och följs som grund för programmering. Hur symboler används vid stegvisa instruktioner. (MA.1-3.2.4)

## Om Skolappar

Kotten och kompassen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och kompassen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
