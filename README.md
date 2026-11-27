# Inverse-Dynamics Feedback in an LLM Revision Loop for Animating Japanese Narrative Passages

**Jia Luo** — Huazhong University of Science and Technology, Wuhan, China

Preprint, version 2, 26 November 2026 (main results re-run with the final system). [Paper (PDF)](paper.pdf)

![Pipeline on one passage](figs/fig_overview.png)

## Abstract

A large language model (LLM) can turn a narrative passage into a program of character actions, but a program that reads well can still ask a body for something no body can do: to reach walking speed within one frame, or to keep a stride on a floor too slippery for it. We convert short Japanese light-novel passages with two characters into a scene and an action program, execute the program kinematically on a template body, and judge the result with a critic that contains an explicit physical-constraint layer. Inverse dynamics of the moving body gives the ground reaction force, its centre of pressure and the joint torques that the motion would require under a chosen gravity, floor friction and body mass; ten rules per character turn them into verdicts, and failed verdicts are returned to the LLM, which revises the program. On 24 held-out passages the loop lowers the failed constraints per run from 2.62 to 0.47 of 20; the same reviser without the constraint report reaches only 0.97, even when its attempts are afterwards ranked by the constraints. Under floor friction 0.2 and lunar gravity the first programs fail more often, and the loop still reduces the failures. We also report a negative result: with an earlier executor the revisions did not help at all, and replaying identical programs through both executors located the cause. A second round repairs two defects that the critic could not see, gestures made facing away and walks through furniture, and on 24 further passages it does so without loss of physical feasibility. The motion stays kinematic throughout: physics is a test with adjustable parameters, not the driver of the motion.

## What is measured

A Japanese passage with two characters is turned by an LLM into a scene and an action program. The program is executed kinematically on a template body in MuJoCo.
A critic then asks, by inverse dynamics, what the world would have to supply for a body with mass to move in this way: ground reaction force, centre of pressure and joint torques under a chosen gravity, floor friction and body mass.
Ten rules per character (20 constraints per two-person run) turn this into verdicts, and the failed ones go back to the LLM, which revises the program (at most four times).
The motion stays kinematic throughout: physics is a test with adjustable parameters, not the driver of the motion.

## Main results

Failed physical constraints per run (of 20), mean over passages, three runs per passage. First program → program chosen by the loop.

| Condition | Held-out passages (n = 24) | Development passages (n = 60) |
|---|---|---|
| Earth, floor friction 0.8, full loop | 2.62 → **0.47** | 1.38 → **0.32** |
| Same, reviser without the constraint report | 2.62 → 1.11 (0.97 with constraint-aware choice) | 1.38 → 0.91 (0.76) |
| Floor friction 0.2 | 3.75 → 1.47 | 2.35 → 0.81 |
| Lunar gravity | 5.62 → 2.96 | 3.82 → 2.03 |

The held-out passages were written after the final code was frozen; the development passages are those the second-round executor was developed on. Results are for the final system (executor and critic v3).

- The constraint report has an effect beyond retrying: the same reviser without it, with its attempts ranked afterwards by the constraints, reaches 0.97 against 0.47 (Holm-adjusted p = 0.036).
- All 20 constraints pass in 17% of the first programs and 61% of the loop outputs on the held-out passages (Earth).
- A negative result: with an earlier executor the revisions did not help at all; replaying the same 257 programs through both executors located the cause (1.40 → 0.64 failed constraints per program).
- A second round repaired two defects that the critic could not see. On 24 further passages, gestures made facing away from the addressee went from 11 to 0 of 54, and runs with a body passing through furniture from 33 to 6 of 72, at unchanged physical feasibility.
- Under one common protocol, a two-person text-to-motion model (InterGen) fails 2.86 constraints per clip, our first programs 1.55, our loop outputs 0.73 (earlier executor); two real walking captures side by side would fail 0.52. This is not a like-for-like comparison; see the paper.

![Failed constraints by round, condition and rule](figs/fig_loop.png)

![One revision](figs/fig_revision.png)

## Caveats

- The test passages and their reference annotations were drafted with an LLM of the same family as the extractor and reviser, and are **not yet verified by hand**.
- There is no human evaluation of the animations yet.
- The motion that passes is slow (about 0.47 m/s), and even after the second round every check of every kind passes in only 39% of the runs.
- Characters do not react to forces: a push is judged, not acted out.

## Code and data

Not in this repository yet. The walking controller was trained on LAFAN1 (CC BY-NC-ND 4.0) and the baseline uses InterGen (CC BY-NC-SA 4.0); these have to be separated from the code before it can be released.

## Use of AI

A large language model (Claude, Anthropic) was used to draft parts of the text of the paper, the test passages and their reference annotations, and parts of the software.

## Citation

```bibtex
@misc{luo2026inversedynamics,
  title  = {Inverse-Dynamics Feedback in an LLM Revision Loop for Animating Japanese Narrative Passages},
  author = {Jia Luo},
  year   = {2026},
  note   = {Preprint, version 2, 26 November 2026},
  howpublished = {\url{https://github.com/gacn2890356890-rgb/inverse-dynamics-feedback}}
}
```

© 2026 Jia Luo. The paper and figures are shared for reading; all rights reserved.
