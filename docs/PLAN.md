# Plan: a larger, more realistic Aotearoa

This map is planned here and built later. The first version is land, sea and three city sites. Streets, buildings and points of interest come after the terrain is the right size.

The 25.6 km map stays as it is. This world uses its own name, `aotearoa_realistic`, and its own P: folder, `maps\aotearoa_realistic`, so packing one does not overwrite the other.

## Why the current cities feel crammed

The current terrain fits the whole country into one 25.6 km square: 4096 cells at 6.25 m. From Northland to Stewart Island is about 1,440 km on the ground, so the land is about 60 times smaller than New Zealand. Auckland and Wellington, about 490 km apart in a straight line, are 8.1 km apart on that map.

Each main city is a filled circle, not a city shape:

| City | Radius on the 25.6 km map | Buildings in that circle |
|---|---|---|
| Auckland / Tāmaki Makaurau | 340 m | 151 |
| Wellington / Te Whanganui-a-Tara | 320 m | 97 |
| Christchurch / Ōtautahi | 320 m | 181 |

A capital is under 700 m across. Hamilton sits about 2 km from Auckland, so the two circles nearly meet. That is the right size for a 60-times-smaller country, and it is too small if the cities themselves should feel like cities.

## What this map is

One terrain, big enough that the three cities have kilometres of streets and kilometres of countryside between them.

Real Auckland to Wellington does not fit in any DayZ world. This map keeps the shape of each place (an isthmus, a harbour bowl, a flat grid on a plain) and shortens the country between them. Travel between the cities is a journey. It is not a 490 km drive.

| | Current map | This map |
|---|---|---|
| World size | 25.6 km | 40.96 km |
| Grid | 4096 × 4096 | 8192 × 8192 |
| Cell | 6.25 m | 5 m |
| Places on the first version | the whole country, every town | Auckland, Wellington, Christchurch, and the land between them |
| Auckland built-up area | about 0.4 km² | about 13 km² (4.0 × 3.2 km) |
| Wellington built-up area | about 0.3 km² | about 3.5 km² (2.2 × 1.6 km) |
| Christchurch built-up area | about 0.3 km² | about 9 km² (3.2 × 2.8 km) |

8192 is the next grid size up from the current map, so the same Terrain Builder path still works. Five metre cells keep roads and building pads sharper than 6.25 m. A 41 km world at one metre per pixel would be a heavier satellite than the current 1–2 GB image, so the first satellite and mask match the heightmap: 8192 pixels, 5 m each. A finer image around a city can wait until that city is being built.

Terrain Builder settings to use when the project is created:

| Field | Value |
|---|---|
| Easting | 200000 |
| Northing | 0 |
| Terrain grid | 8192 × 8192 |
| Cell size | 5 m |
| World class | `aotearoa_realistic` |

## Where the three cities sit

North is up. These are targets for the heightmap, not street plans. When the relief is generated, each centre can slide onto the flattest harbour or plain inside its area. Cities stay the sizes below, and they stay apart.

```
y = 41 km  ·········  north coast and Auckland's outer harbour
           ·  Auckland, about 4.0 × 3.2 km, on the isthmus
           ·  (centre near x = 30 km, y = 36 km)
y = 33 km  ·········  farmland south of Auckland
           ·  about 9 km of open land
y = 25 km  ·········  Wellington, about 2.2 × 1.6 km, in the harbour bowl
           ·  (centre near x = 28 km, y = 24.5 km)
y = 21.5 km  Cook Strait, about 4 km of open water
y = 17.5 km  ·········  northern edge of the South Island
           ·  hills, then the plain
y = 8 km   ·········  Christchurch, about 3.2 × 2.8 km
           ·  (centre near x = 18 km, y = 8 km)
y = 0      ·········  south coast
```

Auckland to Wellington is about 12 km by land. Wellington to Christchurch is about 19 km, and about 4 km of that is the strait, so the crossing needs a boat. Each city is at least 3 km from the map edge.

The land around them is coast, farmland and bush, with one road corridor reserved from Auckland to Wellington and one from the strait south to Christchurch. No other towns go on this version.

## What each city has to feel like

Drawn later, on the pads this terrain leaves flat.

**Auckland / Tāmaki Makaurau.** Two harbours and a narrow neck of land between them, the way the real isthmus sits between the Waitematā and the Manukau. The built-up area follows that neck and the ridge, about 4.0 km east–west and 3.2 km north–south. Water on both sides, so the city cannot sprawl into a circle.

**Wellington / Te Whanganui-a-Tara.** A small flat bowl on the south coast of the North Island land, about 2.2 by 1.6 km, with steep hills behind it and the harbour opening toward the strait. Houses stay in the bowl. The hills stay bush.

**Christchurch / Ōtautahi.** A flat street grid on the eastern plain, about 3.2 by 2.8 km. The coast is to the east. A ridge stands in for the Port Hills on the south side of the city, with more hills to the west of the plain. The grid is the thing that should read as Christchurch. The cathedral, the port and the airport are points of interest and wait.

Names on the map use both languages where the current map already does: Auckland / Tāmaki Makaurau, Wellington / Te Whanganui-a-Tara, Christchurch / Ōtautahi.

## Where the shape comes from

Reuse the current terrain method, with a new window and a new scale.

The 25.6 km generator downloads public Terrarium elevation (AWS Open Data, from SRTM, GEBCO, LINZ and others), fits both islands into the square, and compresses the height so slopes stay walkable. That fit is what shrinks the cities. This map does not run that fit.

For each city, sample the real elevation and coastline around that city only, at a scale where the built-up area matches the sizes above. Sample a shortened corridor of real country for the land between Auckland and Wellington, and for the plain and hills around Christchurch. Join those pieces with sea, including a Cook Strait that is open water. Keep the same height rules that already work in game: the sea at 0, the shore above the water, and slopes clamped so a player can walk them. The current generator clamps slopes to 40 degrees and keeps the broad peaks under about 520 m before detail. Start from those limits and only change them if a city pad or a harbour comes out wrong.

Do not import the current `towns.csv`, the town object lists, or the points of interest. Those belong to the 25.6 km layout.

## Left for later

- Streets and vanilla buildings inside the three pads. Auckland first, then Wellington, then Christchurch.
- The road along each reserved corridor, then a railway if the roads are in.
- Points of interest: the harbours, the bridge, the airports, the cathedral, the ferry terminals, the Sky Tower.
- Every other town. Hamilton, Tauranga, Dunedin and the rest stay off this map until the three cities work.
- Custom building models. Those stay in [aotearoa-WIP](https://github.com/KeybroAU/aotearoa-WIP). This map uses vanilla buildings when the cities are filled in.
- Signs, loot, the paper map and the loading screen. Copy the approach from the current map once there is a world to put them on.

## First build, when we start

1. Heightmap, sea and surface mask for the 40.96 km square, with the three city areas and the strait in the places above.
2. A flat pad inside each city area, large enough for the footprint in the table, and above the water.
3. Terrain Builder project and a world that loads in DayZ, before any buildings.

The terrain is ready for cities when:

- The world is 40.96 km and loads.
- Auckland's pad is about 4.0 × 3.2 km, Wellington's about 2.2 × 1.6 km, and Christchurch's about 3.2 × 2.8 km.
- Open land separates Auckland and Wellington, and the strait between Wellington and Christchurch is open water.
- No other town is placed.
