# Art credits

No licence permits reuse of the pictures below. The owner chose them (ADR-34, ADR-35) and knew this. The site and this public repository show them. We can take down any of them at once (see "If someone asks to delete a picture").

## Genre pictures

**We deleted them on 2026-11-07 (ADR-60).** The site no longer shows the 40 genre pictures from the genres page of StartPlaying. The genres page and the home block are now text cards. Each card has a description that we wrote for this site. Play styles and mechanics use the same cards.

Those pictures had no licence for reuse. The terms of StartPlaying keep its content for its licensors. They forbid copying, republishing and automated downloading. The files stay in git history before the commit "Genres are text cards". To delete them completely, we must rewrite the history.

## Game system pictures

The folder `public/images/systems/` holds 143 pictures. Each system has one picture and no two systems share one.

- Dungeons & Dragons 3e and 3.5e use their own Player's Handbook covers from Open Library, sharpened.
- Dungeons & Dragons 5.5e 2024 uses a file of the owner.
- About 105 pictures are the book covers that the [game systems page](https://startplaying.games/play/game-systems) of StartPlaying shows. We downloaded them on 2026-11-02 and cropped them to 480 x 600 WebP.

**This art belongs to the publishers of the games.** Examples are Wizards of the Coast, Chaosium, Paradox Interactive, Evil Hat, Paizo, Free League and Monte Cook Games.

`src/lib/system-covers.ts` maps each picture to its system. A system without a picture there shows the cover of its soonest listing. Alternatively, it appears as a compact card. No system uses this fallback now, because every listed system has a picture.

The other 31 pictures are for editions that StartPlaying does not list. We found them on 2026-11-02 on product pages of publishers and shops. We used the own preview image of the page, which is the picture that the shop shows for the book. We also used the infobox covers of Wikipedia, the Open Library cover service and the Traveller Wiki. The sources are:

- Shadowrun 3e, 4e and 6e (Dragonstrove, Noble Knight, Gap Games).
- Cairn 1e and 2e (the itch.io pages of Yochai Gal). The 2e picture is the art of the Player's Guide, cropped above its logo and label.
- Nimble 5e (Travelling Man) and Nimble v2 (the Nimble Co. blog).
- Electric Bastionland, Monsterhearts 1e and Classic Traveller (Wikipedia, Traveller Wiki).
- Other editions, with these sources in all: Dragonstrove, Noble Knight, itch.io, Open Library, Troll and Toad and Zulu's Games.
  - The older White Wolf books.
  - Call of Cthulhu 6e.
  - AD&D 1e (Open Library, the 1983 cover by Jeff Easley).
  - GURPS 3e.
  - Exalted 2e.
  - Mutants & Masterminds 2e.
  - Savage Worlds Deluxe.
  - Traveller (Mongoose 1st Edition).
  - Fate Accelerated and Fate Condensed.
  - The One Ring 1e.
  - Legend of the Five Rings 4e.
  - Warhammer Fantasy Roleplay 2e and 3e.

Where a shop page was small or had a white border, the picture is a little soft or shows a white edge.

## If someone asks to delete a picture

1. Delete the file in `public/images/systems/`.
2. Delete its line in `src/lib/system-covers.ts`. The tile then uses the cover of its soonest listing.
3. Push. The next build drops the picture.

The file stays in git history. If the request needs a complete deletion, we must rewrite the history too.

## Later changes to the pictures

A second pass on the same day replaced 14 of those 30 pictures with sharper ones. These are 2e, 3e and 4e covers and older books:

- Fate Condensed (the itch.io page of Evil Hat).
- GURPS 3e (Warehouse 23).
- Call of Cthulhu 6e and Shadowrun 4e (Open Library).
- Nimble 5e and Savage Worlds Deluxe (the shop pages of Nimble Co. and Pinnacle).
- Mutants & Masterminds 2e, Vampire: The Requiem 1st Edition and Warhammer Fantasy Roleplay 2e (Wikipedia), and Warhammer Fantasy Roleplay 3e.
- Pokémon Tabletop United. It now uses its own cover instead of the icon pattern of StartPlaying.
- The One Ring 1e. It now uses the box of 2011. It wrongly showed the cover of the 2nd edition before.
- Classic Traveller. It now uses the art of the Starter Edition box, without its title.
- Traveller (Mongoose 1st Edition). It now uses its black cover, centered.

On 2026-11-04 we replaced Legend of the Five Rings 4th Edition. The new picture is the core book cover from the L5R wiki (Fandom, "Fourth Edition Core Book.jpg"). It measures 721 x 935. The old picture was a scan of 300 px. The new one has much more detail.

Shadowrun 3e stays the Open Library scan of 389 x 500 of the FASA 7001 softcover (ISBN 1-55560-371-8). It is the largest scan that we found. The copy on the Shadowrun wiki is only 300 x 390. We processed it again with one clean resize and no sharpening. It has no halos or blocks. It has no more detail than before.

Warhammer Fantasy Roleplay 1e is the last one that we found. It is the cover of the 1995 reprint of the 1986 core rulebook, from Open Library (cover 946179, 367 px).

Werewolf: The Apocalypse 20th Anniversary Edition (W20) is the product photo of Noble Knight. The "1500 px" file is an upscale of an original of about 200 px. We trimmed it to the book, so the white edge is gone. We sharpened it in two steps. It is crisper but has no more detail. The only scan with more detail that we found is the Spanish edition. It carries the Spanish title.

Warhammer Fantasy Roleplay 2e is now a cover scan of 377 x 500. It is the copy of a library catalogue of the retail cover image from the image server of Amazon. It replaces the picture of 277 px from Wikipedia. We sharpened it in two steps.

Vampire: The Masquerade Revised Edition is now the scan of 349 x 475 from Open Library (cover 802185). It replaces the photo of 199 x 260 from Dragonstrove. We sharpened it in two steps and toned it down a little. The scan is a brighter green than the printed cover.

Dungeons & Dragons 5.5e 2024 is the cover of the 2024 Player's Handbook. The owner supplied an image of 2732 x 3579 (art of Wizards of the Coast). It replaces the cover of 2014 that StartPlaying shows. The 2014 entry keeps the picture of StartPlaying.

Knave 2e is the front cover of the hardback. We cut it from the product photo of the publisher's Kickstarter. We scaled it to the full width of the tile without stretching. The top spires and the bottom of the book fall outside the 4:5 tile.

Knave 1e is its real cover (gold lettering on black). The book of 2018 has no other art. We took it from a shop image. We painted out the "Best Seller" badge of the shop in the black corner. We cropped it to the 4:5 tile.
