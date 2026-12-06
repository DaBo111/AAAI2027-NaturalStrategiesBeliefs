# Model Checking Natural Strategies with Stochastic Transitions and Asymmetric Beliefs: Supplementary Material

Supplementary material for:

> T.-H.-D. Nguyen, C. Mu, and V. Malvone. **Model Checking Natural Strategies with Stochastic Transitions and Asymmetric Beliefs.** In *Proceedings of the 41st AAAI Conference on Artificial Intelligence* (AAAI-27), 2027. To appear.

## Contents

- [`AAAI27_NATS_BELIEF_SUPPL.pdf`](AAAI27_NATS_BELIEF_SUPPL.pdf): full proofs of the paper's results, restated with the paper's numbering. Its sections are:
  - A. Preliminaries
  - B. Gate Evaluation and the Induced MDP
  - C. Memoryless Pure Strategies
  - D. Pure Strategies with Recall
  - E. State 1-Unambiguous Strategies
  - F. Behavioural Strategies: Algebraic Machinery
  - G. Behavioural Strategies: Complexity Results
  - H. Generalisation and Comparison
  - I. A Complete Model-Checking Run on the Warehouse Example

## Summary

Agents that cooperate under uncertainty must reason about two things at once: a world whose dynamics are stochastic, and their own imperfect, graded perception of it. The paper introduces Alternating-time Temporal Logic with Beliefs (ATLB), a logic of bounded-complexity natural strategies evaluated against worst-case adversaries. ATLB is interpreted over stochastic concurrent game structures with beliefs (SB-CGS), which give each agent of a stochastic game a belief function. Strategies can therefore condition on graded beliefs, including nested beliefs about other agents' beliefs.

The paper studies four classes of strategies, memoryless or with recall and pure or behavioural, and gives a model checking procedure for each. It settles the complexity for pure strategies and improves the upper bounds for behavioural ones. The framework strictly generalises both NatATL with imperfect information and probabilistic natural strategy logic.

## Citation

```bibtex
@inproceedings{nguyen2027model,
  author    = {Nguyen, Tien-Hoang-Dat and Mu, Chunyan and Malvone, Vadim},
  title     = {Model Checking Natural Strategies with Stochastic Transitions and Asymmetric Beliefs},
  booktitle = {Proceedings of the 41st AAAI Conference on Artificial Intelligence (AAAI-27)},
  year      = {2027},
  note      = {To appear}
}
```
