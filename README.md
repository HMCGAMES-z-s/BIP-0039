# Trojslovní herní seed pomocí slovníku BIP-0039

Pro uložení a sdílení počátečního stavu offline hry (např. pro deterministické generování krajiny/mapy, aby si kamarád mohl zahrát přesně stejný svět) se používá krátký kód složený ze **3 slov** vybraných z 2048slovního seznamu BIP-0039. Nejde o kryptografickou peněženku ani plnohodnotnou BIP-39 frázi, ale o kompaktní a čitelný „kód světa“ bez postupu ve hře.

## Rozložení 33 bitů (3 × 11 bitů)

Každé slovo ze slovníku BIP-0039 reprezentuje **11 bitů** ($2^{11} = 2048$ hodnot). Tři slova dávají dohromady **33 bitů**:

- **24 bitů (`0 .. 10 485 759`):** počáteční bajtový `SEEK` offset do vloženého 10 MiB bufferu kosmického šumu.
- **6 bitů (`0 .. 63`):** kontrolní součet (CRC / horní či dolní bity hashe) pro zachycení překlepů při přepisování nebo náhodného zkoušení slov.
- **3 bity (`0 .. 7`):** rezerva pro drobné parametry herního startu (např. směr čtení, krok nebo varianta).

### Vazba na hru, verzi a generátor (`GAME_ID`, `GAME_VERSION`, `RNDG_VERSION`)

Aby nešlo seed použít v jiné hře, v jiné verzi téže hry nebo s jiným 10 MiB noise chunkem, započítávají se při výpočtu 6bitového kontrolního kódu (např. přes SHA-256) společně s offsetem a hashem noise chunku také identifikátory:

- **`GAME_ID`** – jednoznačný identifikátor hry (např. `BRATRI`, `ADK^2`).
- **`GAME_VERSION`** – verze herního obsahu / generátoru mapy (např. `v1.0.0`), protože změna pravidel generování by znamenala jiný svět.
- **`RNDG_VERSION`** – verze RNDG šumu či transformací, aby se seed vázal na očekávanou podobu zdroje dat.

Pokud hráč zadá ona tři slova s překlepem, pro jinou hru/verzi nebo nad jiným 10 MiB chunkem, 6bitový kontrolní součet nesedí a engine zadání ihned odmítne jako neplatný seed.
