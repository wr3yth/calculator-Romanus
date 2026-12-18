# Calculator Romanus

**A Roman-native calculator — not a decimal calculator wearing Roman numerals as a costume.**

Calculator Romanus is a self-contained HTML tool that reckons the way a Roman would have reckoned: on a counting board, with stones (*calculi*), in additive numerals that have no zero, in twelfths (*unciae*), and with the practical field formulas of Columella. It is a reconstruction of a *cognitive path*, not a re-skin of a modern calculator.

Part of a larger project to map the mathematical worlds that human cultures have built — and to make each world's contracts visible by putting it next to another.

---

## What it is

Most "Roman calculators" take a modern decimal calculator and swap the digits for `I V X L C D M`. That misses the point. The Roman world did not have a place-value system, did not have zero, did not have negative numbers, did not have decimal fractions, and did not calculate by writing numerals — it calculated by *moving counters on a board*, then recording the result.

Calculator Romanus tries to be honest about that. It shows the Roman *method*, not just the Roman *result*.

## What it does

- **Working counting board (abacus)** — click a column to place a counter, click again to remove one. Read the board into a Roman numeral. This is the Roman working instrument; the numeral is only the record.
- **Additive/subtractive numeral engine** — parses and renders Roman numerals with the vinculum (overline) for large values: `_V` = 5,000, `_M` = 1,000,000.
- **Reckoning operations** — add, subtract, multiply, divide, each explained in the Roman manner (combine and simplify; cancel matching symbols; repeated addition; repeated subtraction). Subtraction refuses to go negative, because the Romans had no negative numbers.
- **Duodecimal fractions** — the twelve *unciae* of the *as*: uncia, sextans, quadrans, triens, quincunx, semis, septunx, bes, dodrans, dextans, deunx, as.
- **Field surveying (*agrimensura*)** — rectangle, triangle, circle, semicircle, trapezium, and solids (block, cylinder). Circle and semicircle use **Columella's rule** (`D × D × 11 ÷ 14`), not modern π. Areas are expressed in *iugera* and *scripula*.
- **Land-unit converter** — square *pedes* → *iugera* and *heredia* (1 *iugerum* = 28,800 sq ft; 2 *iugera* = 1 *heredium*).
- **Measures glossary** — *pes*, *passus*, *actus*, *iugerum*, *heredium*, *uncia*, *scripulum*, *modius*.
- **School of the Abacus (*Schola*)** — eight short lessons on how Romans reckoned, taught, and measured.
- **Hover explanations on every control** — every button, input, and label explains itself. The tool is meant to be readable by someone with no prior context.

## What it is not

- **Not a surviving ancient device.** This is a historically informed reconstruction for learning. The Roman world was diverse and changed over centuries; Greek theoretical geometry, Roman practical reckoning, and local measurement traditions overlapped.
- **Not a full "free of contracts" calculator.** The numeral keypad is a modern convenience for checking written results. Romans commonly reckoned with counters, fingers, and memorised tables.
- **Not the whole project.** It is one specimen in a larger ecosystem of historical mathematical paradigms. See *Ecosystem* below.

## The Roman contracts

The tool makes the Roman worldview explicit. These are the assumptions it commits to — and what it refuses:

| Contract | Roman rule | What it forbids |
|---|---|---|
| Zero | There is no zero. An empty board is *nothing placed*. | Zero as a number |
| Negatives | Subtraction that would go below nothing is refused. | Negative numbers |
| Fractions | Twelfths of the *as* (*unciae*), named portions. | Decimal fractions |
| Numerals | Additive and subtractive; no place value. | Positional notation |
| Area | Columella's practical rules (`11 ÷ 14` for circles). | Theorems, proofs |
| Method | Stones on a board, fingers, memorised tables. | Written column arithmetic |

Each of these is a *choice*, not a necessity. The tool exists to make the choice visible.

## Usage

Open `calculator-romanus.html` in any modern browser. No build step, no dependencies, no network calls. Everything is in one file.

```bash
# clone and open
git clone <repo-url>
cd calculator-romanus
open calculator-romanus.html   # or: xdg-open, start, double-click
