# Soil-nail coupler selection — Type 1 vs Type 2

**Project drawing language:** `HOT DIP GALVANIZED TYPE 2 HIGH YIELD DEFORMED BAR` plus `APPROVED CONNECTOR COVERED WITH HEAT-SHRINKABLE SLEEVE, AS NECESSARY`.

Do **not** treat “Type 2 bar” as “Type 2 coupler”.

## Two different “Type 2”s

| Term | Meaning |
|------|--------|
| Type 2 high yield deformed bar | Soil-nail tendon: CS2 Grade 500B HY deformed bar, hot-dip galvanized. Older HK drawings call this “Type 2” bar (vs mild steel Type 1). |
| Type 1 coupler | CoP for Structural Use of Concrete 2013 **cl. 3.2.8.3** — non-ductility splice. Permanent elongation ≤ 0.1 mm at 0.6fy; static tension ≥ specified bar strength. BD CDB lists many Type 1 products **for soil nail works**. |
| Type 2 coupler | CoP **cl. 3.2.8.4** — ductility splice; bar-break; typically ≥100% Rm or 125% fy. Used for pile caps / superstructure. Quality conditions: BD SE-SA24. |

## Default choice on this project

**Use Type 1 coupler** when all of the following hold:

1. The splice only joins soil-nail bar segments (typical 3–6 m pieces to make total length).
2. The product is on the BD Central Data Bank for **soil nail works** at the specified diameter (25 / 32 / 40 mm).
3. Tests meet CoP cl. 3.2.8.3.
4. Coupler is hot-dip galvanized; after assembly a **heat-shrinkable sleeve + mastic** restores corrosion protection (Geoguide 7).
5. Outside diameter still allows corrugated sheath, centralizers at 1500 c/c max, and grout annulus.

**Use Type 2 coupler only if** the RGE/RSE places the splice in a ductile RC element (nail-head structure / frame) or the approved specification names cl. 3.2.8.4. Type 2 is not a corrosion upgrade.

If a single bar length covers the designed nail, **do not use a coupler**.

## Site QC (T3 hold points)

- [ ] CDB ref + diameter + “soil nail works” match approved plans
- [ ] Mill certs: bar Grade 500B + HDG; coupler batch
- [ ] Sample tensile tests per approval / CDB rate
- [ ] Thread length and torque per manufacturer
- [ ] Damaged zinc repaired with approved system
- [ ] Heat-shrink fully covers coupler and a length of bar each side; no open ends after cooling
- [ ] Centralizer not sitting on the sleeve (keeps sheath concentric)
- [ ] Integrity copper wire (min. 2 mm, subdued colour) not trapped in the thread

## Interview line (Attribute 1)

“On the standard detail the words Type 2 describe the hot-dip galvanized high-yield bar. The connector is a CoP Type 1 coupler accepted by BD for soil-nail works, wrapped with a heat-shrink sleeve so Geoguide 7 corrosion continuity is not broken at the joint. I would only specify a Type 2 (ductility) coupler if the splice sat in a structural element that required cl. 3.2.8.4.”

## References

- Geoguide 7 (2023): coupler + heat-shrinkable sleeve as corrosion measure
- CoP Structural Use of Concrete 2013 cl. 3.2.8.3 / 3.2.8.4
- BD Central Data Bank — mechanical couplers for soil nail works
- BD SE-SA24 — Type 2 coupler quality conditions (only if Type 2 is used)
