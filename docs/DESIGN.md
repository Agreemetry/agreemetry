# Design system

Agreemetry's interface is built to support three kinds of work: rating material without bias, reading where a team agrees and disagrees, and interpreting reliability correctly. Colour is the main tool for the second and third, so every colour has one job and keeps it on every page. This document records those jobs, the values, how they were checked, and the rules for contributors.

The tokens live in [`src/ui/styles.css`](../src/ui/styles.css). Components refer to tokens by role, never to raw colour values.

## Principles

1. **Colour carries meaning, never decoration.** Each hue family stands for one idea. If a colour appears, it says something.
2. **Disagreement is information, not an error.** Red is reserved for errors and destructive actions. Disagreements use orange, so the interface never implies that a rater who disagrees has made a mistake.
3. **A rater working blind sees no agreement cues.** On the rating page, a rater's own progress (submitted, draft) uses the neutral brand indigo, never the agreement teal, because nothing is compared until disclosure. The rating options themselves are never coloured: colouring "include" green and "exclude" red would prime the judgment.
4. **Identity is stable.** Adjudicator R1 has the same colour on the dashboard, in every chart and on every judgment card.
5. **Colour never stands alone.** Every state badge has an icon and a word; every chart has a legend with counts, a tooltip and a table view; every tile has a label.
6. **Light and dark are each selected,** with steps chosen and checked for their own background, not produced by inverting one theme.

## Colour families

### Workflow states

The states form three families, ordered so the workflow bar reads from settled to pending.

| Family | State | Meaning | Light | Dark |
|---|---|---|---|---|
| Settled (teal) | Agreed | Independent judgments meet the agreement rule | `#20a28c` | `#23a48d` |
| | Resolved | A disagreement was settled through the resolution process | `#005f93` | `#3479c2` |
| Open (warm, by how much attention it needs) | Resolution proposed | A resolution is waiting for approval | `#d8981a` | `#bf8812` |
| | Escalated | Handed to the lead | `#a3352d` | `#c43c4c` |
| | Disagreement | Judgments are in and fail the rule, no action yet | `#e5742c` | `#d67a2e` |
| Pending (slate) | In progress | Some of the required judgments are in | `#64748b` | `#8a96aa` |
| | Awaiting judgments | None of the required judgments are in | `#94a3b8` | `#5d687c` |
| | Unassigned | No adjudicator yet | `#cbd5e1` | `#39424f` |

The pending states are deliberately low in colour: grey means there is nothing to compare yet. Within the slate ramp, more contrast with the background means further along.

Each state also has a text colour and a soft background for badges and highlighted values (for example `--dispute-ink` on `--dispute-soft`). The dashboard tiles use the same families: the agreement tile is teal, the disagreement tile orange, the resolved tile deep ocean, and the unresolved tile brick when anything is outstanding.

### Adjudicators

| Pseudonym | Light | Dark |
|---|---|---|
| R1 | `#2a78d6` blue | `#4a8fe6` |
| R2 | `#c2457a` magenta | `#d25f8f` |
| R3 | `#7a5cd6` violet | `#9077e6` |
| R4 | `#8f7400` gold | `#a88a12` |

These hues stay clear of the teal and warm families, so a rater is never mistaken for a workflow state. The colour comes from the pseudonym's number (`raterColor` in [`src/ui/components.tsx`](../src/ui/components.tsx)). Beyond four adjudicators no colour is assigned; hues are never generated or cycled, and charts with more than four series show a table instead.

### Brand and interface

| Role | Light | Dark | Used for |
|---|---|---|---|
| Brand indigo (`--accent`) | `#3b48c4` | `#97a2f7` | Actions, navigation, selection, the rater's own progress, and single estimates in charts |
| Page | `#f4f6fa` | `#0e1219` | Background behind cards |
| Surface | `#ffffff` | `#161b24` | Cards, tables, charts |
| Ink | `#101828` | `#e8ecf3` | Main text |
| Secondary ink | `#3f4a5c` | `#b6bfcd` | Descriptions |
| Muted | `#5d6779` | `#8f99ab` | Hints, axis labels |
| Error (`--critical`) | `#c4321f` | `#e5544a` | Errors and destructive actions only |

