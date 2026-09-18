# Fliken Artikelmatchning

Här grupperas materialbehovet från [Materialbehov](Materialbehov) och matchas mot vilka
handelslängder som faktiskt går att köpa — grunden för kapoptimeringen i nästa flik.

## Vad du ser

En sammanfattningsrad visar antal grupper, totalt antal bitar och total längd.

Materialet är grupperat per **tvärsnitt + hållfasthetsklass** (t.ex. `45x182 C24`). Varje grupp
visas som ett expanderbart fält med en sammanfattningsrad:

- Antal bitar och total längd i gruppen.
- Kortaste–längsta kapbit i gruppen.
- Ett orange **"X över handelslängd"**-märke om någon bit i gruppen är längre än den längsta
  handelslängden som går att köpa (5400 mm). Sådana bitar går inte att täcka med en enskild
  inköpt längd — se [Kapoptimering & inköpsunderlag](Kapoptimering-och-inkopsunderlag) för hur
  de hanteras.

Klicka på en grupp för att expandera den och se:

- Vilka handelslängder (mm) som finns tillgängliga för just den kombinationen av tvärsnitt och
  klass.
- En tabell över varje enskild kapbit i gruppen (OID, längd) och vilken handelslängd som *skulle*
  räcka för att täcka just den biten ensam (kolumnen "Täcks av"). Bitar som är längre än
  längsta handelslängden visas med märket **"skarv"** i den kolumnen istället.

## Vad den här vyn inte gör

"Täcks av"-kolumnen är informativ — den visar bara den kortaste handelslängden som räcker för en
enskild bit. Den säger inget om hur bitarna faktiskt kommer att skäras ur handelslängderna; i
verkligheten packas oftast flera kapbitar ur samma inköpta längd för att minimera spill. Den
riktiga kapoptimeringen (vilka handelslängder som köps, hur de skärs, hur mycket som blir spill)
görs i nästa flik.

## Så här använder du vyn

Använd den här fliken för att förstå *omfattningen* — hur många olika artiklar (tvärsnitt ×
klass) projektet kräver, och vilka bitar som är så långa att de kommer kräva skarvning. Gå sedan
vidare till [Kapoptimering & inköpsunderlag](Kapoptimering-och-inkopsunderlag) för det faktiska
inköps- och kapunderlaget.
