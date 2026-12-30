# Hengxin Mao

I build small, reproducible experiments for machine learning and tools for video and game development. I like questions you can answer with a test, from how much accuracy survives quantization to whether a camera actually moves left when the label says it does.

## Projects

| Project | What you can try |
| --- | --- |
| [Pocket LM Lab](https://github.com/HENGXINMAO/pocket-lm-lab) | Train a tiny language model in NumPy, then compare pruning and int8 storage on the same held-out data. |
| [Continuity Desk](https://github.com/HENGXINMAO/continuity-desk) | Catch costume changes between storyboard shots and export prompts or Unreal Engine DataTable JSON. |
| [Clip Vote Audit](https://github.com/HENGXINMAO/clip-vote-audit) | Audit blind video comparisons when the candidate switches sides between votes. |
| [Rank Delta MCP](https://github.com/HENGXINMAO/rank-delta-mcp) | Find queries that lost relevant documents even when the average retrieval score improved. |
| [Meter Bridge](https://github.com/HENGXINMAO/meter-bridge) | Simulate a model provider timing out after accepting a request and inspect what happens to the token budget. |

## Merged contributions

- **World models** — Checked every step of a training window for gaps in [CleanJepa](https://github.com/HappyFox001/CleanJepa/pull/292) and aligned left and right action labels with camera poses in [WorldFoundry](https://github.com/OpenEnvision/WorldFoundry/pull/44).
- **Training and generation** — Added end-of-sequence handling to both beam search modes in [x-transformers](https://github.com/lucidrains/x-transformers/pull/462) and fixed half-precision overflow in [SoftF1Loss](https://github.com/kozistr/pytorch_optimizer/pull/681).
- **Reinforcement learning** — Reduced dataset size scans to one per episode batch in [Minari](https://github.com/Farama-Foundation/Minari/pull/457) and preserved observation types through automatic resets in [Gymnasium](https://github.com/Farama-Foundation/Gymnasium/pull/1968).
- **Vision and agents** — Supported bfloat16 detections in [Supervision](https://github.com/roboflow/supervision/pull/3469) and kept words intact when rejoining split Markdown lines in [CowAgent](https://github.com/zhayujie/CowAgent/pull/4669).
- **Unreal Engine** — Exposed ability and effect settings to Blueprints as read-only properties in [GMCAbilitySystem](https://github.com/reznok/GMCAbilitySystem/pull/142).

[All merged pull requests](https://github.com/pulls?q=is%3Apr+author%3AHENGXINMAO+is%3Amerged)
