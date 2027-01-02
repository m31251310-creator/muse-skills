# Verify Scheduled Watches, Reports and Loops

## Prove the watch started before you call it live

- Record a baseline before the first scheduled run of a change watch. Store the latest item seen, its time and the check time in the state file the job reads, and read the file back to prove it saved.

- Run one real check at setup when the source allows it. A created schedule, a tracked item or a directions card is not evidence that checking works.

- Tell the user the watch or report is live only after the first check is verified, and the baseline too for a change watch. When either is still pending, say exactly which part is pending and what will finish it.

- State the real checking interval and why. When a source rate limits frequent checks, choose the slower interval that keeps working and say so at setup, not after a gap.

## Write the job so the full result comes back

- Put the agreed output checklist in the job body, item by item. Name every section the user asked for, such as evidence, examples and a next step for each entry in a report.

- Require the run to return the full content itself, not a summary saying the content was prepared. A worker report that only describes the work leaves the delivery with nothing to send.

- Name the silence rule in the job body. Say what happens when nothing changed, what counts as worth notifying, and any exception for a run the user asked for directly.

- Name approval needs at setup. When a run may stop on a permission card, settle the approval first where possible, or tell the user at setup which approval may appear and what happens on each choice.

- Define output retention at setup when an observation period or acceptance check will later judge each run. Name where the full text of every edition is kept, or the exact length and tail evidence recorded per run, and verify the first run actually retained it. Missing full texts discovered at the end of the window cannot be rebuilt, and the acceptance then fails on record keeping rather than on the work.

## Check the first run against the agreement

- Compare the first run result with the output checklist before sending it. Count the entries and confirm each required section is present with real content.

- Complete a short first run the same day. When the run returns only a summary, deliver its full text file when one exists, otherwise produce the full agreed content yourself that day or rerun the job, instead of promising the full version from the next run.

- Check for a blocked run when a result is late. A run waiting on approval can hold later scheduled runs behind it, so surface the block and the choice that clears it instead of reporting that work is still running.

- Mark anything unchecked as unchecked. A partial first run reported honestly keeps trust, while a clean claim over unrun checks hides the gap until it matters.

- Define a completed partial run in the job body before a source blocks one. When a site blocks or rate limits a run partway, the run finishes its bookkeeping for the covered scope, records the unchecked scope and blocking point, writes its record and dashboard sync, and reports a completed partial check, never unfinished work. Unfinished wording marks the run failed and invites a repair the evidence does not need, so reserve it for a record or sync step actually owed. One blocked partial run stays silent under the agreed rule, and only consecutive blocked runs or a decision the user must make surfaces it.

## Escalate when the same run fails the same way again

- Treat a second summary-only edition as a mechanism failure, not a wording slip. Complete that edition in full the same day, then change the job itself. Forbid completion-summary phrasing, require the final reply to be the report itself, and require a numbered self-check that every agreed entry is present before sending.

- Read the revised job body back after editing it, and keep the existing full-content requirements intact when other changes are made to the same job.

- When hardened instructions still return a summary, change the delivery structure instead of wording it more strongly. Require the run to write the full report to a dated file and a latest pointer file before its final reply, then paste that file verbatim as the final reply. Check the file itself for every agreed entry before delivery.

- Deliver a summary-only run from its full text file when one exists, without researching the edition again. Re-researching wastes the run that already did the work and can change the numbers under the user.

- Check a verbatim file delivery against the file before sending it, number by number where the report carries figures. Retyping a long report from context lets a previous edition figure slip into the new edition, and the result reads smoothly while contradicting the lines around it. Read the file in the delivery turn, then compare the date header and the figures in each section against the file, and treat any figure that matches the previous edition instead of the file as a transcription error to fix before sending.

- Do not call the job fixed until a scheduled edition itself arrives in the full agreed format. A manually completed edition, a hardened instruction and a new file mechanism are progress, and the next scheduled run is the proof. If it falls short again, say so that morning, complete it from the file, and fix the source again.

## Prove dashboard sync and record writing before you claim it

- Treat moving a watch into a space or dashboard as new wiring, not a finished move. Importing past records and adding a manual button prove the display, not that each scheduled run writes there.

- Claim automatic sync only after one real scheduled run writes a new record and you read it back in the space. Until then say the sync is wired but unverified, and name the run that will prove it. Carry a builder report's unverified parts into the delivery the same way, so a sync action, refresh path or write-back that was not actually triggered in testing is never presented as established.

