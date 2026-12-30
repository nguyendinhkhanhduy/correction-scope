# Inferring the Scope of User Corrections in Robot Plans

When a user corrects the object in the first step of a robot's plan, the robot must identify the replacement and decide which steps should use it. We call the set of steps that should change the **scope** of the correction. This study uses paired kitchen dialogues adapted from [AmbiK](https://aclanthology.org/2025.acl-long.1593/) to separate these two decisions and test what the robot's own proposal reveals about scope.

The paper is under review. This repository contains the main results and figures. We plan to release the code after acceptance.

## Worked example

A Franka Panda arm works on a kitchen island with an apple and an orange in each of two rows. The user asks for two moves, first to the preparation area and then to the serving area. The robot proposes the back-row apple for the first move and asks, “Which item should I move?” The user replies, “For step one, keep the back row but use the orange.”

Start with panel (a), where the back-row orange moves to the preparation area in both dialogues. Then compare the linked and independent outcomes in panel (b).

- **Linked.** The original instruction calls the second object *that same item*, so the robot initially proposes the back-row apple again. After the correction, the back-row orange continues from the preparation area to the serving area.
- **Independent.** The original instruction specifies *another item (front row orange)*. The back-row orange stays at the preparation area, and the front-row orange moves to the serving area as originally proposed.

![Worked example with the common first move on the left and the linked and independent second moves on the right](figures/fig1_reference_plans.png)

**Figure 1.** Reference plans for AmbiK item 383. The frames show the intended outcomes in Isaac Sim.

## Evaluation

The main evaluation uses 282 AmbiK items, including 30 pilot items and 252 additional items. Each item yields two pairs of scripted dialogues, for a total of 1,128 dialogues.

- **E1 (attribute repair).** The two replies change either the kind of object or its row. The other attribute and the destination stay fixed.
- **E2 (correction scope).** The reply selects the same replacement in both dialogues. The original wording and the proposed second object vary together. The linked branch revises both moves, and the independent branch revises only the first.

An exact match requires the planner to return the complete set of reference plans with the moves in the correct order. A pair is solved when both dialogues are exact matches. For example, a planner that always keeps the second object unchanged can solve the independent dialogue in Figure 1 but will miss the linked one.

## Main results

Across the 282 E2 pairs, Qwen2.5-7B-Instruct selected the correct replacement in both dialogues for 217 pairs. Only one of those 217 pairs also had both scope predictions correct. In 162 of them, the model treated both dialogues as independent, as it did in Figure 1.

The robot proposed the same object twice exactly when the correction applied to both moves. Comparing the proposed objects therefore recovered the correct scope in all 564 E2 dialogues. With Qwen's object choices held fixed, this rule solved all 217 pairs in which the model selected the right replacement twice. Catalog matching recovered all 1,128 reference plans by combining this rule with a lookup of the requested object in the scene catalog.

| System | E1 pairs solved (out of 282) | E2 pairs solved (out of 282) | Exact matches (out of 1,128) |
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

**Full history** predicts complete plans from the dialogue. **Rewrite then ground** first rewrites the instruction to include the correction, then identifies the corresponding objects and destinations in the scene. **Editable slots** change only the first object, while **linked slots** carry the replacement to the second move if the model predicts a link. In an **interpretation belief graph (IBG)**, linked moves share an object choice. The pruning-only IBG can narrow an initial set of three candidates, and the revisable IBG can reconsider all four objects.

**Public Link (PL)** uses a list of expressions in the original instruction to determine scope and falls back to the model's predicted link when there is no match. With PL, linked slots and the revisable IBG returned identical plan sets. **Slots + proposal** keeps the model's replacement choices and determines scope from whether the proposal names the same object twice. **Catalog matching** also derives the replacement choices from the catalog, proposal and reply.

![Paired outcomes before and after Public Link](figures/fig2_public_link_outcomes.png)

**Figure 2.** With Qwen's candidate objects held fixed, Public Link recovered the linked plan in 180 of the 189 pairs where only the independent plan was initially correct. Band widths indicate the number of pairs.

The proposal rule depends on how the dialogues were constructed. Consider two requests that both start with the back-row apple. One refers to *that same item* for the second move and the other explicitly names *the back-row apple* again. Both lead to the same initial proposal. If the user corrects the first move to use the orange, only the first request requires the robot to move the orange twice. Such pairs would test whether a planner can resolve the reference from the instruction itself.

## Wording sensitivity and motion checks

A separate experiment uses 48 RoboCasa dialogues about partially opening doors and drawers. Each linked or independent dialogue has a paraphrased version with the scene, proposal, reply and reference plan held fixed. The revisable IBG with PL matched 22 of 24 plans under the original wording and 2 of 24 under paraphrasing. PL matched none of the paraphrases, so scope was determined by the model. Slots + proposal matched 23 of 24 paraphrased plans.

![Plan counts at successive checks under explicit and paraphrased wording](figures/fig3_wording_sensitivity.png)

**Figure 3.** Panels (a) and (b) show how many dialogues passed each successive check, from producing a plan to verifying both motions. Panel (c) summarizes the outcomes across both wordings. Under paraphrasing, the revisable IBG with PL returned seven plans. All seven used the right first object, but five used the wrong second object.

For the fixture experiment, each motion was checked separately from a reset state in MuJoCo. Catalog matching recovered all 48 reference plans, of which 30 passed both recorded motion checks. Isaac Sim provided the fixture visualizations. A separate set of 112 kitchen-island transfer trials in Isaac Sim tested pick-and-place tasks on 28 eligible items before PL was introduced.

## Additional figures

- [Figure 4. Attribute repair](figures/fig4_attribute_repairs.png) shows how two replies change either the kind or the row of the proposed object.
- [Figure 5. Fixture outcomes](figures/fig5_fixture_outcomes.png) compares nine configurations across the 48 fixture dialogues.
- [Figure 6. Partial-opening tests](figures/fig6_partial_opening_tests.png) shows separate motions for the freezer drawer, microwave and dishwasher.

## Limitations

The evaluation covers one language model and scripted English dialogues with author-drafted reference plans. The diagnostic rules were developed against these dialogue templates. The fixture checks measure the feasibility of individual motions from reset. The effect of the first motion on the second remains open.
