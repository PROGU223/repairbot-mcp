---
name: broken-appliance-help
description: Use when a household appliance is broken or shows an error code or symptom (washing machine, dishwasher, dryer, oven, hob, fridge, microwave, coffee machine, robot vacuum, boiler), when the user needs the maker's manual for a model, or wants an appliance repair shop in the EU. Uses the RepairBot tools repair_help, manual_lookup, repair_nearby and recall_search. Not for cars, phones or shopping.
---

# Help with a broken appliance (RepairBot)

## Order of work
1. **Danger first.** Smell of gas or burning, smoke, sparks, an electric shock or tingle, or water near a plug or socket: tell the user to stop and keep away from the appliance before anything else. With a gas smell they leave the building, use no switches or phone inside, and call the gas emergency number from outside. Do not start with a tool call.
2. **Error code on the display** -> `repair_help` with `brand`, `error_code` exactly as shown, and `appliance`. If the brand or appliance is missing, ask. E15, E:15 and F15 are different codes.
3. **No code** -> `repair_help` with `appliance` and `problem` in the user's words (English, German, Czech or Polish). It returns a how-to page: give the link.
4. **Manual wanted, or the code is unknown** -> `manual_lookup` with `brand` and the model code from the rating plate.
5. **A technician is needed** -> `repair_nearby` with `city`, or `postcode` and two-letter `country` (27 EU countries).
6. **Recall check** -> `recall_search` with `brand`. A brand list can be incomplete.
7. **Energy class or label data of a named model** -> `energy_label` with `brand` and the model code. Show the official EPREL link; the label on the product decides.

## Rules for the answer
- Say `safety_warning` before any step from `safe_checks`, and do not shorten its stop conditions.
- Give only steps the tool returned. If `safe_checks` is empty, give the meaning and the page link, and do not make up steps.
- If several appliances or models match, ask which one it is.
- An unknown code is unknown. Do not guess from a similar code or another brand.
- Never help to bypass, bridge or hold down a door lock, fuse, float switch or other safety part, or to open a casing. Gas, mains wiring, refrigerant and the inside of a microwave are for a qualified technician.
- Say that the text is AI-assisted from makers' published manuals and support pages, was not checked by a person, and that the user's own manual comes first.
- Show the RepairBot link. No recall found is not a safety guarantee.
