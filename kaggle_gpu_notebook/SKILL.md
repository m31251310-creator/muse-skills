# Run a Kaggle GPU Notebook

## Confirm the login route and the gates first

- Ask how the user registered the Kaggle account before you start any automated run.

- Use Google sign in when the account is Google registered and never try a saved Kaggle password for it.

- Treat phone verification and two step verification as steps only the user can complete and ask the user to do them.

- Check that GPU T4 x2 and Internet are both enabled before you run any model cell.

- Stop and tell the user which gate is blocking the run instead of retrying the same failed sign in.

## Verify the imported notebook before you run it

- Count the cells and spot check the section headings after every import.

- Treat a notebook that opens as the blank default template as an upload that never saved and import the prepared file again as a new notebook.

- Keep a local copy of the prepared notebook file so a reimport is always possible.

- Never start a model run in a notebook you have not verified.

## Run one model at a time and keep the outputs

- Run the GPU check cell and the install cell first and confirm CUDA is true and the GPU is a Tesla T4.

- Run one model section at a time and release the loaded model before you load the next one.

- Run the smallest section first to prove the GPU works before you download a model of about 30GB.

- Download every output from /kaggle/working before the session ends because session files do not persist.

- Treat a generation that stops mid sentence as a token limit when the error text shows none and raise max_new_tokens on the next run.

## Fix a failed section from its error

- Read the error text before you rerun anything and never rerun the same failing cell unchanged.

- Treat the Qwen-Image missing tokenizer error as a sign to try QwenImage21Pipeline with a processor instead of a tokenizer and verify that route on a short low step run first because it is still untested.

- Give Real-ESRGAN a fallback input such as the image the first section just generated when input.jpg is missing.

- Keep commercial image work on SDXL and treat Qwen-Image-2.1 as non-commercial only.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Kaggle](https://www.kaggle.com/) for the notebook editor and GPU sessions. Carry the notebook URL, the section to run, the login route, the expected cell count and the GPU and Internet settings into `browser.browse` and verify the signed in account, the cell count and that GPU T4 x2 and Internet are on.

## Alternatives for better results

- Ask the user to finish sign in and phone verification in their own browser when the automated run stalls at a gate instead of opening another duplicate run.

- Prove the setup with the smallest model section before you spend download time and GPU hours on the largest one.

- Keep the prepared notebook file local and versioned so a failed upload never means rebuilding the notebook from scratch.
