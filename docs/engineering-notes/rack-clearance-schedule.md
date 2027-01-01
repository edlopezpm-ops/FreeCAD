<!-- (kommiBo) Source-reviewed engineering note; optional diagnostic. -->
# Calculate deck elevations and nominal vertical gaps

`LEVEL_ELEVATIONS` locates the bottom of each horizontal beam. The deck begins at
the beam's top, so the top-of-deck elevation includes both beam height and deck
thickness. This distinction matters when reading a front elevation.

| Level | Beam bottom | Beam top | Deck top | Gap above deck |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 900 | 1040 | 1095 | 1205 to level-2 beam bottom |
| 2 | 2300 | 2440 | 2495 | 1205 to level-3 beam bottom |
| 3 | 3700 | 3840 | 3895 | 305 to upright top |

All values are millimeters. The example derives these values from the literal
parameters, prints a row per level, and asserts positive gaps. The top-level
comparison is to `RACK_HEIGHT`, which is an upright extent rather than a modeled
roof or overhead obstruction. Floor-to-first-beam space is a separate measurement.

Expected output is the table's numerical schedule. It is an analytical reading of
the current rectangular geometry; it does not account for pallet height, load
deflection, equipment access, protective devices, or operational clearances. The
modeled deck is a solid visual box despite its `WireDeck_Visual` name. Do not use
these gaps to specify an installed rack without the appropriate engineered design
and site requirements.

## Run the complete example

Run from the repository root with Python 3; no FreeCAD runtime is loaded.

```shell
python docs/examples/rack-clearance-schedule.py
```

[Complete example](../examples/rack-clearance-schedule.py). The script is intended to be run as supplied.

## Find the zero-gap boundary

A schedule can have strictly increasing beam elevations and still fail the gap
check. Keep the first beam fixed and move the second beam bottom through the
first deck top. Paste this into Python 3 from the repository root. The existing
recipe prints the baseline first and supplies the dimensions for the calculation.

```python
import runpy

# (kommiBo) Vary the second elevation in memory and keep the source model intact.
p = runpy.run_path("docs/examples/rack-clearance-schedule.py")["p"]
first = p["LEVEL_ELEVATIONS"][0]
deck_top = first + p["BEAM_HEIGHT"] + p["DECK_THICKNESS"]

for second, expected_gap in [(1048, -47), (1095, 0), (1142, 47)]:
    assert first < second
    gap = second - deck_top
    assert gap == expected_gap
    print(second, gap, gap > 0)
```

All three elevations in millimeters exceed the first beam bottom at 900 mm.
At 1048 mm the vertical ranges overlap by 47 mm. At 1095 mm the two elevations
coincide. Only 1142 mm passes the recipe's strict positive-gap check. This
calculation compares Z intervals alone. A physical interference check would
also need the X and Y extents.

## Source anchors

- [`FreeCAD_WHRackDesign/WarehouseRack3x3.py`: `LEVEL_ELEVATIONS`](../../FreeCAD_WHRackDesign/WarehouseRack3x3.py#L32).
- [`FreeCAD_WHRackDesign/WarehouseRack3x3.py`: `create_beam_level`](../../FreeCAD_WHRackDesign/WarehouseRack3x3.py#L107).
