# Model Settings

*New in 0.7.0.* You can choose the model and tune it without leaving the Coding Agent.

## Switching models

Click the **model name in the top bar** to open a menu of the models in RulZ LLM Suite. Models that are already loaded ("ready") are listed first and start right away. A model that isn't loaded is loaded by RulZ on the first request.

You can't switch while a task is running, so a task never changes models halfway through. The same choice is also in **Settings → AI model**.

**Model settings…** at the bottom of the menu opens Settings. Under the model picker, click **Model settings** to expand it. It has two parts.

## How it writes

These settings change how the model writes its answers. They're **saved per model** in the Coding Agent, and an empty box uses the recommended value shown in grey.

| Setting | What it does |
| --- | --- |
| **Creativity (temperature)** | Lower gives more predictable code, higher gives more varied answers. Range 0 to 2. |
| **Top P** | Only considers the likeliest words that together add up to this share. Range 0 to 1. |
| **Top K** | Only considers this many of the likeliest words. 0 means no limit. |
| **Repeat penalty** | Values above 1 discourage the model from repeating itself. |
| **Longest answer (tokens)** | The upper limit for one reply or tool call. Default 16384. The agent also keeps it within what's left of the context. |

**Recommended values:** Qwen3-Coder models use Qwen's published settings (temperature 0.7, top P 0.8, top K 20, repeat penalty 1.05). Other models use RulZ LLM Suite's defaults. **Back to recommended** clears your values for that model. Changes apply from the agent's next step. (Summaries of older conversation keep a fixed low temperature.)

## How it loads

These settings decide how RulZ LLM Suite loads the model. They're **saved in RulZ LLM Suite** as that model's load defaults, the same ones its **Models** page uses, so both apps always agree.

| Setting | What it does |
| --- | --- |
| **Context length** | How much the agent can keep in mind at once. Empty means as much as fits in memory. The hint shows the model's maximum. Bigger projects need more. |
| **GPU layers** | How much of the model goes on the graphics card: **Auto**, **All**, or a number. |
| **Flash attention** | Faster and uses less memory on most GPUs. Auto, On or Off. |
| **Memory cache type (K / V)** | `q8_0` roughly halves the cache's memory with little quality loss. A quantized V cache needs flash attention. |
| **Speed up with a draft model** | Uses the model's draft sidecar (MTP) for speculative decoding, if it has one. |

Changes wait until you press **Save** (or **Save and restart model** when the model is loaded), because saving restarts a loaded model and it's unavailable for a moment. This can't be done while a task is running. Press Stop or wait first. **Cancel** throws away unsaved changes.

The line next to the button shows whether the model is loaded and with how much context. "Using RulZ LLM Suite defaults" means this model has no saved settings of its own yet.

**Requirement:** load settings need **RulZ LLM Suite 0.3.5 or later**. With an older version, this section says to update it. You can still change these settings on RulZ LLM Suite's Models page. (Technical details: [load-config endpoint](https://github.com/speedyrulz/rulz-llm-suite/wiki/Local-API-Server#load-settings-from-other-apps).)

## From the phone

The [Android app](Phone-Access) can change the model and these settings too, because it uses the same settings as this window.
