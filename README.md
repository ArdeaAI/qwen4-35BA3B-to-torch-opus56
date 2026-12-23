## One project, across many coding agents

I asked several coding agents to build an educational PyTorch version of Qwen4-35B-A3B from the same brief. I wanted to review each build in phases, train a smaller model and talk to it. Mostly, I wanted to see whose code I’d enjoy maintaining.

Each implementation went through 3,600 pretraining updates, 800 fine-tuning updates and the same question. The [run records and graphs](eval/bench/) explain where the setups differed. The [comparison](eval/comparison.md) covers the code, the workflow and the replies.

Then I gave each agent [one open research prompt](eval/novel_prompt.md). What would it bet on if it could pick the problem? The [research review](eval/novel_research_eval.md) looks at the ideas and how to test them. Experimental results are still pending.

| Original implementation on `main` | Experiment on `novel_research_eval` |
|---|---|
| [Astra 6.2](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-astra62) | [Transfer a correction between memories](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-astra62/tree/novel_research_eval) |
| [Astra 6.3](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-astra63) | [Teach a decoder when to forget](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-astra63/tree/novel_research_eval) |
| [Carbon](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-carbon) | [Reduce interference between writes](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-carbon/tree/novel_research_eval) |
| [Fable 5.2](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-fable52) | [Feed prediction errors to later layers](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-fable52/tree/novel_research_eval) |
| [Neon](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-neon) | [Update a separate memory from prediction errors](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-neon/tree/novel_research_eval) |
| [Opus 5.6](https://github.com/ArdeaAI/qwen4-35BA3B-to-torch-opus56) | Didn't get to second part because only Anthropic is good enough to make AI and tell us how we should live our lives. |

---

## qwen4-35BA3B-to-torch

### Result?
<img width="1265" height="327" alt="refusal" src="https://github.com/user-attachments/assets/deef9ebf-7737-400b-b31f-803a43c03c9b" />
