# Card database changelog

What changed in the card database (`cards.sqlite`, the `catalog` release) and how it is built, newest first. The generator lives in the separate `Card-collector-db-gen` repository; every entry comes from its history. Add an entry here whenever a new database is published.

## 2026-11-28

The database now has 163,717 cards. It was rebuilt in full from the sources (all languages) and compared with the previous one before publishing: nothing else changed except what is listed here and the cards the sources added since the last rebuild.

**Simplified Chinese (`zh-cn`): 67 sets from CardTrader and Cardmarket** (6,704 cards; the language now has 91 sets)
- Collect 151 (`151C`, 188 cards) with its Master Ball reverse holos as variants (CardTrader blueprints only: Cardmarket has no product for them).
- The booster sets CSV1-CSV7, CSV9.5, CS1.5-CS6.5 (CS5a/b, CS6a/b, the .5 sets and promo packs), CSM1a-c, CSM1.5, CSM2a-c, CSM2.5, the Gem Packs Vol.1-6 (`CBB1C`-`CBB6C`), the Special Packs (CSVL1, CSVL2, CSVN) and the decks and gift boxes CardTrader lists.
- Cards have the English name from Cardmarket, number and rarity from CardTrader; most have an image (Chinese cards with an image: 79.5%, was 69.9%).
- CSV8 and CSV9.5 cards now carry their Poké Ball and Master Ball reverse holo blueprints.
- Sets already in the database are unchanged: CS1a-CS4b, CSMPiC, and CSV8-CSV10 and 30th Anniversary (written by hand).

