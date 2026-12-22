# Question, action, and writeback worksheet

Complete this alongside the segmentation skill. The worked example is fictional and illustrates choices, not a ready-to-run account payload.
Use the customer's approved assets and terminology. All IDs must come from the selected project's live inventory or mutation responses.

## A. Entry agreement

| Decision | Fill before building |
|---|---|
| Survey type | New-subscriber survey, short feedback survey, or another survey; any number of questions or shape the user asked for |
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
| Why: learning priority | Reuse a current trusted preference; otherwise Q1 | Attract new subscribers | `grow_list` | Ask Q2; later, choose the growth guide or checklist |
| Why: learning priority | Same dimension | Turn subscribers into customers | `improve_sales` | Ask Q3; later, choose a sales guide |
| Why: learning priority | Same dimension | I'm exploring | `explore` | No follow-up; later, open the resource index |
| Who: main channel | Q2, growth follow-up | Search / Social media / Word of mouth | `search` / `social` / `referral` | Open the guide's recommendation with their channel |
| Who: offer type | Q3, sales follow-up | Services / Digital products / Still deciding | `services` / `digital_products` / `undecided` | Ask Q4 if they sell something; choose the service, product, or planning guide |
| Why: sales obstacle | Q4, sub-path of Q3 | Not enough interest / People don't buy / Pricing | `interest` / `closing` / `pricing` | Name the obstacle in the recommendation |
| Who: business stage | Q5, everyone | Just an idea / Getting started / Established | `idea` / `starting` / `established` | Choose the first follow-up email |
| Who: implementation context | Q6, everyone | Just me / A team | `solo` / `team` | Growth: solo guide or team checklist. Others: wording of the recommendation |

Reuse an existing equivalent field even if its name differs from the example. Do not create new fields merely to match this table.
If an answer changes nothing in this business, find a use for it. Drop the question only if the user didn't ask for it.

## C. Exact conversation worksheet

This example is a new-subscriber survey built like a triage. Q1, Q5, and Q6 are the main line. Q2 and Q3 open only for the answers that warrant them, Q4 is a sub-path of Q3, and every path returns to the main line at Q5.

| Key | Show when | Question | Choices | Continue to |
|---|---|---|---|---|
| Q1 | Everyone; splits by answer | What would you like help with first? | Attract new subscribers; Turn subscribers into customers; I'm exploring | Growth: Q2. Sales: Q3. Exploring or any other answer: Q5 |
| Q2 | Growth | How do most people find you today? | Search; Social media; Word of mouth | Q5 |
| Q3 | Sales; a condition follows it | What do you sell? | Services; Digital products; Still deciding | Services or digital products: Q4. Otherwise: Q5 |
| Q4 | Sales, with something to sell | What gets in the way of more sales? | Not enough interest; People don't buy; Pricing | Q5 |
| Q5 | Everyone, placed once after the Q1 screen | Where is your business today? | Just an idea; Getting started; Established | Q6 |
| Q6 | Everyone | Who will put this into practice? | Just me; A team | Route on the saved answers to the call to action below |

People who are exploring answer three questions, growth visitors four, and sales visitors four or five. That is enough to recommend something specific without a long path. If the user had asked for a different number, build that number.

For each final route, write actual copy and a real approved destination:

| Route | Example visible copy | Primary action | Missing-data treatment |
|---|---|---|---|
| Growth, solo | Start with a practical plan for attracting your next subscribers. | Read the audience-building guide | Same guide if Q6 is unknown |
| Growth, team | Give your team one shared plan for attracting subscribers. | Open the team checklist | Not reached without a Q6 answer |
| Services | Focus your next step on turning interest into a service conversation. | Read the service-sales guide | Planning guide if offer type is unknown |
| Products | Start with the product-sales guide that matches your goal. | Read the product-sales guide | Planning guide if offer type is unknown |
| Still deciding | Choose what to sell before you work on selling it. | Read the offer-planning guide | This is also the unknown offer route |
| Explore | Browse the starting points and choose what fits today. | Open the resource index | This is also the intentional unknown route |

Build each question and each call to action as its own screen. After Q6, route on the Q1 answer with an `sg` node (`ask: false`): growth then checks Q6, sales checks Q3, and exploring or any other answer gets the resource index.
The routes end on different pages because these audiences need different things. If everyone should end up in the same place, such as event registration, use one call to action after Q6 and skip the routing.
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
| Every route | Exercise every answer at each split, condition, and router, plus each fallback | Correct copy, destination, stored values, and exclusions |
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
