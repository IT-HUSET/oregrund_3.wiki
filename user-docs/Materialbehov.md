# Fliken Materialbehov

Detta är appens startvy och visar hela materialbehovet så som det står i konstruktionsunderlaget
— innan något har grupperats eller optimerats.

## Vad du ser

En sammanfattningsrad högst upp visar totalen, t.ex. *"731 poster · 42 tvärsnitt · 4 klasser ·
1 234 m totalt"* (siffrorna beror på vilket projekt som är inläst).

Under sammanfattningen finns en tabell med en rad per regelbit:

| Kolumn | Betyder |
|---|---|
| OID | Bitens unika ID i konstruktionsunderlaget. Detta är samma ID som kommer att användas för att peka ut biten i 3D-modellen (se [3D-spårbarhet](3D-sparbarhet)). |
| Tvärsnitt | Dimension, t.ex. `45x182`. |
| Klass | Hållfasthetsklass, t.ex. `C24`, `C16`, `C14` eller `GL` (limträ). |
| Längd (mm) | Kapbitens exakta längd, som den behövs i konstruktionen. |
| Modul | Vilken byggmodul/rum biten hör till. |
| Funktion | Vad biten används till, t.ex. öppningsregel. |

## Filtrera på tvärsnitt

Använd rullgardinsmenyn **Tvärsnitt** ovanför tabellen för att bara visa rader med en viss
dimension, t.ex. `45x182`. Antalet rader som visas uppdateras direkt ("X av Y rader"). Välj
**Alla** för att återgå till hela listan.

## Så här använder du vyn

Den här fliken svarar på frågan *"stämmer det här mot vad jag ritade?"* — du kan filtrera på ett
tvärsnitt du känner till och räkna efter att antalet och längderna ser rimliga ut, innan du går
vidare till [Artikelmatchning](Artikelmatchning) där behovet grupperas och matchas mot vad som
faktiskt går att köpa.
