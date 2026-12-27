# Architecture

Does each piece sit where it belongs? The project's design notes are the design. If it has none, the design is the pattern most
of the code follows: say which files you took it from.

1. **Direction.** Search the imports or references. Does anything depend the way the design forbids, or in a circle?
2. **Placement.** A business or game rule in the interface, data in code, one part's job done in another.
3. **One reason to change.** A module now doing two jobs. A branch added where a list should have grown.
4. **Seams.** Is a changed interface the narrowest that works, and does everything behind it still fit?
5. **Drift.** What the code does against what the design says. Either may be the one that is wrong.

A design you would have chosen instead is not a finding. A cost this one has already caused is.
