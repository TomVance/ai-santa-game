# Credits

Every third-party asset used in the game, with its licence. Anything listed as "pending" has been
chosen but not yet downloaded, inspected or shipped.

## Models

| Asset | Author | Source | Licence | Changes | Status |
|---|---|---|---|---|---|
| Stylized Christmas Characters & Santa's Sleigh (Santa, reindeer, sleigh) | WillowBoxArt | https://sketchfab.com/3d-models/stylized-christmas-characters-santas-sleigh-516e18053eb540839a9d9a1a6b721b81 | CC BY 4.0 (listed as "CC Attribution" on the asset page, checked 2026-12-25) | Skeletons, skin weights and all animation clips added (tools/blender); meshes re-centred and scaled to metres; Santa's coat mirrored left-to-right so both arms can move (the source left arm is fused to the body); a girth strap added to the reindeer; the reindeer's nose given its own material; per-reindeer coat tint, size and antler scale applied in the game | In the game |

The landmarks, all vehicles (bus, cab, cars, boats) the moored ships (HMS Belfast, steamer, barge, houseboat) and the people on the pavements were modelled for this game; no third-party licence applies.

## Map data

Building footprints, heights, the river, bridges and roads are from OpenStreetMap:
**© OpenStreetMap contributors**, licensed under the Open Database License (ODbL) 1.0 —
https://www.openstreetmap.org/copyright. Downloaded through the Overpass API and processed offline by
`tools/city`; building heights that OSM does not record are estimated. The game does not call any
map service while running.

## Fonts

| Font | Author | Source | Licence |
|---|---|---|---|
| Fraunces (variable) | Undercase Type (Phaedra Charles, Flavia Zimbardi) and contributors | https://github.com/undercasetype/Fraunces, bundled from the `@fontsource-variable/fraunces` npm package | SIL Open Font License 1.1 |
| Nunito (variable) | Vernon Adams, Cyreal, Jacques Le Bailly | https://github.com/googlefonts/nunito, bundled from the `@fontsource-variable/nunito` npm package | SIL Open Font License 1.1 |

## Audio

No recordings or samples from anyone else. Every sound is synthesised by the code in `src/audio`
with the Web Audio API, and the arrangements are original. The tunes are in the public domain:

| Tune | Origin | Where it plays |
|---|---|---|
| Jingle Bells | James Lord Pierpont, 1857 | Delivery runs; slowly, in free flight |
| Deck the Halls ("Nos Galan") | Traditional Welsh, 18th century or earlier | Delivery runs |
| Good King Wenceslas ("Tempus adest floridum") | Traditional, *Piae Cantiones*, 1582 | Free flight |
| Silent Night | Franz Xaver Gruber, 1818 | Title and results |
| Westminster Quarters | Traditionally attributed to William Crotch, 1793 | Big Ben |

"Snowfall" (interludes) and "Homecoming" (the end of a run) are original to the game.
