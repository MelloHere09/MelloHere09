### Gaurav Gusain · test design & AI evaluation

I write the tests and grading rubrics that decide which code survives: specs precise enough to test, tests that catch broken code, and rubrics two reviewers apply the same way.

| Project | What it shows |
|---|---|
| [**twist-kit**](https://github.com/MelloHere09/twist-kit) | Six famous problems (Two Sum, Merge Intervals...) with one new rule each. The memorised answer passes **every visible example** and fails the hidden tests **6 of 6**. Answers checked by hand and by brute force, never by the solution itself. |
| [**reward-hack-lab**](https://github.com/MelloHere09/reward-hack-lab) | Ten ways an RL agent can game a code grader (fake `==`, `conftest.py` hijack, `os._exit(0)`, reading hidden answers...). A naive grader is fooled by **9 of 10**; my hardened grader stops **all 10** while honest code still passes. Plus a flaky-task detector. |
| [**spec-to-test-kit**](https://github.com/MelloHere09/spec-to-test-kit) | A new feature for [humanize](https://github.com/python-humanize/humanize) (Indian lakh/crore formatting), written as a coding task: 19-requirement spec, 97 hidden tests, a reference patch, and **17 wrong solutions the tests must reject** (all are). Repeat runs caught two flakiness bugs in my own kit. |
| [**tested-calculators**](https://github.com/MelloHere09/tested-calculators) | 99 tests and a **98.7% mutation score** on two pricing calculators. The first suite scored 86%; the README walks through what the surviving mutants revealed. |
| [**receptionist-evals**](https://github.com/MelloHere09/receptionist-evals) | An evaluation suite for a Hindi/English voice AI receptionist: 18 scripted calls, a 14-criterion rubric, code graders that are themselves tested, and an LLM judge that must quote its evidence. |
| [**daily-tests**](https://github.com/MelloHere09/daily-tests) | One small test-writing exercise a day, from parametrize and Hypothesis to hand-made mutants and flaky-test fixes. |
| [**seed-vault**](https://github.com/MelloHere09/seed-vault) | My portfolio: a scroll-through Arctic seed vault in Three.js, built entirely from code (no models, no textures). |

**Tools:** Python · JavaScript · pytest · Hypothesis · Vitest · fast-check · Stryker · Docker · Gemini API · Three.js

Before code I edited YouTube videos with 84M+ views, and my own channel, [Gaurav Here !](https://www.youtube.com/@gauravhere01), passed 131K subscribers (Silver Creator Award), which is where I learned to find the exact frame where things break.

[Portfolio](https://mellohere09.github.io/seed-vault/) · [LinkedIn](https://www.linkedin.com/in/gaurav-gusain-037122279)
