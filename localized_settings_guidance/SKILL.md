---
name: localized_settings_guidance
description: Guide the user through a settings or permission change on their own device or account, in the language their interface shows, verifying the surface and exact labels before sending them hunting.
---

# Guide Settings Changes in the User's UI Language

## Verify the surface before giving a path

- Confirm where the setting actually lives before you name a path. A switch can exist on the web version of a service and be absent from its phone app, and sending the user through the wrong surface costs several screenshot rounds.

- Check what is already done before repeating setup steps. When an earlier step was completed in a previous session, name it as done and start from the actual blocker.

- When the user reports the item is missing after scrolling the full page, switch surfaces instead of asking for more screenshots of the same page. For a Muse network permission switch missing from the app, direct the user to the web settings at muse.ai rather than continuing in the app.

## Give the path in the interface language

- Write every step the user must tap in the language their interface shows. Put the original English label in parentheses only as a cross-check, never as the main instruction.

- Copy exact labels from the user's screenshot when you have one. Never guess a translated label, and say plainly when you do not know the exact wording and need a screenshot to read it.

- Give one step at a time when the user is navigating an unfamiliar settings tree, and ask for a screenshot at the point where the next label is uncertain.

- Number the steps when more than one tap is needed, and keep each step to one action so the user can report which step they are on.

## Confirm the change took effect

- Test the result yourself as soon as the user says the change is made. A reported change can fail to take effect, and only the real connection or action proves it.

- Report what the test showed in plain words. When the test still fails, say which surface and label to recheck instead of repeating the whole path.

- Close the item cleanly once the test passes, and name the next task step so the settings detour does not swallow the original goal.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for one screenshot of the current settings page before giving any path when you are unsure which surface or language the user is looking at. Reading the real labels first is faster than correcting a guessed path.

- Bundle the remaining open checks into one short message after the setting works, instead of sending separate nudges for each item the detour delayed.
