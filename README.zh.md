<p align="center"><img width="50%" src="https://raw.githubusercontent.com/allenai/ai2thor/main/doc/static/Ai2-THOR.svg" /></p>
<h3 align="center"><i>面向具身智能体的近照片级逼真可交互物理仿真框架</i></h3>

<p align="center">
    <b>简体中文</b> | <a href="README.md"><b>English</b></a>
</p>

<p align="center">
    <a href="//travis-ci.org/allenai/ai2thor" target="_blank">
        <img src="https://travis-ci.org/allenai/ai2thor.svg?branch=main">
    </a>
    <a href="//github.com/allenai/ai2thor/releases">
        <img alt="GitHub release" src="https://img.shields.io/github/release/allenai/ai2thor.svg">
    </a>
    <a href="//ai2thor.allenai.org/" target="_blank">
        <img alt="Documentation" src="https://img.shields.io/website/https/ai2thor.allenai.org?down_color=red&down_message=offline&up_message=online">
    </a>
    <a href="//github.com/allenai/ai2thor/blob/main/LICENSE">
        <img alt="License" src="https://img.shields.io/github/license/allenai/ai2thor.svg?color=blue">
    </a>
    <a href="//arxiv.org/abs/1712.05474" target="_blank">
        <img src="https://img.shields.io/badge/arXiv-1712.05474-<COLOR>">
    </a>
    <a href="//www.youtube.com/watch?v=KcELPpdN770" target="_blank">
        <img src="https://img.shields.io/badge/video-YouTube-red">
    </a>
    <a href="//pepy.tech/project/ai2thor" target="_blank">
        <img alt="Downloads" src="https://pepy.tech/badge/ai2thor">
    </a>
</p>

## 🏡 仿真环境矩阵 (Environments)

<table>
    <tr>
        <td width="33%">
            <img src="https://user-images.githubusercontent.com/28768645/115940549-d0134a80-a456-11eb-8737-d89ad75a0f14.jpg" width="100%" />
        </td>
        <td width="33%">
            <img src="https://user-images.githubusercontent.com/28768645/115940534-c689e280-a456-11eb-985a-ca28e63715c7.jpg" width="100%" />
        </td>
        <td width="33%">
            <img src="https://user-images.githubusercontent.com/28768645/115940466-8b87af00-a456-11eb-92e5-25a9f28e7f6b.jpg" width="100%" />
        </td>
    </tr>
    <tr>
        <td align="center" width="33%">
            <code>iTHOR</code>
        </td>
        <td align="center" width="33%">
            <code>ManipulaTHOR</code>
        </td>
        <td align="center" width="33%">
            <code>RoboTHOR</code>
        </td>
    </tr>
    <tr>
        <td width="33%">
            面向高层级交互研究的仿真框架，助力具身常识推理（Embodied Common Sense Reasoning）探索。
        </td>
        <td width="33%">
            面向中层级交互研究的仿真框架，支持基于机械臂的视觉物体精细操控（Visual Manipulation）。
        </td>
        <td width="33%">
            面向虚实迁移（Sim2Real）研究的仿真平台，内置一系列与现实物理世界一一对应的仿真场景。
        </td>
    </tr>
</table>

## 🌍 核心特性 (Features)