The logo is two overlapping circles, indigo and teal: two independent judgments, with the region where they agree filled in the agreement teal.

## Charts

- **Workflow bar.** One stacked bar in the state colours, with the legend grouped as Settled, Open and Pending and a count beside each state.
- **Reliability estimates.** Points and 95% intervals in brand indigo on one shared scale. The region below 0 is shaded faintly and the lines at 0 and 1 are labelled *chance* and *perfect*, so a negative coefficient reads as "worse than chance" without explanation. Interpretation bands stay in the caption as conventions, not standards.
- **Agreement matrix.** Two one-hue ramps: cells on the diagonal (same category, agreement) in teal, cells off it (disagreement) in orange, each darker with more items. Where disagreements concentrate shows at once, for example between adjacent points of a rubric.
- **Adjudicator charts.** Category use and judgments over time use the rater colours.
- Charts are drawn on a 640-unit canvas and capped at 760 pixels wide so their text stays at reading size.

## Typography

[Inter](https://rsms.me/inter/) (variable weight), bundled with the application through `@fontsource-variable/inter` under the SIL Open Font License 1.1. The browser only downloads the character subsets a page uses, and no font is fetched from a third party, so adjudicators' browsers make no outside requests. Numbers in tables use tabular figures so columns align.

## How the colours were checked

**Separation.** Neighbouring colours were compared in the order they appear in the workflow bar and the rater legend. Colour vision deficiency was simulated with the matrices of Machado, Oliveira and Fernandes (2009) at full severity, for protanopia and deuteranopia, and the smaller of the two distances is reported. Distance is the Euclidean distance in OKLab (Ottosson, 2020) multiplied by 100. The targets are at least 8 under simulated deficiency and at least 15 for full colour vision. Contrast is the WCAG 2 contrast ratio against the surface colour.

| Set | Closest neighbours, colour vision deficiency | Closest neighbours, full colour vision | Below 3:1 against the surface |
|---|---|---|---|
| States, light: the five coloured states | 19.8 | 19.9 | Resolution proposed (amber), 2.49:1 |
| States, light: all eight, with the pending greys | 15.5 | 15.6 | Also awaiting judgments (2.56:1) and unassigned (1.48:1) |
| States, dark: the five coloured states | 12.3 | 15.2 | None |
| States, dark: all eight, with the pending greys | 12.3 | 14.0 | Unassigned (1.70:1) |
| Raters, light | 15.0 | 19.1 | None |
| Raters, dark | 13.6 | 16.8 | None |

Amber and the pending greys fall below 3:1 against the surface. They always appear with a label and a count (legend entry or badge text), so colour is never the only cue. In the dark theme the two darkest greys, awaiting judgments and unassigned, are 14.0 apart for full colour vision, just under the target; they differ in lightness, sit together at the pending end of the bar, and are always labelled. Amber and orange are only 8.9 apart for full colour vision, so they are never placed side by side: escalated sits between them in the workflow bar.

**Text contrast.** Every text colour meets 4.5:1 on its background in both themes. Main and secondary text are above 8:1. The state text colours on their soft backgrounds range from 4.84:1 (disagreement text, light) to 8.84:1 (proposed text, dark).

**Behaviour.** The automated tests and the browser test, which checks the dark theme and a phone width of 390 pixels for horizontal scrolling, run on every push and pull request.

**References.** Machado, G. M., Oliveira, M. M., and Fernandes, L. A. F. (2009). A physiologically-based model for simulation of color vision deficiency. *IEEE Transactions on Visualization and Computer Graphics*, 15(6), 1291 to 1298. Ottosson, B. (2020). A perceptual color space for image processing. https://bottosson.github.io/posts/oklab/. World Wide Web Consortium (2018). *Web Content Accessibility Guidelines (WCAG) 2.1*.

## Rules for contributors

- Use the tokens. Do not write colour values in components; if a new role is needed, add a token in both themes and document it here.
- Pick the family by meaning. A new workflow state joins the family it belongs to and must pass the palette checks against its neighbours in the workflow bar.
- Keep red for errors. Keep agreement teal out of anything a blind rater sees.
- Give every coloured mark a word next to it: a label, a legend entry, a tooltip or a table.
- Check both themes and phone width before opening a pull request.
