# Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents

[Project page](https://robota-ai.github.io/robota-rsi/) · [Tech Report](https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf) · [Blog](https://robota-ai.github.io/robota-rsi/blog.html)

**Code release: coming this month.**

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise instructions and executable tools using execution feedback, while model weights remain fixed. The resulting **Robota-Harness** combines a shared strategy with reusable skills for robot tasks.

## From shared capabilities to new tasks

1. **Harness Pre-Training** learns one shared strategy and executable library across RoboDojo tasks.
2. **Harness Consolidation** turns tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness.
3. **Harness Post-Training** adapts the strategy of a separate copy to each new task while retaining the inherited skills.

The shared harness also transfers across backbones. Both the pretrained and consolidated harnesses developed with Opus 5.5 are reused unchanged on PEAR and GPT-6.2 Astra.

## Results

Robota-Harness success rates on 34 RoboDojo configurations, with 10 episodes per configuration:

| Backbone | Harness origin | Success |
| --- | --- | ---: |
| Opus 5.5 | Pre-trained and consolidated on Opus 5.5 | 49.4% |
| PEAR | Direct transfer from Opus 5.5 | 24.4% |
| GPT-6.2 Astra | Direct transfer from Opus 5.5 | 65.3% |

On ten RoboWild tasks, post-training from Robota-Harness reaches mean final task progress of **0.488**, compared with **0.293** from scratch after 30 updates per task. Robot demonstrations include Mahjong Kong and Logo Assembly, using task adaptation in real-to-sim reconstructions.

See the [Tech Report](https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf) for the method and experiments, and the [project page](https://robota-ai.github.io/robota-rsi/) for demonstrations.
