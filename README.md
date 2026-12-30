# Correction Scope in Robot Plans: The Role of Object Identity

When a user corrects one step of a robot's plan, should the next step change too? This paper tests how well a language model decides, for researchers in dialogue and robot planning.

> **Status:** the paper is under review. This repository has the figures and main results. We will release the code here after acceptance.

![Two correct plans after the same correction: the orange moves twice, or a second orange moves](figures/fig1_reference_plans.png)

**Figure 1.** One correction can lead to two different plans. The robot proposes the apple in the back row. The user replies, *"For step one, keep the back row but use the orange."*

- If the instruction calls the second object *that same item*, the robot moves the same orange again.
- If the instruction calls it *another item*, the second step keeps the object that the robot proposed.

## Main findings

1. The model often picks the right object but the wrong scope. Qwen2.5-7B-Instruct chose the correct replacement in both dialogues for 217 of 282 pairs. It also predicted the scope correctly in both dialogues for only 1 of those 217.
2. The robot's own proposal shows the scope. In this data, the proposal names the same object twice exactly when both steps must change. A rule that compares the two proposed objects recovered all 217 pairs, with the model's choices held fixed.
3. A correct plan does not prove that a system understood the instruction. A rule that never reads the original instruction recovered all 1,128 reference plans. When the proposal already contains the answer, exact-plan accuracy says little about how well a system resolves references.

## Results

We adapted the dialogues from 282 [AmbiK](https://aclanthology.org/2025.acl-long.1593/) kitchen requests. Each request gives two pairs of dialogues:

- **E1, attribute repair.** The user changes the kind of object or its row. The other attribute must stay the same.
- **E2, correction scope.** The user gives the same reply in both dialogues. In one, both steps must change. In the other, only the first step must change.

A pair is solved only when both of its dialogues give the exact reference plan. The last column counts single dialogues out of 1,128.

| System | E1 pairs solved | E2 pairs solved | Exact plans |
|---|---:|---:|---:|
| Full history | 202 (71.6%) | 128 (45.4%) | 816 (72.3%) |
| Rewrite then ground | 206 (73.0%) | 153 (54.3%) | 864 (76.6%) |
| Editable slots | 189 (67.0%) | 0 (0.0%) | 690 (61.2%) |
| Linked slots | 189 (67.0%) | 1 (0.4%) | 661 (58.6%) |
| Pruning-only IBG | 68 (24.1%) | 1 (0.4%) | 462 (41.0%) |
| Revisable IBG | 189 (67.0%) | 1 (0.4%) | 661 (58.6%) |
| Pruning-only IBG + PL | 68 (24.1%) | 145 (51.4%) | 651 (57.7%) |
| Linked slots + PL | 189 (67.0%) | 217 (77.0%) | 951 (84.3%) |
| Revisable IBG + PL | 189 (67.0%) | 217 (77.0%) | 951 (84.3%) |
| Slots + proposal | 189 (67.0%) | 217 (77.0%) | 951 (84.3%) |
| Catalog matching | 282 (100%) | 282 (100%) | 1,128 (100%) |

What each system does:

- **Full history:** the model reads the whole dialogue and writes the plan.
- **Rewrite then ground:** the model first rewrites the instruction with the correction, then picks the objects.
- **Editable slots:** only the first step changes.
- **Linked slots:** the second step also changes when the model predicts that the two steps share an object.
- **IBG (interpretation belief graph):** a graph links each object mention to the objects it can refer to. The pruning-only version keeps three of the four objects as options. The revisable version keeps all four.
- **PL (Public Link):** a rule reads the scope from fixed phrases in the instruction, such as *that same item*.
- **Slots + proposal:** the model picks the replacement, and the robot's proposal gives the scope.
- **Catalog matching:** rules use only the object catalog, the proposal and the reply.

With PL, linked slots and the revisable IBG gave the same plans in all 1,128 dialogues.

## Figures

### Effect of Public Link

![E2 outcomes for 282 pairs before and after Public Link](figures/fig2_public_link_outcomes.png)

**Figure 2.** E2 outcomes for the same 282 pairs before and after PL. Wider bands hold more pairs. The model's candidate objects do not change.

### Sensitivity to wording

![Plan counts for explicit and paraphrased wording](figures/fig3_wording_sensitivity.png)

**Figure 3.** With explicit wording, the revisable IBG with PL gave 22 exact plans out of 24. With paraphrases it gave 2 out of 24, because no paraphrase matched the PL phrase list. The rule that reads the proposal gave 23 out of 24 on the same paraphrases.

### Changing one attribute

![Two replies to the same proposal: change the fruit, or change the row](figures/fig4_attribute_repairs.png)

**Figure 4.** Two replies to the same proposal. The upper reply changes the kind of object. The lower reply changes its row.

### Outcomes on kitchen fixtures

![Outcomes of nine systems on 48 fixture dialogues](figures/fig5_fixture_outcomes.png)

**Figure 5.** Nine systems on the same 48 dialogues about kitchen doors and drawers. The best two systems gave 24 exact plans. In 15 of those, both motions also passed their checks.

### Motion tests

![Robot opening a freezer drawer, a microwave and a dishwasher](figures/fig6_partial_opening_tests.png)

**Figure 6.** Partial-opening tests on the freezer drawer, microwave and dishwasher. We checked the motions in MuJoCo and rendered the images in Isaac Sim.

## Limitations

- We tested one model on scripted English dialogues.
- The authors drafted the reference plans.
- The kitchen tests check each motion separately from a reset state. They do not show that the robot can complete a full two-step task.
