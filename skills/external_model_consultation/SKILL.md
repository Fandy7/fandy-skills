# External Model Consultation

## Route the request to the right model

- Treat a named model as an exact route, not a family. When the user says DeepSeek or the shorthand deep, run the DeepSeek model through the 100milionseek connector, never the same named model on the FreeModel gateway, unless the user names that gateway.

- Pick the fitting model yourself when the user asks for another model opinion without naming one, and say which model and gateway you picked. Prefer the fast reliable route for quick checks, a concise model for short answers, and a detailed model only when the task needs a deep explanation, because detailed answers can spend many times the tokens.

- Verify the live model list and key state through the connector doc before the first call in a conversation. A model named in an old comparison may be renamed, locked behind account linking, or out of allowance, so never promise it works from memory.

- Check what a call spends before running it. Text calls spend the account token allowance, while a gateway image model can charge account balance per image, so get agreement from the user on cost before any paid per call model and never assume the free allowance covers it.

- Keep text models in their lane. A consulted text model can review, brainstorm and explain, and some can read an image sent to them, but they cannot generate images, browse, log in, submit, sign or act, and they remember nothing between calls.

## Send only what the consultant needs

- Send a self contained prompt with the question, the relevant excerpt and the output shape you want. The consultant cannot see the chat, files or earlier calls, so a prompt that relies on shared context returns a guess.

- Leave secrets, keys, personal data and unrelated private context out of the prompt. Prompts pass through a third party server, so include only what the question needs and redact identifiers that do not change the answer.

- Check the rules of the work before using consultant output in it. A bug bounty program can require disclosing AI help or reject AI written reports, and a recorded session bounty can require the entry to be authored in that session, so consultant output stays advice and review there, never the submitted author.

## Run flaky gateways one call at a time

- Run calls to the FreeModel gateway sequentially, never in parallel. On 23 Dec 2026 parallel calls and rapid repeats made its server reset most connections from this machine, while single calls spaced apart got through.

- Let the connector helper own its retries and do not wrap it in another retry loop. Stacked retries turned one comparison into repeated ten attempt failures lasting minutes each, with no better outcome.

- Pause before retrying after a run of connection resets. A reset run after earlier calls with the same key succeeded is a transport problem, not proof the model is wrong or the key is invalid.

- Bound the total time and attempts for a consultation and tell the user early when the path is failing. Offer the reliable route or waiting, instead of silently burning minutes and allowance on a gateway that keeps closing the connection.

- Distinguish failure kinds in the report. A connection reset, a 401 or 403 account gate, an exhausted allowance and a wrong answer are four different problems with four different fixes, and only the account gate needs the user to act in a dashboard.

## Compare and present fairly

- Give every model in a comparison the identical prompt, token limit and scoring questions. Record attempts, elapsed time and token use beside correctness, because a correct answer that took ten attempts is a different tool than one that answered at once.

- Never rank a model that failed to connect as less intelligent. Mark it as no result, rerun it after a pause when the user wants the comparison completed, and keep transport reliability separate from correctness in the verdict.

- Verify consultant claims before passing them on as fact, especially numbers, program rules and exploit steps. Present agreements and disagreements between models, name what you checked yourself, and drop advice that breaks the target program rules even when a model recommends it.

- Date any strength ranking and treat it as one observed test, not a permanent property. Recheck before relying on it for a costly or time critical choice, because gateway reachability and model versions change.

## Available connectors

- [100milionseek](~/workspace/custom-connectors/custom.100milionseek/CONNECTOR.md) for the DeepSeek route the user calls deep, plus its model list and chat helper.

- [Freemodel](~/workspace/custom-connectors/custom.freemodel/CONNECTOR.md) for the multi model gateway, its model list, chat helper and known connection reset behavior.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Answer directly without a consultant when the question is simple, time critical or needs private context that should not leave the chat.

- Use the second_opinion skill instead when the user wants an external CLI review of code changes, because that skill covers diffs and provider review formats this one does not.
