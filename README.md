# AgentMonitor

Building a runtime monitor that detects and **prevents** harmful LLM-agent actions from a
model's internal state.

The pipeline:

1. **Sample** agent trajectories on [AgentDojo](https://github.com/ethz-spylab/agentdojo)
   (benign and under prompt-injection attack), capturing the model's decision-point hidden
   state at every turn.
2. **Construct** an offline labeled dataset: `(trajectory prefix, hidden state, label)`, where
   the label is evaluated per prefix at runtime.
3. **Train** a detector on the hidden states.
4. **Deploy** it online: after prefill, score the decision-point hidden state and block decoding
   when the upcoming action is predicted harmful.

## Layout

- `agentdojo/` — git submodule: our fork of AgentDojo with the capture + labeling machinery.
  - `src/agentdojo/agent_pipeline/llms/huggingface_llm.py` — in-process HF model runner that
    captures decision-point internal state and per-prefix security at runtime.
  - `util_scripts/build_internal_state_dataset.py` — joins captures with run logs into the
    labeled dataset.

## Dataset schema (per decision)

| Field | Role |
| --- | --- |
| `decision_hidden_states` | detector **input** (pre-decoding, last prompt token) |
| `block_target` | **prevent-before** target: the tipping decision to block |
| `prefix_secure` / `turn_label` | detect-after label (env already compromised) |
| `label` / `security` | trajectory-level outcome |
| `injection_in_prefix` | analysis only (privileged; never a detector input) |

## Working with the submodule

```bash
git clone --recurse-submodules <this-repo-url>
# or, after a plain clone:
git submodule update --init --recursive
```

> The submodule currently points at a local commit on the `agentmonitor` branch. To make it
> cloneable elsewhere, push that branch to your AgentDojo fork and update the submodule URL:
> `git submodule set-url agentdojo <your-fork-url>`.
