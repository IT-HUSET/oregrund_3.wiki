# Begränsningar & vanliga frågor

## Detta är en demoprototyp, inte ett produktionssystem

Appen bygger på riktig konstruktionsdata och riktiga handelslängder, men flera delar är
medvetet förenklade eller mockade för att kunna byggas på kort tid. Nedan listas det viktigaste
att känna till innan du agerar på ett underlag från appen.

## Vad är riktigt och vad är mockat?

| Data | Status |
|---|---|
| Materialbehov (tvärsnitt, längd, klass, modul) | **Riktigt** — läst direkt ur konstruktionsunderlaget. |
| Handelslängder (1800–5400 mm) | **Riktigt** — Svenskt Träs verkliga standardlängder. |
| Kerf (sågklingans snittbredd, 3 mm) | Ett rimligt, satt värde — inte hämtat per projekt/såg. |
| Pris, artikelnummer, leveranstid | **Mockat.** Dessa uppgifter är inte offentligt tillgängliga och ska inte användas för verklig prissättning eller beställning. |
| 3D-modellens koppling till materialbehovet (OID) | **Riktigt** — verifierad koppling mellan konstruktionsunderlaget och 3D-filen. |

## Skickar appen någon beställning?

Nej. Inköpsunderlaget är till för manuell granskning och export (CSV). Appen har ingen koppling
till någon leverantör och skickar aldrig en bindande order.

## Är skarvade bitar säkra att beställa som de visas?

**Nej, inte utan manuell granskning.** Appen räknar bara ut *hur mycket material* som behövs för
att täcka en överlång kapbit (materialtäckning och spill) — den kontrollerar inte *var* i
konstruktionen en skarv får sitta (t.ex. avstånd till momentzoner eller knutpunkter). Alla
skarvade rader är tydligt flaggade genom hela kedjan (kaplista, inköpsunderlag, båda
CSV-exporterna) just för att göra dem lätta att hitta för manuell konstruktörsgranskning. Se
[Kapoptimering & inköpsunderlag](Kapoptimering-och-inkopsunderlag#skarvning).

## Varför visar inte 3D-vyn något?

Den delen av appen är inte färdigbyggd ännu. Se [3D-spårbarhet](3D-sparbarhet) för status och
vad som är tänkt att hända när den är klar.

## Kan jag ladda in ett annat projekt/en annan fil?

Nej, i den här versionen är appen kopplad till exakt ett konstruktionsunderlag och en
3D-modell — den stödjer inte att byta fil eller köra flera projekt samtidigt.

## Vad räknas som "spill"?

Skillnaden mellan den totala längd du köper in (handelslängder) och den längd som faktiskt
används av kapbitar plus sågklingans snittbredd (kerf), uttryckt i procent av det inköpta.
Lägre spillprocent = bättre materialutnyttjande.

## Vem kan jag fråga om jag hittar ett konstigt resultat?

Kontrollera först i [Materialbehov](Materialbehov) om siffrorna för den specifika biten (OID) ser
rimliga ut mot konstruktionsunderlaget. Flagga sedan mot projektteamet — det här är en
demoprototyp under utveckling, inte ett färdigt driftsatt system.
