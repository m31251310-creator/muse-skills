# Import Health Record Exports

## Handle an encrypted portal export

- Say in the first reply that portal exports are often encrypted by default and downloading the same way again stays encrypted. Give the working route immediately instead of offering a re-download as the first option.

- Tell the user to open the file on their own device with its password, then use print or share to save a new PDF, and send that new copy. A screenshot of the list also works when they mask their name and identification number first.

- Never ask for the file password in chat, and do not promise a secure entry window for a document password when none exists. When the user asks to type it here, say plainly that there is no such window and repeat the save a new copy steps.

## Confirm scope and merge duplicates

- Ask whether to import only recent records or the full history in the file before you import, and name the destination the records will land in. Importing recent records first and redoing the work for the full history wastes a round.

- Merge duplicate rows that report the same event from different reporters, such as a clinic and a pharmacy reporting one prescription. Keep the source and date on the merged record so the provenance stays visible.

- Report the raw row count, the merged record count, the date range covered and any rows that could not be parsed. Verify the counts in the destination after importing, not only in the parsed file.

- State that a manual export does not sync on its own. Name what the user would send next time to refresh the records, so the update path is clear before they need it.

## Available connectors

- [Health Connect](/opt/hatch/connectors/google_health_connect/CONNECTOR.md) for phone health measurements that sit beside imported records.

- [Apple Health](/opt/hatch/connectors/apple_healthkit/CONNECTOR.md) for phone health measurements that sit beside imported records.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check for a connected health connector before asking for a manual export, and use the export only for the record types the connector cannot reach.
