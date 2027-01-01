---
title: Show a repair answer safely
---
# Show a repair answer safely

A repair answer can send someone to a machine full of hot water. These rules keep your app from leaving out the part that matters.

## Put the warning first

An answer can hold several entries for one code. Collect every `safety_warning` and show them before the first meaning or step, without shortening them. Some entries carry no warning of their own, so never print an entry alone.

## An empty list of checks has a meaning

For some codes `safe_checks` is empty on purpose. These are faults where a person should close the tap or call a technician, for example leak protection, gas and microwaves. Do not fill the gap with steps from somewhere else.

## Say how the text was made

The explanations were written with AI from the makers' public manuals. No technician has checked them, and the same code can mean something else on another model. Tell the reader to compare it with their own manual.

## "Not found" is an answer

If RepairBot does not know a code, it says so. Pass that on and offer the maker's manual (`manual_lookup`) or a repair shop (`repair_nearby`). Do not let the assistant guess.

## No recall found does not mean safe

`recall_search` only knows what the authorities published and what we hold. Never turn an empty result into "this appliance is safe".

## Limits

Up to 20 lookups a minute and 200 a day for each client.

[Back to the start](index.md)