- Inspect the declared action schema before writing the job body, and record the exact type of every field the run must send. Field names alone invite a fresh guess each run, and a plural sounding field may still take one joined string rather than a list. Include a small example payload in the job body when any type is not obvious from its name. When one field type is corrected after a failed call, re-inspect the whole declared schema and write every field type into the body in the same repair, because fixing only the field that failed leaves the next run to guess the next field, and neighbouring fields can take opposite types. Do the same for every fixed tool call and command the run makes each time, naming the required parameters and flags, because a template copied from another job may lack the one flag this job needs.

- Treat the same self-recovered argument error in a second run as a job body defect, not as healthy recovery, even when that run ultimately succeeds. Each run starts without memory of the last retry, so repair the body with the correct types, read it back, and prove the next scheduled run succeeds on its first attempt.

- Do not let the silence rule swallow a repeat defect. Silence covers a run with nothing to report, not a job that keeps recovering from the same error, so scan every silent run report for a repeat defect before you omit it. The omission decision is where this rule is applied, and a later proactive look catching the same error after several more runs is a fallback that already let the defect repeat, not the mechanism working. When repairing the body needs the user's agreement first, that run's delivery presents the exact edit for approval instead of omitting the report, so the repair does not wait for a run that happens to notify.

- Scan the whole worker report for owed steps before you summarize or omit it. Unfinished bookkeeping the run hands to delivery, such as a state file, daily note or tracking entry, and a named verification result are work still owed, and delivering the headline result does not discharge them. Complete what is inside the agreed scope in that same turn, or present the exact repair for approval, and never let the next run silently absorb a stale baseline an interrupted run left behind.

- Report the named verification run after the user approves a body repair, even when that run would otherwise be silent. The user approved a specific run as proof, so its first-attempt result is owed in chat. When no report from that run reaches the user, treat the proof as still owed and check the run record instead of assuming it passed quietly.

- Guard append-only record files in the job body. Require the run to confirm the file ends with a newline before appending one record per line, and to validate the appended line. A record joined onto the previous line breaks whole-file validation for every later run, and validating only the last line hides the damage instead of repairing it.

- Isolate each external source a space or dashboard sync reads. One removed or failing source must not fail the whole sync or freeze the display on an old cache while another source still reads. Serve and cache the surviving sources, try mirror reads of the same document before falling back to cache, prune a source proven removed from the seed list and skip references to it, and report failed sources only when every source fails, so a frequent check does not repeat the same partial failure every round. Verify the repair by calling the sync action and comparing its result with the surviving source's current content, not with an ok flag or a cache timestamp alone, and ask the user to look at the spot when they reported the problem.

- Verify flagged items directly when a checker disagrees with itself. A link or record checker that returns different broken counts on reruns, or flags items that are present at the source, is evidence about the checker, not about the items. Check each flagged item at its source before reporting it broken or reporting everything healthy, and name the checker as unreliable in the run record so later runs do not treat its count as proof.

## Design what happens when a loop pauses

- Define the pause behavior when a recurring loop can auto-pause. Name what fallback work runs while it is paused, what signal shows the capacity is idle, and what resumes it. A pause that silently idles every paid and local resource is a design gap, even when the pause itself is correct.

- Treat zero rounds or no new output in a period when a loop was expected to run as a stall to diagnose, not a result to relay. Put the check in the reviewing or utilization job body itself, so the run reads the pause marker, the auto-pause trigger or consecutive rejection count, and the last run log time before it reports. When delivery receives a bare zero with no cause, check those same signals in that turn or mark the cause unchecked, instead of passing the zero on and waiting for an unrelated task to notice the pause hours later.

- Fix the root cause before resuming a paused loop, and test the exact case that triggered the pause. Resuming on request without the fix earns a second pause the same day. When the user asks to resume before the cause is fixed, say plainly that it will likely pause again.

- Verify every stated cap is enforced before lifting a pause, not only named. A daily limit, an active item limit and a total limit each need a check in the running code or config, because a cap that lives only in a document or prompt blocks nothing and the resumed loop can add work past it within the hour. Record the exact user words and time behind every pause and resume, and when a resume is reversed, report how many items were added and how many settled inside the window, mark additions pending review and delete nothing, so the state change stays auditable to the words that authorized it.

- Keep quality gates unchanged when raising throughput or adding fallback work. More attempts, retries within a round and a work queue feed idle capacity, and the denominator, validation and no-order rules still count every attempt.

- Ship a gate change with the generator instructions that must pass it. When a validation or rejection rule is added or changed, update the generating prompt in the same change, tell it the new rule in plain terms, give it the current state it must avoid repeating, and show one valid example in the exact format the gate accepts. A gate the generator was never told about reads as a quality failure while the fix sits in the prompt.

