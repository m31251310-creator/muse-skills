---
name: operate_remote_computer
description: Diagnose and operate the user's own remote computer by verifying its actual local state first, for connection failures, service setup and claims about what is installed or configured there.
---

# Operate the User's Remote Computer

## Verify the actual state before you claim anything

- Read the authoritative local state before you say something is missing, removed, unused or safe to reinstall. Check running processes, loaded and disabled service definitions, login items, background item records and the working tree including uncommitted changes.

- Treat a disabled or unloaded configuration as evidence, not as absence. A setting can sit in a disabled service definition and still explain the behavior you are diagnosing.

- Check decision records and recent notes before you propose reinstalling, removing or replacing a tool. A tool the user deliberately removed stays removed until they decide otherwise.

- Compare requested configuration with resident configuration. A model, service or daemon can report different effective values than the ones you asked for, so read back what is actually loaded before you reason from the request.

- Say plainly which checks you ran and what they showed. When a check cannot reach the machine, name that limit instead of filling the gap with a plausible cause.

## Triage a connection failure in the right order

- Ask whether the machine rebooted, slept or logged out since it last worked, and check that first. Remote access tools and helper sessions often fail to restart after a reboot because auto-start was never enabled for them.

- Verify auto-start for every link in the chain, not only the tunnel. The tunnel, the remote desktop helper and any agent session on that machine can each need their own login item or service.

- Test each layer separately and report which layer failed. Separate the tunnel reaching the machine, the login service answering, and the session accepting your credentials.

- Fix the root cause once access returns. Enable the missing auto-start, confirm it loaded, and verify the current connection still works before you close the incident.

## Do the work yourself once the user agrees

- Ask for permission once for the class of work, then carry it out end to end over the remote connection. Do not make the user relay commands, outputs or files back and forth.

- Avoid long scripts pasted into a terminal by the user. Pasted blocks corrupt easily through quoting and encoding, and the failure looks like a machine problem when it is a transport problem.

- When the user must run something themselves, give the smallest possible step and say exactly what output to return. Prefer one short command over a multi part script.

- Verify the result with a real test after every change. A reported success, a clean exit code or a service listing is not proof until the actual connection or task works.

## Available connectors

- [Tailscale](/opt/hatch/connectors/tailscale/CONNECTOR.md) for joining the user's private network and reaching their machines through the built-in proxy.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a short state snapshot after each remote session, covering what is installed, what auto-starts and what was deliberately removed. Reading it first prevents re-deriving the setup and re-proposing settled decisions.

- Bundle remaining open checks on that machine into one short message after access is restored, instead of sending separate nudges for each item the outage delayed.
