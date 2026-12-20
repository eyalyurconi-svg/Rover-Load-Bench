# Rover Load Bench — Mars Perseverance replica

A single-file web app (`index.html`) for the HowToMechatronics Mars Perseverance rover replica. It has three parts: a circuit diagram, part swaps, and a drive simulation.

## Run it
Open `index.html` in any browser. There's no build step and no dependencies. Google Fonts load from the web. Without internet it still works, but falls back to system fonts.

## Notes for working on it
- Everything (HTML, CSS, JS) is in one file of about 2,900 lines. Keep it that way unless you deliberately split it.
- It links to a companion beginner's guide on claude.ai. That link is private to its owner, so it won't open for anyone else.
- The drive simulation is a load and parts model, not a full physics or terrain sim.
- Before you trust a change, check it in a browser: load the page, swap a few parts, and run the drive sim.
