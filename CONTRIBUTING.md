# Contributing to Conductor

Read [the repository instructions](AGENTS.md), [current evidence and known limits](README.md) and [the product contract](docs/specs/product.md) first. Keep each pull request focused on one change.

The iOS source is a reference. Direct new agent-completion work to [Smart Agents](https://github.com/alvarovillalbaa/smart-agents). For scheduling changes, read [the core contract](docs/specs/core-contract.md). Show the fixed clock, start cues and expected transitions. Keep plan snapshots immutable during a run. Distinguish an estimate from explicit completion and avoid incidental simulator use, notifications or signing.

## Review checklist

- Describe a reproducible problem or an observable documentation improvement. Include expected and actual behavior, the platform and any relevant tool versions. Use fictional examples and remove private information.
- Check the diff with `git diff --check`. For [the offline exercise](docs/launch/index.html), open the HTML locally in a browser. Try a narrow and a wide viewport, keyboard navigation and the interaction below. Keep the example standalone and free of external requests.
- Set a 55-minute room setup and a 35-minute deadline. Verify that freezing is unavailable, choose Soonest finish and check that 18:55 becomes feasible.
- Follow the repository’s Storage Guard and authorization boundaries for native work. List the checks that ran and any that remain unverified. Keep historical evidence intact and separate browser checks from native results.

[MIT license](LICENSE)
