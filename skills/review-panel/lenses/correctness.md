# Correctness

Does each mechanism do what it claims in every path that uses it?

1. **Failures.** Force each: an unknown id, an empty list, a missing key or file, a service that answers nonsense. Does the
   message name the problem and what would be accepted?
2. **State.** After a refusal or a failure, does what is saved match what the program holds?
3. **Order.** Anything counted or applied twice, carried from one run to the next, or wrong when two things happen the
   other way round.
4. **Edges.** Empty, zero, negative, one, the most a real run reaches. A name with a space or an accent.
5. **Swallowed errors.** For each broad catch or fallback: what does it hide, and does it make a broken thing look healthy?
6. **Escaped errors.** For each narrow catch: what else can that line raise, and what does the caller do then? A guard that
   crashes may let through what it was there to stop.
7. **Callers.** Where what a function promises changed, does each caller still hold up its end?
8. **Rules.** For each stated rule, list its edge cases. One that nothing decides is a finding even if the code does
   something sensible.
