<div align="center">

# TrackWAM

**语言引导的目标选择与跟踪**

[English](README.md) · [简体中文](README_zh.md) · [方法概览](#方法概览) · [实验结果](#refine-evt-bench-实验结果) · [真机实验](#真机实验)

</div>

TrackWAM 基于 [MiniCPM-RobotTrack](https://github.com/OpenBMB/MiniCPM-Robot)，将 [ReferTrack](https://github.com/MedlarTea/referTrack) 的结构化候选选择协议适配到 MiniCPM 跟踪骨干，结合显式语言指代选人、目标条件化轨迹预测、静态指代 QA、可选未来特征蒸馏及修正后的 EVT-Bench 评测。

本仓库用于公开展示方法概览、实验结果与演示视频，具体实现代码保存在私人仓库中。TrackWAM 为独立衍生项目；原版 MiniCPM-Robot 的模型与公开指标归上游项目所有。

## 项目亮点

- **先选目标，再预测轨迹：** 根据语言指令与候选框编码选择人物；推理时将预测候选 token 作为 ACT 和轨迹头的条件，导航训练则使用真实候选 token，默认输出 8 个 `[x, y, yaw]` 航点。
- **分片数据训练：** 支持 OmTrack 格式的 episode manifest、内存映射 token shards、分片局部采样、分布式训练、任务混合及断点续训。
- **可选未来特征蒸馏（TrackWAM）：** future queries 仅用于独立的辅助蒸馏前向，不进入 Refer 的选人/动作序列；支持缓存未来目标和 256 查询直接匹配。
- **可靠的 EVT-Bench 人物切换：** `refine_evt_bench` 引入 Habitat-Sim 底层补丁，修复反复删除人物骨骼时的重复释放与残留骨架引用导致的崩溃，使评测能够按 episode 正确更换人物，解决沿用上一轮人物外观造成的“人物与语言指令对不上”问题；同时逐 episode 刷新目标人物的语义 ID，确保检测跟随当前目标。
- **语义渲染与 facing 判定修复：** 修正 MP3D 语义场景在渲染时与 RGB 场景、世界坐标之间的坐标系对齐，并同步更新检测器的目标身份，解决坐标或人物 ID 错位引起的目标语义掩码异常与 `facing` 误判。详见[评测修复说明](#语义渲染修复前后对比)。
- **评测工具：** 包含 STT / DT / AT 评测、分块恢复与实时统计。

## 按 episode 换人修复前后对比

| 原始 EVT-Bench：指令更新，人物未换 | 修复后：按 episode 更新人物 |
| :---: | :---: |
| [![原始 EVT-Bench 的 episode 切换](assets/episode-avatar/original.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/original.mp4) | [![修复后 EVT-Bench 的 episode 切换](assets/episode-avatar/refined.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/refined.mp4) |
| [15 秒完整 MP4：原始版本](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/original.mp4) | [15 秒完整 MP4：修复版本](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/refined.mp4) |

## 语义渲染修复前后对比

以下视频使用相同场景（`2n8kARJN3HM`）、episode 157 和已保存的动作序列，对比 MP3D 语义坐标修复前后的渲染。每段视频中，**左侧为 RGB，右侧为语义分割；红色表示目标人物，蓝色表示其他人物**。点击动态预览或下方链接可查看完整 MP4。

| 修复前：语义场景错位 | 修复后：语义场景对齐 |
| :---: | :---: |
| [![修复前的 RGB 与错位语义渲染](assets/semantic-rendering/before.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/before.mp4) | [![修复后的 RGB 与对齐语义渲染](assets/semantic-rendering/after.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/after.mp4) |
| [完整 MP4：修复前](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/before.mp4) | [完整 MP4：修复后](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/after.mp4) |

**第 1 步中，两个版本的 RGB 都能看到目标人物。** 修复前，错位的静态语义网格产生错误遮挡，使目标在语义图中消失；修复后，目标的红色语义掩码恢复：

| 第 1 步指标 | 修复前 | 修复后 |
| --- | ---: | ---: |
| 目标语义像素数 | 0 | 3680 |
| `human_following`（保存为 `facing`） | 0 | 1 |
| 机器人与目标的距离 | 2.499 米 | 2.499 米 |

### Refine-EVT-Bench 实验结果

<p>
  指标依次为 SR / TR / CR（成功率 / 跟踪率 / 碰撞率），数值单位均为百分比；SR、TR 越高越好，CR 越低越好。仅各列最佳结果加粗，其余正常字体。
</p>

<table align="center">
  <thead>
    <tr>
      <th rowspan="2">方法</th>
      <th rowspan="2">模型规模</th>
      <th colspan="3">STT</th>
      <th colspan="3">DT</th>
      <th colspan="3">AT</th>
    </tr>
    <tr>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TrackVLA</td>
      <td>7.8B+</td>
      <td>85.1</td><td>78.6</td><td>1.7</td>
      <td>57.6</td><td>63.2</td><td>5.8</td>
      <td>50.2</td><td>63.7</td><td>17.1</td>
    </tr>
    <tr>
      <td>TrackVLA++</td>
      <td>7.8B+</td>
      <td>86.0</td><td>81.0</td><td>2.1</td>
      <td>66.5</td><td>68.8</td><td><b>4.7</b></td>
      <td>51.2</td><td>63.4</td><td>15.9</td>
    </tr>
    <tr>
      <td>Qwen-RobotNav</td>
      <td>4.4B+</td>
      <td>77.4</td><td>90.0</td><td>6.4</td>
      <td>&mdash;</td><td>&mdash;</td><td>&mdash;</td>
      <td>&mdash;</td><td>&mdash;</td><td>&mdash;</td>
    </tr>
    <tr>
      <td>OmTrackVLA</td>
      <td>1.0B+</td>
      <td>81.4</td><td>82.8</td><td>5.1</td>
      <td>41.5</td><td>58.8</td><td>11.3</td>
      <td>60.0</td><td>73.9</td><td><b>7.6</b></td>
    </tr>
    <tr>
      <td>MiniCPM-RobotTrack</td>
      <td>0.9B</td>
      <td>83.14</td><td>89.0</td><td>3.07</td>
      <td>52.79</td><td>74.0</td><td>14.5</td>
      <td>53.86</td><td>79.0</td><td>10.29</td>
    </tr>
    <tr>
      <td>TrackWam</td>
      <td>1.0B</td>
      <td>83.79</td><td>91.0</td><td>6.43</td>
      <td>40.29</td><td>65.0</td><td>17.64</td>
      <td>58.5</td><td>81.0</td><td>12.93</td>
    </tr>
    <tr>
      <td>ReferMini</td>
      <td>1.0B</td>
      <td>83.79</td><td>91.0</td><td>6.43</td>
      <td>52.79</td><td>74.0</td><td>14.5</td>
      <td>53.86</td><td>79.0</td><td>10.29</td>
    </tr>
    <tr>
      <td>ReferTrack</td>
      <td>4B</td>
      <td><b>89.4</b></td><td><b>92.5</b></td><td><b>1.6</b></td>
      <td><b>73.3</b></td><td><b>81.8</b></td><td>7.6</td>
      <td><b>74.1</b></td><td><b>85.7</b></td><td>7.7</td>
    </tr>
  </tbody>
</table>

<p>
  ReferTrack 数值引用自<a href="https://github.com/MedlarTea/referTrack#comparison-with-recent-vla-policies">官方 EVT-Bench 实验结果</a>，并非在 Refine-EVT-Bench 上重新评测的结果；其他行沿用本仓库报告的数值。
</p>

<p>
  此外，本仓库报告 MiniCPM-RobotTrack 使用 0.5B 骨干时，AT 的 TR 为 80.35。
</p>

## 更新

- **2026-11-20：** 首次整理为独立源码项目，补充可配置启动脚本、中英文说明及第三方来源记录。

## 目录

- [方法概览](#方法概览)
- [实验结果](#refine-evt-bench-实验结果)
- [按 episode 换人修复前后对比](#按-episode-换人修复前后对比)
- [语义渲染修复前后对比](#语义渲染修复前后对比)
- [真机实验](#真机实验)
- [致谢与许可](#致谢与许可)

## 方法概览

以下两张图分别标明方法来源：**QA／目标选择协议源自 [ReferTrack](https://github.com/MedlarTea/referTrack)，本项目将其适配到 MiniCPM 跟踪模型；future distillation 是 TrackWAM 的方法**。两者共享 MiniCPM / Qwen 骨干，但使用独立的训练前向。

### 图一：ReferTrack 的 QA 与目标条件化导航

```text
ReferTrack：QA 与目标条件化导航

language instruction + 候选 token / bbox embedding
                     + vision tokens / TI / TVI / TVBI
                                  |
                         共享 MiniCPM / Qwen
                                  |
                     在 reasoning-open 处预测候选
                                  |
              +-------------------+--------------------+
              |                                        |
        静态 QA（仅训练）                            导航分支
         候选交叉熵 L_QA                      候选交叉熵 L_cot（训练）
         不使用 ACT / 轨迹头                           |
                                               选中候选 token
                                           + reasoning-close + ACT
                                                     |
                                              同一骨干 + 轨迹头
                                                     |
                                               目标条件化航点

选中候选：训练时使用真实标签，推理时使用模型预测。
```

**方法归属：ReferTrack，本项目进行 MiniCPM-RobotTrack 适配。** 候选目录、27 个专用 token 与 TI/TVI/TVBI 机制遵循 ReferTrack，不作为 TrackWAM 的原创方法。ACT 对应可学习的 `control_query`；固定 Refer 前缀不能通过 `--vision-first` 重排。

静态 QA 仅在训练时使用，止于候选分类。导航训练在真实答案 token **之前**读取候选 logits，再使用真实候选 token 作为轨迹条件；推理改用模型**预测的候选**。这里的 CoT 指结构化目标选择，不是自由文本推理。推理先选目标，再通过复用 cache 的第二次前向处理 `[预测候选, reasoning-close, ACT]`，不读取目标真值。

### 图二：TrackWAM 的 Future Distillation

```text
TrackWAM：Future Distillation（可选，独立训练前向）

vision tokens + language instruction             未来 RGB 帧
     + [future queries] + ACT                    （仅用于训练）
                 |                                    |
       共享 MiniCPM / Qwen 骨干                  冻结的视频教师
                 |                                    |
        future-query 隐藏状态                  未来 DINO 特征目标
                 |                              （可预先缓存）
           特征对齐 / 预测                             |
                 |                                    |
                 +------------------+-----------------+
                                    |
                            未来特征蒸馏损失

Future queries 不进入 ReferTrack 的 QA／动作序列。
```

**方法归属：TrackWAM 的未来特征蒸馏。** 使用可学习的 future queries 预测未来教师特征，为训练提供辅助监督。Future queries 和蒸馏前向都是**可选的**，不进入图一的 ReferTrack 分类／动作前缀。未来帧和教师目标仅用于训练；Refer 推理不使用 future queries 或未来真实观测。256 个查询可直接匹配有序 DINO 特征，较少查询则通过对齐头预测。

联合训练结合目标条件化轨迹预测、导航候选分类、静态 QA 与可选未来特征蒸馏，各项损失合并后执行一次反向传播和优化器更新：

```text
L_total = beta_nav * L_trajectory + nav_cot_weight * L_cot
        + qa_weight * L_QA + L_future_distill
```

## 真机实验

| 真机实验 1 | 真机实验 2 |
| :---: | :---: |
| [![真机实验 1](assets/real-world/experiment-1.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-1.mp4) | [![真机实验 2](assets/real-world/experiment-2.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-2.mp4) |
| [完整视频](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-1.mp4) | [完整视频](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-2.mp4) |

## 致谢与许可

TrackWAM 基于 [OpenBMB/MiniCPM-Robot](https://github.com/OpenBMB/MiniCPM-Robot)。
QA／目标选择协议及 TI/TVI/TVBI 适配自
[MedlarTea/referTrack](https://github.com/MedlarTea/referTrack) 的
`80f8529e182c6a5cb6984d8a6b7d3e8cb1f3a588` 版本，相关上游机制明确归属于
ReferTrack；future distillation 为本项目展示的 TrackWAM 方法。
来源记录及 Apache-2.0 条款见 [NOTICE](NOTICE) 与 [LICENSE](LICENSE)。
第三方场景、人物和模型资产遵循各自提供方条款，本展示仓库不分发其数据集或权重。
