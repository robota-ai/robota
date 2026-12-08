<h1 align="center">Robota-RSI</h1>

<h3 align="center">Toward Unified Harness Pre-Training, Consolidation,<br>and Post-Training for Robot-Use Agents</h3>

<p align="center">
  <a href="https://robota-ai.github.io/robota-rsi/"><img src="assets/readme/project.svg" alt="Project page" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf"><img src="assets/readme/report.svg" alt="Tech Report" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/tools.html"><img src="assets/readme/harness.svg" alt="Harness" height="34"></a>
  <a href="https://robota-ai.github.io/robota-rsi/blog.html"><img src="assets/readme/blog.svg" alt="Blog" height="34"></a>
</p>

<p align="center"><strong>Code release: Coming in two weeks</strong></p>

## Two-minute overview

https://github.com/user-attachments/assets/45ccd8f1-f65c-42fa-b719-c955f43139cc

Robota-RSI uses coding agents to improve harness instructions and executable tools from execution feedback, while model weights remain fixed. The resulting **Robota-Harness** provides a shared strategy and reusable skills for robot tasks.

<p align="center">
  <a href="https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf#page=1"><img src="assets/readme/paper-teaser.png" width="100%" alt="Paper overview: Robota-RSI evolves Robota-Harness, with shared tools that transfer across tasks, backbones, and platforms."></a>
</p>

## Robot demos

Task-specific post-training in real-to-sim reconstructions transfers to robot execution.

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
    <td align="center"><a href="https://robota-ai.github.io/robota-rsi/assets/kong-demo.mp4">▶ Watch full demo</a></td>
    <td align="center"><a href="https://robota-ai.github.io/robota-rsi/assets/logo-demo.mp4">▶ Watch full demo</a></td>
  </tr>
</table>

## One shared harness, then task adaptation

<p align="center">
  <a href="https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf#page=4"><img src="assets/readme/paper-lifecycle.png" width="100%" alt="Paper lifecycle figure: shared harness pre-training and consolidation produce Robota-Harness, followed by separate adaptation to each target task."></a>
</p>

1. **Pre-training** learns one shared strategy and executable library across RoboDojo tasks.
2. **Consolidation** packages tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness.
3. **Post-training** adapts the strategy of a separate copy to each new task while retaining the inherited skills.

The pretrained and consolidated harnesses developed with Opus 5.5 also transfer unchanged to PEAR and GPT-6.2 Astra.

## Results

Robota-Harness success rates on **34 RoboDojo configurations**, with 10 episodes per configuration:

| Backbone | Harness origin | Success |
| --- | --- | ---: |
| Opus 5.5 | Pre-trained and consolidated on Opus 5.5 | **49.4%** |
| PEAR | Direct transfer from Opus 5.5 | **24.4%** |
| GPT-6.2 Astra | Direct transfer from Opus 5.5 | **65.3%** |

On ten RoboWild tasks, post-training from Robota-Harness reaches mean final task progress of **0.488**, compared with **0.293** from scratch after 30 updates per task.

<details>
<summary><strong>Watch the shared harness in RoboDojo</strong></summary>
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

For the full method and evaluation, see the [Tech Report](https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf). The [blog](https://robota-ai.github.io/robota-rsi/blog.html) explains the harness lifecycle with tool examples and task studies.

## Citation

[BibTeX file](CITATION.bib)

```bibtex
@techreport{liu2026robotarsi,
  title  = {Robota-RSI: Toward Unified Harness Pre-Training, Consolidation,
            and Post-Training for Robot-Use Agents},
  author = {Liu, Yunze and Wang, Jing and Cao, Jin and Ge, Haonan and
            He, Wenkun and Zhang, Zhuoyang and Niu, Dantong and Liu, Yunong and
            Li, Boyi and Dong, Zhen and Zhu, Yuke and Fan, Linxi and Han, Song and
            Cai, Han},
  institution = {NVIDIA},
  year   = {2026},
  month  = dec,
  url    = {https://robota-ai.github.io/robota-rsi/assets/robota-rsi-report.pdf}
}
```