**🏡 丰富场景 (Scenes).** 内置 200+ 精心打造的高品质室内场景，可通过[在线演示页面](//ai2thor.allenai.org/demo)交互探索。项目持续快速扩充可用场景数量，并增强各场景内的域随机化（Domain Randomization）能力。

**🪑 海量物体 (Objects).** 涵盖 100+ 物体类别的 2,600+ 定制家居物品模型。每件物体均配备详尽语义与物理标注，支持高度逼真的物理交互。

**🤖 多元智能体 (Agent Types).** 支持多智能体协同，内置定制化 LoCoBot 智能体、受 Kinova 3 启发的机械臂操控智能体以及无人机（Drone）智能体。

**🦾 交互动作集 (Actions).** 提供 200+ 原生交互与导航动作原语，广泛支撑各类基于物理交互与空间导航的具身智能任务。

**🖼 多模态视觉感知 (Images).** 原生提供对多种图像模态与相机参数调节的一流支持，涵盖第一人称视角 RGB 图像、实例分割图、语义分割图、深度图（Depth）、法线图（Normals）、俯视图（Top-down）、正交投影图以及第三人称视角画面。支持灵活调节图像分辨率、视场角（FOV）等相机属性。

**🗺 环境元数据 (Metadata).** 每次环境步进（Step）后均会返回详尽的环境状态传感元数据，可用于构建高度复杂的自定义强化学习奖励函数。

## 📰 最新动态 (Latest Announcements)

<table>
    <tr>
        <td align="center" width="80">
            日期
        </td>
        <td align="center" colspan="2">
            更新公告
        </td>
    </tr>
    <tr>
        <td align="center">
            5/2021
        </td>
        <td width="50%">
            <video src="https://user-images.githubusercontent.com/28768645/118589971-58cf8e80-b756-11eb-82ea-a94f84f57353.mp4"/>
        </td>
        <td>
            现已支持 <code>RandomizeMaterials</code>（材质随机化）！可在各场景中实现大规模高逼真度的视觉域随机化效果，欢迎前往 <a href="https://ai2thor.allenai.org/demo">在线演示</a> 体验。
        </td>
    </tr>
    <tr>
        <td align="center">
            4/2021
        </td>
        <td colspan="2">
            正式发布 <a href="https://ai2thor.allenai.org/manipulathor/">ManipulaTHOR</a>——AI2-THOR 框架下专注机械臂视觉物体操控的新一代子环境。完整更新日志请参阅 <a href="https://github.com/allenai/ai2thor/blob/main/doc/static/ReleaseNotes/ReleaseNotes_3.0.md">3.0.0 版本发布说明</a>。
        </td>
    </tr>
    <tr>
        <td align="center">
            4/2021
        </td>
        <td width="50%">
            <video src="https://user-images.githubusercontent.com/28768645/118590040-7a307a80-b756-11eb-9b4c-c43373bea528.mp4"></video>
            <video src="https://user-images.githubusercontent.com/28768645/118589727-d1821b00-b755-11eb-9dff-9eda97fe0998.mp4"></video>
        </td>
        <td>
            现已支持 <code>RandomizeLighting</code>（光照随机化）！提供丰富的可调参数以精细控制场景光照表现，欢迎前往 <a href="https://ai2thor.allenai.org">在线演示</a> 体验！<br/><br/>
        </td>
    </tr>
    <tr>
        <td align="center">
            2/2021
        </td>
        <td colspan="2">
            联合 CVPR 2021 <a href="https://embodied-ai.org/">Embodied AI 研讨会</a>举办 <a href="https://ai2thor.allenai.org/rearrangement/">AI2-THOR 场景重排挑战赛</a>、<a href="https://ai2thor.allenai.org/robothor/cvpr-2021-challenge/">RoboTHOR 目标导航挑战赛</a> 以及 <a href="https://askforalfred.com/EAI21/">ALFRED 挑战赛</a>。
        </td>
    </tr>
    <tr>
        <td align="center">
            2/2021
        </td>
        <td colspan="2">
            AI2-THOR v2.7.0 带来多项大幅性能加速特性！详情请参阅 <a href="https://medium.com/ai2-blog/speed-up-your-training-with-ai2-thor-2-7-0-12a650b6ab5e">官方技术博客</a>。
        </td>
    </tr>
    <tr>
        <td align="center">
            6/2020
        </td>
        <td colspan="2">
            正式推出 <a href="https://github.com/allenai/ai2thor-docker">🐳 AI2-THOR Docker</a> 轻量级封装框架，大幅简化 Docker 容器化部署流程。
        </td>
    </tr>
    <tr>
        <td align="center">
            4/2020
        </td>
        <td colspan="2">
            2.4.0 重大更新发布：所有非显式属于环境固定结构的仿真物体现均可参与物理交互并移动；同步新增多种物体类别与大量交互动作。详情请参阅 <a href="https://github.com/allenai/ai2thor/blob/main/doc/static/ReleaseNotes/ReleaseNotes_2.4.md">2.4.0 版本发布说明</a>。
        </td>
    </tr>
    <tr>
        <td align="center">
            2/2020
        </td>
        <td colspan="2">
            AI2-THOR 现包含两大核心子框架：<a href="https://ai2thor.allenai.org/ithor/">iTHOR</a> 与 <a href="https://ai2thor.allenai.org/robothor/">RoboTHOR</a>。其中 iTHOR 提供丰富的可交互物体与室内场景，RoboTHOR 则由仿真场景及其对应的物理世界实景构成。
        </td>
    </tr>
    <tr>
        <td align="center">
            9/2019
        </td>
        <td colspan="2">
            2.1.0 版本发布：新增多类物体与初始化动作，并全面提升全场景分割图像生成质量。
        </td>
    </tr>
    <tr>
        <td align="center">
            6/2019
        </td>
        <td colspan="2">
            AI2-THOR 2.0 架构全面升级！交互动作与物体状态数量翻四倍以上，新增多种视觉可辨识的物理状态变化，例如电子设备屏幕碎裂、玻璃窗破碎、易碎餐具、可盛装液体的容器、可清洗餐具以及凌乱/整理后的床铺等。同时为物体引入温度（Temperature）、质量（Mass）与显著材质（Salient Materials）等物理属性并实时反馈至元数据。结合全新上下文敏感交互机制，可自动触发物体状态演变——如将脏碗置于流动水槽下清洗、将马克杯放入咖啡机自动注满咖啡、将点燃的蜡烛放入水中熄灭，或将物体置于开启的炉灶上/冰箱内改变其温度。完整细节请参阅 <a href="https://github.com/allenai/ai2thor/blob/main/doc/static/ReleaseNotes/ReleaseNotes_2.0.md">2.0 版本发布说明</a>。
        </td>
    </tr>
</table>

## 💻 安装指南 (Installation)

### 使用 Google Colab

可通过 [AI2-THOR Colab](https://github.com/allenai/ai2thor-colab) 在 Google Colab 云端免费运行 AI2-THOR，无需本地环境配置即可便捷探索各项功能。

### 使用 pip 安装

```bash
pip install ai2thor
```

### 使用 conda 安装

```bash
conda install -c conda-forge ai2thor
```

### 使用 Docker 部署

可使用 [🐳 AI2-THOR Docker](https://github.com/allenai/ai2thor-docker)，其中已预置 Unity 3D 场景渲染所需的 X Server 环境配置。

### 极简验证示例 (Minimal Example)

安装完成后，运行以下最小示例即可验证环境是否正常工作：

```python
from ai2thor.controller import Controller
controller = Controller(scene="FloorPlan10")
event = controller.step(action="RotateRight")
metadata = event.metadata
print(event, event.metadata.keys())
```

### 系统环境要求 (Requirements)

| 组件 | 最低要求 |
| :-- | :-- |
| 操作系统 | Mac OS X 10.9+、Ubuntu 14.04+ |
| 显卡 | 支持 DX9（Shader Model 3.0）或具备 Feature Level 9.3 能力的 DX11 显卡 |
| 处理器 | 支持 SSE2 指令集 |
| Python | 3.5+ 版本 |
| Linux | 启用 GLX 模块的 X Server |

## 💬 社区支持 (Support)

**使用问答.** 如有任何关于 AI2-THOR 的疑问，欢迎前往 [GitHub Discussions 讨论区](https://github.com/allenai/ai2thor/discussions)交流。

**问题反馈.** 使用过程中如遇到故障或 Bug，请在 [GitHub Issues](https://github.com/allenai/ai2thor/issues) 提交反馈。

## 🏫 更多学习资源 (Learn more)

| 板块 | 说明 |
| :-- | :-- |
| [在线交互演示 (Demo)](https://ai2thor.allenai.org/demo/) | 在浏览器中直接实时体验并操控 AI2-THOR |
| [iTHOR 官方文档](https://ai2thor.allenai.org/ithor/documentation/) | iTHOR 仿真环境完整接口文档 |
| [ManipulaTHOR 官方文档](https://ai2thor.allenai.org/manipulathor/documentation/) | ManipulaTHOR 机械臂操控环境完整接口文档 |
| [RoboTHOR 官方文档](https://ai2thor.allenai.org/robothor/documentation/) | RoboTHOR 虚实迁移环境完整接口文档 |
| [AI2-THOR Colab](https://github.com/allenai/ai2thor-colab) | 基于 Google Colab 免费云端运行 AI2-THOR 的指南 |
| [AllenAct](https://allenact.org/) | AI2 研发的具身智能训练框架，为 AI2-THOR 提供一级原生支持 |
| [AI2-THOR Unity 后端开发](https://github.com/allenai/ai2thor/tree/main/unity#readme) | 针对 AI2-THOR Unity 后端二次开发的简明笔记集合 |
| [AI2-THOR WebGL 开发](https://github.com/allenai/ai2thor/blob/main/WEBGL.md) | 面向 Web 端（如数据标注任务）的 AI2-THOR 打包部署文档 |

## 📒 学术引用 (Citation)

若研究中使用了 AI2-THOR 或 iTHOR 场景，请引用原始 AI2-THOR 论文：

```bibtex
@article{ai2thor,
  author={Eric Kolve and Roozbeh Mottaghi and Winson Han and
          Eli VanderBilt and Luca Weihs and Alvaro Herrasti and
          Daniel Gordon and Yuke Zhu and Abhinav Gupta and
          Ali Farhadi},
  title={{AI2-THOR: An Interactive 3D Environment for Visual AI}},
  journal={arXiv},
  year={2017}
}
```

若使用了 🏘️ ProcTHOR 或程序化生成场景，请引用以下论文：

```bibtex
@inproceedings{procthor,
  author={Matt Deitke and Eli VanderBilt and Alvaro Herrasti and
          Luca Weihs and Jordi Salvador and Kiana Ehsani and
          Winson Han and Eric Kolve and Ali Farhadi and
          Aniruddha Kembhavi and Roozbeh Mottaghi},
  title={{ProcTHOR: Large-Scale Embodied AI Using Procedural Generation}},
  booktitle={NeurIPS},
  year={2022},
  note={Outstanding Paper Award}
}
```

若使用了 ManipulaTHOR 智能体，请引用以下论文：

```bibtex
@inproceedings{manipulathor,
  title={{ManipulaTHOR: A Framework for Visual Object Manipulation}},
  author={Kiana Ehsani and Winson Han and Alvaro Herrasti and
          Eli VanderBilt and Luca Weihs and Eric Kolve and
          Aniruddha Kembhavi and Roozbeh Mottaghi},
  booktitle={CVPR},
  year={2021}
}
```

若使用了 RoboTHOR 场景，请引用以下论文：

```bibtex
@inproceedings{robothor,
  author={Matt Deitke and Winson Han and Alvaro Herrasti and
          Aniruddha Kembhavi and Eric Kolve and Roozbeh Mottaghi and
          Jordi Salvador and Dustin Schwenk and Eli VanderBilt and
          Matthew Wallingford and Luca Weihs and Mark Yatskar and
          Ali Farhadi},
  title={{RoboTHOR: An Open Simulation-to-Real Embodied AI Platform}},
  booktitle={CVPR},
  year={2020}
}
```

## 👋 研发团队 (Team)

AI2-THOR 是由[艾伦人工智能研究所 (Allen Institute for AI, AI2)](//allenai.org) 旗下 [PRIOR 团队](//prior.allenai.org)打造的开源项目。
AI2 是一家致力于通过高影响力人工智能研究与工程推动人类社会进步的非营利性研究机构。

<br />

<a href="//prior.allenai.org">
<p align="center"><img width="100%" src="https://raw.githubusercontent.com/allenai/ai2thor/main/doc/static/ai2-prior.svg" /></p>
</a>
