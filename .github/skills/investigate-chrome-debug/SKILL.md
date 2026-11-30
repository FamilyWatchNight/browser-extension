---
name: investigate-chrome-debug
description: Run an interactive, user-confirmed investigation of a streaming page or browser-extension UI in the workspace's debug Chrome session.
disable-model-invocation: true
---

# Investigate with Chrome Debugger

Use this skill only when the user explicitly invokes `/investigate-chrome-debug`. It guides live investigation and reporting; it does not implement product changes or save findings automatically.

## 1. Interview before investigating

Start by identifying the decisions that could change this investigation. Build a design tree: ask every question whose prerequisites are settled, and defer questions that depend on unanswered choices. Ask about only unresolved decisions; use conversation context as evidence, not as authorization.

Ask in rounds. Number each question, include a recommended answer, and word it so “yes” accepts the recommendation. Use this format:

```text
❓ **Q1** - **<decision>**: <question and choices>

➡️ <recommended answer>
```

Find environmental facts yourself using available workspace and tool documentation. Do not ask the user to look up facts that the tools can establish. Cover the decisions relevant to this session, such as:

- The investigation goal and whether it concerns a streaming page, the running extension UI, or both. Do not require the user to identify the page before the debug browser is ready; ask them to choose and navigate to it afterward.
- What the user wants to learn and what evidence is relevant.
- Action guardrails: which action classes are pre-approved, require approval, or are out of scope. Do not require the user to choose exact tactics during the interview; propose them at the approach checkpoint and seek targeted approval when needed.
- What the findings should report and whether anything should be saved or exported.
- Any screen, viewport, input, or accessibility details relevant to the question.

Treat the user's answers as settled decisions. Continue rounds until the relevant decision tree is settled. Then summarize the agreed goal, target, evidence boundaries, data handling, and report format. Wait for the user's explicit confirmation before planning browser actions or interacting with the browser.

## 2. Propose an investigation approach

After the interview is confirmed and before launching Chrome:

1. Review the available debugger tool documentation and capabilities relevant to the goal; do not connect to or inspect a browser yet.
2. Propose a short, evidence-led approach: what to inspect first, which capabilities or actions may help, and what follow-up actions would depend on findings. Identify disruptive actions and resource-sensitivity uncertainties; keep out-of-scope data and actions excluded.
3. Ask the user to confirm the approach before launching the debug task. This approves the proposed initial steps; later steps may proceed only within the confirmed scope and pre-approved action classes. If new evidence suggests a materially different, disruptive, or newly sensitive action, pause and ask before proceeding.

## 3. Use the authorized debug session

After the approach is confirmed:

1. Verify that the `chrome:debug` VS Code task and Chrome Debugger MCP tools are available. Run the task using the available VS Code task runner; use the desktop Chrome session it launches.
2. Treat a task that reports it started but has no terminal/output as still starting, not as confirmed failure. Wait for task output or the user's confirmation that the debug window is ready; do not start a duplicate task or browser while it may still be running.
3. Once the debug window is ready, ask the user to handle sign-in and navigate to the page they choose, then tell you when it is ready. Verify that page is listed in the debugger before inspecting it. If it is absent, ask the user to check the task-launched window; do not inspect another browser session.
4. Inspect only the confirmed target in that same session. Use only the DOM, console, network, playback, and other evidence sources agreed during the interview. When a transient player control or timestamp matters and pointer movement is in scope, use mouse movement/hover to reveal it without clicking. Reload or control playback only within the confirmed scope; ask before other disruptive or sensitive actions.

Never treat prior authorization as permission to inspect a different site, account, page, or resource. If the investigation changes materially, pause and interview on the new scope before proceeding.

### Iterate from evidence

After each meaningful inspection, summarize new observations separately from interpretations, state what remains unanswered, and propose the smallest useful next probe with its expected evidence and any risk or uncertainty. Continue when it stays within the confirmed target, evidence boundaries, and pre-approved action classes. Otherwise, ask a focused approval question before acting; if the target or goal changes materially, return to the relevant interview and approach-confirmation steps. Do not require the user to predict the full investigation tree in advance.

## 4. Handle page data carefully

Use data minimization. Inspect relevant, non-sensitive application resources, including additional relevant application-resource fetches when needed. If a resource's sensitivity is uncertain, first share only a sanitized origin/path and resource type, state why it may be relevant, and ask the user to assess it; inspect it only after it is confirmed to be an ordinary, non-sensitive application resource. If the available inspection tool would expose out-of-scope data (such as credentials or cookies), do not use it to retrieve the resource.

Keep credentials, personal data, encryption keys, protected media/DRM payloads, and access-control bypass out of scope. User confirmation does not authorize collecting or retrieving those items. Do not save, export, or create persistent artifacts unless the user approves that handling for this investigation. Report uncertainty rather than guessing about a resource's contents or sensitivity.

## 5. Report and stop

Separate observed facts from interpretations. Report findings in the format agreed during the interview, with evidence references and uncertainty at the level the user requested. Include task, MCP, or inspection failures so they remain available in the conversation for later work.

Keep the findings in chat unless the user approved saving or exporting them. If the investigation suggests a reusable capture tool or code change, describe the opportunity and stop for the user's choice. Do not create or modify code, configuration, specifications, tickets, or other persistent project artifacts as part of this skill.

The investigation is complete when the agreed questions have been addressed or explicitly marked unresolved, the requested report has been delivered, and every tool or environment limitation is reported. Then ask what the user wants to do next; do not assume the next step is implementation.
