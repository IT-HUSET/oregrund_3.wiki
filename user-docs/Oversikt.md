# Översikt

## Vad appen gör

Appen tar ett verkligt konstruktionsunderlag för ett husprojekt (en export ur Lindbäcks
konstruktionsverktyg Vertex BD, filen `components.xml`) och automatiserar vägen fram till ett
granskningsbart inköpsunderlag:

1. **Läser in** alla regelbitar (dimension, längd, hållfasthetsklass, modul, funktion) som
   projektet faktiskt behöver — ingen manuell mängdning.
2. **Grupperar och matchar** behovet mot verkliga handelslängder från Svenskt Trä
   (1800–5400 mm, 300 mm-steg) — samma längder du faktiskt kan beställa.
3. **Kapoptimerar**: räknar ut hur få handelslängder som täcker behovet med minst spill,
   inklusive sågklingans snittbredd (kerf) och skarvning av bitar som är längre än den längsta
   handelslängden.
4. Visar allt som ett **granskningsbart inköpsunderlag** med spillrapport, exporterbart som CSV.
5. Ska (när den delen är klar, se [3D-spårbarhet](3D-sparbarhet)) låta dig klicka på en rad och
   se exakt vilken balk det är i 3D-modellen.

## Vem är det till för?

| Roll | Vad du gör i appen | Vad du får ut |
|---|---|---|
| **Konstruktör** | Bläddra i materialbehovet, jämför mot 3D-modellen | Lita på underlaget utan manuell dubbelkontroll |
| **Inköpare** | Läs inköpsunderlaget, exportera CSV för beställning | Rätt volymer och handelslängder, snabbare orderläggning |
| **Kapoperatör** | Läs kaplistan per handelslängd | Exakt, spilloptimerad kaplista att såga efter |

## Vad appen INTE gör

- Skickar ingen bindande beställning till leverantör — du får ett underlag att granska och
  beställa från manuellt.
- Tolkar inga ritningar eller CAD-bilder — indata är redan strukturerad
  (`components.xml`).
- Ändrar aldrig konstruktionsunderlaget eller 3D-modellen — de läses bara.
- Visar riktiga priser, artikelnummer eller leveranstider — dessa är **mockade** (påhittade men
  rimliga). Handelslängderna i sig är däremot riktig branschdata.
- Kontrollerar inte om en skarv (se
  [Kapoptimering & inköpsunderlag](Kapoptimering-och-inkopsunderlag)) hamnar på ett
  konstruktionsmässigt tillåtet ställe — skarvade rader flaggas alltid för manuell
  konstruktörsgranskning.

Se [Begränsningar & vanliga frågor](Begransningar-och-vanliga-fragor) för mer.

## Så hänger vyerna ihop

Appen har tre flikar överst, i den ordning du normalt använder dem:

**Materialbehov → Artikelmatchning → Inköpsunderlag**

Under flikarna finns en **3D-vy**, som ska highlighta det du klickar på i inköpsunderlaget.

Se respektive sida för detaljer om varje flik.
