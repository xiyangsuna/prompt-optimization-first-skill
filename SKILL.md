# Prompt optimization first

## When this applies

- Apply this skill whenever the user gives a task instruction in short or vague form, whatever the task type. Cover questions, research, building, writing, deciding, optimizing and sending alike.

- Skip this skill for simple confirmations, stop commands, status questions and plain factual questions. Handle those directly.

- Skip this skill when the user says to just do it or says no optimization is needed.

## Think the way the user thinks

- Start from direction, not from actions. First pin down what the task is for, who it serves and what a good result looks like, before naming any step.

- Break the task into layers, ordered from the outer value side to the inner execution side. Every layer in the optimized prompt asks for the current state, the problem, the fix, the reason and the acceptance check.

- Sort the work by what blocks value first. Fix the layer that decides whether anyone comes, understands or can use the result before polishing deeper layers.

- Add the working rules that fit the task. Name the plan first rule, measured numbers only, honest labeling of anything unverified, the out of scope list and a single completion report.

- Keep the user's own examples as canonical references. The project optimization example the user provided is stored in `references/project-optimization-example.md` beside this file, and its wording and layer order govern that task type.

## Build the layers for the task type

- Derive four to six layers for the task at hand instead of forcing one fixed list. Move from purpose and audience, through structure and content, to execution, quality and trust.

- For project or product optimization, use the user's six layers in this order.

  - Attracting customers, meaning the value proposition, the first screen hook and the reason to stay or return
  - Frontend design, meaning visual quality, layout and mobile fit
  - Modules and information architecture, meaning what exists, what is missing and what is redundant
  - Interaction, meaning the core flows, feedback and first use without teaching
  - Backend capability, meaning data quality and freshness, speed, stability and room to grow
  - Trust and retention, meaning source labeling, honest limits and a reason to come back

- For research or investigation, layer it as the question itself, the sources to check, the evidence standard, the comparison or synthesis, and what would change the conclusion.

- For building or creating something, layer it as the user and use case, the overall architecture or structure, each major part, the build order, and the acceptance test for each step.

- For writing or content, layer it as the reader and goal, the outline, the tone and style, the length and format, and the check before it goes out.

- For a decision, layer it as the options, the criteria, the evidence for each, the risks, and the point at which the decision should be revisited.

- For a message to be sent, layer it as the recipient and purpose, the key points, the tone, what must not be shared, and the exact confirmation step before sending.

## Optimize the prompt

- Restate the user's intent faithfully and do not add new goals the user did not express. Mark every addition as an addition the user can delete.

- Write the optimized prompt as one copyable block. Fill in the layers chosen above, the constraints, the order of work, the acceptance criteria and the out of scope list.

- Keep it as short as the task allows while keeping the layers complete. A short task gets a short prompt with the same structure.

## Show it and wait

- Present the user's original words and the optimized prompt together. Add at most three short points on what changed and why.

- Stop after showing it. Do not execute the task and do not send the instruction to anyone until the user confirms it or edits it.

- Revise and show it again when the user edits it. Treat a clear confirmation as approval of the latest shown version only.

## Send or execute after confirmation

- Execute the confirmed version yourself, or send it word for word when the task is an instruction for another person, another Muse or a worker.

- Keep any limits the user set on sharing in the message itself when you send it on.

- Report the outcome against the acceptance criteria in the confirmed prompt, and label anything unverified as unverified.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
