# Design step (UI projects)

Always ask; never assume.

## Question
Offer these options with a one-line effect each:
1. **AI design tool first:** design the key screens with an AI design or prototyping tool the user has (if one is connected or available) before writing UI code. The user reviews and approves, then the agent implements.
2. **Figma (or another design tool):** design there, then implement from the design (design-to-code). Record file and node links in PLAN.md. Use a design-tool connector if the environment has one.
3. **No design step:** the plan describes the UI in text (layout, components, states) and the agent builds directly.

## If a design step is chosen
- Settle first: users and key journeys, screen list, platforms and breakpoints, brand (colors, logo, theme), tone, UI language, light and dark, accessibility target (WCAG 2.2 AA), and the UI library or design system if one exists.
- Produce: screen list, one to three directions if the user wants options, a design-token list (colors, type scale, spacing, radius), a component inventory, and empty, error and loading states.
- The user approves before implementation. Record the approved design (links or file names) and token list in PLAN.md and add a "design source of truth" line to `AGENTS.md`.
- Add a "Design" phase before the UI phases with done-when "screens approved by the user".

## If no design step
Write a "UI spec" section in PLAN.md: screens, layout notes, components, states, responsive rules, accessibility rules.
