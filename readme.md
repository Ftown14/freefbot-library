# Freefbot Test Library

Test definitions for Freefbot, the self-hosted controller for the ReefBot water-testing robot.
Bots running Freefbot check this repo for updates (**Settings → Test Library Updates**).

- `manifest.json`: the version, every test's file path and SHA-256, and where labeled runs are uploaded
- `tests/<type>/<brand>/<test>.json`: one file per test. Reagent bottle slots are `{R1}`..`{R4}`

## Interpretation status

| Status | Meaning |
|---|---|
| `untuned` | No color interpretation yet. The bot records colors but can't give a value. |
| `unverified` | Has a color interpretation, but not enough labeled runs to trust it yet. |
| `verified` | Checked against labeled runs and signed off. |

## Helping tune a test

After a test that isn't verified finishes, the bot asks you to:
- pick the reading where the color changed (titration tests), and/or
- enter the value from your own manual test.

The bot sends that label plus the color readings, and nothing else: no serial number, tank or account details.
You can also download the same JSON file from the labeling card.

This repo is data only. Bots validate every file and its checksum before applying it, and only after the user approves the update.
