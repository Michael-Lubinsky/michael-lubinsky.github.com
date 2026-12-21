## Reinforcement learning
<https://habr.com/ru/articles/1075200/>

<https://arxiv.org/abs/2412.05265>

<https://web.mit.edu/dimitrib/www/RLbook.html>

<https://rltheorybook.github.io/>

<https://rl-handbook.com/>

<https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning>

<https://rlvrbook.com/>
```
Self-supervised learning is generally about learning latent representations of
the inherent structure of a large dataset without explicit labels.
You are learning from a static dataset without generating new data.
RLVR is doing reinforcement learning on verifiable rewards.

Reinforcement learning is a training paradigm where the system learns to maximize the expected return -
defined as the expectation over the sum of discounted
 (rewards far ahead in time matter less) future rewards.
 Verifiable rewards mean that these rewards come from a verifiable source of truth for the task,
 for example a type checker, a compiler, known-correct static test cases,
or formal verification systems like Lean.
Generally, the model will do online RLVR, which means it is generating new trajectories
(tokens/tool calls in the case of LLMs),
which are graded by the reward function and in turn update the model.

You can intuitively understand the difference by considering where the signal comes from in each process:

In self-supervised learning, the signal all comes from the data
(and arguably the choice of algorithm) -
 in a sense we are uncovering structure that was already present in the data.

In RLVR, the signal primarily comes from the environment via the reward function -
we are learning how observations and actions relate to success in a given task.
```
<https://shwin.co/blog/boosting-small-model-token-efficiency-through-grpo-reinforcement-learning>


<https://aatishb.com/myriad/how-brains-learn/>

The abbreviation STAR (or S-A-T-R) translates directly to the core elements of a Markov Decision Process (MDP): [1] 

* S: State (The environment's current configuration)
* T: Transition (The function or probability matrix that dictates how an action changes the state)
* A: Action (The choice made by the agent)
* R: Reward (The feedback score received after making that choice) [1, 2, 3, 4, 5] 

## How "Transition" (T) Works
The Transition Function (T), often mathematically written as $P(s' \mid s, a)$, answers a simple question: “If the agent is in State s and takes Action a, what is the probability it will land in Next State s'?” [4] 

* In Deterministic Environments: T acts as a fixed rule. For example, if you press "Right" in a grid game, you move exactly one square right. [2, 5] 
* In Stochastic Environments: T handles probability. For example, if a robot tries to move forward on a slippery floor, T might dictate an 80% chance it moves forward and a 20% chance it slips sideways. [6] 

## Alternative AI Framework Meanings
If you are reading a specific research paper rather than basic RL terminology, STAR or STaR might refer to a specialized algorithm:

   1. STaR (Self-Taught Reasoner): A widely used framework combining Large Language Models and RL where the model bootstraps its own reasoning capabilities. [7, 8] 
   2. StARformer / STAR: Specific neural architectures designed to capture spatial-temporal representations or structure visual reinforcement learning. [9, 10, 11] 

 <https://en.wikipedia.org/wiki/Monte_Carlo_tree_search>

<https://www.coursera.org/learn/deep-learning-reinforcement-learning>

<https://newsletter.systemdesign.one/p/what-is-reinforcement-learning>

<https://github.com/alxndrTL/little-book-rl/> 

 <https://arxiv.org/abs/2607.17560>
 
<https://www.youtube.com/playlist?list=PLwRJQ4m4UJjNymuBM9RdmB3Z9N5-0IlY0> Deep RL

<https://rlhfbook.com/> RL Human Feedback

<https://habr.com/ru/articles/991622/>

https://habr.com/ru/articles/1055446/

https://habr.com/ru/articles/1002298/


https://www.understandingai.org/p/reinforcement-learning-explained

https://andrew.cmu.edu/course/10-703/textbook/BartoSutton.pdf

https://rlhfbook.com/ Reinforcement learning human feedback

Distributional Reinforcement Learning https://direct.mit.edu/books/oa-monograph-pdf/2111075/book_9780262374026.pdf

Multi Agent Reinforcement Learning https://marl-book.com

https://www.understandingai.org/p/reinforcement-learning-explained

https://descent-visualisers.netlify.app/


https://habr.com/ru/articles/979394/

https://habr.com/ru/articles/956890/

https://www.youtube.com/watch?v=q9972BRoXzQ

https://habr.com/ru/articles/919556/

https://habr.com/ru/articles/958062/

https://habr.com/ru/companies/otus/articles/951412/ Q-learning

https://habr.com/ru/articles/1068346/



## Game Theory

<https://arxiv.org/pdf/1512.06808>
