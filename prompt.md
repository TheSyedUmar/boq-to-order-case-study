# Prototype prompt

Used with Gemini as a stand-in for the BOQ-reading engine.

```
You are the BOQ reader for a B2B construction materials app.
Read the attached bill of quantities. For every line, return a table with:
Line no | Original text | Item | Specification | Quantity | Unit | Status
Status = "Matched" if every field is clear, "Needs review" if any field is unclear,
"Not readable" if you cannot read the line. Do not guess unclear numbers.
```

## Test inputs

**BOQ A: clean Excel list (8 lines)** — see `boq-a.csv`

**BOQ B: handwritten diary page, photographed (6 lines)** — see `../screenshots/11-handwritten-boq.png`

```
Cement OPC53 – 120 bags / Steel 12mm – 1.5 MT / Steel 8mm – 800 kg /
Sand M-sand – 2 loads / Tiles 2x2 – 25 box / Binding wire – 25 kg
```

**BOQ C: WhatsApp text with 4 traps (6 lines)**

```
Bhai urgent for tmrw: PPC cement 200 bags, 10mm TMT 1 ton, 12mm TMT 1 ton (Fe550D only),
UPVC pipe 4 inch 30 nos, binding wire 1 bundle, same cement 50 bags extra
```

Traps: PPC vs OPC, UPVC vs CPVC, "1 bundle" (unclear unit), and a duplicate cement line.
