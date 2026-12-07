# Cestovní Pájka – web moderátorky na cestách

Osobní web: pořad z cest, mapa, cesty, deník, fotodokumentace, vysílání, kontakt.

## Jak upravit obsah
Vše se mění v souboru `index.html` v bloku **OBSAH WEBU** na konci souboru:

- `TRIPS` – cesty a jejich zastávky (souřadnice `[šířka, délka]`). Aktuální polohu označíte u zastávky `now:true`, další zastávku `next:true`.
- `DIARY` – zápisky v deníku.
- `PHOTOS` – položky galerie.
- `CAL` – plán vstupů do vysílání.

Jméno („Jméno Příjmení“), e-mail a medailonek najdete přímo v textu stránky.

## Zveřejnění
Web je statický a nepotřebuje sestavení. Netlify publikuje kořen repozitáře (viz `netlify.toml`) a po každé změně na větvi `main` se znovu nasadí.
