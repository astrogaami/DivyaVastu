# DivyaVastu

**A Vastu tool that reads the horoscope as well as the floor plan.**
Free, open source, runs in your browser. One HTML file, no install, no account, no server. Your chart and your house plan never leave your computer.

By Astrogaami · www.astrogaami.com

---

## What it is

Most Vastu tools give the same rules to every house. DivyaVastu adds a second question: what does *this person's horoscope* say about each room and direction?

It is two single-file tools that talk to each other:

| Tool | Job |
|---|---|
| **DivyaVastu** | Takes the birth chart, and turns it into a Vastu report for a plot or a house. |
| **DivyaVastu Designer** | A quick sketch tool. You draw the plot and rooms as rectangles, add doors, windows and fixtures, and save a survey file. |

Draw the house in the Designer, load the file in DivyaVastu, and get a scored report.

## What it does

**From the horoscope (works with a chart exported from JHora)**
- Gives each room type its good and avoid zones from the chart: kitchen, bedroom, toilet, mandir, study, stairs, entry, water, and more.
- Shows the Rahu and Ketu roles (entry and block, or the older toilet and exit reading).
- Draws the plot plan, room by room, with wall guides and do's and don'ts.
- Lets you choose House, Rashi or Hybrid directions, and Home or Company mode.

**From a house survey**
- Scores the whole house, floor by floor, from underground to terrace.
- Reads room placement, main door, windows and doors, centre kept free, toilet or kitchen stacked over each other, staircase, lift, shoe rack, washing machine, mirror, tree, tank, septic, borewell and more.
- Reads the plot: cuts and extensions, road and T-junction, slope, soil, level against the road, neighbours and nearby places.
- Works on tilted plots. The Designer records the plot's north bearing, and zones turn with it.
- Suggests swaps when two rooms would both do better in each other's place.
- Checks each room against the chart's zone, so you see where the house and the horoscope agree and disagree.

**Reports**
- A single-house report and a two-plot comparison ("buy A or B") with a plain-language verdict.
- Opens in a new tab. Use Print to save as PDF.
- Every result carries a plain-language line and a label: Classic, Classic (adapted), MahaVastu or Kerala.

**Calculators**
- Handy proportion and measure calculators for plot, wall and room work.

## Who can benefit

- **Home owners and buyers.** Compare two plots, or check a house before you buy or build. See which problems are fixable and which are fixed by the site.
- **Vastu consultants.** Survey a house quickly, get a consistent checklist, and hand the client a clean report.
- **Jyotishis.** Add a property view to a chart reading, without redoing the room work by hand.
- **Architects and builders.** Test a layout against Vastu early, when moving a room costs nothing.
- **Students and researchers.** All rules sit in one visible config, with the school and source named. You can read them, argue with them and change them.

## How it works, in short

- **Rules are data, not code.** Room rules, weights, grades and plot checks live in editable tables. Change the table, and the tool and the report change.
- **Schools are switchable.** Classic (8 or 16 zones), MahaVastu and Kerala views.
- **Zones.** Judged by compass angle from the plot centre, or by a 3×3 grid. The 16-zone school always uses angles.
- **Scores.** 80 and above is Strong, 65 and above Good, 50 and above Fair, below that Needs work. A critical issue caps the grade at Fair.
- **Honest labels.** Each rule says whether it comes from a classical text, a school, or common practice.

## What it imports and what it computes

- **Imported:** the birth chart (planets, signs, houses) from JHora.
- **Computed here:** the direction zones, the room and plot verdicts, the chart match, scores, swaps and the reports.

## Please read: what it is not

- It is **guidance, not a prediction**. A high score means the house follows the rules well. It does not promise results in life.
- Many rules (lift, shoe rack, washing machine and similar) are **common practice, not verses**. They are marked "Classic (adapted)". Their weights are a judgement call and have not been tested against real outcomes.
- It is **not a building or engineering tool**. It does not check structure, drainage, fire safety or local building rules.
- It is **not a substitute for a trained Vastu or Jyotisha consultant**, a licensed architect or an engineer.
- Not built yet: the 45-deity Vastu Purusha map with entrance padas, property astrology from the 4th lord and dasha, and construction muhurta.

## Getting started

1. Open `DivyaVastu.html` in any modern browser.
2. Click **Chart data** and bring in the horoscope from JHora.
3. For a house plan: open `DivyaVastu_Designer.html`, draw the plot and rooms, and save the survey file.
4. In DivyaVastu, click **Survey** and load the file. Load a second file to compare two plots.
5. Click **Report**, and use Print to save a PDF.

Two sample plots are included so you can try it at once. The survey file format is described in `DivyaVastu_survey_format_v2.md`.

## Contributing

Welcome:
- Rule corrections, with a source (verse, book, teacher, or field experience).
- Real house cases to tune the weights. Please remove names and addresses.
- Translations of rule wording and reports.
- Bug reports with the survey file that shows the problem.

Please keep the rule tables as the single place for rules, and keep each rule's plain-language line and source label.

## Licence

*(Choose before publishing. MIT or Apache 2.0 are common for tools like this; CC BY-SA suits the rule text and knowledge tables if you want them shared back.)*

## Credits

Built under the pen name Astrogaami. Offered with gratitude to the teachers and traditions this knowledge comes from, and to the goddess Bala Tripura Sundari.

**लक्ष्मीनारायण कटाक्ष सिद्धिरस्तु**

---
www.astrogaami.com | astrogaami@gmail.com | +91-8500-74-1729
