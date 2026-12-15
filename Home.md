# Status Updates

## Week 3 (26.10–)
### Setup & Definition (by Ali)
* Picked project idea: Prompt #11 (Moodle)
* Assigned team roles: 
  * Project Manager: [Ali](https://github.com/quack-b1) 
  * Research Lead: [Doğa](https://github.com/dogasenyuz)
  * Design Lead: [Yifan](https://github.com/TundraTlt7097)
  * Implementation Lead: [Yan](https://github.com/yani0s)
  * Evaluation Lead: [Javidan](https://github.com/javidanhajiyev12)
  * Documentation Lead: [Ali](https://github.com/quack-b1), [Doğa](https://github.com/dogasenyuz)

***
## Week 4 (02.11–)
### Setup & Definition (by Ali)
* Identified Target Users:
  * Students learning hardware assembly
  * Home users repairing or building a home PC
* Identified Core Scenarios:
  1. Unplug the power cable from the back of the computer case;
  2. Unscrew the four screws on each corner of the glass side panel to unlock the side panel;
  3. Lift the glass side panel to remove it and expose the motherboard;
  4. Click the top plastic clip on the RAM slot to unlock the memory stick;
  5. Click the bottom plastic clip on the RAM slot to fully release the stick;
  6. Click the old RAM stick to pull it out of the slot;
  7. Click the RAM slot to place a new memory stick in the slot;
  8. Click the top plastic clip on the RAM slot to lock the new memory stick;
  9. Click the bottom plastic clip on the RAM slot to fully lock the new memory stick;
  10. Click the glass side panel back into place and screw it in.
- Distraction: TBD
- Hazard Event: TBD
- Set Measurable Acceptance Criteria:
  1. **Task Accuracy:** Users must complete at least 90% of the 10 repair steps without clicking the wrong part of the image.
  2. **Safety & Hazard Response:** 100% of users must successfully notice the "Static Electricity" pop-up warning and click the Pause button before continuing to the next step.
  3. **Speed Improvement:** The average total time to complete all 10 steps must be faster when using the on-screen overlay guidance compared to using the text-only manual.
  4. **User Frustration (Workload):** The design must score lower on the NASA-TLX (mental demand and frustration) questionnaire than the text-only manual baseline.

### Research and Requirements (by Doğa)
* Compiled research on existing AR guidance products
* Conducted interviews with 3 AI agents simulating dummy users
* Wrote testable safety and attention requirements
* Defined system robustness requirements for handling wrong parts, skipped steps, or lost places

> The committed comments on issues [#2](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/issues/2) and its children [#3](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/issues/3), [#4](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/issues/4), [#5](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/issues/5), [#6](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/issues/6) have been rejected in their current states by the project manager due to a lack of sources, a missing AI usage declaration, and inconsistency across issues. The assignee was requested to realign their findings and submit a more organized commit to the Kanban board.
> — 08.11.2026

> A new version was submitted on 09.11, which was accepted.

***
## Week 5 (09.11–)
### Design & Low-Fidelity Prototyping (by Yifan)
* Three interface sketches were committed to the repo via [PR #44](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/44)
* The secondary distraction task and its sketch were committed to the repo via [PR #45](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/45)
* A basic clickable HTML-based prototype was committed to the repo via [PR #46](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/46)
  * The user can see the current steps
  * The hazard event is perceived as a full-screen modal
  * Clickable areas of the task are highlighted with a hollow circle
  * A pop-up warning in the corner of the screen for incorrect steps

### Full Technical Implementation (by Yan)
* All design images uploaded to [/_assets](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/tree/main/_assets) by [Ali](https://github.com/quack-b1)
* Fully functional prototype submitted and merged via [PR #47](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/47)
* Various important feedback given on PR to be kept in mind for the next prototype
* Repo reorganization

***
## Week 6 (16.11–)
* (by Yan) Comments from prototype 1 corrected in prototype 2 and merged via [PR #49](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/49)

***
## Week 7 (23.11–)
* (by Ali) Added GPU replacement to core scenarios
* (by Yan) Revisited the secondary distraction task to brainstorm an alternative, more relevant task
* (by Yan) Began redesign of prototype to include a menu navigator with multiple tabs to simulate the three initial sketches
* (by Yan) Secondary distraction task removed, per Dr. Akbarinia's feedback

### Testing with Real Users (by Javidan)
* Selected 4 users to test the program in an alternating pattern
* Prepared survey questions

***
## Week 8 (30.11–)
* (by Yan) **Prototype development:** Completed the prototype v3.1 refinements and removed the secondary task.
* (by Yan) **Final implementation:** Merged Prototype v3 via [PR #52](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/52) and added tabs, the procedure menu, GPU procedure, and system-meltdown behavior.
* (by Javidan) **Testing:** User testing, survey preparation, pilot testing, recruitment, and test-order variation were completed.
* (by Javidan) **Ubuntu compatibility:** Confirmed and closed.
* (by Ali) **Code delivery:** Tagged the final version in GitHub.

***
## Week 9 (07.12–)
* **Prototype v4:** Completed and merged the two-mode page tour and general prototype cleanup.
* **Documentation:** Merged [PR #55](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/pull/55) to update the README, add the documentation to the [Wiki](https://github.com/2627-LZSCC241-CD6/hci-group-coursework/wiki/Documentation), improve setup/run documentation, add the AI-use placeholder, update `.gitignore`, and fix an output error.
* **Final delivery:** The final report and presentation work began; report conversion and presentation preparation remained outstanding.
* **Code delivery:** Tagged updated version with typo fixes in GitHub.

***
## Week 10 (14.12–)
* (by Ali) Created final PowerPoint presentation.
* (by Doğa) Wrote first draft of report pending feedback from final presentation.
* 