**EX Legend Maker in Traditional Chinese and Italian** (184 cards, from Bulbapedia's EX Legend Maker page)
- `zh-tw:ex12` EX 傳說的締造者, released 23 June 2006: 92 cards, Normal and Holo only (the Chinese edition had no Reverse Holos and no Pikachu Secret Rare). Pokémon have their Chinese name, trainers and energies keep the English one; English set name EX Legend Maker.
- `it:ex12` EX La Leggenda di Mew: all 93 cards with Reverse Holos (it only had the Pikachu δ).
- No source lists these sets: the cards are copies of the English ones (number, rarity, illustrator, Cardmarket product for prices), without images. The generator's new `data/model/set-copies.tsv` describes them.
- There is no Portuguese edition, although Bulbapedia's language list mentions one.

**Corrections**
- Japanese Diamond & Pearl sets (Moonlit Pursuit `DP4m`, `dp2-sol`, `dad`, `cfm`, `dp2-bas`, `dp5`) take their Pokoin images from Pokoin's own set lists: their DPBP numbers were not read, so the images were guessed from CardTrader blueprints, and some were other cards (Omastar Lv.53, `ja:DP4m-169`, showed a Bronzong). This replaces the hand fix for Omastar published earlier the same day.
- Hail Blizzard (`ja:hab`, 51 cards), Intense Fight in the Destroyed Sky (`ja:ifd`, 91) and Shaymin LV.X Collection Pack (`ja:pt5`, 11) have their printed numbers from CardTrader, so their ids change (`ja:hab-Cardmarket569472` is now `ja:hab-001`). The app shows the old card as replaced by the new one (same Cardmarket product) from the version released together with this database.

**How it is built**
- Every set that comes only from CardTrader/Cardmarket has a fixed id, recorded per CardTrader expansion in the generator's `data/cardtrader/extra-set-ids.tsv`: a code change on CardTrader (Mewtwo vs Genesect Deck Kit went from `mg` to `mgd`) no longer changes card ids.

## 2026-11-20

The database now has 156,688 cards. It was rebuilt in full from the sources (all languages) instead of patched, and compared with the previous one before publishing: nothing else changed except what is listed here.

**Traditional Chinese (`zh-tw`), from Bulbapedia's Traditional Chinese set lists**
- 750 rarities filled for Sword & Shield (`SC1b`, `SC2a`, `SC2b`) and Amazing Volt Tackle / Shiny Star V (`S4`, `S4a`), which had none. Seven conflicts in `SC1a` follow Bulbapedia: six VMAX cards are Triple Rare instead of Rare, one card is Common instead of Uncommon.
- 245 cards that TCGdex lacks (secret and shiny rares past the official count): `S4a` 140, `S4` 21, `SC1a` 15, `SC1b` 16, `SC2a` 25, `SC2b` 28. Every set now has the card count Bulbapedia gives (Shiny Star V 330, was 190). `S4` and `S4a` cards take the CardTrader blueprint of the Japanese card with the same number; the others have no images.
- Four Sun & Moon catch-up sets (1,779 cards, no images or Cardmarket ids): All Stars Collection `AC1a`/`AC1b`, Dreams Come True Collection `AC2a`/`AC2b`, Double Burst `AS5a`/`AS5b` and Legendary Clash `AS6a`/`AS6b`. Trainer Rare and Prism Star cards are written as Rare Holo because the database has no better name.
- `S4` is named Amazing Volt Tackle (Bulbapedia), not Shocking Volt Tackle (the Japanese set).
- On these cards Pokémon have their Chinese name and trainers keep the English one.

**Promo cards for Traditional Chinese, Thai and Indonesian** (2,269 cards in `zh-tw`, `th`, `id`)
- The Sun & Moon (`sm-p`), Sword & Shield (`s-p`), Scarlet & Violet (`SV-P`) and Mega (`M-P`) promo sets only had the few Pikachu cards from the collection sheet. The three Mega sets (`zh-tw` 199 cards, `th` 147, `id` 171) are new.
- 2,175 cards come from the pokumon.com list (name and promo number; the Hong Kong and Taiwan copies of a number are one card), 2,136 of them with its image.
- 94 more come from the Elite Fourum guide to the Asia Championship Series (2019-2025), including three Victory Proof trophy cards per language (number N/A). The English-region prizes of that series are stamped copies of existing English cards and are not added.
- All have rarity Promo. Pokémon in Traditional Chinese have their Chinese name; Thai and Indonesian cards and trainers keep the English name.

**Corrections**
- 56 wrong card links in the Taiwan and Thai Scarlet & Violet promos (`zh-tw:SV-P` 55 cards, `th:SV-P-001`): their Cardmarket product, CardTrader blueprint, English name and Pokédex number belonged to another card, because Taiwan promo numbers differ from the English `SVP` ones (`zh-tw:SV-P-008` Miraidon was linked to Oinkologne). The links are removed, so they show no wrong price or image; the English name and Pokédex number now come from the pokumon.com list.
- Rarities from the 2026-11-17 corrections that a rebuild would have lost are now in the data files.
- Jumbo promos from the collection sheet in `ja:unpromo`, checked against Bulbapedia:
  - Pokérun (`jumbo-pokerun`) is Pokérun Channel's Pikachu & Friends, given out by Pokémon Center Japan from May to August 2021 (illustrator Toki-chan); it showed the placeholder date of the set, 1996, and the name Pikachu.
  - Toys "R" Us Pokémon Christmas Fair (`jumbo-toysrus-christmas-fair`) gets its date, 14 November 2014, its illustrator (Naoki Saito) and the five Pokémon on the card.
  - Removed: the PokéPark Kanto Pikachu (a photo cutout at the park, not a collectible card, with no source) and the Team Up Pikachu & Zekrom-GX (its unnumbered jumbos are Korean, a language the database does not have; no Japanese one is confirmed).
- PokéPark's Pikachu 2005: the Premium File card (`ja:pp-f-004`) is holographic with illustrator Kanako Eo, and both it and the PCG-P promo (`ja:pcgpromo-043`) have the year 2005.
- Twelve Japanese promo sets that had no set code now have the code printed on their cards (`XY-P`, `SM-P`, `S-P`, `BW-P`, `DP-P`, `DPt-P`, `ADV-P`, `PCG-P`, `L-P`, `P`, `T`, `J`); the app showed N/A.
- Three Pikachu promos have their pokumon.com image, matched by hand because the name Pikachu is not unique among the promos: the Toyota campaign and the World Hobby Fair Special Sheet (1997) and the CoroCoro 1996 insert (`ja:corocoro-025`, the wrong-illustrator print).

**World Championship Decks**
- 147 more cards (2004-2025): the same card is printed in several decks and the generator dropped the extra copies of a number. They are now separate cards (the id carries the Cardmarket product, e.g. `en:wcd2006-090-869561`), all with a Cardmarket product (price) and 145 with a CardTrader blueprint (image). Live Code Cards are left out on purpose.
- All 20 sets have a release date (2004-2019, 2022-2025), the date the decks came out, from Bulbapedia's deck pages (day 01 where only the month is known).

**Release dates for other English sets that had none** (13 sets; 312 English cards are still without one)
- Pikachu World Collection 2000 (2000-09-12) and 2010 (2010-07-08).
- Nine promo sets (BREAKpoint, Cosmic Eclipse, Dragon Majesty, HeartGold & SoulSilver, Lost Thunder, Plasma Storm, Shining Legends, Rising Rivals and Ultra Prism Promos) take the date of their main set.
- Play! Pokémon Prize Pack (2022-11-09) and Trick or Trade (2022-09-01) take their first release, from Bulbapedia.

**Images**: the rebuild adds 697 Pokoin and 27 Pokellector images (Simplified Chinese CSV8-10, Shiny Treasure ex) and the Pokédex number of 2,818 cards. Chinese image coverage is now 69.9% and Southeast Asia 84.7%.

## 2026-11-19

- **Rarities for Chinese, Thai and Indonesian cards** (1,830 cards that had none): 1,142 copied from the Japanese card with the same set, number and name (same-card agreement where both have a rarity: 99.9%), plus 688 for Terastal Festival ex (`SV8a`) from Bulbapedia's Simplified Chinese Terastal Gathering list, matched by card name and only where every print of the name has the same rarity (130 each in ja, zh-tw and zh-cn, 122 in th, 176 in id from the Japanese card).
- **English set names for non-Japanese sets** (`card_set.nameEn`, so they can be searched in English): 137 sets (zh-tw 81, th 29, id 17, zh-cn 10). Most reuse the CardTrader name of the Japanese set with the same id; the Taiwanese, Thai and Indonesian exclusives use Bulbapedia titles (Black Shine, Paradox Encounters, ex Compact Deck, Sword & Shield V Starter Deck, ...) or a translation of the Chinese name.
- **Four Simplified Chinese sets** (`zh-cn`, 990 cards, no rarity yet): Chasing Glory CSV10 (287), Stellar Crystal CSV9 (266), Bright Fantasy CSV8 (264) and 30th Anniversary 30thC (173), with number, English name and finishes from the pokipair.com card lists (one image per finish: Normal, Poké Ball, Master Ball). No images from that site are used. The Chinese image badge drops from 80.7% to 73.6% because these cards have none yet.

## 2026-11-17

- **Pikachu World Collection 2000 and 2010**: the 19 cards now have their Cardmarket product, so they show Cardmarket prices. The 2010 set is one card per country (USA, DE, ES, FR, IT, PL, PT, KR, two JPN), each with its own CardTrader blueprint.
- Published as a patch of the 2026-11-16 database (the Pikachu cards' `cardmarketId`, `cmProduct` and `cmHow`, the rarity corrections and the MC variants changed; nothing else).
- **Special Deck Set MEGA** (`ja:mgds`, official code MG, released 2026-11-13, 38 cards: the Mega Feraligatr ex, Mega Dragonite ex and Mega Gengar ex decks): new set from Cardmarket expansion 6963, with the card numbers (001/038–038/038) and each card's Cardmarket product. It is not on CardTrader yet, so it has no blueprints or images.
- **Shiny Treasure ex** (`ja:SV4a`): the 27 cards that TCGdex lacks (main-set numbers 127–155: Shroodle to Flamigo, 5 of them Double rare ex) are added, with their Cardmarket product and CardTrader blueprint (all three sources, plus Fuji Card Shop, agree on them). Rarities: 32 from the Fuji Card Shop list (SSR Shiny Ultra Rare, SAR, SR, UR), 147 Common, Uncommon or Rare from the English print on Bulbapedia, 4 more Shiny rare. 6 cards stay without a rarity.
- **Pokellector rarities**: 39 Japanese cards filled from jp.pokellector.com, each checked by card name: 21 Hyper rare (its Ultra Rare), 17 Special illustration rare (its Special Art Rare) and one ACE SPEC Rare. Its plain-tier "Common" is not used in the High Class Pack sets, where it lists every plain card as Common.
- **Corrections from Bulbapedia** (card pages and its Rarity (TCG) page):
  - 546 English holofoil rares (Rare Holo on Bulbapedia) that TCGdex lists with a normal finish, mostly XY, Black & White and Sun & Moon: the Normal variant becomes Holo, the Reverse stays. The same fix applies to their French, German, Italian, Spanish and Portuguese versions (3,018 cards). Collections move their Normal copies to Holo.
  - 36 Japanese cards wrongly labelled Mega Hyper Rare (35 of them in Storm Emeralda) now have Illustration rare, Special illustration rare or Ultra Rare.
  - 44 English cards stored as Rare are now Secret Rare (32) or ACE SPEC Rare (12).
  - 253 Japanese Scarlet & Violet cards that had no rarity now have Illustration rare, Special illustration rare or ACE SPEC Rare.
  - 104 more Japanese cards that had no rarity, from Bulbapedia's Japanese codes: SR becomes Ultra Rare (72), UR becomes Hyper rare (19), CHR Character Rare (6), K Radiant Rare (3), RRR Triple Rare (1), Uncommon (3).
  - 125 Shiny Treasure ex (`ja:SV4a`) cards coded S are Shiny rare; 4 Pokémon VS cards (Steelix ×2, Murkrow, Sneasel) are Holo Rare.
  - 70 Common, Uncommon or Rare fixes: 6 English cards with their copies in the other languages, and 40 Japanese cards.
  - Enhanced Hammer (`sm2-124`), Kiawe (`sm3-116`) and Rescue Stretcher (`sm2-130`) are Uncommon, not Rare, in all six European languages (18 cards).
  - The 32 Japanese cards from S10P to SV10 (e.g. `ja:S10a-099`) that were wrongly Mega Hyper Rare are Hyper rare, since Mega Hyper Rare only exists from the M1 sets.
  - **Start Deck 100 Battle Collection** (`ja:MC`): Bulbapedia marks with † the cards that can be a Holofoil (Mirror Holo for Pokémon ex and Basic Energy, Reverse Mirror Holo for the others). 159 cards get that finish next to Normal (59 Holo, 100 Reverse), only where Cardmarket has holo sale data; the other † cards stay Normal only. The set has no rarity on Bulbapedia, so its rarities stay empty.

## 2026-11-16

- **New sets and cards**: German Radiant Collection, Spanish HGSS and Unleashed, SM30a Tapu Koko. SM04 Pikachu is removed in German and French (never printed in those languages).
- **Malie** (malie.io) as an image source for localized prints.
- **CardTrader blueprints** for Pikachu World Collection 2000 and 2010.
- **pcg-search.com** as an image source for the first Japanese sets, with corrections to their names and illustrators.

## 2026-11-15

- **Pokumon**: numbered matches rebuilt (Mega promos 135–165), English pages for Miscellaneous Promos, name order ignored in "A and B" titles. Zorua, Zoroark and Raikou promos moved to `en:miscp`.

## 2026-11-14

- **Single-variant rarities**: Double Rare, Ultra Rare, Secret Rare, Shiny Rare, and Shiny Rare V/VMAX cards have only a NORMAL variant (no holo or reverse holo).
- **Pokoin**: manual images for Nidoran Lv.13 and the six Unown of Shining Darkness.
- **Cardmarket product titles** keep the Unown letter and the Nidoran gender (Nidoran ♂ Lv.13, Unown [K] Lv.15).

## 2026-11-13

- **TCGplayer**: product ids (`card.tcgplayer`) from TCGCSV.

## 2026-11-09

- **Release dates** for Japanese sets that exist only on Cardmarket: Perfect Battle Deck 60 Zygarde EX (xyg), Golduck BREAK + Palkia EX Combo Deck (xyf), M Audino EX Mega Battle Deck (xyh), 24 more decks and starters, promos with their start month, and the Classic sets.
- **Printed numbers** of Space-Time Creation (`ja:dp1`, 122 cards) from TCG Collector.
- The empty extra set `meproducts` was removed.

## 2026-11-08

- **Shining Darkness** (`ja:dp3`): printed numbers 001/119–119/119 from TCG Collector.

## 2026-11-07

- **Japanese set fixes**: names, dates and official card counts of BW8a, SV4a, CP5, XY3, SM7a and SM8b, confirmed against Bulbapedia and Serebii. The corrected name also applies to Cardmarket-only sets (CP5).
- **Chinese Cardmarket expansions** (CS1a…) that had landed in TCGdex's Japanese placeholder sets now go in `zh-cn`, with their English name. The manual card CS2a moved to `zh-cn`.
- **Pikachu's New Friends** (SM0): 4 promos from Cardmarket, images from Pokellector.
- **Pokoin** also gives images to Simplified Chinese cards.
- **Shining Darkness** (`ja:dp3`): new set with 119 cards (Cardmarket 4313, CardTrader 2009) and its release date.

## 2026-11-06

- **Simplified Chinese (`zh-cn`)**: TCGdex cards plus promos from Pokumon; Cardmarket prices where the name is unique. Chinese promos with Pokumon finishes (Poké Ball, Master Ball, Reverse, Holo) become variants of the same card.
- **Pokumon** as an image source: Japanese unnumbered and numbered promos, matched by language, set and number; PNG/WebP images; set aliases (`xy-p`, `bw-p`, `pcg-p`, `dp-p`, `l-p`, `p`, `ppp`, `mcdonalds`, `t`); several pages for the same number (Staff, Winner…); missing Japanese promos added (`manual-cards-ja.tsv`).
- **STAMPED variants**: Pokumon pages with a stamp (Staff, Winner, Finalist…) become STAMPED variants with their own image (`card_variant.pokumon`).
- **Promo details** for Japanese unnumbered promos: dates and occasions (`card_promo`).
- **Set English names**: `card_set.nameEn` for Japanese sets (from CardTrader, with corrections).
- **Variant corrections**: Espeon ★ and Umbreon ★ of POP Series 5 have no holo (`variant-overrides.tsv`).
- **Manual Cardmarket products** added to Cardmarket-only sets without touching the whole set (`extra-products.tsv`).
- **Pokédex**: Heliolisk of Phantom Gate (CardTrader blueprint with a non-existent Cardmarket id) and the Mega cards with the M attached to the name (MGengar EX) now have a Pokédex number.
- **Bill's Archive** removed completely (source, `card.billsarchive` column, data, tests). The badges count Pokumon.

## 2026-11-05

- **Pokoin** as an image source: Battle Academy stamps, CardTrader blueprints (also for cards that already have an image from another source: 1,122 more cards), manual images, placeholder images discarded, accented names (Pokémon), cards without a number (duplicate pages, same name by Cardmarket order).
- **Dedupe of sets** and corrections to products and variants; faster image phase.
- **CardTrader blueprints**: Energies with a stamp, SM Trainer Kit Alolan Sandslash & Ninetales Great Balls, stamped Bulbasaur (350890) and Pikachu (359086).
- **Release dates**: sets take the date of their European twin (same as TCGdex) and Bulbapedia dates for decks, gyms, kits and promos: 187 sets fewer without a date.
- **Celebrations Classic Collection**: the six cards with the original set's numbering merge with TCGdex's (CC014–CC021), with no duplicates in the two sets.
- **Mega Evolution Products** without the Cardmarket catalog cards that the site does not list.
- **Badges** for the README (cards in the database, % with an image per group: TCG, OCG, Chinese).
- Corrections for Beginning Set and SE Asia Gym Promos; manual release dates; manual Trainers without a Pokédex number.

## 2026-11-04

- **Pokoin** first used as an image source; set dedupe, product and variant corrections, faster image phase.

## 2026-11-03

- **Image sources** (Pokellector); English names and Pokédex numbers corrected; CardTrader blueprints checked (including typos).
- **Manual corrections** of products, blueprints, Pokédex numbers and names; Pokédex corrections apply before CardTrader; hand-picked products skip the marker check; Trainer images with differently translated names.

## 2026-10-30

- **Oversized (JUMBO)** cards from CardTrader and Cardmarket, also for European languages; generic Cardmarket prints confirmed as oversize become JUMBO; manual oversize matches (GX/EX/V of SM, XY, SWSH, SV, WCD); JUMBO without a Cardmarket product get the CardTrader blueprint on the variant; blueprint of Terapagos & Friends.
- Wrong Cardmarket hints from TCGdex (card with the wrong name) are discarded.
- Cardmarket-only cards without a Pokémon in the name (Trainers, Energies) enter the database like TCGdex ones.

## 2026-10-29

- **Ascended Heroes and MEGA Dream ex**: reverse Ball/Rocket and Energy variants from Cardmarket's Additionals expansions.

## 2026-10-28

- **First database** built by the generator (moved from the Card-collection repository).
- **English names** of the cards (`card.nameEn`), also from CardTrader (Trainers, old spellings, Dark/Brock's).
- **All the catalog's cards** are included (Trainers and Energies too), and the Pokémon in names without spaces is recognised.
- Trainers and Energies without a product link to Cardmarket by position, when the order of the products is confirmed.
