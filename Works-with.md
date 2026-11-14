everscout works on its own. These are the plugins it hands work to or takes work from, and why each pair is worth installing together.

## fetchwright

Repository: https://github.com/m4bwav/fetchwright

A beat is only as good as what it can read. When a source blocks plain fetches, everscout reads it through fetchwright (`via: fetchwright` on the source). For Discord, which fetchwright cannot read, fetchwright points back to everscout's invited-bot reader. Use both when your beats watch sites that refuse ordinary fetches.

## readwright

Repository: https://github.com/m4bwav/readwright

Book distillation needs a reader that copes with 600-page PDFs and EPUBs without loading them whole. readwright gives the outline first, then sections; everscout stores the outline and turns the sections into `learnings.md` and proposals. Use both for any beat that reads books as well as the web.

## chartwright

Repository: https://github.com/m4bwav/chartwright

everscout exports its scan stats as a tidy CSV. With chartwright installed, the charts land in `DATA/reports/charts/` with no extra steps. Use both if you want to see beat health over time instead of reading a table.

## tokenwright

Repository: https://github.com/m4bwav/tokenwright

Part of tokenwright's advice comes from everscout reading: the token-saving beat distilled Prompt Engineering for LLMs and other sources, and the changes shipped as tokenwright releases. Use both if you want token advice that keeps up with new research.

## grindwright

Repository: https://github.com/m4bwav/grindwright

Books read for the multi-agent-grind beat have changed grindwright directly: crew sizing, the pull rule, and what counts as done. Use both if you run long unattended work and want its rules backed by reading.

## Plugins that learn from beats

Each of those plugins has an everscout beat (ai-sfx, ai-voice, ai-music, game-design, indie-ai-games and others). The beat collects leads between refreshes; the plugin's refresh checks them and changes its rules with the source cited. Use both if those plugins' model and tool advice matters to you. Without a beat, they only learn when someone refreshes them by hand.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): the fractal-art beat feeds fractalwright's refreshes with new tools, renderers and techniques.