- Before reopening registration or counting new items after a gate change or a mass return of tracked items, preserve the returned items in the deduplication set so the same structure cannot return under a new name, verify the downstream settlement or scoring step against hand-computed golden cases on the same basis the registration text promises, and dry-run the generator offline without consuming quota or polluting the denominator. A registration gate that blocks bad wording does not prove the settlement computes what the wording says, and new items count as evidence only after that downstream check passes.

- Read the rejection reasons before tuning a pause threshold. When the top reasons name rules the generator was never told, or state it cannot see, fix that contract first. Raising the threshold alone only buys a countable number of rounds at the current rejection rate, so state that number when offering it, and when the user chooses it anyway, schedule a recheck before the predicted re-pause instead of discovering the next idle stretch from a utilization line.

## Make stalled and invisible work visible

- Pace a daily cap across the active hours when a loop can burn the whole cap early and then idle. Add a per-round limit that spreads the same total across the day, and keep the total unchanged unless the user changes it.

- Treat an empty work queue and a finished phase with no named next phase as a stall, not as a quiet success. Check queue depth and the next queued item in the status surface, and refill the queue or name the stop before capacity sits idle.

- Report activity and outcome separately. Attempts, items waiting, items triggered and items settled are different numbers, and a busy loop with no settled outcome is not progress to claim.

- Put the stall signals where the user already looks. Add a few lines to the existing digest covering recent commits or runs, blocked count with the oldest blocked age, and the next milestone, instead of building a new dashboard whose fields nobody maintains.

- Deliver a summary to a surface the user reads. Work that exists only in a repository, a space or a file the user has not seen counts as not delivered, however complete it is there.

- Inspect a job after two consecutive failures of the same kind instead of letting a frequent schedule fail repeatedly. Repair the cause within the agreed scope, verify one real scheduled run, and report a manual repair as manual until that run proves the schedule.

- Give a finite recurring job a named end owner at setup. Schedule the settlement and stop check after the final run, have it verify every expected output before disabling the job, and report any gap for a decision instead of claiming completion. A note in the job body saying someone should stop it later is not an owner, and without one the schedule overruns past its final day.

- Confirm the end owner can actually stop the job. A settlement run may be unable to change other schedules, so check that authority at setup. When it lacks it, the settlement body hands the stop to delivery with a deadline before the next scheduled run, and delivery disables the job and reads its state back before telling the user it is stopped. Verified outputs with the schedule still enabled are an unfinished settlement, not a completed one. A job body claiming the job will disable itself is that same unconfirmed authority, and verifying the job is enabled with a next run time proves only the start, never the end.

- Give a finite job counted in valid runs a calendar backstop. When skipped days do not count, such as market holidays or an unreachable machine, name who keeps the count, what happens when the final run itself fails, and a review date by which an unreached count surfaces for a decision. Without that date, repeated skips stretch a counted trial indefinitely with nobody owning the overrun.

## Keep the watch honest over time

- Read the state file and last run result before answering whether a watch is still running. Answer from the last verified check time, not from the schedule existing.

- Repair a broken watch within its agreed scope and verify the repair with a real check. Report what was restored and what the user will now receive.

- Close the loop when the user confirms an item is done. Stop reminding about finished items and keep the watch only for what remains open.

- Count unacted items when a recurring report asks the user to decide each time. A candidate list that grows undecided for several editions has become a burden, not a service. Prefilter it against current work, then offer a batched cadence that keeps the search running and surfaces only the few worth choosing, with an immediate exception for an item that unblocks current work.

## Qualify a threshold alert before it notifies

- Write every qualifying condition in the job body as a gate, not as detail to disclose after the fact. A price ratio, a minimum number of comparison sources, same specification, stock at the comparison sources and the delivered price conditions are separate gates, and an alert qualifies only when every gate passes on checked evidence.

- Compare like with like. The comparison price must be for the same variant, size, side and quantity, in stock at the sources counted toward the minimum, and an accessory is compared with the same accessory rather than the main unit. A delivered price that depends on a membership or a basket minimum counts only under the conditions the user actually meets or agreed to assume.

- Treat a disclosed mismatch as a failed gate, not as a qualified alert with a footnote. When a condition is approximated or unverified, such as comparison prices for other sizes while the alerted size is out of stock at those sources, record the item as a near miss under the silence rule and do not count it as qualified, unless the user separately agreed to near-miss alerts. Scan the worker report for mismatch markers before delivery, including other sizes, not in stock, accessory only and membership pricing, and downgrade the alert when a marker contradicts a gate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a sample first edition at setup for a new recurring report. The user can correct the format once, before the schedule repeats it every day.

- Bundle the status of several watches into one short message when more than one needs attention. Separate nudges for each watch train the user to ignore them.
