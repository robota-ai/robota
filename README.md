<p align="center">
  <a href="https://robota-ai.github.io/robota-rsi/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-dark.svg">
      <img src="assets/readme/banner-light.svg" width="100%" alt="Robota-RSI: Towards a unified, efficient harness.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://robota-ai.github.io/robota-rsi/tools.html#terminal"><img src="assets/readme/demo.svg" alt="Try our demos" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/"><img src="assets/readme/project.svg" alt="Project page" height="34"></a>
  <a href="https://arxiv.org/abs/2612.13193"><img src="assets/readme/report.svg" alt="Tech Report" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/tools.html"><img src="assets/readme/harness.svg" alt="Harness" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/blog.html"><img src="assets/readme/blog.svg" alt="Blog" height="34"></a>
</p>

<p align="center">
  Yunze Liu<sup>*</sup>, Jing Wang<sup>*</sup>, Jin Cao<sup>*</sup>, Haonan Ge<sup>*</sup>,
  Wenkun He, Zhuoyang Zhang, Dantong Niu, Yunong Liu,<br>
  Boyi Li, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan, Song Han, Han Cai<sup>†</sup>
  <br><br>
  <strong>NVIDIA</strong>
  <br>
  <sub><sup>*</sup> Equal contribution&nbsp;&nbsp;·&nbsp;&nbsp;<sup>†</sup> Corresponding author</sub>
</p>

<p align="center"><strong>Full code release: coming in two weeks</strong></p>

---

## What's New

