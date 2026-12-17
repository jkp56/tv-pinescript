# Changelog

Alle noemenswaardige wijzigingen aan `trade_lines.pine` worden hier bijgehouden.
Versienummering volgt [Semantic Versioning](https://semver.org/lang/nl/) (MAJOR.MINOR.PATCH).

## 2.4.2 — 2026-12-17 (v2-bestanden)

### Correcties
- **Labels vielen over elkaar.** Lag een SL, TP of "doorbroken" vlak bij een level (bijv. Short SL 26755.13 en Resistance 26755.63), dan schoof het ene label over het andere. Liggen ze nu binnen een halve ATR(14) van elkaar, dan staat de tekst van het hoogste boven de lijn en van het laagste eronder.
- **Rejection 15m in het checklist-blok leesbaar.** In plaats van een negatief aantal ticks staat er nu "tegen (… ticks)" als de 2e 15m-candle tegen de richting in sloot, "mee (… ticks)" als hij met de richting mee sloot, of "doji".

## 2.4.1 — 2026-12-17 (v2-bestanden)

### Correcties
- **Checklist-blok was niet zichtbaar.** TradingView toont per schermpositie alleen de laatst aangemaakte tabel, ook als die leeg is. De statistiek-tabel (standaard ook linksonder) werd altijd aangemaakt, ook als de statistiek uit stond, en verborg zo het checklist-blok. Elke tabel (checklist, statistiek, afwijkende instellingen, statusregel, waarschuwing instrument) wordt nu alleen aangemaakt als de functie aan staat.
- **Statistiek standaard linksboven** in plaats van linksonder, zodat ze niet op dezelfde plek staat als het checklist-blok. Staan twee tabellen die aan staan op dezelfde positie, dan zie je er nog steeds maar één.

## 2.4.0 — 2026-12-17 (v2-bestanden)

### Nieuw
- **Checklist-blok** (groep *Checklist en labels*, standaard aan, linksonder) vervangt de tabel 15m/30m en het oranje "Trade niet mogelijk"-blok. Donker, met felle kleuren voor goed contrast op een lichte chart.
  - Bij een signaal: richting en tijd, variant, oordeel (TRADEN / NIET TRADEN, met de reden in de tooltip), checks met ✓/✗ en de gemeten waarde (close voorbij level, kleur, body %, R ≤ max, ruimte, rejection 15m), entry, SL, R, TP, Target en lotgrootte.
  - Breakout om :00/:30: 15m en 30m naast elkaar, ook als beide niet mogelijk zijn (voorheen het korte blok).
  - Zonder signaal: de laatste breakout, de koers, de levels met hun afstand tot de koers, en de range S - R.
- **Regels voor de breakout-candle** (groep Trade Mogelijkheid, standaard aan): *juiste kleur* (Long bullish, Short bearish, doji = fout) en *minimale body* (standaard 50% van high - low). Staan ze aan, dan maken ze de trade niet mogelijk; ze tellen dan ook mee in de statistiek (redenen "kleur" en "body te klein") en in "Toon afwijkende instellingen". De checklist toont de gemeten waarde altijd. **Gevolg:** omdat ze standaard aan staan, zijn er minder trades "mogelijk" dan in 2.3.0, en verandert de statistiek.
- **Labelstijl Compact** (standaard): gevulde labels met naam en prijs. Resistance en Support zijn vol rood/groen met witte tekst, de Targets lichtrood/lichtgroen met donkere tekst. SL, TP en "doorbroken" krijgen ook een gevuld label. De labels van de levels staan rechts van de laatste candle (standaard 6 candles). De details staan in de tooltip van het label en in het checklist-blok. *Uitgebreid* = de labels van 2.3.0.

### Vervallen
- Instelling *Kleur 'Trade niet mogelijk'-blok*.

## 2.3.0 — 2026-12-17 (v2-bestanden)

### Correcties
- **Statistiek: vaste periode in dagen in plaats van "alle berekende candles".** Op de Nasdaq rekent het script op de feed van de chart. Op de 30m-chart vraagt het dan hetzelfde symbool en timeframe op als de chart, en TradingView gebruikt daarvoor de bars van de chart zelf, zonder de grens van 5000 candles. Met 10000 chart-bars werd de periode daar twee keer zo lang (2115 breakouts tegen 1170 op de 15m-chart). Het aantal bars, de feed en het timeframe bepalen nu niet meer welke periode geteld wordt.
- **Nasdaq: 15m- en 30m-chart gaven verschillende Targets.** Breakouts waren gelijk (1066), maar "mogelijk" niet (456 tegen 488, alleen door de Range-check). Om dezelfde reden als hierboven begon de 30m-berekening op de 30m-chart veel eerder dan op de 15m-chart. De 1h/4h-niveaus voor Targets bouwen zich op vanaf het begin van de berekening, dus een langere geschiedenis gaf soms een ander Target. De berekening (signalen en de 1h/4h-niveaus) begint nu op elke chart op hetzelfde moment: 10 dagen vóór het begin van de statistiek. **Gevolg voor de signalen:** Targets op 1h/4h komen alleen nog uit niveaus die in die periode (standaard ca. 150 dagen) zijn ontstaan, niet uit oudere niveaus. Ook XAUUSD verandert daardoor iets.

### Nieuw
- **Statistiek: periode (dagen terug)**, standaard 140. De telling begint om 00:00 Nederlandse tijd, zoveel dagen geleden. Daardoor geven alle charts exact dezelfde periode, ook als ze op een ander moment van de dag geladen zijn. De kop toont de echte begindatum. Is er minder data dan gevraagd, dan wordt de kop oranje met "minder dan … dagen data".
- **Statistiek-tabel: deel "andere variant" duidelijker.** Het deel staat nu los, met een lege regel ervoor. Het heeft een eigen kop over de hele breedte ("Andere variant: 30m-candle ook door het level") en eigen kolomkoppen: "30m ook door", "30m mogelijk", "Alleen 30m mogelijk", "%". Voorheen stonden "Mogelijk / Bestaat / Alleen 30m" in dezelfde kolommen als "Mogelijk / Niet / Totaal" erboven, waardoor "Alleen 30m" voor een totaal kon worden aangezien. Ook "Niet mogelijk door" heeft nu een lege regel ervoor.
- De standaard is 140 en niet 150: de berekening heeft vooraf ca. 10 dagen nodig om Support/Resistance op te bouwen, en 5000 30m-candles beslaan ca. 153 dagen.

## 2.2.0 — 2026-12-17 (v2-bestanden)

### Nieuw
- **Toon afwijkende instellingen** (groep Info, standaard uit): een tabel bovenaan in het midden met alleen de instellingen die afwijken van de standaardwaarden van dit script (Nu / Standaard). Bovenaan staan ook de chart, de tickgrootte van de chart en de rekenfeed. Weergave-instellingen (kleuren, posities, lijnen tonen) staan er niet in. Handig om verschillen tussen charts of met een eerdere telling te verklaren; TradingView kan instellingen zelf niet exporteren.

### Correcties
- **Statistiek op de 15m-chart klopte niet voor het oudere deel van de periode.** De 15m-candles van de rekenfeed worden binnen de 30m-berekening opgehaald, en zijn maar zo ver terug beschikbaar als de chart zelf bars berekent. 5000 chart-bars is op de 30m-chart ca. 5 maanden, op de 15m-chart maar ca. 2,5 maand. Voor het oudere deel ontbraken daardoor de 15m-candles: vroege 15m-breakouts werden niet gezien en als 30m-breakout geteld. XAUUSD op 15m gaf 1013 breakouts (257 mogelijk), op 30m 1090 (332). Het script berekent nu 10000 chart-bars (`calc_bars_count` op `indicator()`); de 30m-berekening blijft 5000 candles, dus de periode verandert niet en 15m en 30m tellen nu hetzelfde (getest: 15m met 10000 bars → 1090 / 332). Huidige signalen waren niet geraakt: die vallen in de recente periode waarin de 15m-candles er wel zijn.

## 2.1.0 — 2026-12-17 (v2-bestanden)

### Nieuw
- **Breakout-statistiek** (groep *Statistiek*, *Toon breakout-statistiek*, standaard uit): een tabel met het aantal breakouts over de berekende periode (ca. 5000 30m-candles van de rekenfeed). De tabel splitst naar Long en Short, naar breakout-candle (1e 15m, of 2e 15m/30m) en naar mogelijk of niet mogelijk, met percentages. Daaronder staat hoe vaak de andere variant (30m of 15m) bestond en mogelijk was, en de redenen voor "niet mogelijk". De telling gebruikt dezelfde regels en instellingen als de signalen op de chart.
- **Tijdvak**: alleen breakouts op 30m-candles die beginnen tussen *vanaf uur* en *tot uur* (Nederlandse tijd) worden geteld, standaard 06:00–22:00. Is *vanaf* groter dan *tot*, dan loopt het tijdvak over middernacht. Het filter verandert alleen het tellen, niet de signalen.
- Positie (standaard linksonder) en tekstgrootte (Klein/Normaal/Groot) zijn instelbaar.

## 2.0.0 — 2026-12-16 (nieuwe bestanden, test naast 1.31.0)

Nieuwe bestanden `trade_lines_v2.pine` en `trade_lines_nasdaq_v2.pine` (titel "… v2"). Ze kunnen naast 1.31.0 op dezelfde chart staan om te vergelijken. De berekening van Resistance, Support, Targets, signalen, venster en doorschuiven is ongewijzigd; het moment van beslissen en het tekenen zijn opnieuw opgezet.

### Gedrag
- **Beslissen alleen op afgesloten candles van de rekenfeed.** De chart leest de toestand van de laatst afgesloten 30m-candle van de rekenfeed. Een signaal verschijnt bij de eerste tick nadat de rekenfeed de candle heeft afgesloten, meestal enkele seconden na de close, in plaats van op de laatste tick ervoor. Live en historisch is dat hetzelfde moment, dus een chart die openstaat toont hetzelfde als een chart die later geladen wordt.
- **Entry, SL, R, TP, Range en de andere variant komen altijd uit definitieve 15m-candles van de rekenfeed**, uit een buffer van afgesloten 15m-candles. De nacontrole uit 1.31.0 is daardoor niet meer nodig en vervalt.
- **Vroeg 15m-signaal alleen nog op de 15m-chart**, zodra de rekenfeed de 1e 15m-candle heeft afgesloten. Op de 30m-chart verschijnt het niet meer live tijdens de 30m-candle; met venster 1 zie je een vroeg 15m-signaal op de 30m-chart dus niet.
- **Tekenen uit één toestand.** Op de laatste bar worden alle lijnen, labels, de tabel en het blok gewist en opnieuw getekend uit één signaal-record. De oude logica voor wanneer er getekend moest worden (nieuwe 30m-data, vroeg signaal, nacontrole, laatst getekende candle) is weg.
- **Freeze** bewaart een kopie van dat record en van de levels bij de eerste geldige trade.

### Nieuw
- **Statusregel** (*Toon statusregel*, groep Info, standaard uit): rechtsonder de laatst afgesloten 30m-candle van de rekenfeed, het getoonde signaal en of de definitieve 15m-candles binnen zijn. Handig om twee charts te vergelijken.

### Intern
- In de 30m-berekening is de close van de 2e 15m-candle nu de 30m-close zelf in plaats van de geneste 15m-data, die live een tick achter kan lopen.

## 1.31.0 — 2026-12-16

### Correcties
- **Een live getekend signaal wordt gecorrigeerd zodra de definitieve candles binnen zijn** (beide scripts). Live tekent het script op de laatste tick van de chart-candle (FTMO_OANDA). De rekenfeed (FXCM) had op dat moment soms zijn laatste tick nog niet verwerkt, vooral in de geneste 15m-data. Entry, SL, R en Range stonden dan op een close die nog niet definitief was, en dat bleef zo staan. Een chart die later geopend werd, rekende met de definitieve candles en kon een ander oordeel geven. Voorbeeld XAUUSD 16-12-2026, BO (15m) 07:15, Short onder Support 3681.01: op de chart die live openstond entry 3679.39, R 3.73, Range 1.47R, "niet mogelijk"; op een later geopende chart entry 3679.69, R 3.43, Range 1.68R, "mogelijk".
  Nu rekent het script, zodra de rekenfeed de breakout-candle(s) heeft afgesloten, entry, SL, R, TP, Range en de andere variant in de tabel opnieuw uit met de definitieve 15m-candles, tegen hetzelfde doorbroken niveau en Target. Wijkt dat af, dan worden lijnen, labels, BO-marker en tabel of blok opnieuw getekend. Geldt ook voor het vroege 15m-signaal op de 15m-chart. Staat *Lijnen bevriezen* aan, dan geldt na de correctie het gecorrigeerde oordeel.
- **Vroeg 15m-signaal op de 15m-chart: altijd de juiste 15m-candle** (beide scripts). Was de rekenfeed bij de close van de chart-candle al naar de volgende 15m-candle gegaan, dan werd de lopende candle van de rekenfeed gebruikt in plaats van de breakout-candle. Het script kiest nu de 15m-candle met dezelfde tijd als de chart-candle.

## 1.30.1 — 2026-12-14

### Weergave
- **Het rode waarschuwingslabel "alleen 30m en 15m worden ondersteund" is weg** (beide scripts). Op een ander timeframe tekent het script nog steeds niets, maar zonder melding.

### Correcties
- **De wijziging uit 1.30.0 werkte niet** (beide scripts): het vroege 15m-signaal bleef op de 15m-chart nog steeds een 30m-candle te lang staan. De controle "staat dit op de 15m-chart?" zat binnen `request.security`, waar `timeframe.period` altijd het 30m-timeframe geeft. Die controle gebeurt nu op de chart zelf. Voorbeeld Nasdaq 14-12-2026: BO (15m) om 07:30; het blok "Long trade niet mogelijk (15m en 30m)" stond na 08:00 nog.
- **Ook op de 30m-chart** verdwijnt een vroeg 15m-signaal nu bij de close van de 30m-candle waarin de breakout zat. Live zie je het tijdens die candle (vanaf de 15m-close); in de geschiedenis van de 30m-chart staat het niet meer.

## 1.30.0 — 2026-12-14

### Weergave
- **Een vroeg 15m-signaal blijft op de 15m-chart niet meer te lang staan** (beide scripts). Een breakout op de 1e 15m-candle van een 30m-candle stond tot nu toe nog een hele 30m-candle ná de 30m-close van de BO-candle op de chart (3 candles van 15m na de BO-candle). Nu telt de 30m-candle van de breakout als candle 1 van het venster `slSignalWindow`: met de standaardwaarde 1 verdwijnen BO-marker, SL-, TP- en doorbroken-lijnen en het blok "Trade niet mogelijk" of de tabel bij de 30m-close van de BO-candle. Een breakout bij de 30m-close (:00/:30) blijft gelijk; voor de 30m-chart zie 1.30.1. De blokkade van een nieuw signaal in dezelfde richting verandert niet.

## 1.29.0 — 2026-12-09

### Weergave
- **Het SL-label toont de SL-afstand en het risico in dollars** (beide scripts), ook het dunne label van de andere variant. Voorbeeld XAUUSD (R 17.55): `Long SL: 3756.32 · 175.5 pips · $17.55 · risico $88.05 (0.05 lot)`. De afstand is R (entry − SL) gedeeld door de eenheid uit de nieuwe instellingen *SL-afstand in label: grootte van 1 eenheid* (XAUUSD 0.1 = 1 pip, Nasdaq 1 = 1 punt) en *naam eenheid* (`pips` / `punten`). Het eerste dollarbedrag is de SL-afstand zelf in USD (koersverschil per eenheid, XAUUSD: per ounce). Daarna het risico in dollars bij de lotgrootte uit de groep Lotgrootte, incl. commissie, met die lotgrootte (zelfde berekening als in het TP-label).
- **De BO-marker toont de SL-afstand in dollars, het risico en de lotgrootte**, bijv. `BO (15m) $17.55 · risico $88.05 (0.05 lot)` (ook als de trade niet mogelijk is).

## 1.28.2 — 2026-12-04

### Instellingen
- **Nasdaq: standaard *Maximaal toegestane R (punten)* van 110 naar 1000** (`trade_lines_nasdaq.pine`). De coachwaarde 110 speelt niet meer; met 1000 begrenst de regel in de praktijk niet. De tooltip (beide scripts) en de handleiding zijn bijgewerkt. XAUUSD blijft 10. Op bestaande charts blijft de daar opgeslagen waarde staan.

## 1.28.1 — 2026-11-30

### Correcties
- **De 30m-variant verschijnt alleen nog als de 30m-candle zelf ook door het level sluit** (beide scripts). Sinds 1.25.0 werd na een vroeg 15m-signaal (breakout op de 1e 15m-candle) bij de 30m-close altijd een 30m-variant berekend, ook als de 30m-candle weer terug boven Support of onder Resistance sloot. Dan was er geen 30m-breakout, maar kwam er wel een 30m-kolom in de tabel met een onzinnige entry en R. Voorbeeld XAUUSD 30-11-2026: short-break op de 1e 15m-candle (close 3650.09 onder 3651.67); de 30m-candle sloot op 3662.84, boven het level. De tabel toonde een 30m-short met entry 3662.84, SL 3663.52, R 0.68 en status "mogelijk". Nu: geen 30m-kolom, alleen het 15m-signaal.
- **Extra controle in de trade-check**: ligt de entry (close van de breakout-candle) niet voorbij het doorbroken level, dan is de trade "niet mogelijk" met de reden `Close … niet voorbij level …`, ook als Range en R kloppen. Geldt voor het 15m-signaal, het 30m-signaal, de andere variant en het vroege 15m-signaal. In normale gevallen verandert er niets: een signaal ontstaat alleen als de close door het level gaat.

## 1.28.0 — 2026-11-24

### Alerts
- **Alerts verwijderd** (beide scripts). Het script roept geen `alert()` meer aan; een TradingView-alert met *Any alert() function call* op deze indicator gaat niet meer af. Lijnen, labels, tabel en het "Trade niet mogelijk"-blok blijven gelijk.

## 1.27.0 — 2026-11-23

### Instellingen
- **Nieuwe instelling *Maximaal toegestane R gebruiken*** (`maxROn`, groep "Trade Mogelijkheid", standaard **aan**; beide scripts). Uit: de regel "Maximaal toegestane R (punten)" wordt niet meer toegepast, en een grote R maakt de trade niet meer "niet mogelijk". De Range-check en de rejection-check werken ongewijzigd. Aan: gedrag gelijk aan 1.26.0.

## 1.26.0 — 2026-11-23

### Target-fallback
- **De Target-fallback zoekt niet meer op Daily, alleen nog op 1h en daarna 4h** (beide scripts). Levert ook 4h niets op, dan geldt de vaste fallback-afstand. De instelling heet nu *Geen Target op 30m: zoek verder op 1h en 4h*.
- Eén geneste `request.security` minder; scheelt geheugen (o.a. in Bar Replay).
- `sr_levels.py` en `HANDLEIDING_SR_LEVELS.md` zijn gelijkgetrokken: de optie `--d1` is vervallen.

### Geheugen (vooral Bar Replay: "onvoldoende geheugen")
- **HTF-levels begrensd** (beide scripts): per kant worden nog **10** in plaats van 40 levels doorgegeven (`htfMaxOut`), en per kant worden er maximaal **150** bewaard (`htfMaxKeep`). Bij meer valt het level dat het verst van de koers ligt af (Resistance: het hoogste, Support: het laagste). Het gekozen Target is vrijwel altijd een van de eerste paar levels, dus de uitkomst verandert in de praktijk niet. `sr_levels.py` doet hetzelfde.
- **Alleen de laatste 5000 30m-candles worden berekend** (`calc_bars_count`, op `indicator()` en op de 30m-request; ongeveer 3,5 maand). Lijnen, labels en alerts gebruiken alleen recente data en S/R zoekt maximaal 500 candles terug, dus daar verandert niets. Signalen ouder dan dat worden niet meer berekend. De 1h- en 4h-requests voor de Target-fallback rekenen nog steeds over de volledige historie.

## 1.25.0 — 2026-11-23

### Weergave
- **Ook bij een 15m-signaal op de 1e 15m-candle verschijnt de 30m-variant** (beide scripts). Tot nu toe kwam de 15m/30m-tabel alleen bij een breakout om :00/:30 (2e 15m-candle = 30m-close). Bij een breakout op de 1e 15m-candle wordt nu bij de 30m-close ook de 30m-variant berekend: entry = 30m-close, SL voorbij de wick van de hele 30m-candle, met rejection-check op de 2e 15m-candle. Daarna verschijnt de tabel (15m ◀ lijnen + 30m), of, als beide niet mogelijk zijn, het blok `... trade niet mogelijk (15m en 30m)` met beide redenen.
- De 30m-variant is alleen informatief: het blijft één signaal (15m), en de lijnen blijven die van de 15m-trade. Is de 15m-trade mogelijk en staat *Freeze* aan, dan worden de lijnen bevroren en verschijnt de tabel niet.
- De alert die bij de 30m-close afgaat (30m-chart niet live tijdens de candle) bevat nu ook de 30m-variant. De vroege 15m-alert verandert niet; die komt vóór de 30m-close.
### Instellingen
- **Instelling *SL: trailing (bijwerken bij elke nieuwe candle in het venster)* verwijderd** (beide scripts). De SL staat altijd vast op de signaal-candle; dat was al de standaard.

### Voorbeeld
- XAUUSD, 23-11-2026: long-break boven 3626.30 op de 1e 15m-candle, 15m niet mogelijk (R 13.37 > max 10). Tot nu toe was er geen 30m-informatie.

## 1.24.0 — 2026-11-20

### Weergave
- **Breakout om :00/:30 waarbij zowel 15m als 30m niet mogelijk is: geen tabel meer, alleen het korte "Trade niet mogelijk"-blok** (beide scripts), ongeacht de instelling *Breakout om :00/:30 ... SL/TP-lijnen van*. Het blok toont beide redenen, bijvoorbeeld `Long trade niet mogelijk (15m en 30m) (FXCM)` met daaronder `15m: …` en `30m: …`. Is minstens één variant mogelijk, dan verschijnt de tabel zoals voorheen.

### Standaardwaarden
- *TP: Risk/Reward ratio* standaard **1.0** in plaats van 1.2 (beide scripts).

## 1.23.1 — 2026-11-20

### Weergave
- **De range staat niet meer in de labels van Resistance en Support** (beide scripts). De labels van Target Resistance en Target Support tonen de range nog wel (afstand tot Resistance resp. Support).

## 1.23.0 — 2026-11-20

### Target-fallback op hogere timeframes
- **Geen Target op 30m: het script zoekt verder op 1h, dan 4h, dan Daily** (beide scripts, nieuwe instelling *Geen Target op 30m: zoek verder op 1h, 4h en Daily*, standaard aan). Op elk timeframe gelden dezelfde regels als op 30m: overgang op body-niveau (na een sessie-gap: open van de reversal-candle), level ongeldig zodra een latere body erdoorheen sluit (body-toleranties tellen mee), wick niet geraakt (behalve de respecterende candle direct na de reversal-candle) en minimaal `minTargetDistance` voorbij Resistance/Support. Gezocht wordt over de volledige beschikbare historie van dat timeframe, niet alleen binnen *Max bars terugzoeken*. Het dichtstbijzijnde geldige level wordt het Target. Er wordt alleen met gesloten candles van het hogere timeframe gerekend; daarnaast mag geen 30m-wick sinds het begin van de lopende candle van dat timeframe het level geraakt hebben. Pas als ook Daily niets oplevert, geldt de vaste fallback-afstand.
- Het label toont het timeframe en de pivot-datum (Nederlandse tijd), bijvoorbeeld `Target Support (FXCM) · Range 41.94 [1h pivot 02-09-2025 14:00]`. `[FALLBACK]` verschijnt alleen nog bij de vaste afstand.
- Voorbeeld XAUUSD, 20-11-2026 05:30: Support 3523.93, geen Target op 30m (koers op het laagste punt sinds januari). Tot nu toe Target Support 3513.93 `[FALLBACK]`; nu **3481.99** `[1h pivot 02-09-2025 14:00]`.
- De Range-check rekent met dit Target, dus een trade die eerder "niet mogelijk" was door de krappe vaste fallback, kan nu wel mogelijk zijn (en omgekeerd).

### Standaardwaarden
- *Fallback afstand target lijnen* in `trade_lines.pine` (XAUUSD) standaard **1000** ticks ($10) in plaats van 100. De Nasdaq-versie is ongewijzigd (700).

## 1.22.0 — 2026-11-18

### Rekenfeed
- **De Nasdaq-versie rekent standaard op de feed van de chart, niet meer op FXCM.** In `trade_lines_nasdaq.pine` staat *Berekeningen op andere feed dan de chart* standaard uit en is de exchange-prefix standaard leeg. `trade_lines.pine` (XAUUSD) blijft op FXCM rekenen; daar verandert alleen het versienummer.

## 1.21.0 — 2026-11-18

### Weergave
- **Grootte van de range in de labels van Support, Resistance en de Target-lijnen** (beide scripts), in punten (prijseenheden). Resistance en Support tonen de afstand tussen Support en Resistance; Target Resistance de afstand tot Resistance; Target Support de afstand tot Support. Voorbeeld: `Target Resistance (FXCM) · Range 12.34 [pivot 8 candles terug]`.

## 1.20.3 — 2026-11-12

### Standaardwaarden
- *SL: lijn actief na signaal (aantal 30m-candles)* (`slSignalWindow`, het signaalvenster) standaard **1** in plaats van 2, in beide scripts.

## 1.20.2 — 2026-11-12

### Signalen
- **Vals vroeg 15m-signaal op de 30m-chart opgelost** (beide scripts). Voorbeeld FTMO_OANDA:XAUUSD 30m, 12-11-2026: alert om 08:59:58 "Bearish breakdown (15m)" (entry 3956.73), terwijl er geen geldige breakout was. De rekenfeed (FXCM) sloot de 30m-candle van 08:30 net iets eerder dan de chart (FTMO_OANDA); in die laatste seconden vergeleek het vroege signaal de 1e 15m-candle (08:30–08:45) al met de nieuwe Support die pas door de close van diezelfde 30m-candle ontstond. Het vroege signaal op de 30m-chart wordt nu alleen gegeven zolang de rekenfeed de lopende 30m-candle nog niet heeft afgesloten.

## 1.20.1 — 2026-11-12

### Instellingen
- **Schakelaar "Toon TP-lijn en Trade-mogelijkheid check" verwijderd** (beide scripts). Die stamde uit de tijd dat de Range-check een extra functie was; uitzetten haalde ook de tabel/het blok, de lijnen van de andere variant en TP/status in de alert weg, wat verwarrend samenliep met *Toon tabel 15m/30m en 'Trade niet mogelijk'-blok*. De trade-check (TP, Range, max R) staat nu altijd aan; voor een rustiger beeld zet je alleen de tabel/het blok uit.

## 1.20.0 — 2026-11-12

### Twee scripts in plaats van een instrumentprofiel
- **`trade_lines.pine` is de versie voor XAUUSD, nieuw is `trade_lines_nasdaq.pine` voor de Nasdaq.** De code is gelijk; alleen de standaardwaarden verschillen (Nasdaq: SL-buffer 200, fallback target 700, min. afstand Target 2100, body-toleranties 350/350, max R 110 punten, rejection 350, contractgrootte 1, commissie 0) en de naam: *Trade Lijnen XAUUSD (SL/S/R)* en *Trade Lijnen Nasdaq (SL/S/R)*.
- Het instrumentprofiel uit 1.19.0/1.19.1 is weer verwijderd (instellingen *Instrumentprofiel*, *Toon profiel*, *Positie profiel*). Alle instellingen werken weer rechtstreeks, en de alertnaam toont weer precies de gebruikte waarden.
- De instelling *Toon tabel 15m/30m en 'Trade niet mogelijk'-blok* (1.19.0) blijft.
- Nieuw: staat een script op het verkeerde instrument, dan verschijnt midden onderaan een oranje waarschuwing.
- Onderhoud: elke wijziging wordt in beide scripts doorgevoerd; ze houden hetzelfde versienummer.

## 1.19.1 — 2026-11-12

### Weergave
- Het profiel stond linksboven en viel daar weg achter de legenda en de koop/verkoopknoppen van TradingView. Nieuwe instelling *Positie profiel* (standaard **Middenonder**); *Toon profiel linksboven* heet nu *Toon profiel*.

## 1.19.0 — 2026-11-12

### Instrumentprofiel
- **Automatisch de juiste instellingen per instrument.** Nieuwe instelling *Instrumentprofiel* (standaard **Automatisch**). Het script herkent goud (ticker met XAU of GOLD) en de Nasdaq (NAS100, US100) en gebruikt dan vaste waarden voor SL-buffer, fallback- en minimale Target-afstand, body-toleranties, max R, rejection, contractgrootte en commissie:
  - Goud: 50 / 100 / 300 / 50 / 50 / 10 punten / 50 / 100 / $6
  - Nasdaq: 200 / 700 / 2100 / 350 / 350 / 110 punten / 350 / 1 / $0
- Op een ander symbool, of met *Handmatig*, gelden de getallen uit het Inputs-tabblad zoals voorheen.
- Linksboven staat het actieve profiel met de belangrijkste waarden (groen), of "handmatig – controleer de instellingen" (oranje). Uit te zetten met *Toon profiel linksboven*.
- Let op: de alertnaam toont de getallen uit het Inputs-tabblad, ook als het profiel ze vervangt. Accountgrootte en risico % vallen buiten het profiel.

### Weergave
- Nieuwe instelling *Toon tabel 15m/30m en 'Trade niet mogelijk'-blok* (groep Trade Mogelijkheid, standaard aan). Uit: geen tabel en geen blok; signalen, lijnen en alerts werken gewoon door.

## 1.18.3 — 2026-11-12

### Alerts
- **Alert bij een breakout om :00/:30 kwam 15 minuten te laat op de 15m-chart.** Voorbeeld NAS100 12-11-2026: breakout-candle 06:15–06:30, alert pas om 06:45. Op de 15m-chart komt het nieuwe 30m-resultaat binnen in de candle ná de breakout-candle; de alert stond op "1x bij candle-close" en ging dus pas aan het eind van die candle af. Nu "1x per candle": de alert gaat af bij de eerste tick na de close van de breakout-candle (zelfde moment waarop lijnen en tabel verschijnen). Inhoud van de alert ongewijzigd.

## 1.18.2 — 2026-11-11

### Weergave
- Het SL/TP-label van de gekozen variant blijft weer op zijn plek; alleen het dunne label van de andere variant wijkt uit (boven of onder de lijn). In 1.18.1 kon het SL-label daardoor over het Support/Resistance-label vallen.
- Tabel 15m/30m ondoorzichtig: lijnen lopen niet meer door de tabel heen.

## 1.18.1 — 2026-11-11

### Weergave
- **SL/TP-lijnen van de andere variant:** bij een breakout om :00/:30 staan nu ook de SL- en TP-lijn van de niet-gekozen variant (15m of 30m) op de chart, dun gestippeld en lichter van kleur, met een kort label ("Long SL (30m): …", "TP (30m): … · R …"). De gekozen variant houdt de dikke gestreepte lijnen. Liggen de labels dicht bij elkaar, dan komt de tekst van de hoogste boven en die van de laagste onder de lijn.
- Nieuwe instelling *Breakout om :00/:30: ook SL/TP-lijnen van de andere variant* (groep Stop Loss lijnen, standaard aan). Lijnen alleen als die variant mogelijk is.

## 1.18.0 — 2026-11-11

### Signalen
- **15m of 30m bij een gelijktijdige close (tradeplan):** om :00 en :30 sluiten de 15m- en de 30m-candle tegelijk. Het script rekent nu beide varianten uit: de 2e 15m-candle en de hele 30m-candle (zelfde entry, andere SL, R, TP en Range-check; de rejection-check alleen bij de 30m). Tot nu toe koos de modus vast één variant, waardoor er met de standaardinstelling nooit een "(30m)"-signaal verscheen.
- De instelling "Breakout-candle" heet nu **"Breakout om :00/:30 (15m en 30m sluiten tegelijk): SL/TP-lijnen van"** met de opties **15m** (standaard, was "Elke 15m-candle") en **30m** (was "30m-candle + 1e 15m"). De gekozen variant bepaalt signaal, SL/TP-lijnen, flip-lijnen, BO-marker en wat meetelt voor het signaalvenster en doorschuiven. Na het updaten staat de instelling op de standaard 15m.

### Weergave
- **Tabel 15m/30m:** bij elk signaal om :00/:30 staat op de plek van het "Trade niet mogelijk"-blok een tabel met beide varianten naast elkaar (Entry, SL, R, TP, Range, Status). De kolom van de getekende variant is gemarkeerd met "◀ lijnen"; de status is groen (mogelijk) of oranje (niet mogelijk, met reden). Er blijft altijd maar één set SL/TP-lijnen op de chart, voor het plaatsen van orders.
- Bij een breakout om :15/:45 (alleen 15m) verandert er niets.

### Alerts
- Bij een breakout om :00/:30 noemt de alert ook de andere variant: `| 30m: SL … · TP … · mogelijk` (of `niet mogelijk: <reden>`). Meerregelige redenen staan in de alert nu op één regel, gescheiden door "; ".

## 1.17.0 — 2026-11-11

### Trade Mogelijkheid
- **Max R in punten in plaats van ticks:** "Maximaal toegestane R (ticks)" (`maxRTicks`, 1000) is vervangen door **"Maximaal toegestane R (punten)"** (`maxRPoints`, standaard **10**). Punten zijn prijseenheden, zoals de price range tool ze toont; voor XAUUSD is 10 punten hetzelfde als de oude 1000 ticks (100 pips, $10). Ticks en "pips" waren per instrument verwarrend: op US100 is 1000 ticks maar 10 punten, waardoor vrijwel elke trade werd afgekeurd.
- Tooltip met richtwaarden: XAUUSD 10, Nasdaq 110 (110 indexpunten, waarde van de coach).
- Reden in het "Trade niet mogelijk"-blok nu in punten, bijv. "R 46.50 > max 10 punten".
- **Let op bij updaten:** de instelling is nieuw, dus TradingView zet hem op elke chart op de standaard 10. Zet hem op de Nasdaq-charts handmatig op 110.

## 1.16.0 — 2026-11-11

### Signalen
- **Vroeg 15m-signaal ook op de 30m-chart:** een breakout op de 1e 15m-candle van een 30m-candle verscheen tot nu toe op de 15m-chart bij het sluiten van die 15m-candle, maar op de 30m-chart pas bij de 30m-close. Daardoor toonden een 15m- en een 30m-chart naast elkaar een kwartier lang verschillende signalen (bijv. US100 11-11-2026 09:15: links nog de oude short, rechts al de nieuwe long). Nu kijkt het script op de 30m-chart tijdens de lopende 30m-candle naar de 15m-candles van de rekenfeed: zodra de 2e 15m-candle begonnen is, is de 1e definitief en wordt die met dezelfde controle beoordeeld (zelfde niveaus, blokkade/doorschuiven, entry, SL, R, Range- en max-R-check). Bij de 30m-close neemt de gewone 30m-verwerking het over met hetzelfde signaal.
- Alleen live: historische 30m-candles zijn al gesloten en zien er hetzelfde uit als voorheen.

### Alerts
- Op de 30m-chart gaat de alert van zo'n vroeg 15m-signaal af bij de eerste tick na het sluiten van de 1e 15m-candle (1x per candle). Bij de 30m-close volgt voor hetzelfde signaal geen tweede alert. Staat er op een 15m- én een 30m-chart een alert, dan krijg je er twee (van elke chart één).

## 1.15.1 — 2026-11-11

### Rekenfeed
- **FTMO-symbolen met ".cash" werken nu:** op een FTMO_OANDA-chart van bijv. `US100.cash` gaf de rekenfeed "Invalid symbol: FX:US100.CASH". Het achtervoegsel `.cash` valt nu weg en de basisnaam wordt naar FXCM vertaald: `US100` → `NAS100`, `US500` → `SPX500`, `GER40` → `GER30`, `JP225` → `JPN225`, `EU50` → `EUSTX50`, `HK50` → `HKG33`. Namen die op FXCM gelijk zijn (bijv. `US30`, `UK100`, `US2000`) blijven ongewijzigd.

## 1.15.0 — 2026-11-10

### Signalen
- **Doorschuiven na "Trade niet mogelijk"** (tradeplan): binnen het signaalvenster blokkeert een vorig signaal in dezelfde richting nu alleen nog als dat een **mogelijke** trade was. Was het vorige signaal "Trade niet mogelijk", dan telt een breakout van een **verder liggend niveau** (hogere Resistance bij Long, lagere Support bij Short) direct als nieuw signaal, met eigen entry, SL, TP en Range-check. Een verspringende lijn op of terug richting het vorige niveau blijft geblokkeerd. Geldt ook voor het vroege 15m-signaal.
- Gevolg: het signaal hangt niet meer af van de waarde van *SL: lijn actief na signaal* zolang het vorige signaal niet mogelijk was. Voorbeeld XAUUSD 10-11-2026: short 17:00 "niet mogelijk" (Range 0,55R), daarna breakout van de volgende Support om 17:30, trade mogelijk. Met venster 2 werd die tweede breakout tot nu toe geblokkeerd, met venster 1 niet.

### Instellingen
- Tooltip bij *SL: lijn actief na signaal* legt de twee functies uit: zichtbaarheid van de lijnen en de blokkade na een mogelijke trade.

## 1.14.0 — 2026-11-10

### Alerts
- **Uitgebreide alerttekst:** symbool (+ rekenfeed), richting, (15m)/(30m), entry, SL, TP en "Trade mogelijk" / "Trade niet mogelijk: <reden>". TP en trade-status alleen als "Toon TP-lijn en Trade-mogelijkheid check" aanstaat.
- **Geen alert op een lopende 30m-candle:** de 30m-alert wacht nu, net als de lijnen, tot de 30m-candle ook op de chart gesloten is. Voorheen kon live op de 15m-chart (met het vroege 15m-signaal uit) al bij de close van de 1e 15m-candle een "(30m)"-alert afgaan op een nog lopende 30m-waarde.

## 1.13.0 — 2026-11-09

Wijzigingen ten opzichte van 1.11.0 (getest als 1.12.0-test t/m 1.13.0-test).

### Signalen
- **Breakout op elke 15m-candle** (nieuwe instelling "Breakout-candle", standaard "Elke 15m-candle"): sluit een 15m-candle voorbij Support/Resistance, dan is die 15m-candle de breakout-candle. Entry, SL, R, TP, de Range-check en de max-R-controle (1000 ticks) komen van die 15m-candle. "30m-candle + 1e 15m" geeft het oude gedrag plus het vroege 15m-signaal.
- **Vroeg 15m-signaal:** een breakout op de 1e 15m-candle van een 30m-candle verschijnt op de 15m-chart direct bij het sluiten van die 15m-candle (lijnen en alert). Per breakout is er maar één signaal.
- **Geen signaal vóór de close:** lijnen en signalen verschijnen pas als de breakout-candle ook op de chart zelf gesloten is (voorkwam te vroege signalen in Bar Replay met een andere chart-feed).

### Weergave
- Labels en alerts tonen **(15m)** of **(30m)**.
- **BO-marker** bij de breakout-candle ("BO (15m)" / "BO (30m)").
- Op de 15m-chart beginnen lijnen en marker bij de candle waarvan de close de breakout bepaalt.
- **Geen overlap meer** tussen het "doorbroken"-label en het flip-label, en tussen "Target bij break" en de Resistance/Support/Target-labels (samengevoegd of boven/onder de lijn).

### Flip-hulplijnen
- **Flip-lijn op de body** van de breakout-candle: 0,12 × body terug vanaf de entry (Gann box: close = 0, open = 1), volgens de uitleg van de coach. Was 0,12 × R.
- "Te ver"-lijn ongewijzigd: 0,6 × R voorbij de entry.
- De lijnen beginnen bij de flip-candle: de eerstvolgende candle na de breakout-candle.

### Standaardwaarden
- Minimaal benodigde ruimte tot het Target: **1,5R** (TP blijft 1,2R).


## [1.11.0]

### Toegevoegd
- **Flip-hulplijnen** (nieuwe groep *Flip-hulplijnen*, standaard uit). Bij een mogelijke trade staan er twee paarse stippellijnen vanaf de candle na de breakout-candle: **"Flip 0.12R"** op 0,12R terug vanaf de entry richting het level, en **"Te ver zonder flip 0.6R"** op 0,6R voorbij de entry in de trade-richting. Puur visueel: je ziet of de body van de volgende candle tijdens zijn vorming diep genoeg tegen de break in komt, en of de prijs al te ver is doorgeschoten zonder flip. Het script beslist hier niets mee. Beide afstanden en de kleur zijn instelbaar.

## [1.10.0]

### Gewijzigd
- **Break-tolerantie als percentage van het level** in plaats van in ticks. De instelling *X: aantal ticks voorbij S/R voor signaal* (10 ticks) is vervangen door *Break-tolerantie: close voorbij S/R (% van het level)*, standaard **0,01%**. Een break telt pas als de 30m-close minimaal dat percentage voorbij Resistance/Support sluit. Alleen de close telt, wicks niet. 10 ticks was op instrumenten met tick 0,01 en een hoge koers (XAUUSD, NAS100) vrijwel nul: een close die precies op de lijn sloot, gaf al een signaal. 0,01% is ca. 0,40 op XAUUSD (~4000) en ca. 2,7 punt op NAS100 (~27000), en is direct na te meten met de price range tool van TradingView. Ook doorgevoerd in `trade_lines_strategie.pine` (v1.4.0).

## [1.9.38]

### Toegevoegd
- **Target-lijn bij de break.** Naast de zwarte "doorbroken"-lijn staat nu een gestippelde lijn (rood bij Long, groen bij Short) met het label "Target Resistance/Support bij break: [prijs]". Dat is het Target zoals het op de chart stond vóór de signaal-candle, precies het target waar de Range-check mee rekent. Het Target op de chart wordt na de break opnieuw berekend en kan dan elders liggen, waardoor een negatieve Range (de close ligt al voorbij het target) niet meer te controleren was. Alleen zichtbaar als *Toon SL lijnen* aan staat, net als de doorbroken-lijn.

## [1.9.37]

### Gewijzigd
- **Trade niet mogelijk: geen SL-lijn meer.** Is de trade niet mogelijk, dan worden SL-lijn en -label niet meer getekend. De reden staat nu in een vast oranje blok op het scherm (tabel), standaard **rechtsboven**, zodat het niet meer over candles of S/R-lijnen valt. Nieuwe instelling *Positie 'Trade niet mogelijk'-blok* (rechts/midden/links, boven/midden/onder). Het blok verschijnt ook als *Toon SL lijnen* uit staat. De "doorbroken"-lijn blijft gewoon staan.

## [1.9.36]

### Opgelost
- "Invalid symbol: FX:NAS100USD" op een OANDA-chart van de US Nas 100. OANDA en FXCM gebruiken voor indices en olie andere tickernamen. De rekenfeed vertaalt die nu bij prefix `FX`: `NAS100USD` → `NAS100`, `US30USD` → `US30`, `SPX500USD` → `SPX500`, `DE30EUR`/`DE40EUR` → `GER30`, `UK100GBP` → `UK100`, `FR40EUR` → `FRA40`, `EU50EUR` → `EUSTX50`, `JP225USD` → `JPN225`, `AU200AUD` → `AUS200`, `HK33HKD` → `HKG33`, `WTICOUSD` → `USOIL`, `BCOUSD` → `UKOIL`. Andere tickers (zoals `XAUUSD` en forex-paren) blijven ongewijzigd.

## [1.9.35]

### Toegevoegd
- **Rejection candle (15m)** als extra voorwaarde in "Trade Mogelijkheid" (standaard uit, komt uit de NASDAQ-strategie). Sluit de tweede 15m-candle van de breakout-30m-candle tegen de trade-richting in (bearish bij Long, bullish bij Short) met een body van minimaal *Rejection candle: minimale tegengestelde body* ticks (standaard 50), dan is de trade niet mogelijk: geen TP-lijn, oranje SL-label met "Rejection candle 15m (x ticks >= 50)". Een doji of kleinere tegengestelde body telt niet. De check draait op de rekenfeed via een geneste `request.security_lower_tf`. De alert gaat gewoon af.

## [1.9.34]

### Opgelost
- **Wick-gratie van de Target-lijnen zat op de verkeerde candle.** Een overgang bestaat uit de pivot-candle en de reversal-candle. De gratie hoort bij de eerste candle ná die overgang, maar werd aan de reversal-candle zelf gegeven. De candle daarna werd daardoor wél gecontroleerd en kon een level onterecht ongeldig maken. Daardoor viel bijvoorbeeld op XAUUSD het level 4126.67 (pivot 29-09 06:30) af als Target Support, door de wick van de bullish candle direct na de overgang. Support schoof toen door naar dat level in plaats van 4139.41. Nu wordt de reversal-candle niet gecontroleerd, en krijgt de eerste candle erna gratie, maar alleen als hij in de respecterende richting sluit (bullish bij Support, bearish bij Resistance). Elke candle daarna telt, net als voorheen, altijd mee.

## [1.9.33]

### Gewijzigd
- De labels **"Long/Short SL"** (incl. "Trade niet mogelijk: …"), **"TP"** en **"Resistance/Support doorbroken"** staan nu vlak naast de breakout-candle. De streeplijnen eindigen waar het label begint. De instelling *SL: lengte lijn* heet nu *SL/TP/doorbroken: lengte lijn tot label* en staat standaard op 5 in plaats van 20 30m-candles.

### Verwijderd
- De groene/rode signaalpijl bij de breakout-candle.

## [1.9.32]

### Opgelost
- Op de signaal-candle wordt de SL nu **altijd** gezet, ook als die candle niet de "juiste" kleur heeft. Na een gap (dagsluiting/weekend) kan een break-candle boven Resistance sluiten en toch bearish zijn, of andersom bij Support. In 1.9.31 bleef de SL-lijn dan op de waarde van een eerder signaal staan, terwijl de Range-/R-check met de low/high van de break-candle rekende. Met *SL: trailing* aan werken daarna, net als voorheen, alleen candles van de juiste kleur de SL bij.

### Verwijderd
- De debug-instellingen **"Debug: toon eerste Support-kandidaat + reden verwerping"** en **"Debug: toon diagnosepaneel"**. De eerste werkte alleen voor Support, bouwde de geldigheidscheck in een eigen kopie na en keek sinds 1.9.31 naar de chart-feed in plaats van de rekenfeed. Het diagnosepaneel was bedoeld voor een opgelost probleem met `request.security`.

### Gewijzigd (intern, geen verschil op de chart)
- De Range-/R-check staat in één functie (`f_tradeCheck`) voor Long en Short.
- Break-lijn, SL-lijn en TP-lijn gebruiken elk één set lijn/label voor Long en Short. Er is immers maar één signaal tegelijk actief.
- Overbodige `if not na(...)`-controles rond `line.delete`/`label.delete` en dubbele deletes weggehaald.
- Verouderd commentaar ("ongewijzigd t.o.v. v1.8.2", uitleg van 1.9.0) bijgewerkt.
- Het script is van 926 naar 759 regels gegaan.

## [1.9.31]

### Toegevoegd
- Nieuwe groep **"Rekenfeed"** met *Berekeningen op andere feed dan de chart* (standaard **aan**) en *Exchange-prefix van de rekenfeed* (standaard `FX`, de prefix die TradingView voor FXCM gebruikt).
- Alle berekeningen draaien op `<prefix>:<ticker>` van de chart, bijv. `FX:XAUUSD` (FXCM) op een `FTMO_OANDA:XAUUSD`-chart. Dat zijn Resistance/Support, de Targets, de breakout-signalen, SL/TP, de Range-/R-check en de lotgrootte. De beslissing is dan op FTMO_OANDA dezelfde als op FXCM. De lijnen staan op de FXCM-prijzen.
- Komen de waarden van een andere feed, dan staat die in de labels, bijv. `Resistance (FXCM) [pivot 46 candles terug]`, `Long SL (FXCM): …` en `TP (FXCM) (1.2 R/R): …`.
- Het diagnosepaneel toont nu ook `calcTicker`.
- Aanleiding: XAUUSD op 29-09. Op FTMO_OANDA brak Resistance 4141.94 al op de 11:30-candle, met "Trade niet mogelijk: Range 0.12R". Op FXCM lag Resistance op 4146.49 en kwam de break pas op de 12:00-candle. Op beide feeds was dat dezelfde pivot, maar op FTMO_OANDA had die de rol van Target en op FXCM de rol van Resistance.
- Op de FXCM-chart zelf, of met de instelling uit, werkt alles exact als in 1.9.30.

## [1.9.30]

### Toegevoegd
- Nieuwe instelling **"Overgang over dagsluiting/weekend: level = open van de reversal-candle"** (standaard **aan**) in de groep "Support / Resistance".
- Ligt er tussen de pivot-candle en de reversal-candle een tijdsgat van meer dan één 30m-candle (dagsluiting of weekend), dan wordt het level niet de close van de pivot-candle maar de **open van de reversal-candle**, de eerste prijs na de gap. Dat geldt bij een gap up en een gap down, en voor alle vier de S/R-lijnen plus het debug-label van de Support-kandidaat. De body- en wick-checks gebruiken daarna dit level.
- Overgangen zonder tijdsgat werken exact als in 1.9.29.
- Aanleiding: op XAUUSD (28/29-09) sloot de candle van 22:30 op FTMO_OANDA op ≈4112.3, terwijl de eerste candle na de dagsluiting op ≈4121.0 opende. Die gap-up-overgang werd Target Support 4112.3 (pivot 14). Op FXCM sloot de overgang netjes aan en was het level terecht ongeldig (FALLBACK). Met de open na de gap (≈4121) wordt het level op FTMO_OANDA door latere candles doorbroken, net als op FXCM.
- Staat de instelling uit, dan werkt alles exact als in 1.9.29.

## [1.9.29]

### Gewijzigd
- De zwarte stippellijn met het label "Resistance doorbroken: …" / "Support doorbroken: …" wordt alleen nog getekend als **Toon SL lijnen** aan staat. De signaalpijl (groen omhoog / rood omlaag) blijft altijd zichtbaar.

## [1.9.28]

### Toegevoegd
- Nieuwe groep **"Lotgrootte"** met de instellingen *Toon lotgrootte in TP-label* (standaard aan), *Accountgrootte ($)* (10000), *Risico per trade (%)* (1.0), *Contractgrootte* (100, XAUUSD) en *Commissie per lot ($)* (6).
- Bij een geldige trade staat onder het TP-label nu de lotgrootte en het werkelijke risico, bijv. `Lot 0.27 · risico $98.76 (0.99%)`. Formule (zelfde als de Lotcalculator): `lot = account × risico% / (R × contractgrootte × koers-naar-USD + commissie per lot)`, naar beneden afgerond op 0.01 lot. R is de vaste R van de signaal-candle.
- Is de stop te ruim voor het ingestelde risico, dan toont het label de minimale 0.01 lot met de melding "min. lot, boven je risico!".
- Voor symbolen die niet in USD genoteerd zijn wordt via `request.currency_rate` omgerekend naar USD.

## [1.9.27]

### Toegevoegd
- Nieuwe instellingen **"Body-tolerantie voor alle latere candles"** (standaard **uit**) en **"Body-tolerantie latere candles (ticks)"** (standaard 50) in de groep "Support / Resistance".
- Staat de tolerantie aan, dan mag **elke** candle na de overgang, ongeacht kleur, met zijn body maximaal het ingestelde aantal ticks door het level gaan zonder het ongeldig te maken. Dat geldt voor alle vier de S/R-lijnen. Pas een body die verder doorgaat maakt het level ongeldig. De wick-check van de Target-lijnen is ongewijzigd. Het debug-label voor de Support-kandidaat houdt ook rekening met deze tolerantie.
- Werkt naast de bestaande "Body-tolerantie voor candle na de overgang": voor de candle direct na de reversal-candle geldt de grootste van de twee toleranties (mits bullish/bearish zoals bij die instelling).
- Aanleiding: op XAUUSD (25-09, 06:30) sloot de bearish break-candle op FTMO_OANDA een paar tienden onder het Support-level 4262.99 (pivot 21), op FXCM net erboven (4262.97 t.o.v. ~4262.6). Daardoor bleef 4262 op FXCM Support met Target Support 4250, terwijl FTMO_OANDA doorzocht naar 4250 als Support en Target Support op FALLBACK kwam. 50 ticks (0.50 op XAUUSD) dekt dat verschil met marge.
- Let op: is de tolerantie groter dan `xTicks` (standaard 10), dan kan een close tussen die twee grenzen een breakout-signaal geven terwijl het level zelf blijft staan.
- Staat de instelling uit, dan werkt alles exact als in 1.9.26.

## [1.9.26]

### Toegevoegd
- Nieuwe instellingen **"Body-tolerantie voor candle na de overgang"** (standaard **uit**) en **"Body-tolerantie (ticks)"** (standaard 50) in de groep "Support / Resistance".
- Staat de tolerantie aan, dan mag de candle **direct na** de reversal-candle met zijn body maximaal het ingestelde aantal ticks door het level gaan zonder het ongeldig te maken, **mits die candle in de respecterende richting sluit**: bullish bij Support/Target Support, bearish bij Resistance/Target Resistance. Alle andere candles, en een candle in de aanvallende richting, blijven de strikte body-check volgen.
- Geldt voor alle vier de S/R-lijnen. De wick-check van de Target-lijnen is ongewijzigd. Het debug-label voor de Support-kandidaat houdt ook rekening met de tolerantie.
- Aanleiding: op XAUUSD (16/17-09) was het Support-level 4260.04 op FXCM geldig, maar op FTMO_OANDA niet: de bullish candle na de overgang opende daar 35 ticks onder het level en sloot er ruim boven. Dat verschil is feed-ruis, geen echte doorbraak.
- Staat de instelling uit, dan werkt alles exact als in 1.9.25.

## [1.9.25]

### Gewijzigd
- De Range in de Trade-mogelijkheid-check wordt nu gemeten vanaf de **entry** (close van de signaal-candle) tot de Target-lijn: `Target Resistance − entry` (Long) resp. `entry − Target Support` (Short). Voorheen was dit de afstand tussen het (verschoven) Resistance/Support-level en de Target-lijn.
- Daarbij wordt de Target-lijn gebruikt zoals die op de chart stond **op het moment van de break** (de waarde van vóór de signaal-candle, net als de doorbroken Resistance/Support in de breakout-check). Voorheen gebruikte de check de Target-waarde zoals die op de signaal-candle zelf opnieuw werd berekend, dus al ná de break.
- Aanleiding: bij een short op XAUUSD (24-09) koos FXCM als verschoven Support een tussenliggend level op 4260 (pivot 249), slechts twee candles na het Target Support op 4253.4 (pivot 251); FTMO_OANDA koos 4271.5 (pivot 244). Daardoor gaf FXCM "Range 0.85R < 1R" en FTMO_OANDA een geldige trade, terwijl de trade op beide feeds vrij baan had van entry (~4276.3) richting het Target. Omdat de shift-logica Support/Resistance naar het level het dichtst bij het Target verschuift, kon één candle-detail vlak bij het Target de Range kunstmatig klein maken. De Support/Resistance-lijnen en de shift zelf zijn ongewijzigd; alleen de Range-check (en de "Range xR"-tekst in de labels) is aangepast.

## [1.9.24]

### Toegevoegd
- Het TP-label toont nu ook de entry (close van de signaal-candle) en R (SL-afstand in prijs), bijv. `TP (1.2 R/R): 4279.86 · Entry 4284.16 · R 3.58 · Range 1.50R`. Zo staan alle getallen die nodig zijn om de trade in een externe position sizer (bijv. MT5 Position Sizer) in te voeren direct in beeld.

## [1.9.23]

### Gewijzigd
- Default van `minRangeRR` ("Minimaal benodigde R/R-ruimte in de Range") verlaagd van **1.5** naar **1.0**. De trades liggen rond een TP van 1.2R, dus 1.5R ruimte eisen was strenger dan nodig; de Range hoeft slechts ongeveer 1R te bevatten. Het voorbeeld uit v1.9.22 (FTMO_OANDA 1.46R, FXCM 1.50R) is daarmee op beide brokers een geldige trade.
- Let op: heb je `minRangeRR` op de chart ooit handmatig aangepast, dan blijft die eigen waarde staan; zet hem dan zelf op 1.0 (of klik "Reset settings").

## [1.9.22]

### Toegevoegd
- De Range in de Trade-mogelijkheid-check wordt nu ook uitgedrukt in R (Range ÷ R, naar beneden afgerond op 2 decimalen) en altijd getoond:
  - Trade mogelijk: TP-label toont nu `TP (1.2 R/R): 4279.86 · Range 1.62R`.
  - Trade niet mogelijk: reden toont nu `Range 1.46R < 1.5R (5.57 < 5.70)` in plaats van alleen de prijsafstanden.
- Aanleiding: op FTMO_OANDA faalde een short-trade net (Range 5.57 < 5.70 benodigd), terwijl dezelfde trade op FXCM wél geldig was doordat close/high van de signaal-candle iets afweken (R 3.80 vs 3.58). Omdat de 1.5R-grens een marge is boven de ~1.2R TP en geen harde eis, maakt het tonen van de Range in R zulke grensgevallen direct herkenbaar, op beide brokers.

## [1.9.21]

### Opgelost
- De SL-lijn begon nog steeds bij `calcBarTime` (de meest recent gesloten 30m-candle op het moment van tekenen) in plaats van bij de signaal-candle. Bij elke nieuwe candle binnen het signaalvenster werd de lijn dus opnieuw getekend met een later startpunt, terwijl de TP-lijn sinds v1.9.18/1.9.20 wel al vanaf `calcBreakTime` (de signaal-candle) begint. Hierdoor leken SL en TP niet bij dezelfde candle te beginnen. De SL-lijn start nu ook vanaf `calcBreakTime`, net als de TP-lijn en de break-lijn.

## [1.9.20]

### Toegevoegd
- Nieuwe instelling `trailSL` ("SL: trailing (bijwerken bij elke nieuwe candle in het venster)", groep "Stop Loss lijnen"), **default uit**. Voorheen werd de getoonde SL-lijn altijd bijgewerkt bij elke nieuwe candle van de juiste kleur binnen het signaalvenster (trailing gedrag), wat tijdens een sterke beweging kon overkomen als "verspringen" naar een andere candle. Met `trailSL = false` (default) wordt de SL, net als de TP-lijn, vastgezet op de signaal-candle zelf en blijft hij daarna ongewijzigd; met `trailSL = true` blijft het oude trailing-gedrag beschikbaar voor wie dat wil gebruiken.

## [1.9.19]

### Opgelost
- `bullishBreakNow`/`bearishBreakNow` konden een tweede keer afvuren terwijl het vorige signaal in dezelfde richting nog actief was (binnen `slSignalWindow`), puur omdat Support/Resistance van candle op candle flink kan verspringen na een sterke beweging (het dichtstbijzijnde nog-niet-gebroken level verandert). Omdat de doorbraak-drempel (`bullishLevel`/`bearishLevel`) is afgeleid van deze steeds herberekende prevResistance/prevSupport, kon zo'n verschuiving een spurious tweede breakout veroorzaken - met een compleet nieuwe (vaak veel grotere) R, die dan de trade alsnog blokkeerde terwijl het eigenlijk om dezelfde, al gesignaleerde doorbraak ging.
- Een nieuwe breakout telt nu alleen als er nog geen actief signaal in dezelfde richting loopt (`not wasLongActive` / `not wasShortActive`, gebaseerd op de originele `lastLongBar`/`lastShortBar` van vóór deze candle). Het eerste signaal (met de bijbehorende, correcte R) blijft zo leidend zolang het venster loopt.

## [1.9.18]

### Gewijzigd
- `excludeReversalCandle` staat nu standaard op `true` in plaats van `false`. Zonder deze instelling telt de body van de candle die een bullish/bearish-overgang zelf afrondt mee in de invalidatie-check van die overgang; omdat de open van die candle nagenoeg gelijk is aan de close van de vorige candle (het candidate-niveau zelf), kan een verschil van een fractie van een tick tussen broker-feeds bepalen of de overgang wel of niet geldig blijft. Dit verklaarde waarom Resistance/Support bij dezelfde candle-patronen op de ene broker (bijv. FTMO) wél overgeslagen werden en op een andere broker niet. Met `excludeReversalCandle = true` telt alleen de candle zelf niet meer mee voor zijn eigen invalidatie; latere candles kunnen het level nog steeds legitiem doorbreken.
- De TP-lijn vereist nu ook `showSL` ("Toon SL lijnen"), naast de bestaande `showTradeCheck`-instelling. Voorheen bleef de TP-lijn zichtbaar wanneer alleen de SL-lijnen werden uitgezet, terwijl de TP juist is afgeleid van de SL/R-berekening. De losse "Trade niet mogelijk"-label die voorheen verscheen wanneer showSL uitstond, is daarmee ook vervallen (die informatie stond toch al op de SL-lijn zelf wanneer showSL aanstaat).

## [1.9.17]

### Toegevoegd
- Versienummer staat nu bovenaan het Inputs-tabblad van de instellingen (groep "Info"), zodat de actieve versie direct zichtbaar is zonder in de code te hoeven kijken.

## [1.9.16]

### Opgelost
- `f_autoTargetResistance`/`f_autoTargetSupport` eisten ten onrechte wick-validiteit voordat een tussenliggend level als shift-level (het nieuwe Resistance/Support) mocht gelden. Resistance/Support zelf (`f_autoResistance`/`f_autoSupport`) hebben nooit een wick-check gehad - ze mogen best door latere candles met een wick geraakt worden. Hierdoor werd een geldig tussenliggend level soms volledig genegeerd (leek "overgeslagen") puur omdat een lateretere candle het al eens met een wick had aangeraakt.
- De wick-check (`f_wickValidAboveLevel`/`f_wickValidBelowLevel`) geldt nu alleen nog voor het uiteindelijke Target-level zelf (dat moet nog "schoon"/ongeraakt zijn om als geldig doel te tellen); het shift-level (bodyValid, maar niet ver genoeg of met wick geraakt) hoeft dat niet meer te zijn.

## [1.9.15]

### Gewijzigd
- Aanpak voor Support/Resistance vs. Target-lijnen herzien naar een duidelijker tweestaps-model:
  1. Bepaal eerst Resistance/Support zoals voorheen (eerste geldige pivot-level, `f_autoResistance`/`f_autoSupport` - de "keten"-wijziging uit v1.9.14 is hierop teruggedraaid).
  2. Zoek op basis daarvan het EERSTE geldige (bodyValid + wick-valid) Target-level dat ver genoeg ligt (`minTargetDistance`) - dat Target-level ligt vast.
- Tijdens die Target-zoektocht wordt nu ook het laatste geldige (bodyValid + wick-valid) level bijgehouden dat wél gevonden werd maar niet ver genoeg lag (dus tussen Resistance/Support en het Target in). Bestaat zo'n tussenliggend level, dan verschuift Resistance/Support daar naartoe; bestaat het niet, dan blijven Resistance/Support en Target ongewijzigd.
- `f_autoTargetResistance`/`f_autoTargetSupport` geven nu 4 waarden terug (`[level, barsBack, shiftLevel, shiftBarsBack]`) in plaats van 2.

## [1.9.14]

### Gewijzigd
- Support/Resistance en de bijbehorende Target-lijnen gebruiken nu allemaal dezelfde keten-logica: vanaf de huidige candle wordt door opeenvolgende geldige (bodyValid + wick-valid) pivot-levels gelopen, waarbij het level steeds wordt bijgewerkt naar het diepste/verste nog geldige level; zodra een level ONGELDIG blijkt (al eerder met een wick geraakt), stopt de zoektocht en wordt het laatste nog geldige level gebruikt.
- Voor de Target-lijnen (`f_autoTargetResistance`/`f_autoTargetSupport`) geldt dit met een extra afstandsfilter (`minTargetDistance`): levels die niet ver genoeg van Resistance/Support liggen tellen niet mee voor de keten (ze worden overgeslagen zonder de keten te breken), maar zodra een level dat wél ver genoeg ligt ongeldig blijkt, stopt de zoektocht daar. Hierdoor kan de Target-lijn wel degelijk dieper liggen dan het punt waar de Resistance/Support-keten zelf al eerder afbrak.
- De wick-validatiefuncties zijn hernoemd naar `f_wickValidAboveLevel`/`f_wickValidBelowLevel` omdat ze nu door zowel Resistance/Support als de Target-lijnen gebruikt worden (was `f_targetResistanceWickValid`/`f_targetSupportWickValid`).

## [1.9.13]

### Opgelost
- `f_autoTargetResistance`/`f_autoTargetSupport` sloegen geldige pivot-levels over: zodra een gevonden pivot niet ver genoeg lag (`minTargetDistance`), zocht de functie gewoon door naar een verder gelegen pivot, waardoor er tussenliggende geldige levels tussen Support/Resistance en de bijbehorende Target-lijn onopgemerkt bleven liggen.
- De zoektocht stopt nu op het EERSTE geldige pivot-level (zelfde body-top/bottom- en wick-validatie als voorheen), ongeacht de afstand. De `minDistance`-instelling wordt pas achteraf gebruikt om te bepalen of dat gevonden level bruikbaar is als target; is het te dichtbij, dan valt de target terug op de bestaande ticks-fallback in plaats van door te zoeken naar een level verderop.

## [1.9.12]

### Opgelost
- Target Resistance/Target Support werden ten onrechte niet ongeldig verklaard wanneer een reeks candles van dezelfde kleur na de bearish/bullish-overgang het target-level met een wick raakte: de gratieperiode bleef actief zolang de candles van gelijke kleur bleven, waardoor bijvoorbeeld de 2e candle nog steeds vrijuit ging. Nu geldt de gratie uitsluitend voor de allereerste candle na de overgang; elke candle daarna (ongeacht kleur) maakt het target level meteen ongeldig ("uitgenomen") zodra de wick het raakt.

## [1.9.11]

### Gewijzigd
- Instelling "Lijnen bevriezen zodra een geldige trade ontstaat" verplaatst naar een eigen groep "Freeze" bovenaan het Inputs-tabblad (was onderaan de groep "Trade Mogelijkheid"), zodat hij zonder scrollen als eerste item in de instellingen te vinden is.

## [1.9.10]

### Opgelost
- Bug uit v1.9.9: het aanvinken van "Lijnen bevriezen zodra een geldige trade ontstaat" liet alle lijnen (inclusief Resistance/Support) direct verdwijnen. Oorzaak: het aanpassen van een input laat Pine Script het hele script herberekenen vanaf de allereerste candle in de geschiedenis; `linesFrozen` werd daardoor al bevroren bij de EERSTE geldige trade die ooit ergens diep in de geschiedenis voorkwam (ruim voor het huidige chart-venster) en bleef daarna voorgoed bevroren, waardoor er nooit meer iets bijgewerkt werd tot aan de huidige candle.
- `linesFrozen` mag nu alleen nog op `true` gezet worden op de actuele/laatste bar (`barstate.islast`), niet tijdens het doorrekenen van de historische data. Hierdoor bevriest de instelling pas echt op het moment dat er nú (of vanaf nu) een geldige trade actief is, precies zoals bedoeld.

## [1.9.9]

### Toegevoegd
- Instelling **"Lijnen bevriezen zodra een geldige trade ontstaat"** (groep "Trade Mogelijkheid", standaard uit). Staat deze aan, dan blijven zodra er een geldige LONG/SHORT-trade ontstaat (`calcLongTradeOk`/`calcShortTradeOk`) ALLE lijnen en labels (Resistance/Support, Target-lijnen, break-lijn, SL-lijn en TP-lijn) precies staan zoals ze op dat moment zijn - er wordt niet meer bijgewerkt, ook niet bij volgende 30m-candles of nieuwe signalen. De bevriezing wordt pas weer opgeheven door de instelling handmatig uit en weer aan te zetten ("resetten"), waarna de eerstvolgende geldige trade opnieuw bevriest. Staat de instelling uit, dan blijft alles werken zoals voorheen (lijnen worden elke 30m-candle bijgewerkt).
- Geïmplementeerd via een nieuwe `effectiveNewData`-variabele (= `newData and not linesFrozen`) die overal de bestaande `newData`-check vervangt in de teken-blokken; de bevriezing zelf wordt pas gezet nadat de lijnen van de geldige trade zelf nog normaal getekend zijn, zodat die trade wel zichtbaar wordt.

## [1.9.8]

### Gewijzigd
- "Trade niet mogelijk"-label samengevoegd met de SL-label in plaats van als los label getoond: zolang de SL-lijn zichtbaar is (`showSL` aan), toont het SL-label zelf de reden ("Long/Short SL: ... \nTrade niet mogelijk: ...") in de oranje kleur, in plaats van een apart label dat elders op het chart met de Support/Resistance-lijnen kon overlappen. Het losse "Trade niet mogelijk"-label blijft alleen bestaan als fallback wanneer `showSL` uitstaat.

## [1.9.7]

### Gewijzigd
- "Trade niet mogelijk"-label verplaatst van de signaalcandle (`calcBreakTime`) naar de rechterrand van de chart (`calcRightEdgeTime`), in dezelfde `label.style_label_left`-stijl als de SL/TP-labels. Voorheen stond het label bovenop de breakout-candle en overlapte het met de SL-lijn/label; nu staat het als aparte rij aan de rechterkant, net als de andere samenvattende labels.

## [1.9.6]

### Gewijzigd
- "Trade niet mogelijk"-label beter leesbaar gemaakt: tekstkleur van wit naar zwart (veel hoger contrast op de oranje achtergrond) en tekstgrootte van `size.small` naar `size.normal`.

## [1.9.5]

### Opgelost
- Eindelijk de daadwerkelijke oorzaak van "geen enkele lijn" gevonden via het diagnosepaneel: op een ondersteund timeframe (30m) waren `calcBarTime`/`calcResistance`/`calcSupport` (afkomstig uit `request.security()`) wél gewoon gevuld, maar `lastDrawnBarTime` bleef voor altijd `na` staan, zodat `newData` nooit `true` werd. Oorzaak: `calcBarTime != lastDrawnBarTime` is onbetrouwbaar zolang `lastDrawnBarTime` nog `na` is - Pine's `==`/`!=`-operatoren gedragen zich niet zoals verwacht met een `na`-operand (de documentatie waarschuwt hier expliciet voor: gebruik `na()` i.p.v. `==`/`!=`). Hierdoor kon `newData` nooit voor de allereerste keer `true` worden: een permanente "kip-en-ei"-deadlock, aanwezig sinds de introductie van dit `newData`/`lastDrawnBarTime`-patroon in v1.9.0.
- Dezelfde fout zat ook in de alert-conditie (`calcBreakTime != lastAlertedBreakTime`).
- Beide condities expliciet gemaakt met `na(...) or ...`, bijvoorbeeld: `newData = isSupportedTF and not na(calcBarTime) and (na(lastDrawnBarTime) or calcBarTime != lastDrawnBarTime)`.

### Toegevoegd
- Instelling **"Debug: toon diagnosepaneel (calc*/newData-waarden)"** (groep "Support / Resistance", standaard uit) - het tijdelijke gele paneel uit v1.9.4 blijft in de code zitten, maar staat nu standaard uit en is met één vinkje weer aan te zetten mocht dat nog eens nodig zijn.

## [1.9.4] (diagnose-build)

### Toegevoegd
- Tijdelijk geel diagnosepaneel rechtsboven in de chart (via `table.new`), dat op elke realtime update `isSupportedTF`, `timeframe.period`, `calcBarTime`, `calcResistance`, `calcSupport`, `newData`, `lastDrawnBarTime` en `bar_index` toont. Ook na de v1.9.3-fix (tuple i.p.v. Calc30-object) werden nog steeds geen lijnen getekend, zonder foutmelding - dit paneel moet aantonen of `calc*` uit `request.security()` echt gevuld wordt en of `newData` ooit `true` wordt, zodat de volgende fix op feiten i.p.v. giswerk gebaseerd kan worden. Wordt verwijderd zodra het onderliggende probleem gevonden is.

## [1.9.3]

### Opgelost
- Nog steeds geen enkele lijn/label zichtbaar, ook niet meer nadat 1.9.2 de `max_bars_back(time, 500)` had toegevoegd - en zonder foutmelding in de legenda (de losstaande debug-functionaliteit op de 30m-chart, die buiten `request.security()` om draait, werkte wél gewoon). Dit wijst erop dat het `Calc30`-object dat via `request.security()` werd opgehaald in de praktijk niet betrouwbaar gevuld werd (alle velden bleven op hun startwaarde `na` staan), ondanks dat `request.security()` in theorie objecten van een user-defined type ondersteunt.
- `f_calc30m()` en de `request.security()`-aanroep geven/ontvangen de berekende waarden nu als gewone TUPLE van 35 simpele waarden (float/int/bool/string) in plaats van als `Calc30`-object. Dit is de vorm die `request.security()` al sinds jaar en dag zonder twijfel ondersteunt. Alle `calc.veldnaam`-verwijzingen zijn hernoemd naar losse `calcVeldnaam`-variabelen; het `type Calc30` is verwijderd.

## [1.9.2]

### Opgelost
- Er werd helemaal geen enkele lijn/label meer getekend. Oorzaak: `rPivotTime`/`sPivotTime`/`trPivotTime`/`tsPivotTime` worden sinds v1.9.0 berekend via `time[rBarsBack]` (dynamische offset, tot 450 candles terug), maar alleen voor `open`/`close`/`high`/`low` was een `max_bars_back(..., 500)` gedeclareerd - niet voor `time`. Zonder die declaratie kon Pine de benodigde historische buffer voor `time` niet bepalen, bleven de pivot-tijden op `na` staan zodra de pivot verder dan de (te kleine) standaardbuffer terugligt, en crashte het script op `line.new()` met een `na` x1-coördinaat - waardoor er niets meer getekend werd. Opgelost door ook `max_bars_back(time, 500)` toe te voegen.

## [1.9.1]

### Opgelost
- Compile-error "Cannot assign a value of the 'simple na' type ... The variable is declared with the 'const bool' type" bij `rFallback`/`sFallback`/`trFallback`/`tsFallback`/`slSide`/`breakSide` in `f_calc30m()`. Oorzaak: bij `var bool x = na` legt de Pine-compiler het qualifier van `x` vast op `const`, waardoor een latere `:=` met een series/simple bool-waarde niet meer is toegestaan. Opgelost door de expliciete `bool`-type-annotatie te vervangen door de typecast-vorm (`var x = bool(na)`), zodat het qualifier vrij kan meegroeien.

## [1.9.0]

### Gewijzigd
- Alle berekeningen (Support/Resistance, Targets, LONG/SHORT-signalen, SL, TP + Range-check) draaien nu ALTIJD op het 30-minuten timeframe, ongeacht op welk timeframe de chart zelf staat. Dit gebeurt via `request.security()`, waarbij het volledige berekeningsresultaat als één user-defined type (`Calc30`) wordt opgehaald.
- De indicator ondersteunt voortaan uitsluitend de timeframes 30m en 15m; op elk ander timeframe verschijnt een waarschuwingslabel en wordt er niets getekend.
- Lijnen/labels worden getekend met tijd-gebaseerde coördinaten (`xloc.bar_time` i.p.v. `xloc.bar_index`), zodat ze exact hetzelfde prijsniveau tonen op zowel de 30m- als de 15m-chart.
- Belangrijk gevolg: de lijnen/labels worden bijgewerkt op het moment dat een 30-minuten candle sluit - ook als de 15m-chart op dat moment bekeken wordt. Ze volgen dus de 30m-klok, niet de 15m-klok.
- De debug-instelling "Debug: toon eerste Support-kandidaat + reden verwerping" blijft, zoals voorheen, alleen werkzaam op de native 30m-chart (bar_index-gebaseerd, buiten `request.security` om).

## [1.8.2]

### Gewijzigd
- Default van **"Max bars terugzoeken"** (`maxScanBars`, groep "Support / Resistance") gewijzigd van 250 naar **450**. Op XAUUSD werd anders niet ver genoeg teruggezocht naar een geldige Target Support/Resistance-pivot, waardoor die te vaak op de (te kleine) fallback-afstand terugviel - zie eerdere test met Range 3.00 - en de Range-check in "Trade Mogelijkheid" onterecht bijna altijd faalde.

## [1.8.1]

### Gewijzigd
- De break-lijn (Resistance/Support-doorbraakniveau, zwart/dashed) loopt nu onbeperkt door naar links (`extend.left`) in plaats van pas te beginnen bij de signaal-candle, zodat het niveau makkelijk te herleiden is naar de candles ervoor. De marge naar rechts (`lineLen` bars) blijft ongewijzigd - de lijn loopt dus niet oneindig door naar rechts.

## [1.8.0]

### Toegevoegd
- De break-lijn (het zwarte stippellijntje op het niveau van de doorbraak zelf) heeft nu een label met het exacte doorbroken niveau, plus of het om **Resistance** (bij LONG) of **Support** (bij SHORT) ging - bv. "Support doorbroken: 4429.10".
- Reden: het signaal wordt getoetst tegen Resistance/Support zoals die golden VOORDAT de candle sloot (`prevResistance`/`prevSupport`). Zodra de candle die lijn doorbreekt, wordt die lijn zelf ongeldig en herberekent het script Resistance/Support naar het eerstvolgende geldige (verder terugliggende) niveau - dat is de lijn die je ná het signaal op de chart ziet. Zonder label was het gebroken niveau zelf nergens meer af te lezen, waardoor het leek alsof een signaal niet bij een "echte" doorbraak van de zichtbare S/R-lijn hoorde. Met dit label is elk signaal achteraf direct te verifiëren.
- Break-labels volgen dezelfde levenscyclus als de break-lijnen zelf (signaalvenster `slSignalWindow`, max. 1 tegelijk zichtbaar per richting).

## [1.7.0]

### Toegevoegd
- Extra geldigheidsvoorwaarde bij de "Trade Mogelijkheid"-check (naast de Range-check): R (het verschil tussen de close van de signaal-candle en de SL-lijn) mag, uitgedrukt in ticks, niet groter zijn dan een instelbaar maximum (`maxRTicks`, standaard **1000 ticks**). Is R te groot, dan is de trade ook ongeldig, los van of de Range wel voldoende ruimte biedt.
- Nieuwe instelling **"Maximaal toegestane R (ticks)"** (groep "Trade Mogelijkheid", default 1000).
- Het "Trade niet mogelijk"-label toont nu per reden een eigen regel: als zowel de Range te klein is als R te groot, staan beide meldingen onder elkaar in hetzelfde label.

## [1.6.0]

### Toegevoegd
- Nieuwe sectie **"Trade Mogelijkheid"**: bij een LONG/SHORT-signaal wordt automatisch een Take Profit (TP) berekend op basis van een instelbare Risk/Reward-ratio (standaard 1.2). `R` = het verschil tussen de close van de signaal-candle en de waarde van de bijbehorende SL-lijn (Long: `low - x ticks`, Short: `high + x ticks`) - dezelfde formule als de bestaande Long/Short SL.
- Extra haalbaarheidscheck: de beschikbare Range (Resistance -> Target Resistance bij Long, Support -> Target Support bij Short) moet minimaal een instelbare R/R-ruimte (standaard 1.5 x R) kunnen bevatten. Is die ruimte er niet, dan wordt geen TP-lijn getekend maar verschijnt in plaats daarvan een **"Trade niet mogelijk"**-label, met de gemeten Range en de benodigde afstand erbij.
- Nieuwe instellingen (groep "Trade Mogelijkheid"): aan/uit-schakelaar, TP Risk/Reward-ratio, minimaal benodigde R/R-ruimte in de Range, kleur TP-lijn, kleur "Trade niet mogelijk"-label.
- TP-lijn/labels volgen hetzelfde signaalvenster (`slSignalWindow`) en dezelfde exclusiviteitslogica (max. 1 tegelijk zichtbaar, nieuw signaal verwijdert meteen het vorige) als de bestaande SL-lijnen en break-lijn.

## [1.5.0]

### Toegevoegd
- Nieuwe (uit) instelling **"Support/Resistance: reversal-candle uitsluiten van eigen invalidatie"** (groep "Support / Resistance"). Dit is de fix die eerder werd getest in het losse `trade_lines_experimental.pine`-bestand, nu ingebouwd in `trade_lines.pine` zelf als schakelbare optie - dat experimentele bestand is hiermee overbodig geworden.
- Achtergrond: in `f_autoResistance`, `f_autoSupport`, `f_autoTargetResistance` en `f_autoTargetSupport` telde de reversal-candle die een overgang bevestigt standaard ook mee in de check die bepaalt of het niveau nadien is doorbroken - waardoor die candle, bij een gap t.o.v. de pivot-candle, zijn eigen pivot kon afkeuren. Op sommige databronnen (waargenomen op Pepperstone, gaps van 35-41 ticks) zorgde dit voor onterechte FALLBACK-uitkomsten bij Support/Target Support, ook al was er een overduidelijke pivot.
- Met de instelling AAN telt de reversal-candle niet meer mee voor de geldigheid van zijn eigen pivot (wel gewoon voor het beoordelen van oudere kandidaten verderop in de terugzoek-lus). De debug-toggle (`debugSupportPivot`) houdt hier ook rekening mee.
- Standaard UIT, zodat het gedrag exact hetzelfde blijft als voorheen (o.a. voor de FXCM-feed, waar dit al goed werkte) totdat je 'm zelf aanzet.

## [1.4.1]

### Opgelost
- Tekstkleur van de debug-labels was oranje op een (semi-transparante) oranje achtergrond en dus slecht leesbaar. Tekst staat nu in zwart, en het lettertype is een maatje groter (`size.small` i.p.v. `size.tiny`).

## [1.4.0]

### Toegevoegd
- Nieuwe (uit) instelling **"Debug: toon eerste Support-kandidaat + reden verwerping"** (groep "Support / Resistance"), voor het vergelijken van Support-detectie tussen verschillende databronnen/brokers.
- Zoekt onafhankelijk van de normale Support-logica de meest recente bearish->bullish overgang op en toont een oranje label op die kandidaat-candle, met `[GELDIG]` of `[VERWORPEN]`.
- Bij een verworpen kandidaat: een tweede oranje label op de eerste latere candle die met zijn body het kandidaat-niveau doorbreekt/raakt - dat is de candle die de kandidaat ongeldig maakt.
- Bedoeld als tijdelijk diagnosemiddel: door dezelfde instellingen op twee chart-databronnen (bv. Pepperstone vs. FXCM) te vergelijken, is te zien of ze dezelfde kandidaat-candle vinden en of dezelfde candle 'm afkeurt - zo niet, dan zit het verschil in de onderliggende koersdata van die bron, niet in de scriptlogica.

## [1.3.0]

### Toegevoegd
- Het LONG/SHORT-signaallabel zelf verdwijnt nu ook weer na `slSignalWindow` candles - hetzelfde signaalvenster als de SL-lijnen en de break-lijn al gebruikten. Zolang de eerstvolgende LONG of SHORT binnen dat venster valt, wordt het label meteen vervangen zoals voorheen; anders wordt het na het verlopen venster verwijderd.

## [1.2.1]

### Opgelost
- Break-lijn was niet exclusief: als binnen elkaars signaalvenster zowel een LONG- als een SHORT-signaal optrad, stonden beide break-lijnen tegelijk op het scherm. Nu geldt, net als bij de SL-lijnen, dat een nieuw signaal de break-lijn van de andere richting meteen verwijdert - maximaal 1 break-lijn zichtbaar.

## [1.2.0]

### Toegevoegd
- Lijnstukje op het niveau van de break zelf (Resistance/Support + x ticks), zwart, 1px, dashed - even lang als de SL-lijnen (`lineLen`). Verschijnt bij een LONG- resp. SHORT-signaal op het exacte niveau waar de doorbraak plaatsvond.
- Deze break-lijn wordt verwijderd volgens hetzelfde signaalvenster (`slSignalWindow`) als de SL-lijnen.

## [1.1.0]

### Toegevoegd
- Nieuwe setting **"SL: lijn actief na signaal (aantal candles)"** (groep "Stop Loss lijnen", default 5).
- De Long/Short SL-lijn wordt nu alleen getekend/getoond als: "Toon SL lijnen" aan staat, de candle bullish/bearish is, ÉN er binnen het ingestelde aantal candles een LONG- resp. SHORT-signaal is geweest (de signaal-candle zelf telt als candle 1 van het venster).
- Als het signaalvenster verloopt terwijl er geen nieuwe bullish/bearish candle is (bv. tijdens een reeks doji's), wordt de SL-lijn alsnog verwijderd.

### Gewijzigd
- Interne codevolgorde: het Support/Resistance- en signaalblok wordt nu vóór het SL-blok berekend, omdat de SL-lijn het LONG/SHORT-signaal van dezelfde candle nodig heeft. Geen functionele wijziging voor S/R of de signalen zelf.

## [1.0.0]

### Toegevoegd
- Eerste samengevoegde versie: `sl_lines.pine` (Stop Loss lijnen) en `sr_lines.pine` (Support/Resistance, Targets en breakout-signalen) samengevoegd tot één indicator, `trade_lines.pine`.
- `max_lines_count`/`max_labels_count` opgehoogd naar 30 zodat alle lijnen/labels van beide onderdelen tegelijk kunnen bestaan.
- Functionaliteit en instellingen van beide originele scripts ongewijzigd overgenomen.
