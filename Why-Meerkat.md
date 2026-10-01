# Why "Meerkat"

A meerkat colony works the way this project does.

## Division of labour

Each member of a colony has a role. In Meerkat, mechanical work (formatting, git, pattern checks, first-pass analysis) goes to local scripts and local AI, and the coding assistant keeps the strategic reasoning: architecture, root causes, design decisions.

## Sentinels

While the colony forages, one member stands watch. In Meerkat, the analyzers watch the code so the rest of the work stays focused:

- **CCA — Clean Code Analyzer**: SOLID, DRY, KISS, YAGNI, naming, comments, Law of Demeter, …
- **SSA — Security Safety Analyzer**: injection, weak crypto, unsafe deserialization, secrets, crash bugs, concurrency, …
- **BBA — Black-Box Analyzer**: test gaps, across 19+ project types
