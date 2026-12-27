# Tests

If this were broken, would a check fail? Work in a copy of the project in your scratch folder, and break things there. The
copy needs the changes that are not committed yet. Run the checks in it once before the first break: they should give the same
result as in the project.

1. **Break each mechanism** in the smallest way: remove the call, turn the condition round, return the default. Run the checks
   that should notice. A break that nothing notices is a finding: name the break and what you ran.
2. **Checks that cannot fail.** An assertion that is never reached, a test that skips when its file is missing.
3. **Setups that miss.** A test whose data never reaches what its name promises.
4. **The real path.** A test of a helper while the program calls something else.
5. **Unreliable tests.** The network, the clock, chance, or the order the tests run in.

Put each break back before the next. Start with what would hurt most if it broke. When the checks are slow, run the nearest ones
first, but a break has gone unnoticed only when **all** of them have run and passed.
