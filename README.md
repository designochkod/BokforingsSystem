# Bokföring System
En webbaserad kalkyl för att uppskatta kassaflöde, personalkostnader och skattereserver när du planerar att starta företag. Ange företagets intäkter, kostnader och personal för att se en månadsvis prognos och en summering per år.

![GUI av bokföringssytem](bokforing1.png)
![GUI av bokföringssytem](bokforing2.png)
![GUI av bokföringssytem](bokforing3.png)

## Funktioner

- Stöd för aktiebolag, enskild näringsverksamhet och handelsbolag/kommanditbolag.
- Prognos för försäljning med valfri månatlig tillväxt.
- Personalroller med antal personer, bruttolön och startmånad.
- Inställningar för arbetsgivaravgifter, pension/försäkring och semesterkostnad.
- Beräkning av uppskattad moms, skattereserv och kassaflöde.
- Hantering av fasta och rörliga kostnader, startkostnad, buffert, kundernas betalningsfördröjning och ägaruttag.
- Månadsvis prognos och årsvis summering.
- Automatisk lagring i webbläsaren.
- Export och import av kalkylens inställningar som JSON.

## Kom igång
Projektet använder HTML, CSS och vanlig JavaScript och kräver ingen byggprocess eller externa paket.

1. Spara sidans HTML och JavaScript i en HTML-fil, till exempel `index.html`. Om CSS-koden ligger i en separat fil, placera den enligt länkningen i HTML-filen.
2. Öppna `index.html` i en modern webbläsare.

Om projektet har fler filer än den inklistrade HTML- och JavaScript-koden, behåll deras befintliga struktur och länkar när du lägger till README-filen.

## Användning
1. Välj företagsform och fyll i startkapital, prognoslängd och försäljning.
2. Ange skatte-, moms- och kostnadsantaganden.
3. Lägg till eller ta bort personalroller och ange när de börjar.
4. Granska sammanfattningen, kassaflödet och tabellerna för månads- och årsprognos.
5. Exportera kalkylen som JSON för att spara eller flytta inställningarna. Använd importfunktionen för att läsa in en tidigare exporterad fil.

Ändringar sparas automatiskt lokalt i webbläsaren. Knappen **Återställ** raderar de lokalt sparade uppgifterna och laddar om kalkylen med standardvärden.

## Beräkningsantaganden
Kalkylen är en förenklad uppskattning, inte en fullständig bokförings- eller skatteberäkning.

- Prognosen omfattar högst 60 månader.
- Skattereserven beräknas på positivt månadsresultat enligt angivna procentsatser. För enskild näringsverksamhet och handelsbolag används användarens antaganden för inkomstskatt och sociala avgifter.
- Handelsbolagets överskott visas som lika fördelat mellan delägarna i skatteförklaringen; själva skatteantagandet anges som en sammanlagd procentsats.
- Personalkostnaden beräknas från bruttolön med angivna påslag för arbetsgivaravgifter, pension/försäkring och semesterkostnad.
- Momsflödet antar samma momssats på försäljning och inköp. Ingående moms beräknas på de fasta och rörliga kostnaderna, justerat med angiven avdragsgill andel.
- Kundbetalningsfördröjningen påverkar när försäljningsintäkter tas emot i kassaflödet.
- Ägaruttag påverkar kassan men räknas inte som lönekostnad. I den här kalkylen används ägaruttag för enskild näringsverksamhet och handelsbolag.
- Individuell och progressiv beskattning, grundavdrag, individuella avdrag, utdelning och andra särskilda skatteregler beräknas inte.

Kontrollera antaganden och resultat mot aktuella regler och din egen situation innan du fattar beslut. Detta är inte finansiell rådgivning.
