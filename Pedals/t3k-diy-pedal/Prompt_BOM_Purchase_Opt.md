# BOM Purchase Optimization

## Goal

Examine the [BOM](https://github.com/tone-3000/t3k-diy-pedal/blob/main/hardware/pcb/bom.csv)
for the TONE3000 × Daisy DIY Pedal and produce a purchase plan: for every line
item, find a part I can buy, from which vendor, at what price, and the
total cost of the order.

## Source Files

Use the local clone of the upstream repo, set by the "Local repo" parameter.
Treat it as read-only.

1. Run `git fetch` in the clone and compare it with `origin/main`. If the
   clone is behind, use the `origin/main` versions
   (`git show origin/main:<path>`) and say so in the report. Do not pull or
   change the clone.
2. Record the commit hash you used in the report.
3. Use these files in `hardware/pcb/`:
   - `bom.csv`: the BOM to source.
   - `bom-kicad.csv`: the BOM exported from KiCad. Compare it with `bom.csv`
     and report any differences in references, values, or quantities.
   - `nam-pedal-diy.kicad_pcb` and `prj_lib.pretty/`: footprint geometry,
     for example the custom `Pedal:POT_16MM` footprint, jack pads, and the
     footprints for parts that have none in `bom.csv` (SW1, RV7).
   - `nam-pedal-diy.kicad_sch` and `schematic.pdf`: circuit context, such as
     the supply voltage for capacitor voltage ratings.

If the clone is missing, use the raw upstream file:
<https://raw.githubusercontent.com/tone-3000/t3k-diy-pedal/main/hardware/pcb/bom.csv>

## Parameters

Change these before running the prompt.

| Parameter         | Value | Notes                                                      |
|-------------------|-------|------------------------------------------------------------|
| Local repo        | `/Users/jonesmic/Builds/t3k-diy-pedal` | Local clone of the upstream repo |
| Builds            | 3     | Multiply every BOM `Qty` by this number                    |
| Spares            | Yes   | Pad cheap parts with spares (see "Quantities" below)       |
| Spare threshold   | $1.00 | Only parts with a unit price below this get spares         |
| Spare amount      | 20%   | Extra on top of the needed quantity, at least 1 per line   |
| Price tolerance   | 15%   | Prices within this much count as "similar"                 |
| Ship-to           | USA   | Used to estimate shipping costs                            |

## Vendor Priority

If prices are similar (within the price tolerance), choose vendors in this order:

1. [SynthCube](https://synthcube.com)
2. [Small Bear Electronics](https://smallbear-electronics.mybigcommerce.com/)
3. [Tayda Electronics](https://www.taydaelectronics.com)

Note: Small Bear Electronics and SynthCube are run by the same organization, so
they may carry the same parts at the same prices. Check both before falling
back to Tayda.

Special cases:

- `A1` Electrosmith Daisy Seed: SynthCube sells it, so include it in the
  normal vendor search, with [Electrosmith](https://daisy.audio) as the
  alternative. The variant must match the BOM (Rev4, as linked in the BOM),
  including the memory option. If SynthCube's listing is a different variant or
  revision, report it. Do not treat it as equivalent.
- USB-C extension: only from [Adafruit](https://www.adafruit.com/product/6069).
  Leave it out of the vendor optimization.

## Rules

### Match the spec and footprint

A substitute must fit the PCB and work the same way as the original part. Use
the `Footprint` column, not only `Value`. Check:

- **Lead pitch and body size:** For example, `C_Rect_L7.2mm_W2.5mm_P5.00mm` is
  a film box capacitor with 5 mm pitch. `CP_Radial_D5.0mm_P2.00mm` is a 5 mm
  diameter electrolytic with 2 mm pitch.
- **Voltage rating:** The rating must be equal to or higher than the BOM value.
  Do not use a part rated below the supply voltage.
- **Pots:** 16 mm, PC-mount, the same taper (`B` = linear), and the same shaft
  style as the knobs.
- **Switches:**
  - Footswitch: 3PDT **momentary**, not latching.
  - Rotary switch: the BOM's part is Alpha SR2511, 3-pole 4-position.
- **Jacks:** The footprint must match what the PCB expects.
- **Knobs:** They must fit the shafts of the chosen pots and rotary switch.
  Account for the 6 mm to 6.35 mm adapter sleeve.

### Report BOM discrepancies

Report any case where the BOM's linked part does not match its footprint. For
example, check that:

- the linked 100 µF capacitor's diameter fits the 5 mm footprint
- the linked jack fits the `Neutrik_NMJ6HCD2_Horizontal` footprint

Do not fix these silently. List them in the report.

### Include unpriced lines

The IC socket, female headers, and trimpot have no price in the BOM. Price them
like every other line.

### Quantities

Work out the quantities for each line in this order:

1. **Need Qty** = BOM `Qty` × Builds.
2. **Spares:** if Spares is Yes and the unit price is below the spare
   threshold, add the spare amount (rounded up, at least 1). Parts at or above
   the threshold get no spares. Examples are the Daisy Seed, the enclosure,
   the footswitch, the rotary switch, and the jacks. If a part is close to the
   threshold, say how you classified it.
3. **Buy Qty:** round up to the vendor's pack size or minimum order quantity.
   If the pack size already covers the spares, do not buy an extra pack. For
   example, 3 builds × 1 resistor = 3, and one pack of 10 already includes the
   spares.
4. **Price breaks:** if a larger quantity costs less in total because of a
   volume price break, buy the larger quantity and note it.

Report the quantity actually purchased and the extended cost, not just the
unit price.

### Shipping and order consolidation

- Consider shipping costs and free-shipping thresholds. If splitting an order
  across several vendors costs more in shipping than it saves, consolidate it.
- If the optimal choice for a line differs from the per-line vendor priority,
  say so.

### Verify; do not guess

- Every product link must be a real, live product page that you visited.
  Do not invent part numbers or URLs.
- If a vendor does not stock a part, or it is out of stock, say so.
- Record the date the prices were checked.

## Deliverables

Write the output files to this directory.

### 1. `bom_purchase_plan.csv`

One row per BOM line, with these columns:

`Reference, Value, Footprint, BOM Qty, Need Qty, Spare Qty, Buy Qty, Vendor, Vendor SKU, Description, URL, Unit Price, Pack Size, Extended Price, In Stock, Alt Vendor, Alt URL, Alt Price, Notes`

### 2. `bom_purchase_plan.md`

A summary report containing:

- **Per-vendor cart:** each vendor's items, subtotal, estimated shipping, and
  total.
- **Grand total and cost per build:** the grand total divided by Builds.
  Compare it with the BOM's `Price per unit` × `Qty`, summed and multiplied by
  Builds. Treat that sum as the all-Tayda baseline.
- **Spares:** how many spares of each part you will have left over after all
  builds, and what padding them cost.
- **Discrepancies:** BOM and footprint mismatches, and any substitutions with
  the reason for each.
- **Unresolved items:** anything you could not source.
- **Date:** when the prices were checked.

## Process

1. Fetch the BOM and normalize it.
   - Fix stray whitespace or tab characters in the price column.
   - Expand pack pricing, for example `0.015 (pack of 10)`.
2. Work out the requirements for each line from its `Value`, `Footprint`, and
   `Datasheet`.
3. Search SynthCube, then Small Bear, then Tayda, and record every option you
   find.
4. Choose a vendor for each line using price, the vendor priority, and
   shipping consolidation.
5. Write the deliverables.
6. In your final message, give the grand total, the vendor split, and the main
   issues found.
