# Correction Scope in Robot Plans: The Role of Object Identity

When a user corrects one step of a robot's plan, should the later steps change too? This paper tests how well a language model answers that question, for researchers working on dialogue and robot planning.

> **Status:** the paper is under review. This repository currently holds the figures and main results. The code will be released here after acceptance.

![The two reference plans for source 383](figures/fig1_reference_plans.png)

**Figure 1.** One correction, two correct outcomes. The robot proposes the back-row apple, and the user replies, *"For step one, keep the back row but use the orange."* If the second step refers to *that same item*, the orange moves again. If it refers to *another item*, the second step keeps its original object.

## Main findings

- **Choosing the right object is not enough.** Qwen2.5-7B-Instruct selected the intended replacement in both dialogues for 217 of 282 pairs. It also predicted the scope correctly in both dialogues for only 1 of those 217.
- **The robot's own proposal reveals the scope.** In this data, the proposal names the same object twice exactly when both steps must change. Comparing the proposed objects, with the model's choices held fixed, recovered all 217 pairs.
- **High plan accuracy can be misleading.** A rule that never reads the original instruction recovered all 1,128 reference plans. Exact-plan accuracy therefore says little about reference resolution when the proposal already contains the answer.

## Results

The dialogues are adapted from 282 [AmbiK](https://aclanthology.org/2025.acl-long.1593/) kitchen requests. Each request gives two pairs of dialogues:

- **E1, attribute repair:** the reply changes either the kind of object or its row, and the other attribute must stay the same.
- **E2, correction scope:** the same reply must change both steps in one dialogue and only the first step in the other.

A pair counts as solved only when both of its dialogues give the exact reference plan.

| System | E1 pairs solved | E2 pairs solved | All dialogues |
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

IBG is the interpretation belief graph, which links each object mention to the objects it could refer to. PL is Public Link, a rule that reads the scope from the wording of the instruction. *Slots + proposal* and *Catalog matching* read the scope from the robot's proposal.

## Figures

### Effect of Public Link

![E2 outcomes before and after Public Link](figures/fig2_public_link_outcomes.png)

**Figure 2.** E2 outcomes for the same 282 pairs before and after applying Public Link. Band width shows the number of pairs. The model's candidate lists stay fixed.

### Sensitivity to wording

![Wording sensitivity in the kitchen study](figures/fig3_wording_sensitivity.png)

**Figure 3.** Public Link gave 22 exact plans out of 24 with explicit wording and 2 out of 24 with paraphrases, because none of the paraphrases matched its phrase list. The rule based on the proposal gave 23 out of 24 on the same paraphrases.

### Changing one attribute

![The two E1 replies for source 383](figures/fig4_attribute_repairs.png)

**Figure 4.** Two replies to the same proposal. The upper reply changes the kind of object and the lower reply changes its row.

### Outcomes on kitchen fixtures

![Outcomes on 48 fixture dialogues](figures/fig5_fixture_outcomes.png)

**Figure 5.** Results of nine systems on the same 48 fixture dialogues, with plan accuracy and motion checks shown together.

### Motion tests

![Partial-opening tests on three fixtures](figures/fig6_partial_opening_tests.png)

**Figure 6.** Partial-opening tests on the freezer drawer, microwave and dishwasher. The motions were checked in MuJoCo and the images were rendered in Isaac Sim.

## Limitations

The study tests one model on scripted English dialogues, with reference plans drafted by the authors. The kitchen tests check each motion separately from a reset state, so they do not show that a full two-step task succeeds.

## Citation

Author names and a BibTeX entry will be added after review.

## Contact

Please open an issue for questions about the paper.
