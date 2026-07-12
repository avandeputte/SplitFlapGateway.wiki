# Flaps & character sets

**What's printed on your reels is your choice — and the firmware adapts to it.**

On Adam's original firmware the character set is fixed: the reel is what the firmware
expects, and that's that. The **[Universal Firmware](Module-Firmware)** (v31+) makes both
the **flap count** and the **character set** *configurable per module* and stores them in
the module's EEPROM. That's what lets you print a reel with `É`, `Ö` or `Ñ` on it — or a
reel with no punctuation at all — and have text land on the right flap.

This is one of the bigger differentiators of the Universal Firmware, and it's what makes
the companion's **[localization](Companion#localization)** actually show up on the wall
rather than as blanks.

## How it works

Each module stores two things you can change:

| | |
|---|---|
| **Flap count** | `1`–`64`. It drives the step maths (`index × totalSteps ÷ count`), so it must match the real reel. |
| **Character set** | The ordered character at each flap index. Index `0` is always the **blank / home** flap. |

Send a character (`m<ID>-É`) and the module looks it up in *its* set and turns to that
flap. If the character isn't on the reel, the module **homes** — a visible, predictable
"I can't show that" rather than silence.

**Setting it** — easiest from the **[Gateway's](Gateway) Modules tab** (**ℹ Info** → *Flap
Set*, on v31+ modules). Over the bus it's the `N` command, which works direct, **by
broadcast** (configure a whole wall in one shot) or by serial number:

```text
m<ID>N<count>:<chars>      one module
m*N<count>:<chars>         every module on the bus
```

Both parts are independent — set the count, the characters, or both. They persist in
EEPROM and survive a reflash (as long as you wrote the `EESAVE` fuse; see
[Module Firmware](Module-Firmware#1-flash)).

## The 64-flap budget

A reel holds at most **64** flaps, so a character set is a zero-sum choice. The fixed
costs:

| Slot | Count |
|---|---|
| Blank / home flap (index 0) | 1 |
| `A`–`Z` | 26 |
| `0`–`9` | 10 |
| Colour flaps `r o y g b p w` | 7 |
| **Subtotal** | **44** |
| **Left for punctuation + accents + currency** | **20** |

So every accented letter you print costs you a punctuation mark or a colour flap.
Thirteen French accents (`ÀÂÇÈÉÊËÎÏÔÙÛÜ`) eat most of the budget on their own.

## The default (English) set

This is what a module ships with — no accents, a full punctuation run, all seven colours:

```text
 ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$&()-+=;q:%'.,/?*roygbpw
```

*(In printed listings a `q` in the punctuation run stands in for the double-quote flap.)*

**If you don't want accents, stop here — use the default set.** Nothing else in the stack
requires them. The companion will simply blank (or home) anything your reel can't show.

## Starter sets by locale

A starting point, **not a prescription** — what you print is 100% up to you. Each row below
is exactly 64 unique flaps, all printable on a Windows-1252 wall, built as:

> blank + `A–Z` + the locale's accents + `0–9` + its currency symbol + as much punctuation
> as still fits + the seven colour flaps

| Locale | Language | Accents | 64-flap set (`␣` = the blank / home flap, index 0) |
|---|---|:-:|---|
| `en-US` | English (US) | 0 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789$!?.,'-:%&()@#+=/;*"roygbpw` |
| `en-GB` | English (UK) | 0 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789£!?.,'-:%&()@#+=/;*"roygbpw` |
| `fr-FR` | French | 13 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÀÂÇÈÉÊËÎÏÔÙÛÜ0123456789€!?.,'-roygbpw` |
| `de-DE` | German | 4 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÄÖÜß0123456789€!?.,'-:%&()@#+=roygbpw` |
| `es-ES` | Spanish | 7 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÁÉÍÑÓÚÜ0123456789€!?.,'-:%&()@roygbpw` |
| `it-IT` | Italian | 6 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÀÈÉÌÒÙ0123456789€!?.,'-:%&()@#roygbpw` |
| `pt-PT` | Portuguese | 12 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÀÁÂÃÇÉÊÍÓÔÕÚ0123456789€!?.,'-:roygbpw` |
| `nl-NL` | Dutch | 7 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÁÉËÍÓÚÜ0123456789€!?.,'-:%&()@roygbpw` |
| `sv-SE` | Swedish | 3 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÅÄÖ0123456789€!?.,'-:%&()@#+=/roygbpw` |
| `da-DK` | Danish | 3 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÆØÅ0123456789€!?.,'-:%&()@#+=/roygbpw` |
| `nb-NO` | Norwegian | 3 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÆØÅ0123456789€!?.,'-:%&()@#+=/roygbpw` |
| `fi-FI` | Finnish | 3 | `␣ABCDEFGHIJKLMNOPQRSTUVWXYZÄÖÅ0123456789€!?.,'-:%&()@#+=/roygbpw` |

Trim or reorder freely: drop the colour flaps to buy four more accents, drop `@ # % &` if
you never show them, or print a 40-flap reel and set `count` to 40. The firmware only
needs the count and the set to *match what you actually printed*.

## How this relates to the rest of the stack

- **[Companion](Companion) localization** picks the *words* (French app text, `9 JUILLET`,
  `1 234,50`). Whether those words can be *shown* depends on your reels. Language and
  flaps are independent settings — set both.
- The companion **never polices characters**: it sends what the app produced, and each
  module shows it or homes. So a mixed wall (some reels with accents, some without) is
  fine — it just degrades per module.
- Text is handled as **Windows-1252**, which is why the character sets above stay inside
  that code page.
- On the **[Matrix Portal Gateway](Matrix-Portal-Gateway)** there are no printed flaps at
  all — its virtual reels carry the full printable set, so accents and lowercase come free.

---
**Next:** [Module Firmware](Module-Firmware) · [Companion](Companion)