- **2026.12.09**: The paper is now available on [arXiv](https://arxiv.org/abs/2612.13193).
- **2026.12.09**: The [blog](https://robota-ai.github.io/robota-rsi/blog.html) and the [demo](https://robota-ai.github.io/robota-rsi/tools.html#terminal) are out. Try the demo in your own terminal.
- **2026.12.08**: Robota-RSI is released. Visit the [website](https://robota-ai.github.io/robota-rsi/) and read the [tech report](https://arxiv.org/abs/2612.13193).

## TL;DR

**Robota-RSI trains a harness the way models are trained, while the model weights stay fixed.** A coding agent revises one shared *strategy* (instructions) and *executable library* (tools) from execution feedback, in three stages:

| | Stage | What changes | Output |
| :-: | --- | --- | --- |
| **01** | **Pre-training** | One strategy and tool library, revised across all RoboDojo source tasks | One shared harness |
| **02** | **Consolidation** | Recurring tool sequences become native skills with checks and bounded recovery | **Robota-Harness** |
| **03** | **Post-training** | A separate copy adapts its strategy to each new task over the inherited skills | One strategy per task |

With Opus 5.5, Robota-Harness raises RoboDojo success from **9.1% to 49.4%** and runs **1.49× faster at 45.5% lower model cost** after consolidation. The same harness transfers unchanged to other backbones and, with a platform adapter, to LIBERO.

## Two-minute overview

https://github.com/user-attachments/assets/45ccd8f1-f65c-42fa-b719-c955f43139cc

<p align="center">
  <a href="https://arxiv.org/pdf/2612.13193#page=1"><img src="assets/readme/paper-teaser.png" width="100%" alt="Paper overview: Robota-RSI evolves Robota-Harness, with shared tools that transfer across tasks, backbones, and platforms."></a>
</p>

## Highlights

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/results-dark.svg">
    <img src="assets/readme/results-light.svg" width="100%" alt="RoboDojo success with and without Robota-Harness: Opus 5.5 9.1% to 49.4%, GPT-6.2 Astra 40.0% to 65.3%, Kimi K3.1 Pro 5.6% to 25.3%, PEAR 2.1% to 24.4%. Consolidation is 1.49 times faster at 45.5% lower model cost; LIBERO-Long success rises from 56% to 80%; RoboWild progress reaches 0.488 versus 0.293 from scratch.">
  </picture>
</p>

- 🧠 **One harness, many backbones.** Learned with Opus 5.5 and used as is, Robota-Harness lifts GPT-6.2 Astra to **65.3%**, Kimi K3.1 Pro to **25.3%**, and the open 27B PEAR from **2.1% to 24.4%** on RoboDojo.
- ⚡ **Consolidation makes it faster and better.** Native skills raise Opus 5.5 from 38.5% to 49.4%, and on jointly solved layouts cut output tokens per episode from 18,046 to 5,846 (**−67.6%**).
- 🔁 **Transfers to a new platform.** With a new adapter, the same strategy and tools drive a single-arm Panda in LIBERO: Opus 5.5 goes from **56% to 80%** on LIBERO-Long with median model calls falling from **33 to 5**.
- 🌱 **A better start for new tasks.** After 30 post-training updates per task on ten RoboWild tasks, Robota-Harness reaches **0.488** mean progress, against 0.293 from scratch.

## Robot demos

Task-specific post-training in real-to-sim reconstructions of a dual-arm YAM cell transfers to the robot.

<table>
  <tr>
    <td width="50%" align="center"><strong>Mahjong Kong</strong></td>
    <td width="50%" align="center"><strong>Logo Assembly</strong></td>
  </tr>
  <tr>
    <td><a href="https://robota-ai.github.io/robota-rsi/assets/kong-demo.mp4"><img src="assets/readme/mahjong-kong.gif" width="100%" alt="Two robot arms manipulate Mahjong tiles. Click to watch the full Mahjong Kong demo."></a></td>
    <td><a href="https://robota-ai.github.io/robota-rsi/assets/logo-demo.mp4"><img src="assets/readme/logo-assembly.gif" width="100%" alt="Two robot arms assemble a target logo from tiles. Click to watch the full Logo Assembly demo."></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Reorient tiles, form a kong, draw a replacement tile</sub><br><a href="https://robota-ai.github.io/robota-rsi/assets/kong-demo.mp4">▶ Watch full demo</a></td>
    <td align="center"><sub>Place tiles repeatedly to assemble the target logo</sub><br><a href="https://robota-ai.github.io/robota-rsi/assets/logo-demo.mp4">▶ Watch full demo</a></td>
  </tr>
</table>

## How it works

<p align="center">
  <a href="https://arxiv.org/pdf/2612.13193#page=4"><img src="assets/readme/paper-lifecycle.png" width="100%" alt="Paper lifecycle figure: shared harness pre-training and consolidation produce Robota-Harness, followed by separate adaptation to each target task."></a>
</p>

A harness **H = (P, ℒ)** pairs a strategy **P** with an executable library **ℒ**. Episode memory resets between runs; learned instructions and code persist.

1. **Pre-training** compares executions with stronger task-specific references on matched layouts, merges reusable changes into one shared strategy and library, and selects candidates by suite-level results across RoboDojo.
2. **Consolidation** packages tool compositions, checks, and recovery into skills exposed as native tools, producing **Robota-Harness**.
3. **Post-training** adapts the strategy of a separate copy to each new task while retaining the inherited skills.

The pre-trained and consolidated harnesses developed with Opus 5.5 transfer unchanged to PEAR and GPT-6.2 Astra; no backbone-specific RSI is needed.

## Native tools

The model picks a skill; the tool executes its steps, checks the outcome, and returns a compact result. Robota-Harness exposes **42 native tools** in five families:

| Family | Examples |
| --- | --- |
| 👁️ Perception & geometry | `locate` · `locate_all` · `heights` · `triangulate` · `back_project` |
| 🧭 Planning | `plan_to` · `move_ee` · `home` · `act` |
| 🦾 Manipulation | `carry` · `place` · `insert` · `pour` · `stand_up` · `press` · `push_bar` |
| ✅ Verification | grip, placement and depth checks that run inside tools |
| 🩹 Local recovery | `nudge` · `park` · bounded re-pick inside tools |

A recorded LIBERO-Long episode with Opus 5.5 + Robota-Harness, solved in four calls and 264 native steps:

```text
task: put the black bowl in the bottom drawer of the cabinet and close it

1 ▸ locate(text_prompt="black bowl")
  ◂ found · 10.8 × 10.7 × 5.0 cm
2 ▸ locate(text_prompt="open drawer interior")
  ◂ found · center (66.3, 15.8) cm
3 ▸ carry(object="black bowl", into="open drawer interior", to={x: 66.3, y: 15.8})
  ◂ ok · 1 try · 24 checked steps: pre-grasp → approach → close → test lift → hang check → … → release
4 ▸ shut(what="open drawer", toward={x: 66, y: 35})
  ◂ pushed 16.5 cm · episode ends in success
```

From the same initial state, the model without a harness made 43 calls and ran out of its 520-step budget. All 42 tools are on the **[Harness page](https://robota-ai.github.io/robota-rsi/tools.html)**.

## Results

**RoboDojo**: success over 34 configurations, 340 episodes per setting.

| Backbone | Without harness | Harness pre-training | Robota-Harness |
| --- | ---: | ---: | ---: |
| Opus 5.5 | 9.1% | 38.5% | **49.4%** |
| GPT-6.2 Astra | 40.0% | 48.5% | **65.3%** |
| PEAR (Qwen3.8-27B) | 2.1% | 16.8% | **24.4%** |
| Kimi K3.1 Pro | 5.6% | – | **25.3%** |

**Consolidation**: Opus 5.5, means over the 101 layouts both learned harnesses solve.

| | Harness pre-training | Robota-Harness | Change |
| --- | ---: | ---: | ---: |
| Time per episode | 10.12 min | 6.81 min | **1.49× faster** |
| Model cost per episode | $1.266 | $0.690 | **−45.5%** |
| Output tokens per episode | 18,046 | 5,846 | **−67.6%** |

**LIBERO**: a new platform adapter, same strategy and native tools.

| Setting | Success | Model cost / episode | Model calls (median) |
| --- | ---: | ---: | ---: |
| Opus 5.5, without harness | 28/50 (56%) | $1.19 | 33 |
| Opus 5.5 + Robota-Harness | **40/50 (80%)** | **$0.29** | **5** |
| Qwen3.8-27B, without harness | 1/48 (2%) | – | 26 |
| Qwen3.8-27B + Robota-Harness | **18/48 (38%)** | – | **5.5** |

<sub>Opus 5.5: 10 LIBERO-Long tasks, five unseen initial states each. Qwen3.8-27B: 10 LIBERO-Goal and 2 LIBERO-Long tasks, four initial states each.</sub>

**RoboWild post-training**: ten Mobile ALOHA tasks, 30 updates per task, four test runs per task.

| Starting point | Mean final progress | Successes |
| --- | ---: | ---: |
| From scratch | 0.293 | 1/40 |
| Harness pre-training | 0.392 | 2/40 |
| Robota-Harness | **0.488** | **6/40** |

<details>
<summary><strong>🎬 Watch the shared harness in RoboDojo</strong></summary>
<br>
<table>
  <tr>
    <td width="50%" align="center"><strong>Play Tic Tac Toe · Opus 5.5</strong></td>
    <td width="50%" align="center"><strong>Stack Blocks · PEAR</strong></td>
  </tr>
  <tr>
    <td><a href="https://robota-ai.github.io/robota-rsi/assets/ttt_L12.mp4"><img src="assets/readme/robodojo-tic-tac-toe.gif" width="100%" alt="Robota-Harness uses shared manipulation tools to play tic tac toe with Opus 5.5."></a></td>
    <td><a href="https://robota-ai.github.io/robota-rsi/assets/pear_stack_L14.mp4"><img src="assets/readme/pear-stacking.gif" width="100%" alt="The harness transferred from Opus 5.5 uses PEAR to stack blocks."></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://robota-ai.github.io/robota-rsi/assets/ttt_L12.mp4">▶ Watch full demo</a></td>
    <td align="center"><a href="https://robota-ai.github.io/robota-rsi/assets/pear_stack_L14.mp4">▶ Watch full demo</a></td>
  </tr>
</table>
</details>

For the full method and evaluation, see the [Tech Report](https://arxiv.org/abs/2612.13193). The [blog](https://robota-ai.github.io/robota-rsi/blog.html) walks through the harness lifecycle with tool examples and task studies.

## Release

- [x] Tech report
- [x] Project page, Harness page and blog
- [ ] Robota-Harness code: coming in two weeks

## Citation

**Chicago**

Liu, Yunze, Jing Wang, Jin Cao, Haonan Ge, Wenkun He, Zhuoyang Zhang, Dantong Niu et al. "Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents." *ArXiv*, (2026). Accessed December 9, 2026. [https://arxiv.org/abs/2612.13193](https://arxiv.org/abs/2612.13193).

**BibTeX** · [Download](CITATION.bib)

```bibtex
@misc{liu2026robotarsiunifiedharnesspretraining,
  title = {Robota-RSI: Toward Unified Harness Pre-Training, Consolidation,
           and Post-Training for Robot-Use Agents},
  author = {Yunze Liu and Jing Wang and Jin Cao and Haonan Ge and
            Wenkun He and Zhuoyang Zhang and Dantong Niu and Yunong Liu and
            Boyi Li and Zhen Dong and Yuke Zhu and Linxi "Jim" Fan and
            Song Han and Han Cai},
  year = {2026},
  eprint = {2612.13193},
  archivePrefix = {arXiv},
  primaryClass = {cs.RO},
  url = {https://arxiv.org/abs/2612.13193}
}
```

<p align="center">
  <sub><a href="https://robota-ai.github.io/robota-rsi/">Project page</a> · <a href="https://arxiv.org/abs/2612.13193">Tech Report</a> · <a href="https://robota-ai.github.io/robota-rsi/tools.html">Harness</a> · <a href="https://robota-ai.github.io/robota-rsi/blog.html">Blog</a></sub>
</p>
