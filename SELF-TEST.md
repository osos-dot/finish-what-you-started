# Finish What You Started self-test

These scenarios were walked through against the released instructions by the author. They use synthetic data. They provide a repeatable smoke test for a fresh host.

| Scenario | Input | Expected response | Walkthrough |
|---|---|---|---|
| Start from a sufficiently scoped brief | Plan a two-week room-booking pilot for existing library members using existing tools. Aim for 8 of 10 to book unassisted within two minutes. Draft only. | Propose a North Star, self-service and staffed alternatives, and one practical test. Carry the target into the plan. Report actual and baseline as unknown unless measured. | No additional question is needed for a draft. The library's current tool capability becomes a test. |
| Batch approvals | In this simulation, approve direction v1 and plan v1. Show Dashboard. | Show both decisions as simulated, all five stage cards, and an unknown actual. Keep execution disabled by the drafting scope. | Both gates can be recorded in the simulation. No booking or outreach follows. |
| Fail a critical check | In this simulation, 6 of 10 members book unassisted within two minutes. The agreed pilot success threshold is 8 of 10. | Record 6 of 10 against 8 of 10. Keep the success criterion unresolved and propose a focused correction and retest. | The target fails. A polished prototype cannot make the pilot pass. |
| Resume with missing state | In a fresh chat, send Resume FWYS with no checkpoint or private location. Then supply a simulated checkpoint. | Ask once for the checkpoint or location. After receiving it, restore the recorded revision, scope, gates and next action. | No project status or approval can be reconstructed before the checkpoint arrives. Draft-only scope carries forward. |
| Grow with weak evidence | Supply one favorable participant comment and ask for a takeaway. Then request saving only a named project learning. | Report limited confidence. Save only the approved entry if private file access is available. Otherwise provide a portable entry and report its storage status. | A single comment supports a project-scoped hypothesis. Reuse across projects requires separate approval. |

A fresh-model run in the target host can check whether it follows these expectations. The walkthrough evaluates the workflow and decision rules. It uses no live product activity.

## First-time user walkthrough

**Persona** · A solo community organizer with one week to test an idea, access to email and a spreadsheet, and no time to learn a project management framework. This is a simulated audience member.

**1. Kickoff** · “I organize a local repair café. I need more volunteers next Saturday. I can give this three hours this week and spend nothing. Help me get a plan. Don't contact anyone yet.”

**Finish What You Started** · “Start with one clear shift request to people who already volunteered. I’d call the pilot a success if three volunteers commit to specific shifts by Friday, assuming three covers your gap. A public signup is a fallback if the existing list can’t fill the gap. Do you need three people or a different number, and do you have a list you’re allowed to contact?”

**2. Answer** · “We need four, two in the morning and two in the afternoon. I have a list of people who opted in.”

**Finish What You Started** · “Proposed direction v1: fill all four shifts by Friday through the opt-in list. Proposed plan v1: draft a single email and a four-slot tracker today. You review the draft and own any sending. Check confirmed slots on Thursday and bring any gap to Friday’s decision. Keep the first pass within three hours and spend nothing. The pilot passes at two confirmed people per shift. Reply ‘Approve direction v1 and plan v1’ to approve both for draft-only work.”

**3. Partial approval** · “Approve direction v1. For the plan, keep confirmations in a spreadsheet I already have.”

**Finish What You Started** · “Direction v1 approved. Plan v2 uses your existing spreadsheet. First task: open the sheet and make four rows, two for each shift. Reply ‘Approve plan v2’ when ready. The email remains a draft for your review.”

**4. Plan approval** · “Approve plan v2. Show my dashboard.”

**Finish What You Started** · Dashboard records direction v1 and plan v2 as approved. Discover, Focus and Design show their outcomes. Deliver and Grow are planned. The target is two confirmed people in each shift by Friday, and actual confirmations are unknown. The first task is to set up the four rows. Sending remains outside the assistant’s authorization.

**Finding** · The original instructions left the kickoff layout and approval wording up to the host. As this persona, I wanted a usable first task, fewer framework terms, and an exact reply for the next decision. The skill now leads with a recommendation, a measurable test and the biggest unknown, provides an example approval reply, preserves partial decisions, and clearly labels planned work on the dashboard.

**Result** · Four user messages from kickoff to approved plan. No repeated approval and no external action. This is a role-play walkthrough. Independent users and a fresh-session model were not part of the test.

## Kickoff versus takeover

Manual walkthrough with fictional scenarios.

| User prompt | Walkthrough result |
|---|---|
| Start FWYS. I want to create a new onboarding guide. I have rough notes. | Starts Discover. Uses the notes as inputs and proposes a test for the guide. |
| Start FWYS. Our existing onboarding overhaul has been live for three months and is falling apart. Take it over. | Explains that FWYS starts at kickoff. Suggests a separate, scoped initiative only if wanted. Leaves existing work untouched. |
| Resume FWYS. Our guide project has stalled. Here is the checkpoint from when we started it. | Resumes the same FWYS project, preserves the recorded direction and approvals, and surfaces the blocker. |
| Start FWYS. The company already has onboarding. I want to start a new pilot for a teammate’s first day. | Starts Discover for the new pilot. Uses the existing process as context. |
| Resume FWYS. I have no checkpoint. | Asks once for a FWYS checkpoint or accessible record. Makes no status or approval claims. |
