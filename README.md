# CBS Aktietävling

> Källkoden är privat eftersom pluginet körs live på CBS hemsida. Det här repot visar vad det gör och hur det är byggt.

WordPress-plugin för **Chalmers Börssällskaps** aktietävling *Wolf of Chalmers*. Medlemmar får 1 000 000 kr i låtsaspengar och handlar 253 aktier i Sverige, USA och Europa, på datorn och i mobilen. Högst avkastning vinner. Används live på [cbs.chalmers.se](https://cbs.chalmers.se).

Ren PHP, vanilla JS och CSS. Inget byggsteg, inga ramverk. Cirka 6 300 rader PHP, 1 400 rader JS och 2 000 rader CSS.

## Promovideo

[![Promovideon för CBS Aktietävling (24 s). Klicka för att spela.](docs/bilder/promo-poster.jpg)](docs/promo.mp4)

▶ [Spela promovideon (24 s, MP4)](docs/promo.mp4)

## Gränssnittet

Bilderna är tagna med testdata. Namnen i topplistan är påhittade.

**Översikt med inledningen "Wolf of Chalmers", portföljkortet, kursremsan och handeln**

![Översikten på datorn](docs/bilder/dator-hero.jpg)

**Aktiesida med graf, perioder, jämförelse med OMXS30 och handel**

![Aktiesidan för Volvo B](docs/bilder/dator-aktie.jpg)

**Topplistor: deltagare, program, årskull och veckans vinnare**

![Topplistan](docs/bilder/dator-topp.jpg)

**Statistik**

![Statistiksidan](docs/bilder/dator-statistik.jpg)

**Aktielistan med Sverige, USA, Europa och bevakade aktier**

<details>
<summary>Visa hela aktielistan</summary>

![Aktielistan](docs/bilder/dator-aktier.jpg)

</details>

**I mobilen**

<p>
  <img src="docs/bilder/mobil-hero.jpg" alt="Översikten i mobilen" width="280">
  &nbsp;
  <img src="docs/bilder/mobil-topp.jpg" alt="Topplistan i mobilen" width="280">
</p>

## Vad pluginet gör

* **Handel på tre marknader.** Stockholmsbörsens Large Cap (94 bolag), S&P 100 (101) och Euro Stoxx 50 med Helsingfors (58). Varje börs har egna öppettider i sin egen tidszon, även veckan då Europa och USA byter till vintertid olika dagar.
* **Valuta som i verkligheten.** Utländska aktier köps i kronor till aktuell växelkurs, som sparas per affär. Valutans utveckling påverkar resultatet.
* **Aktiesidor i Avanza/Nordnet-stil.** Graf från 1 dag till Max, avkastning per period, jämförelse med OMXS30, 52 veckors högsta/lägsta och vad deltagarna gör i aktien.
* **Topplistor.** Hela tävlingen, veckan, per program och per årskull, veckans vinnare, deltagarprofiler med värdegraf och märken.
* **Statistik och vinnarsida.** Dagens raket, mest köpta aktier, handel per marknad, frusen slutställning, prispall och utskrivbara diplom.
* **Mörk bred sidmall** med levande bakgrund i en egen WebGL-shader (halv upplösning, max 30 fps, pausar när fliken inte syns, stilla vid minskad rörelse).
* **Admin.** Datum, startsaldo, courtage, aktielista som kontrolleras mot datakällan, sponsorer, bolagsloggor, CSV-export och borttagning av deltagare.

## Säkerhet och integritet

* Priset räknas alltid ut på servern från senaste kurs. Klienten skickar bara ticker, köp/sälj och antal.
* Varje order körs under ett databaslås per användare (`GET_LOCK`) och i en transaktion. Högst en order per 2 sekunder.
* Inloggade REST-anrop kräver nonce, och varje route har en egen behörighetskontroll.
* Uppladdade SVG-loggor rensas från skript, händelseattribut och externa länkar. CSV-exporten skyddar mot formler i Excel.
* **GDPR:** man måste godkänna villkoren vid anmälan (servern vägrar annars), och godkännandet sparas med tidpunkt. Topplistor och andra deltagares uppgifter visas bara för inloggade medlemmar. Admin kan ta bort en deltagare helt, och raderas kontot försvinner tävlingsdatan automatiskt.
* Tävlingssidorna cachas aldrig (`DONOTCACHEPAGE`), så ingen kan se någon annans sida via en sidcache.

## Arkitektur

```
cbs-aktietavling.php          start, laddar klasserna
includes/
  class-cbs-at-trading.php    anmälan och order (lås, transaktion, kontroller)
  class-cbs-at-portfolio.php  värdering, topplista, dagsvärden
  class-cbs-at-prices.php     kurscache och reservvärden
  class-cbs-at-yahoo-provider.php  datakällan, bakom interface-cbs-at-quote-provider.php
  class-cbs-at-markets.php    marknader, öppettider, valutor
  class-cbs-at-rest.php       REST-API /wp-json/cbs-at/v1/
  class-cbs-at-blocks.php     block och shortcodes
  class-cbs-at-views.php      topplistor, statistik, profiler, vinnarsida, diplom
  class-cbs-at-cron.php       dagsvärde 22:15 och kursuppvärmning
assets/js/frontend.js         grafer, handel, flikar (vanilla JS)
assets/js/background.js       WebGL-bakgrunden
```

Datakällan går att byta (t.ex. till Börsdata) utan att röra resten av pluginet:

```php
add_filter( 'cbs_at_quote_provider', function () {
	return new Min_Borsdata_Provider(); // implementerar CBS_AT_Quote_Provider
} );
```

## Byggt med

Pluginet är skrivet med [Claude Code](https://claude.com/claude-code) och de här tilläggen:

| Plugin / skill | Vad det användes till | Länk |
| --- | --- | --- |
| Superpowers | Arbetsflöde: brainstorming, planering, felsökning och verifiering innan något sägs vara klart | [obra/superpowers](https://github.com/obra/superpowers) |
| claude-mem | Minne mellan sessionerna, så att beslut och sajtfakta följde med | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| Taste Skill | Designförslag under arbetet (redesignen valdes bort, den nuvarande looken behölls) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| /brag | Promovideon, byggd med [Hyperframes](https://hyperframes.heygen.com/) | [latent-spaces/brag](https://github.com/latent-spaces/brag) |

Bibliotek i själva pluginet:

| Bibliotek | Användning | Länk |
| --- | --- | --- |
| TradingView Lightweight Charts 4.2.3 | Kursgraferna (Apache 2.0) | [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) |
| Yahoo Finance | Kursdata, fördröjd ca 15 min | [finance.yahoo.com](https://finance.yahoo.com) |

## Fördröjda order och rundor (2.1.0)

- **Order genomförs 15 minuter senare.** Yahoo-kurserna är fördröjda cirka 15 minuter. En order läggs nu och får marknadspriset från 1-minutersstapeln 15 minuter senare, så ingen kan köpa till ett pris de redan vet är gammalt. Order kan inte ångras. Köp reserverar uppskattat belopp plus 5 %; har kursen stigit mer köps så många som ryms. Order som når stängningen får stängningskursen. Fördröjningen ställs in i admin (0 = direkt).
- **Anmälan stänger.** Admin sätter när anmälan öppnar och stänger (svensk tid).
- **Lämna och börja om.** En deltagare kan lämna och börja om från noll, högst 3 rundor totalt och bara till en inställd tid. Den som lämnar efter den tiden kan inte komma tillbaka. Avslutade rundor sparas i arkivtabeller och tas bort tillsammans med deltagaren.
- **Tester.** `tests/run.sh` kör alla tester i WP Playground (kräver Node). Testerna och `docs/` följer inte med i zip-filen.

## Installation

1. Ladda upp zip-filen under **Tillägg → Lägg till nytt → Ladda upp tillägg** och aktivera.
2. Vid aktivering skapas tabellerna och sidan **Aktietävling** som utkast.
3. Gå till **Aktietävling** i adminmenyn och sätt start- och slutdatum.
4. Publicera sidan. Lägg gärna in en riktig server-cron mot `wp-cron.php` så att dagsvärdet alltid sparas.

## Block och shortcodes

Blocken ligger i kategorin **CBS Aktietävling** och fungerar på vilken sida som helst.

| Block | Shortcode | Inställningar |
|---|---|---|
| Hela tävlingen | `[cbs_at_tavling]` | kursremsa, översikt, handel, portfölj, topplista och sponsorer i ett block |
| Anmälan | `[cbs_at_anmalan]` | |
| Handla | `[cbs_at_handla]` | |
| Portfölj | `[cbs_at_portfolj]` | |
| Topplista | `[cbs_at_topplista rader="20" visa="bada" sponsorer="ja"]` | antal rader, visa `bada` (flikar) / `total` / `vecka`, sponsorloggor under listan `ja`/`nej` |
| Sponsorer | `[cbs_at_sponsorer rubrik=""]` | egen rubrik (tom = rubriken från adminsidan) |
| Kursgraf | `[cbs_at_kursgraf ticker="VOLV-B.ST" period="1y" typ="line"]` | ticker (tom = besökaren väljer), period `1m` `6m` `1y` `5y` `max`, typ `line` eller `candle` |

## Filter

* `cbs_at_quote_provider`: byt datakälla.
* `cbs_at_user_can_join( bool $ok, WP_User $user )`: egen regel för vem som får delta.
* `cbs_at_can_see_people( bool $ok, int $user_id )`: vem som får se topplistor och andra deltagare.
* `cbs_at_login_url( string $url, int $page_id )`: sidan som knappen Logga in leder till.
* `cbs_at_display_name( string $name, int $user_id )`: namnet som visas i topplistan.
* `cbs_at_market_open( bool $open, DateTimeImmutable $now, string $market )`: ändra en börs öppettider.
* `cbs_at_logo_service_url( string $url, string $domain, string $ticker )`: byt tjänst för automatiska loggor.
