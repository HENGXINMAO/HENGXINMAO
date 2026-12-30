![Hengxin Mao — World models, computer vision and AI agents](./horizon.svg)

## Open source contributions

| ⭐ Stars | Project | What I changed |
| ---: | :--- | :--- |
| **52,363** | [**Supervision**](https://github.com/roboflow/supervision/pull/3469)<br><sub>Roboflow</sub> | Added support for `bfloat16` boxes and scores from MMDetection. |
| **48,589** | [**CowAgent**](https://github.com/zhayujie/CowAgent/pull/4669)<br><sub>zhayujie</sub> | Kept words intact when the memory system reassembled split Markdown lines. |
| **12,966** | [**Gymnasium**](https://github.com/Farama-Foundation/Gymnasium/pull/1968)<br><sub>Farama Foundation</sub> | Fixed the return type of `Autoreset.reset()` so it matches the observation from `step()`. |
| **5,971** | [**x-transformers**](https://github.com/lucidrains/x-transformers/pull/462)<br><sub>lucidrains</sub> | Added end-of-sequence handling to deterministic and stochastic beam search. |
| **1,713** | [**Minari**](https://github.com/Farama-Foundation/Minari/pull/457)<br><sub>Farama Foundation</sub> | Reduced dataset size scans from once per episode to once per batch for Arrow and Parquet. |
| **982** | [**CleanJepa**](https://github.com/HappyFox001/CleanJepa/pull/292)<br><sub>HappyFox001</sub> | Caught gaps inside HDF5 training windows even when the endpoints looked valid. |
| **437** | [**pytorch_optimizer**](https://github.com/kozistr/pytorch_optimizer/pull/681)<br><sub>kozistr</sub> | Prevented `SoftF1Loss` from overflowing on large half-precision masks. |
| **381** | [**WorldFoundry**](https://github.com/OpenEnvision/WorldFoundry/pull/44)<br><sub>OpenEnvision</sub> | Fixed reversed left and right labels by checking WorldPlay camera poses. |
| **56** | [**GMCAbilitySystem**](https://github.com/reznok/GMCAbilitySystem/pull/142)<br><sub>reznok</sub> | Exposed ability and effect settings to Unreal Engine Blueprints as read-only properties. |

<sub>Repository stars on December 30, 2026. Each project links to my change.</sub>

## Projects I built

**Agents and retrieval**

- [**HengPilot**](https://github.com/HENGXINMAO/hengpilot) turns a crowded task list into a plan you can review before adding it to your calendar.
- [**TurnFence**](https://github.com/HENGXINMAO/turnfence) trims agent history to a message budget while keeping tool calls with their results.
- [**Rank Delta MCP**](https://github.com/HENGXINMAO/rank-delta-mcp) finds queries that lost relevant documents even when the average retrieval score improved.
- [**Meter Bridge**](https://github.com/HENGXINMAO/meter-bridge) simulates a timeout after a model provider accepts a request and shows what happens to the token budget.

**Training, video and games**

- [**Pocket LM Lab**](https://github.com/HENGXINMAO/pocket-lm-lab) trains a small language model in NumPy and compares pruning and int8 storage on the same test data.
- [**Continuity Desk**](https://github.com/HENGXINMAO/continuity-desk) flags costume changes between storyboard shots and exports prompts or Unreal Engine DataTable JSON.
- [**Clip Vote Audit**](https://github.com/HENGXINMAO/clip-vote-audit) counts votes by model even when the same clip switches sides in a blind comparison.
