# CLAUDE.md

Tato složka slouží k tvorbě HTML pozvánek na akce (teď vánoční večírek, později další).

## Pravidla
- Odpovídej česky.
- Výstup je vždy **jeden samostatný HTML soubor** (bez externích knihoven a obrázků), pojmenovaný podle akce malými písmeny bez diakritiky, slova spojená pomlčkou: `vanocni-vecirek.html`, `firemni-snidane.html`.
- Soubor ukládej do této složky.
- Nový soubor vytvoř kopií stávající pozvánky ([vanocni-vecirek.html](vanocni-vecirek.html)) a uprav jen konfigurační blok `EVENT` a podle akce barvy v `:root`. Strukturu a skript neměň, pokud o to uživatel nepožádá.

## Vzhled
- Barvy a font vždy podle [assets.md](assets.md): primární Škoda Emerald Green `#0E3A2F`, font SKODA Next.
- Soubory fontu drž ve složce `fonts/` vedle HTML a odkazuj na ně relativně. Při posílání pozvánky musí složka putovat s ní.
- Řez W01 nemá velká písmena s háčkem (Č, Ě…), proto nepoužívej `text-transform: uppercase`.

## Konfigurace akce (blok `EVENT`)
| Pole | Význam |
|---|---|
| `emoji`, `eyebrow`, `title`, `tagline` | Hlavička pozvánky |
| `date` (RRRR-MM-DD), `start`, `end` | Kdy. Konec před začátkem (např. 01:00) znamená konec další den |
| `venue`, `address` | Kde, z toho se tvoří odkaz na mapu |
| `dress` | Dress code |
| `note` | Volitelný vzkaz hostům |
| `rsvpEmail`, `rsvpDeadline` | Potvrzení účasti. Prázdný `rsvpEmail` = tlačítko se skryje |
| `snow` | Padající sníh, pro nevánoční akce `false` |

## Co když údaje chybí
- Nevymýšlej adresu, e-mail ani čas. Zeptej se uživatele, nebo pole nech prázdné a upozorni na to.
- Datum vždy ověř (rok, den v týdnu se dopočítá sám).

## Po úpravě
- Zkontroluj, že se stránka otevře bez chyb v konzoli a tlačítko **Přidat do kalendáře** vytvoří platný `.ics` s DTEND po DTSTART.

## Aktuální akce: Vánoční večírek
- 21. 12. 2026, 19:00–01:00
- Karlínská holka, Lyčkovo náměstí, Praha 8 – Karlín
- Dress code: casual
- Bez potvrzování účasti
