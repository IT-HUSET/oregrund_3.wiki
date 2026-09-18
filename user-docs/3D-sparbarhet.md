# 3D-spårbarhet

## Nuvarande status: inte implementerad ännu

Under de tre flikarna finns en sektion **"3D-vy"**. I nuvarande version visar den bara en
platshållarruta:

> IFC-viewer ej implementerad än (inkrement 4).
> Vald oid: (ingen)

Att klicka på en kapbit i [Inköpsunderlag](Kapoptimering-och-inkopsunderlag) uppdaterar redan nu
raden "Vald oid" i rutan — kopplingen mellan tabellerna och 3D-vyn finns alltså förberedd, men
själva 3D-modellen ritas inte upp ännu.

## Så är det tänkt att fungera

När den här delen är klar ska sektionen ladda in projektets 3D-modell (en IFC-fil,
branschstandardformat för byggnadsinformationsmodeller) direkt i webbläsaren. Varje balk i
3D-modellen har ett ID-fält som matchar OID:t på motsvarande kapbit i materialbehovet exakt.

Det innebär att när det är klart kommer du att kunna:

1. Klicka på en kapbit-rad i [Inköpsunderlag](Kapoptimering-och-inkopsunderlag) (eller en
   OID-knapp i kaplistan).
2. Se rätt balk lysa upp i 3D-vyn under flikarna — samma balk som kapbiten hör till i
   verkligheten.

Detta är tänkt att ge konstruktören en visuell dubbelkoll: istället för att lita blint på en rad i
en tabell kan du se exakt vilken del av byggnaden en kapbit motsvarar.

## Vad du kan göra redan nu

Även utan 3D-vyn kan du använda OID-kolumnen i [Materialbehov](Materialbehov) och
[Inköpsunderlag](Kapoptimering-och-inkopsunderlag) för att slå upp en specifik bit manuellt i
ert egna 3D/BIM-verktyg, om ni behöver verifiera en enskild rad redan idag.
