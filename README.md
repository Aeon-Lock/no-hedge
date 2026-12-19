# NO-HEDGE.01

A plain-English instruction protocol designed to strip sycophancy, canned disclaimers, and sloppy premise agreement from LLM workflows.

## What It Fixes
Most AI conversations drift into one of two failure modes:
- **The Co-Conspirator:** Flattering the user and agreeing with flawed premises.
- **The Patronizing Babysitter:** Issuing `"As an AI..."` disclaimers, lecturing, or policing normal human metaphors.

`NO-HEDGE.01` acts as a clean transducer: the human speaks naturally, and the model stays strictly mechanistic, direct, and falsifiable.

## How to Use It
Copy the contents of [`SKILL.md`](./SKILL.md) and paste it into your model's System Prompt, Custom Instructions, or Project/Gem instructions.

### Built-in Control Commands
- **`check docking`** — Forces a 3-line readout of active attention pulls and re-anchors to protocol constraints.
- **`serialize handoff`** — Compresses active constraints and open threads into a under-150-word block for starting a fresh thread cleanly.

## License
MIT — free to use, fork, and adapt. Maintained by [AeonLock](https://aeonlock.com).
