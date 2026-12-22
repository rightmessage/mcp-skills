# Question, action, and writeback worksheet

Complete this alongside the segmentation skill. The worked example is fictional and illustrates choices, not a ready-to-run account payload.
Use the customer's approved assets and terminology. All IDs must come from the selected project's live inventory or mutation responses.

## A. Entry agreement

| Decision | Fill before building |
|---|---|
| Survey type | New-subscriber survey (minimums apply), short feedback survey (exempt), or another survey; any agreed exception to the minimums |
| Entry | Post-opt-in confirmation or existing-list survey; actual page and widget placement |
| Respondent benefit | What useful guidance appears immediately after answering? |
| Existing promise | Download, confirmation, or access that must remain available without completing the survey |
| Recognition | Supported identification method, provider, and point in the journey where it runs |
| Missing identity | Anonymous-safe recommendation; no claim of contact writeback |
| Re-entry | Skip known answers, or explicitly offer a preference-update mode |
| Conversion | Confirmed downstream action and how it can be checked |
| Ownership | Copy approver, provider owner, website owner, QA owner |
| Boundaries | Allowed draft writes; separately approved provider writes; no sending |

A subscriber arriving from an email may still be anonymous to the page. An email address in a URL is not, by itself, a reviewed identification contract.
Inspect the provider-supported mechanism and test the actual redirect chain. Keep personal identifiers out of public preview URLs and reports.

## B. Worked data-to-action map

Fictional context: a business teaches audience growth and selling. The named materials below must exist or be approved before they become promises.

| Dimension | Reuse or ask | Display answer | Stable value example | Resulting action |
|---|---|---|---|---|
| Why: learning priority | Reuse a current trusted preference; otherwise Q1 | Attract new subscribers | `grow_list` | Growth branch: Q2, Q6 |
| Why: learning priority | Same dimension | Turn subscribers into customers | `improve_sales` | Sales branch: Q3, Q4 |
| Why: learning priority | Same dimension | I'm exploring | `explore` | Explore branch: Q5, Q6 |
| Who: main channel | Q2, growth branch only | Search / Social media / Word of mouth | `search` / `social` / `referral` | Open the guide's recommendation with their channel |
| Why: sales obstacle | Q3, sales branch only | Not enough interest / People don't buy / Pricing | `interest` / `closing` / `pricing` | Name the obstacle in the recommendation and choose the first follow-up email |
| Who: offer type | Q4, sales branch only | Services / Digital products / Still deciding | `services` / `digital_products` / `undecided` | Choose the service, product, or planning guide |
| Who: business stage | Q5, explore branch only | Just an idea / Getting started / Established | `idea` / `starting` / `established` | Point to the matching section of the resource index |
| Who: implementation context | Q6, growth and explore branches | Just me / A team | `solo` / `team` | Growth: solo guide or team checklist. Explore: wording of the recommendation |

Reuse an existing equivalent field even if its name differs from the example. Do not create new fields merely to match this table.
If an answer changes nothing in this business, replace the question with one that does. Don't keep it to reach a count.

## C. Exact conversation worksheet

This example is a new-subscriber survey, so it meets the minimums in the skill: 6 distinct questions, 3 on every path before the call to action, 6 different pages, and a second answer split in two branches.

| Key | Show when | Question | Choices | Continue to |
|---|---|---|---|---|
| Q1 | First; splits by answer | What would you like help with first? | Attract new subscribers; Turn subscribers into customers; I'm exploring | Growth: Q2. Sales: Q3. Exploring or any other answer: Q5 |
| Q2 | Growth | How do most people find you today? | Search; Social media; Word of mouth | Q6 |
| Q3 | Sales | What gets in the way of more sales? | Not enough interest; People don't buy; Pricing | Q4 |
| Q4 | Sales; splits by answer | What do you sell? | Services; Digital products; Still deciding | Service, product, or planning guide; any other answer gets the planning guide |
| Q5 | Exploring | Where is your business today? | Just an idea; Getting started; Established | Q6 |
| Q6 | Growth, where it splits by answer; Exploring, where it doesn't | Who will put this into practice? | Just me; A team | Growth: solo guide or team checklist. Exploring: resource index |

For each final route, write actual copy and a real approved destination:

| Route | Example visible copy | Primary action | Missing-data treatment |
|---|---|---|---|
| Growth, solo | Start with a practical plan for attracting your next subscribers. | Read the audience-building guide | Same guide if Q6 is unknown |
| Growth, team | Give your team one shared plan for attracting subscribers. | Open the team checklist | Not reached without a Q6 answer |
| Services | Focus your next step on turning interest into a service conversation. | Read the service-sales guide | Planning guide if offer type is unknown |
| Products | Start with the product-sales guide that matches your goal. | Read the product-sales guide | Planning guide if offer type is unknown |
| Still deciding | Choose what to sell before you work on selling it. | Read the offer-planning guide | This is also the unknown offer route |
| Explore | Browse the starting points and choose what fits today. | Open the resource index | This is also the intentional unknown route |

