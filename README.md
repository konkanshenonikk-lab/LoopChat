# Loop Engineering v2.4

Loop Engineering helps an AI work through a task, check the result, and revise when a check fails. It keeps progress updates brief and returns the result, relevant verification, and any open items.

## Install locally in Codex

Add this GitHub repository as a plugin marketplace. If you're installing from a ZIP, use the absolute path of the extracted folder as the marketplace source.

```text
codex plugin marketplace add konkanshenonikk-lab/RVELoop
codex plugin add loop-engineering@loop-engineering-local
```

Open a new Codex session, run `/skills`, and select **Loop Engineering** for your task. The private account release is also available from the plugin directory in Codex and ChatGPT.

## Install locally in Claude Code

Use the same GitHub repository or extracted folder as the marketplace source.

```text
claude plugin marketplace add konkanshenonikk-lab/RVELoop
claude plugin install loop-engineering@loop-engineering-local
```

Open a new session and run `/loop-engineering:loop-engineering <task>`. For one session, you can load the folder with `claude --plugin-dir "/absolute/path/to/loop-engineering"`.

For a project setup, copy [AGENTS.md](AGENTS.md) for Codex or [CLAUDE.md](project-instructions/CLAUDE.md) for Claude Code. Put that file and `LOOP_PROTOCOL.md` at the project root.

## Install in OpenCode

1. Clone this repository or download its ZIP.
2. Copy [`skills/loop-engineering`](skills/loop-engineering) into `.opencode/skills/` in the project you want to work on. The skill file should be at `.opencode/skills/loop-engineering/SKILL.md`.
3. Open OpenCode in that project and enter `@loop-engineering Implement this change and verify the result.`

OpenCode also reads `.agents/skills/` if you share skills with another agent in the same project. [OpenCode skill setup](https://opencode.ai/docs/skills/)

## Install in other agents

Copy the whole [`skills/loop-engineering`](skills/loop-engineering) folder into your project's skill directory. Start a new session or reload skills in your agent, then ask it to use `loop-engineering`.

| Agent | Project skill directory |
| --- | --- |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` · [Setup](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot CLI | `.github/skills/` or `.agents/skills/` · [Setup](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| GitHub Copilot in VS Code | `.github/skills/` · [Setup](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |
| Grok Build (formerly Cursor) | `.agents/skills/` for the Agents Window or `.grok/skills/` for the Terminal UI · [Setup](https://cursor.com/docs/context/skills) |
| Devin Local | `.devin/skills/` or `.agents/skills/` · [Setup](https://docs.devin.ai/desktop/devin-local/customizations) |
| Amp | `.agents/skills/` · [Setup](https://ampcode.com/docs/customize/skills) |
| Kilo Code | `.agents/skills/` · [Setup](https://kilo.ai/docs/customize/skills) |
| Cline | `.cline/skills/` · [Setup](https://docs.cline.bot/customization/skills) |
| Kiro | `.kiro/skills/` · [Setup](https://kiro.dev/docs/skills/) |

For agents that read project instructions, copy [`AGENTS.md`](AGENTS.md) and [`LOOP_PROTOCOL.md`](LOOP_PROTOCOL.md) to the project root. This repository also includes [`.cursorrules`](.cursorrules) for Cursor setups that read it.

For UI work, you can load a design skill such as UI/UX Studio alongside Loop Engineering. The design skill guides the interface work, and Loop Engineering guides how the agent checks the result.

The protocol defaults to **AUTO**. It uses one work-and-check cycle for simple tasks and up to five for complex tasks. You can ask for **LITE** or **HARDCORE** explicitly. The cycle runs inside the active task.

## Run the loop from your app

Open the repository or extracted package folder. For Python 3.10 or later, run `python -m pip install .`. For JavaScript, import the included ES module in Node.js 18 or later or a browser that supports modern ES modules.

Give the runner two callbacks. The model adapter takes chat messages and returns candidate text. The verifier checks the candidate against a real acceptance criterion and returns one of these results.

| Verifier result | What the runner does |
| --- | --- |
| `{"status": "pass"}` | Return `VERIFIED`. |
| `{"status": "retry", "feedback": "Short failed check"}` | Revise within the round limit. Try a different approach when the same check fails twice. |
| `{"status": "blocked", "feedback": "Missing prerequisite"}` | Return `BLOCKED` and the feedback. |

The SDK defaults to three rounds in AUTO, one in LITE, and five in HARDCORE. Override the limit with `max_rounds` or `maxRounds` from one to five. LITE stays at one. The runner returns `PARTIAL` at the limit or when the same failure persists after an alternate approach. Without a verifier, it makes one call and returns `UNVERIFIED`.

### Python

```python
from loop_plugin import loop_until_verified


def check_total(answer):
    if answer.strip() == "12":
        return {"status": "pass"}
    return {"status": "retry", "feedback": "The total must be exactly 12."}


# Replace this sample adapter with your model call.
answers = iter(["11", "12"])
result = loop_until_verified(
    lambda messages: next(answers),
    "Add 2, 3 and 7. Return just the integer.",
    verify=check_total,
)
print(result["text"])              # 12
print(result["status"]["status"])  # VERIFIED
```

### JavaScript

```js
import { loopUntilVerified } from "./loop_plugin.js";

const answers = ["11", "12"];
const result = await loopUntilVerified(
  async (messages) => answers.shift(),
  "Add 2, 3 and 7. Return just the integer.",
  {
    verify: (answer) => answer.trim() === "12"
      ? { status: "pass" }
      : { status: "retry", feedback: "The total must be exactly 12." },
  },
);
console.log(result.text, result.status.status); // 12 VERIFIED
```

The result contains the last candidate, the number of calls in `rounds`, and a `status` object with `status`, `verified`, `reason`, and `feedback`. Adapter and checker errors propagate to the app.

Each request uses short candidate instructions. A retry carries the original task, up to 400 characters of check feedback, and the latest candidate if it fits within 2,000 characters. Earlier attempts stay out of retry prompts. To enforce a per-call generation cap, set `max_output_tokens` in Python or `maxOutputTokens` in JavaScript and forward it from your adapter to the model provider’s output-limit setting. The Python adapter receives it as a keyword argument. The JavaScript adapter receives it in the second argument, `{ maxOutputTokens }`. Provider usage also depends on its input, reasoning, and caching rules.

For prompt-only use, call `get_system_prompt` / `getSystemPrompt`, `inject_loop_protocol` / `injectLoopProtocol`, or `wrap_prompt` / `wrapPrompt`. An application can set `LOOP_PROTOCOL_PATH` in Python or Node to use a custom protocol for those helpers. `verify_response_tag` / `verifyResponseTag` reads legacy footers as claims. The SDK uses the verifier callback to decide whether a check passed.

## Connect over MCP

Install from the repository or extracted folder with `python -m pip install ".[mcp]"`. Add `loop-protocol-mcp` as a stdio server in your MCP client. You can also use a Python executable with the package installed and arguments `-m mcp_server`.

Use the `loop_engineering_system_prompt` prompt, the `loop://protocol` resource, or the `get_loop_protocol` tool. The `verify_loop_status` tool reads legacy footer claims. The connected client applies the protocol using its own model and tools.

## Tests

Run from the repository root.

```text
python -m unittest discover -s tests -v
python tests/check_plugin_layout.py -v
npm test
```

GitHub Actions also builds the Python distributions, checks the npm tarball, and tests the installed MCP command over stdio with the minimum and latest resolvable MCP SDK versions.

## License

Loop Engineering is licensed under the Apache License, Version 2.0. [Full license text](LICENSE)
