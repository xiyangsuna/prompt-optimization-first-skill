# Prompt optimization first

## When this applies

- Apply this skill whenever the user gives a task instruction in short or vague form, such as asking to optimize, build, research, redesign or send something.

- Skip this skill for simple confirmations, stop commands, status questions and plain factual questions. Handle those directly.

- Skip this skill when the user says to just do it or says no optimization is needed.

## Optimize the prompt

- Restate the user's intent faithfully and do not add new goals the user did not express. Mark every addition as an addition the user can delete.

- Add the missing pieces a good instruction needs, chosen to fit the task. Cover the goal, the background the worker needs, the constraints, the order of work, the acceptance criteria and what is out of scope.

- For project optimization work, diagnose in layers from the user side to the technical side. Use this order and cover every layer that applies.

  - Attracting customers, meaning the value proposition, the first screen hook and the reason to stay or return
  - Frontend design, meaning visual quality, layout and mobile fit
  - Modules and information architecture, meaning what exists, what is missing and what is redundant
  - Interaction, meaning the core flows, feedback and first use without teaching
  - Backend capability, meaning data quality and freshness, speed, stability and room to grow
  - Trust and retention, meaning source labeling, honest limits and a reason to come back

- Add the working rules the user has settled on when they fit the task. Name the plan first rule, the branch rule for code changes, parallel work where independent, measured numbers only and a single completion report.

- Keep the optimized prompt copyable as one block. Keep it as short as the task allows while keeping the pieces above.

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
