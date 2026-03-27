# Temp Thing Sorry I Forgot to Push

# Can you chain implications together?

That is, if $P \rightarrow Q$ and $Q \rightarrow R$, does that mean $P \rightarrow R$? Prove that the following is a valid deduction rule:

$P \rightarrow Q$

$Q \rightarrow R$
***
$\therefore$ $P \rightarrow R$

## Proof

Assume that $P \rightarrow Q$ and $Q \rightarrow R$ are true.

We also assume that $P$ is true for this proof (though assuming $P$ is false can also work).

Therefore, if we assume $P \rightarrow Q$ is true and $P$ is true, then $Q$ must be true.

And because we assume $Q \rightarrow R$ is true, and we know $Q$ is true, we know $R$ must be true too.

Therefore, when we assume $P$, it leads to $R$, meaning that the statement is true.

## Verification via Truth Table

We can verify this through the truth table, where we can see whenever the first two statements are true, the third is always true:

| $P$ | $Q$ | $R$ | $P \rightarrow Q$ | $Q \rightarrow R$ | $P \rightarrow R$ |
|:---:|:---:|:---:|:----------------:|:----------------:|:----------------:|
| T   | T   | T   | T                | T                | T                |
| T   | T   | F   | T                | F                | F                |
| T   | F   | T   | F                | T                | T                |
| T   | F   | F   | F                | T                | F                |
| F   | T   | T   | T                | T                | T                |
| F   | T   | F   | T                | F                | T                |
| F   | F   | T   | T                | T                | T                |
| F   | F   | F   | T                | T                | T                |

Notice that in every row where both $P \rightarrow Q$ and $Q \rightarrow R$ are true, $P \rightarrow R$ is also true. This confirms the validity of the deduction rule, which is known as the **Hypothetical Syllogism** or the **Transitive Property of Implication**.