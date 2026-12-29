# LiveRUA

LiveRUA 是一个机器人 agent 研究项目，让机器人边执行动作边观察，随时能被用户打断。

这个仓库只放项目的网页：<https://sormaker.github.io/LiveRUA/>

实验都在 LIBERO 仿真里完成，没有真机结果。实验代码和原始数据不在这里。

| 页面 | 内容 |
|---|---|
| [首页](https://sormaker.github.io/LiveRUA/) | 拖动杯子，对比两种抓取方式 |
| [系统结构](https://sormaker.github.io/LiveRUA/system.html) | 机器人 agent 由哪些部分组成 |
| [项目进展](https://sormaker.github.io/LiveRUA/progress.html) | 每项实验的原因、做法、结果和仿真视频 |
| [我们的判断](https://sormaker.github.io/LiveRUA/thinking.html) | 相信什么，凭什么，有多大把握，以及每天的记录 |
| [复现与验证](https://sormaker.github.io/LiveRUA/verify.html) | 哪些论文的结果由我们重新测过 |

想在本地看，克隆以后在仓库目录里运行下面的命令，再打开 <http://localhost:8000>：

```bash
python3 -m http.server 8000
```

本项目和 [arXiv 2612.34811](https://arxiv.org/abs/2612.34811) 的 LiveRUA 论文同名，但不是同一个项目。

首页的机械臂模型来自 robosuite，许可见 [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)。