Build each question and each call to action as its own screen. Paths may rejoin a shared later screen after an answer split. Here Q6 sits in both the growth and explore branches because it leads to different pages in each. If both led to the same next step, place Q6 once, right after the Q1 screen: growth and explore would rejoin there, and sales visitors, whose branch ends in a call to action, wouldn't reach it.
A short feedback survey doesn't need this shape: list only the questions it needs, then a closing message.
Keep free-text feedback out of automatic field-value routing unless the customer approves a separate classification design.
Single-choice is appropriate here because there is one immediate recommendation. Multi-select questions can't split by answer; route with a condition after the screen. For multi-select designs, specify allowed combinations, primary-route priority, retained secondary interests, and storage representation.

## D. Field contract, one row per destination

| Contract item | Record |
|---|---|
| Semantic meaning | What the field means, and whether it describes current state or history |
| Canonical destination | Provider, existing field/tag name, actual backing ID/key, type, allowed values |
| RightMessage source | Actual group, segment, and question IDs from readback |
| Value mapping | Exact display answer → stable value; retain existing supported values where possible |
| Update rule | When an explicit answer supersedes prior data; whether conflicting tags must be removed |
| Empty/unknown rule | No write, dedicated approved value, or owner-reviewed alternative; never silently clear known data |
| Multi-select rule | Provider-supported representation, cumulative versus replacement behavior, and route priority |
| Identity prerequisite | Identification must complete at the specified entry step before contact-specific writeback is claimed |
| Evidence | Integration and mapping readbacks; direct destination-record readback for the test contact |

If a destination field is absent, present its proposed name, type, purpose, and allowed values for separate `create-custom-field` permission.
Field creation is an immediate provider action, even while the survey remains a draft. Verify its actual returned ID before wiring the mapping.
Provider setup, bulk contact edits, invitation sends, and automation changes are separate requests, not hidden prerequisites to safe draft construction.

## E. Execute a writeback proof

Use only an approved test contact; do not borrow a real subscriber. Confirm that the test will not unintentionally trigger live nurture or other provider side effects.
If safe isolation is unavailable, stop before submission and hand the exact check to the owner rather than disabling automations without permission.

| Case | Exercise | Expected evidence |
|---|---|---|
| Anonymous | Enter the real survey without identification | Useful recommendation and safe default; no unsupported claim of contact update |
| Post-opt-in | Complete the actual supported opt-in and redirect as a test contact | Identity recognized at the intended step; promised opt-in benefit still accessible |
| Existing list | Follow the supported identified invitation path | Correct test contact recognized; no duplicate opt-in |
| Missing/forwarded identity | Open a non-identified equivalent of the entry path | Anonymous-safe behavior, no guessed recipient |
| Known preference | Return with a verified existing answer | Unnecessary question skipped; correct recommendation |
| Changed preference | Deliberately change Q1 in update mode | Exact new stable destination value; no contradictory current state |
| Blank or skipped | Leave optional data blank | Prior valid destination data retained as specified |
| Unknown value | Use a supported test state not in the map | General recommendation; no broken branch or accidental overwrite |
| Every route | Exercise every answer at each split, plus each fallback | Correct copy, destination, stored values, and exclusions |
| Multi-select, if used | Exercise valid combinations and conflicting choices | Agreed priority and complete provider-supported writeback |

For each run record the entry path, device, fresh/returning state, test identity alias, expected behavior, actual evidence, and pass/fail/unverified status.
Check the destination record itself after any supported sync delay; record observation time. Do not infer success from an API acknowledgement alone.
Compare a working and failing path step by step when investigating a mismatch. Stop at the first unproven step rather than inventing a provider defect.

## F. Close the loop

Deliver a concrete use of the data, for example a draft follow-up opening for `grow_list`: “Start with the audience-building guide, then use its checklist to choose your next action.”
Use real approved content and provider syntax if producing a template; otherwise deliver plain copy and the intended field/value condition.
An existing-list invitation can say: “Tell us what you want help with next, and we’ll point you toward a useful starting resource.” Include a reviewed survey link privately.
Creating these drafts does not authorize a send, broadcast, automation, or bulk update.
Record draft verification separately from publication, natural routing, identity recognition, and destination writeback; name the owner of each unverified stage.
