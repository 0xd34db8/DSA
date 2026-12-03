DP is a problem-solving technique for tasks containing **repeated smaller problems**.

A DP solution:

- solves each useful smaller problem once,
- stores the answer
- reuses the stored answer later

Central idea: avoid **solving the same state again**.

The difficult part is:

- learning to describe a state clearly
- connecting smaller states to a larger answer.

Many algorithmic problems ask for a `minimum cost`, `maximum value`, `number of ways`, or `possible decision`.

A direct recursive solution may explore every choice, but different choice sequences often reach the same smaller problem.

---

Dynamic Programming removes repeated work by **remembering the answer for each state**.

#### Four building blocks appear in almost every DP solution:

`State`: the exact meaning of one stored answer (represents one smaller version of the original task.)

`Transition`: the rule used to combine smaller answers (explains how already solved states build a new state)

`Base case`: a smallest state with a direct answer.

`Evaluation order`: an order that prepares dependencies before use.
