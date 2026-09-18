# Fliken Inköpsunderlag

Det här är appens huvudresultat: en färdig kaplista, spillrapport och ett granskningsbart
inköpsunderlag, redo att exportera. Vyn kan ta någon sekund att ladda första gången — backend kör
kapoptimeringen (den girig-algoritm som beskrivs nedan) när du öppnar fliken.

## Sammanfattningen högst upp

Två rader text summerar hela underlaget, t.ex.:

> 6,4 % spill · 210 handelslängder · 452 310 SEK
>
> 654,3 m inköpt mot 612,3 m behov. Algoritm: girig FFD, kerf 3 mm. 43 kapbitar är skarvade över
> 46 skarvar — skarvens placering är inte strukturellt validerad. Pris, artikelnummer och
> leveranstid är mockade.

Att läsa ut:

- **Spillprocent** — hur mycket av det inköpta virket som blir över (kapspill), totalt över hela
  projektet.
- **Antal handelslängder** — hur många fysiska stänger som behöver köpas totalt.
- **Total kostnad** — summan av inköpsunderlaget, med **mockat** pris (se
  [Begränsningar & vanliga frågor](Begransningar-och-vanliga-fragor)).
- **Kerf** — sågklingans snittbredd (3 mm), som räknas bort för varje kapsnitt.
- **Skarvade kapbitar** — hur många kapbitar som är för långa för en enskild handelslängd och
  därför byggs av flera ihopfogade längder. Se avsnittet [Skarvning](#skarvning) nedan.

## Exportknappar

Två knappar exporterar var sitt CSV-underlag:

- **Exportera inköpsunderlag (CSV)** — `inkopsunderlag.csv`: en rad per handelslängd/antal att
  beställa, plus en sammanfattning längst ner (algoritm, kerf, totalt spill, totalkostnad osv).
  Detta är filen att skicka vidare till inköp.
- **Exportera kaplista (CSV)** — `kaplista.csv`: en rad per enskild kapbit, med vilken
  handelslängd den skärs ur, om den är skarvad och vilket segment i så fall. Detta är filen att
  ta med till sågen.

## Kaplista (per grupp)

Under sammanfattningen listas varje grupp (tvärsnitt + klass), sorterad efter mest inköpt
material först. Varje grupprad visar spillprocent och antal handelslängder för just den gruppen,
samt ett **"X skarvade"**-märke om gruppen innehåller skarvade bitar.

Expandera en grupp för att se en tabell per inköpt handelslängd (bar):

| Kolumn | Betyder |
|---|---|
| Handelslängd (mm) | Vilken längd som köps in för den här stången. |
| Kapbitar (OID) | Varje kapbit som skärs ur stången, som en klickbar knapp med OID och längd. |
| Använt (mm) | Summan av kapbitar + kerf på den här stången. |
| Kerf (mm) | Total snittbredd som går åt på stången (antal snitt × 3 mm). |
| Spill (mm) | Vad som blir över på stången efter kapbitar och kerf. |

**Klicka på en kapbit** (OID-knappen) för att markera den — det är den här interaktionen som är
tänkt att highlighta biten i [3D-vyn](3D-sparbarhet).

### Skarvning

Kapbitar längre än 5400 mm (längsta handelslängden) går inte att täcka med en enskild inköpt
stång. De byggs då ihop av flera handelslängder ("skarvas"), och visas:

- I kaplistan som **flera rader** — en per segment, med en orange bakgrund och en etikett som
  `(skarv 1/2)`, `(skarv 2/2)` osv.
- I en egen tabell **"Skarvade kapbitar"** under gruppens kaplista, med kapbitens fulla
  behovslängd, vilka handelslängder den är byggd av (t.ex. `5400 + 4500`) och antal skarvar.

Skarvning löser bara materialtäckning och spill — appen tar inte ställning till *var* i
konstruktionen en skarv får sitta. Skarvade rader ska alltid granskas manuellt av en
konstruktör innan beställning. Se
[Begränsningar & vanliga frågor](Begransningar-och-vanliga-fragor).

## Inköpsunderlaget (tabellen längst ner)

En rad per artikel att beställa — en unik kombination av tvärsnitt, klass och handelslängd:

| Kolumn | Betyder |
|---|---|
| Tvärsnitt / Klass | Vad artikeln är. |
| Handelslängd (mm) | Längden att beställa. |
| Antal | Hur många stänger av den längden. |
| Artikelnr | Mockat artikelnummer. |
| Pris/st, Summa (SEK) | Mockat pris. |
| Leveranstid (dagar) | Mockad leveranstid. |

Sist i tabellen summeras totalt antal handelslängder och total kostnad.

## Om algoritmen

Appen kör som standard en **girig algoritm (First-Fit-Decreasing)**: den packar de längsta
kapbehoven först i den första handelslängd de får plats i. Det är snabbt (resultatet visas
direkt) och ger ett bra, men inte garanterat matematiskt optimalt, resultat.

Det finns även en **exakt lösare** (CP-SAT) inbyggd i backend som kan hitta bevisat optimala
lösningar — men den tar sekunder till minuter per grupp och triggas i dagsläget inte från
gränssnittet. Den vy du ser använder alltid girig-läget. Om/när ett UI-val för exakt läge läggs
till kommer den här sidan uppdateras.
