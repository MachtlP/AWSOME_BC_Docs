# Read the Map

The map shows up to three sources. All of them are coloured by the same variable: the one picked with
**Classify** (default [Sk38_CCL](panels.md#sk38_ccl)). Points that the current filters exclude are greyed out.

## Hexagons

*Source: Semi-Distr.* Each 15 km hexagon gets one simulation per elevation band.

<div class="grid" markdown>

![How to read a hexagon](assets/images/mountain_icon.svg)

<div markdown>

**Fill:** the colour of the hexagon's **most critical band**.

**Mountain icon:** one level per band, from the bottom: **below treeline → treeline → alpine**. Each level shows
that band's class.

| Level colour | Meaning |
|---|---|
| <span class="chip c-none">White</span> | no value for the variable that colours the map |
| <span class="chip c-filtered">Light grey</span> | removed by the current filters |
| <span class="chip c-missing">Dark grey</span> | the band doesn't exist here (no terrain in that elevation range) |

**Hover** a level for that band's values. **Click** it for its details. If several aspects are selected, the most
critical aspect counts.

</div>
</div>

![Rogers Pass: 15 km hexagons with their mountain icons, the 2.5 km grid cells underneath and the Fidelity station](assets/images/map_rogers_hex.jpg)

## Grid Cells

*Source: Fully gridded.* One simulation per 2.5 km HRDPS cell.

- Each cell is filled with its **most critical selected aspect**.
- Thin grey lines mark the cells. The black line is the operation's outline.
- Cells have no icon. Their band follows from their elevation.

## Stations

*Source: Stations.* One marker per station and slope (flat + 8 aspects). The marker label shows the value of the
labelling variable (see the badge at the top right of the map). [List of stations →](operations.md)

## Avalanche Problem Wedges { #problem-wedges }

While [Avalanche Problem](panels.md#grain-type) colours the map, a hexagon, grid cell or station with several problems
is split into **equal wedges**, one per problem.

<div class="grid" markdown>

![Avalanche problems over the Whistler area: hexagons and grid cells split into wedges](assets/images/map_problem_wedges.jpg)

<div markdown>

| Problems | Split |
|---|---|
| 1 | filled completely |
| 2 | two halves |
| 3 and more | thirds, quarters, … |

- The **main problem is on the left**, the others follow clockwise.
- **!** marks a **natural** problem. For now only the main problem can have one.
- The **mountain icon** shows the main problem of each band.
- With hexagons on the map, the small cells have no **!**. Switch off the hexagons under **Sources** to see it.
- **Click** a point for its [timeline and weak layers](panels.md#problem-timeline).

</div>
</div>

## Wind Arrows

Arrows appear while **Wind 24 h Mean** or **Gust 24 h Max** colours the map or has a class selected.

<div class="grid" markdown>

![Wind arrows over Rogers Pass](assets/images/map_wind_arrows.jpg)

<div markdown>

- **Direction:** the arrow points **downwind**, i.e. where the wind blows *to*. The arrowhead points at the lee
  slopes.
- **Size:** grows with the speed.
- **Colour:** the wind class.
- One arrow per hexagon (in its upper part, clear of the icon), grid cell and station. Where arrows would overlap,
  the strongest wind is kept.

!!! warning "Opposite conventions"
    The arrows show where the wind blows **to**. The [Wind Direction 24 h](panels.md#dw24) panel counts where it
    blows **from**.

</div>
</div>

## Map Controls

| Control | Does |
|---|---|
| :material-plus: / :material-minus: | zoom |
| :material-image-filter-hdr: | 3D terrain on or off |
| :material-navigation: compass | drag to rotate, click to point north again |
